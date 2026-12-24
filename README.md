# Robot Shop on Azure AKS: GitOps and DevSecOps platform

**A platform for a 12-service, five-language app on AKS where every change is scanned, every deploy is a Git commit, secrets never touch the repo, and SLO breaches page someone.**

[![Azure AKS](https://img.shields.io/badge/Azure-AKS-0078D4?logo=microsoftazure&logoColor=white)](#architecture)
[![Terraform](https://img.shields.io/badge/Terraform-%E2%89%A51.5-7B42BC?logo=terraform&logoColor=white)](terraform/)
[![Argo CD](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo&logoColor=white)](argocd/)
[![Helm](https://img.shields.io/badge/Helm-charts-0F1689?logo=helm&logoColor=white)](helm-charts/)
[![App: Apache-2.0 (Instana)](https://img.shields.io/badge/app-Apache--2.0%20(Instana)-blue.svg)](https://github.com/instana/robot-shop)

![Architecture: GitHub Actions builds changed services behind a Trivy gate, commits the tag to Git, Argo CD syncs to AKS; Key Vault secrets via CSI; Prometheus SLO alerts](docs/architecture.svg)

**What this shows**

- **GitOps release model:** CI never runs `kubectl`; it commits an immutable image tag and Argo CD syncs it (automatic in dev, manual in prod).
- **Graduated security gates:** Trivy blocks fixable CRITICAL CVEs, every image gets a CycloneDX SBOM, and Terraform policy findings are fixed or suppressed with a written reason.
- **Secrets out of Git:** Terraform writes secrets to Key Vault and the Secrets Store CSI driver mounts them; no secret appears in a manifest.
- **Layered Terraform:** bootstrap, shared and per-environment state, composed from reusable modules.
- **Operability:** SLO, service and database alerts, plus [engineering notes](docs/engineering-notes.md) on real incidents found while running it.

> **Who wrote what.** The application is the open-source [Stan's Robot Shop](https://github.com/instana/robot-shop) by Instana (Apache-2.0); I didn't write the app. **I built the platform around it**: Terraform, pipelines, Helm charts, GitOps, secrets, networking and observability. It is a public rebuild of platform work done at Luul Solutions, run as a lab: dev was deployed and run, then torn down for cost.

## Overview

A microservices app in five languages (Node.js, Java, Python, Go, PHP) with MySQL, MongoDB, Redis and RabbitMQ is a realistic stand-in for what most product teams run. The question this repo answers: **how do you give a team like that a platform where every change is scanned, every deploy is a Git commit, secrets never touch the repo, and you can tell when a service is breaking its SLO?**

## Architecture

<sub>Earlier diagrams: [animated walkthrough](docs/images/architecture-flow.gif) · [static PNG](docs/images/architecture.png) · [app running on AKS](images/robot-shop-platform.png)</sub>

1. **CI (GitHub Actions)** detects which services changed and builds only those, in a matrix. TruffleHog, Trivy fs and Semgrep report to GitHub code scanning as SARIF.
2. **Image gate**: Trivy fails the build on fixable CRITICAL vulnerabilities (`ignore-unfixed`); every image gets a CycloneDX SBOM. Images are pushed to ACR with an immutable `v<date>-<sha>` tag.
3. **Promote by Git**: CI commits the new tag into `helm-charts/robot-shop/values-dev.yaml`. There is no `kubectl` in CI.
4. **Argo CD** auto-syncs, prunes and self-heals dev; staging auto-syncs without self-heal; prod syncs only when a person triggers it.
5. **Runtime**: NGINX ingress with cert-manager (Let's Encrypt), NetworkPolicies, secrets mounted from Key Vault through the Secrets Store CSI driver, kube-prometheus-stack with SLO, service and database alerts.

**Terraform layout** (`terraform/`):

| Layer | Purpose |
|---|---|
| `bootstrap/` | Local state; creates the Azure Storage backend for everything else |
| `shared/` | Resources shared across environments |
| `environments/{dev,staging,prod}` | Compose the modules per environment; dev reads bootstrap/shared through `terraform_remote_state` |
| `modules/` | `aks`, `networking`, `storage` (ACR), `keyvault`, `monitoring`, `databases`, `bastion`, `backend`, `github-federated-identity` |

## Key decisions

Longer write-ups are in [docs/adr/](docs/adr/).

| Decision | Trade-off accepted | Alternative rejected |
|---|---|---|
| **Build once, promote by Git** ([ADR 0001](docs/adr/0001-promote-by-git-with-argocd.md)) | CI needs write access to the repo | `kubectl`/`helm upgrade` from CI: no single source of truth, harder rollback |
| **Auto-sync dev, manual prod** ([ADR 0001](docs/adr/0001-promote-by-git-with-argocd.md)) | Prod changes wait for a person | Auto-sync everywhere |
| **Trivy gate on fixable CRITICAL only** ([ADR 0002](docs/adr/0002-graduated-security-gates.md)) | HIGH and unfixed CRITICAL pass (reported, not blocked) | Blocking on HIGH: blocks on findings nobody can fix yet |
| **tfsec/Checkov soft-fail on `develop`, block elsewhere** ([ADR 0002](docs/adr/0002-graduated-security-gates.md)) | Insecure Terraform can land on `develop` | Hard fail everywhere from day one |
| **Key Vault + Secrets Store CSI** ([ADR 0003](docs/adr/0003-secrets-from-key-vault-csi.md)) | Pods depend on Key Vault at start-up | Kubernetes Secrets in Git (even encrypted with SOPS/Sealed Secrets) |
| **Change detection + matrix build** | More workflow logic | Rebuilding all 12 images on every push |
| **System vs user node pools** | Two pools to size | One pool where app pods can starve add-ons |

`azure-pipelines.yml` repeats the Terraform and Helm checks as Azure DevOps stages; an optional plan/apply path uses a workload-identity service connection and applies the saved plan only after the `robot-shop-dev` environment approval. Setup: [docs/azure-devops.md](docs/azure-devops.md).

## Security model

- **Supply chain**: secret scanning (TruffleHog), SAST (Semgrep), filesystem and image scanning (Trivy), SBOM per image, results in GitHub code scanning.
- **Infrastructure policy**: Checkov reports 0 failed; 55 of the 100 findings reported in October 2026 were fixed and 44 are suppressed in code, each with a `#checkov:skip` reason (`grep -rn checkov:skip terraform`).
- **Secrets**: generated by Terraform into Key Vault (expiry dates and content types set, purge protection on), mounted by the CSI driver; none in manifests. AKS has the OIDC issuer and Workload Identity enabled.
- **Network**: NetworkPolicies allow the web tier only from ingress-nginx, with explicit rules for intra-app traffic and Prometheus scraping. SSH is limited to the Bastion subnet; every subnet has an NSG; the ACR admin user is off.
- **Known gaps** (see [Roadmap](#roadmap)): public API server, service-principal secret in CI, no default-deny policy.

## Operations

- **Monitoring:** kube-prometheus-stack with SLO, service and database alert rules in `helm-charts/monitoring/templates/*-alerts.yaml`, and Grafana dashboards in `helm-charts/monitoring/dashboards/`.
- **Releases and rollback:** a release is a tag commit in `values-<env>.yaml`; rollback is `git revert`, and Argo CD syncs the previous image.
- **Drift:** dev self-heals back to Git; staging and prod show OutOfSync until a person syncs.
- **Incident history:** problems found while running the platform, with cause and fix, are in [docs/engineering-notes.md](docs/engineering-notes.md).
- **Cost:** dev (Standard-tier AKS, 1–2 × D2s_v3 nodes, Basic ACR, Log Analytics) is roughly $150–250/month in East US; Free tier plus a single node brings it well under $100. Run `terraform destroy` when you're done.

## Failure modes

| Failure | What happens |
|---|---|
| Bad release reaches dev | `git revert` the tag commit; Argo CD syncs the previous image. |
| Someone edits the cluster by hand | Dev: Argo CD self-heals back to Git. Staging and prod: shows as OutOfSync until a person syncs. |
| Fixable CRITICAL CVE in an image | The Trivy gate fails the build; nothing is pushed or committed. |
| Service breaching its SLO | Prometheus SLO and service alerts in `helm-charts/monitoring/templates/*-alerts.yaml`. |
| NetworkPolicy blocks monitoring | Happened (namespace-wide default-deny blocked Prometheus); see [engineering notes](docs/engineering-notes.md) #1. |
| Argo CD prunes something it shouldn't | Happened with an ingress; fix and cause in the engineering notes. |
| MongoDB OOMKilled after a version bump | Happened; memory request/limit raised to 256Mi/512Mi, see the engineering notes. |
| Deploy pipeline can't push the tag commit | The final deploy runs in January 2026 failed at this step; deploys only run when `DEPLOY_ENABLED` is `true`. |

## How to run

The static checks need no Azure account (this is what the `validate` workflow runs):

```bash
cd terraform && terraform fmt -check -recursive
for d in bootstrap shared environments/dev environments/staging environments/prod; do
  (cd $d && terraform init -backend=false -input=false >/dev/null && terraform validate); done
cd ../helm-charts && helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm dependency build robot-shop && helm lint robot-shop -f robot-shop/values-dev.yaml
```

To deploy dev (Azure subscription, Azure CLI, Terraform ≥ 1.5, kubectl, Helm; creates billable resources):

```bash
cd terraform/bootstrap && terraform init && terraform apply
cd ../environments/dev && cp terraform.tfvars.example terraform.tfvars   # edit values
terraform init -backend-config="storage_account_name=<from bootstrap output>" \
               -backend-config="container_name=tfstate" \
               -backend-config="key=dev/terraform.tfstate" \
               -backend-config="resource_group_name=robot-shop-tfstate-rg"
terraform apply -var="backend_storage_account_name=<from bootstrap output>"
az aks get-credentials -g robot-shop-dev-rg -n robot-shop-dev-aks
kubectl apply -f argocd/robot-shop-dev.yaml
```

## Roadmap

- **Private API server**: `authorized_ip_ranges` is empty and local accounts are enabled. Restrict to CI and admin IPs or go private, and enforce Entra ID auth.
- **OIDC in CI**: workflows still use a service-principal secret (`AZURE_CREDENTIALS`) although the federated-identity module exists.
- **Narrow `lifecycle.ignore_changes`** on the AKS cluster (network profile, identity): it can hide drift.
- **Managed databases**: MySQL, MongoDB and Redis run in-cluster as single replicas. Use Azure Database for MySQL, Cosmos DB (Mongo API) and Azure Cache for Redis; the `databases` module is a start.
- **Finish staging and prod**: their Terraform validates in CI, but the Helm values files are drafts containing template expressions, which Helm doesn't evaluate in values files. Pass per-environment values from Terraform to Argo CD as parameters, as `argocd/monitoring.yaml.tpl` already does.
- **Default-deny** ingress and egress, with an egress allow-list (DNS, Stripe, Key Vault).
- **Clear the remaining 44 Checkov suppressions**: mostly Premium SKUs, customer-managed keys and private networking that needs self-hosted runners.
- **Base images**: the cart image is still on Node 14.

### Repository layout

```
terraform/                  bootstrap, shared, environments/{dev,staging,prod}, modules/
helm-charts/                umbrella chart (robot-shop), per-service charts, monitoring chart + dashboards
argocd/, argocd-apps/       Argo CD applications per environment
.github/workflows/          build-and-push, infrastructure, security-scan, pr-validation, validate
azure-pipelines.yml         Azure DevOps equivalent
cart/ catalogue/ … web/     upstream Robot Shop services (Instana, Apache-2.0)
docs/                       architecture, ADRs, engineering notes, Azure DevOps setup
```

---

Built by Abdihakim Said · HumanLayer AI ([humanlayer.uk](https://humanlayer.uk)). Application code © Instana, Apache-2.0.
