# AGENTS.md — api-cpintl/.github

Guidance for AI assistants modifying files in this repository.

## Conventions

1. **Prefix-free naming:** Do not add numeric serial prefixes (`00-`, `01-`, `001-`) to folders, docs, or workflows. Keep GitHub-reserved root community files uppercase (`README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `CODEOWNERS`, `LICENSE`, `AGENTS.md`).
2. **GitHub paths:** Keep public org landing content in `profile/README.md`. Keep reusable workflows in `.github/workflows/`.
3. **Reusable workflow safety:**
   - Pass `workflow_call` inputs through `env:` before referencing them inside `run:` shell commands.
   - Never reference `secrets.*` inside step or job `if:` conditions (map to `env:` and check inside bash instead).
   - Keep default `permissions:` minimal (`contents: read`), elevating only inside `reusable-publish-pages.yml` (`pages: write`, `id-token: write`).
   - Redact matched values in `reusable-secret-pii-guard.yml` so public Actions logs do not expose leaked strings.
4. **Public data boundary:** Never commit secrets, personal emails (other than approved org contacts), phone numbers, beneficiary/patient records, or proprietary grant documents.
5. **Change validation:** Ensure YAML indentation uses 2 spaces and passes `validate-self.yml` (`actionlint`, docs lint, and secret/PII guard).
