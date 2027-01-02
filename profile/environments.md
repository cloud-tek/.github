# Environments

The environments used across cloud-tek and their codes. This page is the single source of
truth for environment codes. The
[Azure Resource Naming Convention](azure-resource-naming.md) and the
[GCP Project Naming Convention](gcp-project-naming.md) both use them.

## Environment codes

| Code  | Environment           | Purpose |
|-------|-----------------------|---------|
| `poc` | Proof of concept      | Throwaway experiments and spikes; not a promotion target. |
| `ops` | Operations / IaC      | Shared platform and infrastructure-as-code resources not tied to a single app stage. |
| `dev` | Development           | Day-to-day engineering environment. |
| `tst` | Test                  | Automated and integration testing. |
| `prf` | Performance testing   | Load, stress, and performance benchmarking. |
| `stg` | Staging               | Production-like pre-release validation. |
| `prd` | Production            | Live, customer-facing environment. |

## Rules

- A code is exactly 3 lower-case characters and comes from this closed set.
- New environments are added here as 3-char codes before they may appear in a name.
- When you add a code, also update the places that list the codes explicitly: the
  `env` segment and the validation regex in the
  [GCP Project Naming Convention](gcp-project-naming.md).
