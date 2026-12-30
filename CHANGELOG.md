# Changelog

All notable changes to `api-cpintl/.github` are documented in this file. This repository follows [Semantic Versioning](https://semver.org/) and Conventional Commits.

## [1.0.0] - 2026-12-30

### Added

- Initial prefix-free `api-cpintl/.github` control-plane repository layout.
- Organization profile landing page in `profile/README.md` (including `google-catalog` in the core repository table).
- Dual organization owner and contact person entries (`bgd.cpms@cpintl.org` and `ariful@cpintl.org`) across `CODEOWNERS`, `README.md`, `profile/README.md`, `AGENTS.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `LICENSE`, and `ISSUE_TEMPLATE/config.yml`.
- Reusable GitHub Actions workflows: `reusable-validate-docs.yml`, `reusable-validate-contracts.yml`, `reusable-secret-pii-guard.yml`, and `reusable-publish-pages.yml`.
- Self-validation CI workflow in `.github/workflows/validate-self.yml` (`docs`, `safety`, `actionlint`) and `.github/dependabot.yml`.
- Issue forms (`new-domain-api.yml`, `schema-change.yml`, `bug-report.yml`, `config.yml`) and `pull_request_template.md`.
- Repository hygiene files (`.editorconfig`, `.gitattributes`, `.gitignore`).

### Fixed

- Added `"MD025": { "front_matter_title": "" }` to the fallback `markdownlint` config in `reusable-validate-docs.yml` to match `api-cpintl/standards/rulesets/markdownlint.json`.
- Set `check-keys: false` under `yamllint` `truthy` rules in `reusable-validate-docs.yml` to avoid false positives on GitHub Actions `on:` keys.
- Replaced falsy-zero expression `inputs.scan-history && 0 || 1` in `reusable-secret-pii-guard.yml` with explicit conditional checkout steps for `fetch-depth: 0` vs `fetch-depth: 1`.
- Added optional `artifact-name` input to `reusable-publish-pages.yml` so separate build jobs can pass compiled `dist/` artifacts via `actions/download-artifact@v4`.
- Replaced draft `LICENSE` body with an accurate SPDX `Apache-2.0` notice referencing the unmodified official license text URL.
