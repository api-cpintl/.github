## Summary

<!-- Describe what changed and why. Link related issues (e.g., Closes #12). -->

## Change Type

- [ ] `feat` — Additive API endpoint, optional field, or new dataset slice
- [ ] `fix` — Correction to data, schema, workflow, or endpoint behavior
- [ ] `docs` — Documentation, OpenAPI description, or metadata only
- [ ] `chore` — Workflow maintenance, linting, or dependency updates
- [ ] `BREAKING CHANGE` — Incompatible change requiring a new major path (`/v2/`)

## Quality & Public-Data Checklist

- [ ] No serial numeric prefixes (`00-`, `01-`, `001-`) were added to files or folders.
- [ ] No secrets, credentials, personal phone numbers/emails, or non-public beneficiary/operational records are included.
- [ ] Source data licenses allow public redistribution and are attributed in `governance/licensing.md` (if data changed).
- [ ] OpenAPI 3.1.2 / JSON Schema Draft 2020-12 changes pass validation checks (if contracts changed).
- [ ] Breaking changes keep the prior major version active alongside a deprecation notice in `meta.json` and `versions.json` (if applicable).
