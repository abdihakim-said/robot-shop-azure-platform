# 0001: Build once, promote by Git, Argo CD deploys

**Status:** accepted

## Context

Twelve services ship independently. Deploying from CI with `kubectl` or `helm upgrade` would leave the cluster as the only record of what's running, and rollback would mean re-running old pipelines.

## Decision

CI builds only the services that changed, tags each image `v<date>-<sha>`, pushes it to ACR and commits the new tag into `helm-charts/robot-shop/values-dev.yaml`. Argo CD watches the repo. Dev (`argocd/robot-shop-dev.yaml`) has automated sync with `prune` and `selfHeal`; staging auto-syncs without self-heal; prod (`argocd/robot-shop-prod.yaml`) has no `automated` block, so a person triggers every sync.

## Alternatives considered

- **Push-based deploys from CI**: simpler, but CI then needs cluster credentials and Git stops being the source of truth.
- **Argo CD Image Updater**: avoids CI committing to the repo, but adds a component and makes promotions less visible in Git history.
- **Auto-sync in prod**: rejected; prod changes should have a human trigger.

## Consequences

- Rollback is `git revert` of the tag commit.
- CI needs write access to the repo; the final deploy runs in January 2026 failed at exactly this step.
- Promotion to staging and prod is not automated yet; the values files there are drafts.
