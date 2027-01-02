# GCP Project Naming Convention

Naming rules for cloud-tek Google Cloud projects, the folders that hold them, and their
labels. This document is language-agnostic and is the spec for an HCL (Terraform)
implementation. It follows the same segment model as the
[Azure Resource Naming Convention](azure-resource-naming.md) and reuses its
vocabularies.

**Status:** approved. Decisions recorded under [Decisions](#decisions).

## Design goals

1. **Consistent** — the same slug, environment codes and segment order as repositories
   and Azure resources, so `villy` + `prd` means the same thing everywhere.
2. **Collision-proof** — a project ID built from the pattern can always be created,
   whatever other GCP customers already hold.
3. **Derivable** — an ID can be computed from its segments by any tool, with no lookup.
4. **Simple** — one assembly rule, one validation step, no exception lists.

Names identify projects; **labels** (`project`, `environment`, `module`, `owner`) are
the machine-readable source of truth.

---

## GCP constraints

The project ID is the one name that has to be right on day one.

| Identifier     | Scope                 | Mutable | Rules |
|----------------|-----------------------|---------|-------|
| Project ID     | global, all of GCP    | **no**  | 6–30 chars; `[a-z0-9-]`; starts with a letter; must not end with `-`; must not be in use or previously used, deleted projects included; must not contain `google`, `ssl`, `null`, `undefined`. |
| Project name   | display only          | yes     | 4–30 chars; letters, digits, `'`, `-`, space, `!`. |
| Project number | global                | no      | Assigned by Google. |
| Folder name    | unique among siblings | yes     | 3–30 chars; starts and ends with a letter or digit; letters, digits, space, `-`, `_`. Nesting ≤ 10 levels. |
| Labels         | per resource          | yes     | Lower-case keys and values, `[a-z0-9_-]`, ≤ 63 chars. |

## Pattern

```
id   = {slug}-{env}-{module}[-qualifier]-{token}
name = {slug}-{env}-{module}[-qualifier]
```

- Segments are lower-case `[a-z0-9]`, joined by a single `-`.
- `qualifier` is the only optional segment; when absent it is dropped, never left empty.
- The **project name** is the project ID without the token.
- No **region** segment: a project is global. Regional resources inside it carry their
  own region code.
- No **type** suffix: a project ID only appears as `projects/{id}` or inside an email
  domain, where the type is already obvious.

## Segments

| Segment     | Required | Length | Charset    | Rules |
|-------------|----------|--------|------------|-------|
| `slug`      | yes      | 2–5    | `[a-z0-9]` | Project slug from [metadata.md](metadata.md). Must start with a letter. |
| `env`       | yes      | 3      | enum       | [Environment code](environments.md#environment-codes): `poc ops dev tst prf stg prd`. |
| `module`    | yes      | 3–5    | `[a-z0-9]` | Business module / workload, same code as in Azure. `core` when a project has only one module. Reserved platform codes below. |
| `qualifier` | no       | 1–4    | `[a-z0-9]` | Disambiguator (`02`, `blue`, `data`). Also used to recreate a deleted project. |
| `token`     | yes      | 4      | `[0-9a-f]` | The org token. Constant: **`0213`**. |

### Length budget

Worst case: `5 + 3 + 5 + 4 + 4` plus 4 hyphens = **25** characters, under the limit of 30.
Shortest: `ai-dev-app-0213` = 15, over the minimum of 6.

## Org token

### What it is

The first 4 hex characters of the SHA-256 of the GCP organization ID:

```bash
gcloud organizations list            # cloud-tek.io → 1007474518189
echo -n 1007474518189 | sha256sum | cut -c1-4
# 0213
```

Terraform: `substr(sha256(var.org_id), 0, 4)` with `org_id` passed as the digit string.
The org ID never changes, so neither does the token: every cloud-tek project ID ends
in `-0213`.

### Why it is used

Project IDs share one namespace with **every GCP customer** — other organizations and
personal accounts. Our segments are short and generic (`ai`, `ops`, `idp`, `chat`,
`core`, `net`), so an ID such as `ai-dev-chat` or `ops-prd-core` may already be held by
another company. Without the token, creation fails with "already exists", someone
invents a one-off suffix, and the project leaves the convention.

With the token:

- an ID rendered from the pattern can always be created, so the ID is always exactly
  what its segments say;
- the same convention works unchanged in a second GCP org (test org, acquired company,
  customer org), because each org derives its own token;
- `-0213` identifies a cloud-tek project in logs, service-account emails and
  cross-project grants.

It is **derived, not random**: a random suffix would force a lookup to find any
project's ID; a derived token lets every tool compute it from the segments.

### What it does not solve

Inside our org, a clash can only come from one of our own projects, live or deleted.
Deleted project IDs can never be reused; recreate with a new qualifier:
`villy-dev-shop-0213` → `villy-dev-shop-02-0213`. The project name stays
`villy-dev-shop`.

## Folder hierarchy

```
cloud-tek.io            organization
├─ ops                  platform landing zone
│  └─ ops-idp           seed · log · sec · bill
├─ prd                  production guardrails
│  ├─ prd-idp           network host
│  ├─ prd-villy
│  └─ prd-ai
├─ stg · tst · dev      created on first use
│  └─ dev-villy
└─ poc                  sandboxes · budget caps
   └─ poc-ai
```

- **Level 1**: environment code, exactly as in the [environment table](environments.md#environment-codes). Created on first use.
- **Level 2**: `{env}-{slug}`. Projects live here.
- No deeper levels until a project needs different IAM per module.

`{env}-{slug}` rather than the bare slug: folder names need at least 3 characters
(`ai` fails), and the console breadcrumb shows only the folder's own name.

### Why environment first, not project first

Folders exist to carry IAM and org policies, which everything below inherits. Our
controls differ by environment far more than by project.

| Concern | env → project (chosen) | project → env |
|---|---|---|
| Prod guardrails (org policies, VPC-SC, allowed regions) | Set once on `prd`; new projects inherit them | One copy per project; a missed copy leaves prod unguarded, copies drift |
| Team access | Bound on `dev-villy`; prod access is a separate, deliberate binding on `prd-villy` | One binding on `villy` also grants prod |
| Shared VPC | One host per environment, next to the projects it serves | Hosts sit outside every project subtree |
| New environment | One folder plus its policies | A subfolder in every project |
| Cost per project | Equal — `project` label | Equal — `project` label |
| Team autonomy | A team admin needs a binding per env folder | One Folder Admin binding covers the whole subtree |

This matches Google's enterprise foundations blueprint, which groups projects into
folders by environment. Revisit if a project becomes a separate business unit with
its own admins and guardrails.

## Platform projects

Shared platform projects belong to `idp`. Org-wide ones use env `ops`; network hosts
are per environment. These module codes are **reserved** — workload projects must not
use them.

| Module | Project              | Folder              | Holds |
|--------|----------------------|---------------------|-------|
| `seed` | `idp-ops-seed-0213`  | `ops/ops-idp`       | Terraform state bucket and Terraform service accounts. Created by hand once. |
| `log`  | `idp-ops-log-0213`   | `ops/ops-idp`       | Org-level log sinks, audit log storage. |
| `sec`  | `idp-ops-sec-0213`   | `ops/ops-idp`       | KMS keyrings, Security Command Center, shared secrets. |
| `bill` | `idp-ops-bill-0213`  | `ops/ops-idp`       | Billing export to BigQuery, budgets. |
| `net`  | `idp-{env}-net-0213` | `{env}/{env}-idp`   | Shared VPC host, one per environment. |

New platform codes are added to this table before use.

## Labels and tags (companion policy)

Every project carries the same keys as the Azure tags:

| Label         | Value                                                    |
|---------------|----------------------------------------------------------|
| `project`     | slug                                                     |
| `environment` | environment code                                         |
| `module`      | module code                                              |
| `owner`       | owner's email local part, `.` → `-` (e.g. `maciej-misztal`) |
| `expires`     | `YYYYMMDD` — **required in `poc`**, optional elsewhere   |

Labels drive cost reporting (they flow into the billing export) and search. They
cannot drive IAM or org policy, so one org-level secure tag, `environment`, with the
environment codes as values, is bound to every project for conditional IAM and
org-policy rules.

Sandboxes in `poc` must carry `expires`; a scheduled cleanup job deletes projects past
that date.

## Related names

| Object          | Pattern                                 | Example |
|-----------------|-----------------------------------------|---------|
| IAM principal   | Google group per the identity convention, bound on the `{env}-{slug}` folder | `gws-villy-prd-gcp-readers-sg@cloud-tek.io` |
| Workload SA     | repository name without the slug        | `be-shop-api@villy-prd-shop-0213.iam.gserviceaccount.com` |
| Terraform SA    | `tf-{slug}-{env}` in the seed project   | `tf-villy-prd@idp-ops-seed-0213.iam.gserviceaccount.com` |

Roles are bound to groups, never to individuals. Role ladder → GCP role:
`readers` → Viewer, `contrib` → Editor (not in `prd`), `admins` → Project IAM Admin +
Editor, `owners` → Owner (break-glass only in `prd`).

Resources inside projects (buckets, datasets, …) are out of scope; they get their own
type table in a future document.

## Validation

**An invalid context or rendered ID is a hard error, never a best-effort name.**

1. **Segment validation** — every required segment present, within its bounds, matching
   its charset or enum; `module` not a reserved code (unless `slug = idp`).
2. **Rendered-ID validation** — length ≤ 30 and no restricted string:

```
^(?!.*(google|ssl|null|undefined))[a-z][a-z0-9]{1,4}-(poc|ops|dev|tst|prf|stg|prd)-[a-z0-9]{3,5}(-[a-z0-9]{1,4})?-0213$
```

Terraform's RE2 engine has no look-ahead, so the restricted-string check is a separate
condition.

## Reference implementation (Terraform)

```hcl
locals {
  token = substr(sha256(var.org_id), 0, 4) # "0213"
  base  = join("-", compact([var.slug, var.env, var.module, var.qualifier]))
  id    = "${local.base}-${local.token}"
}

resource "google_project" "this" {
  project_id = local.id
  name       = local.base
  folder_id  = var.folder_ids["${var.env}-${var.slug}"]
  labels = {
    project     = var.slug
    environment = var.env
    module      = var.module
    owner       = var.owner
  }

  lifecycle {
    precondition {
      condition     = length(local.id) <= 30 && !can(regex("google|ssl|null|undefined", local.id))
      error_message = "Invalid project ID: ${local.id}"
    }
  }
}
```

## Worked examples

| Project ID               | Project name        | Folder           | Purpose |
|--------------------------|---------------------|------------------|---------|
| `villy-prd-shop-0213`    | `villy-prd-shop`    | `prd/prd-villy`  | Villy storefront, production |
| `villy-dev-shop-0213`    | `villy-dev-shop`    | `dev/dev-villy`  | Same workload, dev |
| `villy-dev-shop-02-0213` | `villy-dev-shop-02` | `dev/dev-villy`  | Recreated after deletion |
| `ai-dev-chat-0213`       | `ai-dev-chat`       | `dev/dev-ai`     | Chat assistant backend |
| `ai-poc-rag-0213`        | `ai-poc-rag`        | `poc/poc-ai`     | Sandbox (`expires` label) |
| `idp-ops-seed-0213`      | `idp-ops-seed`      | `ops/ops-idp`    | Terraform state + SAs |
| `idp-prd-net-0213`       | `idp-prd-net`       | `prd/prd-idp`    | Shared VPC host, production |
| `ops-prd-core-0213`      | `ops-prd-core`      | `prd/prd-ops`    | Single-module project |

## Existing projects

Project IDs cannot be renamed, so existing projects keep their IDs, as
[metadata.md](metadata.md) allows for legacy infrastructure. They still get a
conforming project name, the labels above, and a move into the correct folder.

## Decisions

| # | Question            | Decision |
|---|---------------------|----------|
| 1 | Uniqueness          | Org token suffix, derived from the org ID (not a readable prefix, not retry-on-clash). |
| 2 | Folder layout       | Environment first, then `{env}-{slug}`. |
| 3 | Type suffix         | None (`-prj` would leave no headroom under 30). |
| 4 | Sandbox expiry      | `expires` label required in `poc`, enforced by a cleanup job. |
