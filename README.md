# api-cpintl `.github`

Organization control plane for **`api-cpintl`** — Community Partners International's public, prefix-free, static-first API hub.

This repository provides two things for the entire organization:

1. **Default community health files** (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `ISSUE_TEMPLATE/`, `pull_request_template.md`) inherited automatically by any `api-cpintl` repository that does not define its own.
2. **Reusable GitHub Actions workflows** inside `.github/workflows/` so domain API repositories (`geo`, `brand`, `terminology`, `research-meta`, `workspace-schemas`) stay lightweight with zero local tooling required.

> The public organization profile displayed on `https://github.com/api-cpintl` lives at `profile/README.md`, not in this root file.

## Repository Layout

```text
.github/
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── reusable-publish-pages.yml
│       ├── reusable-secret-pii-guard.yml
│       ├── reusable-validate-contracts.yml
│       ├── reusable-validate-docs.yml
│       └── validate-self.yml
├── ISSUE_TEMPLATE/
│   ├── bug-report.yml
│   ├── config.yml
│   ├── new-domain-api.yml
│   └── schema-change.yml
├── profile/
│   └── README.md
├── AGENTS.md
├── CODE_OF_CONDUCT.md
├── CODEOWNERS
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── SECURITY.md
├── SUPPORT.md
└── pull_request_template.md
```

## Calling Reusable Workflows from Domain Repositories

Because reusable workflows sit inside `.github/workflows/` of the `.github` repository, callers use the double `.github/.github/workflows/` path:

```yaml
name: validate-pr

on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  docs:
    uses: api-cpintl/.github/.github/workflows/reusable-validate-docs.yml@main
    with:
      link-check-mode: offline

  contracts:
    uses: api-cpintl/.github/.github/workflows/reusable-validate-contracts.yml@main
    with:
      openapi-entry: spec/v1/openapi.yaml

  safety:
    uses: api-cpintl/.github/.github/workflows/reusable-secret-pii-guard.yml@main
```

For publishing `dist/` to GitHub Pages, the **caller workflow** must explicitly grant `pages: write` and `id-token: write`:

```yaml
name: publish-pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    uses: api-cpintl/.github/.github/workflows/reusable-publish-pages.yml@main
    with:
      publish-dir: dist
      domain-slug: geo
      notify-portal: false
    secrets:
      PORTAL_DISPATCH_TOKEN: ${{ secrets.PORTAL_DISPATCH_TOKEN }}
```

## Licensing

* Workflows, templates, and repository configuration in this repository: **Apache-2.0** (`LICENSE`).
* Public reference datasets and documentation published by domain API repositories: typically **CC-BY-4.0** (declared per repository).
