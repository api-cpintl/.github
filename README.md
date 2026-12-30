# api-cpintl `.github`

Organization control plane for **`api-cpintl`** — Community Partners International's public, prefix-free, static-first API hub.

This repository provides two things for the entire organization:

1. **Default community health files** (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `ISSUE_TEMPLATE/`, `pull_request_template.md`) inherited by any `api-cpintl` repository that does not define its own.
2. **Reusable GitHub Actions workflows** inside `.github/workflows/` so domain API repositories (`geo`, `brand`, `terminology`, `research-meta`, `workspace-schemas`, and `google-catalog`) stay lightweight with minimal local tooling required.

> The public organization profile displayed on `https://github.com/api-cpintl` lives at `profile/README.md`, not in this root file.

## Organization Owners and Contacts

| Role | Contact |
| :--- | :--- |
| **Organization Owner & Contact Person** | `bgd.cpms@cpintl.org` |
| **Organization Owner & Contact Person** | `ariful@cpintl.org` |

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
├── .editorconfig
├── .gitattributes
├── .gitignore
├── AGENTS.md
├── CHANGELOG.md
├── CODEOWNERS
├── CODE_OF_CONDUCT.md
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
      standards-repo: api-cpintl/standards
      standards-ref: main
      use-org-standards: true
      link-check-mode: offline

  contracts:
    uses: api-cpintl/.github/.github/workflows/reusable-validate-contracts.yml@main
    with:
      standards-repo: api-cpintl/standards
      standards-ref: main
      use-org-standards: true
      openapi-entry: spec/v1/openapi.yaml

  safety:
    uses: api-cpintl/.github/.github/workflows/reusable-secret-pii-guard.yml@main
    with:
      scan-history: true
```

For publishing `dist/` to GitHub Pages, the **caller workflow** must grant `pages: write` and `id-token: write`. If `dist/` is built in an earlier job instead of committed to the branch, pass the uploaded artifact name via `artifact-name`:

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
      artifact-name: ""
      domain-slug: geo
      notify-portal: false
    secrets:
      PORTAL_DISPATCH_TOKEN: ${{ secrets.PORTAL_DISPATCH_TOKEN }}
```

## What `reusable-validate-docs.yml` Checks

- **Markdownlint (`markdownlint-cli2`):** Uses `rulesets/markdownlint.json` from `api-cpintl/standards` when `use-org-standards: true`, or an identical built-in fallback config that includes `"MD025": { "front_matter_title": "" }` so YAML front matter `title:` fields work cleanly alongside `# Heading` titles.
- **YAML lint (`yamllint`):** Disables line-length and document-start noise and sets `check-keys: false` under `truthy` so GitHub Actions `on:` keys pass without false positives.
- **Link checking (`lychee`):** Supports `offline` (default, relative links), `online`, or `skip`.

## Supporting Files

- [profile/README.md](profile/README.md) — public organization landing page
- [AGENTS.md](AGENTS.md) — guardrails for AI coding assistants
- [CHANGELOG.md](CHANGELOG.md) — notable changes to this repository
- [CODEOWNERS](CODEOWNERS) — organization owners (`bgd.cpms@cpintl.org` and `ariful@cpintl.org`)
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — community expectations and enforcement contacts
- [CONTRIBUTING.md](CONTRIBUTING.md) — naming, Conventional Commits, and versioning rules
- [SECURITY.md](SECURITY.md) — private reporting for vulnerabilities and accidental data exposure
- [SUPPORT.md](SUPPORT.md) — routing guide for issues and questions
- [LICENSE](LICENSE) — Apache-2.0 SPDX notice for workflows, templates, and configs

## Licensing

- Workflows, templates, and repository configuration in this repository: **Apache-2.0** (`LICENSE`).
- Public reference datasets and documentation published by domain API repositories: typically **CC-BY-4.0** (declared per repository).
