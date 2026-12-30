# AGENTS.md — api-cpintl/.github

Guidance for AI assistants modifying files in this repository.

## Organization Owners and Contacts

- `bgd.cpms@cpintl.org`
- `ariful@cpintl.org`

Keep both contact addresses synchronized across `CODEOWNERS`, `README.md`, `profile/README.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, `LICENSE`, and `ISSUE_TEMPLATE/config.yml` unless instructed otherwise by the owners.

## Conventions

1. **Prefix-free naming:** Do not add numeric serial prefixes (`00-`, `01-`, `001-`) to folders, docs, or workflows. Keep GitHub-reserved root community files uppercase (`README.md`, `AGENTS.md`, `CHANGELOG.md`, `CODEOWNERS`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `LICENSE`).
2. **GitHub paths:** Keep public org landing content in `profile/README.md`. Keep reusable workflows in `.github/workflows/`.
3. **Markdownlint parity:** Keep the fallback config in `.github/workflows/reusable-validate-docs.yml` aligned with `api-cpintl/standards/rulesets/markdownlint.json`, including `"MD025": { "front_matter_title": "" }`.
4. **Reusable workflow safety:**
   - Pass `workflow_call` inputs through `env:` before referencing them inside `run:` shell commands.
   - Never reference `secrets.*` inside step or job `if:` conditions (map to `env:` and check inside bash instead).
   - Avoid `inputs.flag && 0 || 1` expressions in GitHub Actions because `0` is falsy; use separate conditional checkout steps for `fetch-depth: 0` vs `fetch-depth: 1`.
   - Keep default `permissions:` minimal (`contents: read`), elevating only inside `reusable-publish-pages.yml` (`pages: write`, `id-token: write`).
   - Redact matched values in `reusable-secret-pii-guard.yml` so public Actions logs do not expose leaked strings.
5. **Public data boundary:** Never commit secrets, personal emails (other than approved org contacts), phone numbers, beneficiary/patient records, or proprietary grant documents.
6. **Change validation:** Use 2-space YAML indentation, LF line endings, and verify changes pass `validate-self.yml` (`docs`, `safety`, and `actionlint`).
