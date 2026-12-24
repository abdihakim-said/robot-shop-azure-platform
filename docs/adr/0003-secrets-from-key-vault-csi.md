# 0003: Secrets from Key Vault via the Secrets Store CSI driver

**Status:** accepted

## Context

The services need database, RabbitMQ, Redis and Stripe credentials. Nothing secret should be in the repo, including the Helm values Argo CD reads.

## Decision

Terraform generates random passwords and writes them to Key Vault (with expiry dates, content types and purge protection). Charts define `SecretProviderClass` resources (for example `helm-charts/redis`, `rabbitmq`, `payment`) and pods mount the secrets through the Secrets Store CSI driver. AKS has the OIDC issuer and Workload Identity enabled; Argo CD gets the Key Vault name, tenant and identity client ID as parameters from Terraform outputs (`argocd/monitoring.yaml.tpl`).

## Alternatives considered

- **Sealed Secrets or SOPS in Git**: works, but key rotation and re-encryption become a Git workflow, and the ciphertext lives forever in history.
- **External Secrets Operator**: a good option; CSI was chosen because it is the AKS add-on path and needs no extra controller.

## Consequences

- No secret values in Git or in rendered manifests.
- Pods depend on Key Vault being reachable at start-up.
- CI itself still uses a service-principal secret; moving CI to OIDC is listed as a next step.
