# api-cpintl

Public, read-only, static-first API hub maintained by **Community Partners International (CPI)** contributors.

Every repository in this organization serves versioned, open-CORS JSON endpoints, OpenAPI 3.1.2 contracts, and JSON Schema Draft 2020-12 definitions built in the cloud via GitHub Actions and published through GitHub Pages.

## Public API Architecture

* **Root Portal & Global Catalog:** `https://api-cpintl.github.io/`
* **Standards & Naming Policy:** `https://github.com/api-cpintl/standards`
* **Shared JSON Schemas (Draft 2020-12):** `https://api-cpintl.github.io/schemas/v1/`
* **Pinned CDN Mirror:** `https://cdn.jsdelivr.net/gh/api-cpintl/<domain>@<tag>/dist/v1/...`

## Core Repositories

| Repository | Purpose | Endpoint Base |
| :--- | :--- | :--- |
| `.github` | Org-wide reusable workflows, issue forms, and security/contribution policies | Control plane only |
| `api-cpintl.github.io` | Portal landing page and global `catalog/v1/index.json` | `https://api-cpintl.github.io/` |
| `standards` | Naming conventions, OpenAPI 3.1.2 style guide, deprecation policy, rulesets | `https://api-cpintl.github.io/standards/` |
| `schemas` | Shared RFC 9457 error, envelope, and version-meta schemas | `https://api-cpintl.github.io/schemas/v1/` |
| `geo` | Public reference geography and administrative metadata | `https://api-cpintl.github.io/geo/v1/` |
| `terminology` | License-cleared clinical/public-health classification metadata | `https://api-cpintl.github.io/terminology/v1/` |

## Public Data Boundary

`api-cpintl` publishes **public reference data and technical specifications only**. Beneficiary records, patient/clinical data, camp-level operational files, staff details, grant financials, and internal or third-party restricted datasets do not belong in this organization.

## Governance & Contact

* Propose a domain API or report a broken endpoint via repository Issues.
* Report security or accidental data-exposure concerns privately to `ariful@cpintl.org` , or `bgd.cpms@cpintl.org` (see `SECURITY.md`).
* Code and workflows: **Apache-2.0**. Public datasets and docs: **CC-BY-4.0** unless noted otherwise in a domain repository.
