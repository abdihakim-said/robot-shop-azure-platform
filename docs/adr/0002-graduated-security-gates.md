# 0002: Graduated security gates

**Status:** accepted

## Context

Turning every scanner to "block" on day one would stop all delivery: the upstream images carried known CVEs (16 CRITICAL in cart alone) and the Terraform had about 100 Checkov findings.

## Decision

- **Images**: Trivy fails the build on CRITICAL vulnerabilities that have a fix (`severity: CRITICAL`, `ignore-unfixed: true`, `exit-code: 1`); HIGH and MEDIUM are reported as SARIF. Every image gets a CycloneDX SBOM.
- **Code and secrets**: Semgrep and TruffleHog run on every build and report to GitHub code scanning.
- **Terraform**: tfsec and Checkov `soft_fail` on `develop` and block on other branches (`infrastructure.yml`). Accepted Checkov findings are suppressed in code with a reason.

## Alternatives considered

- **Block on HIGH**: blocks on findings nobody can fix yet; teams learn to bypass the gate.
- **Report-only everywhere**: findings pile up with no forcing function.

## Consequences

- A fixable CRITICAL never reaches ACR.
- Insecure Terraform can land on `develop`, but not beyond it.
- 44 Checkov suppressions remain, each greppable with `grep -rn checkov:skip terraform`.
