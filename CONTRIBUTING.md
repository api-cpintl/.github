# Contributing to `api-cpintl`

Thank you for helping improve `api-cpintl` public specifications, schemas, and reference datasets.

## Organization Contacts

For governance or cross-repository questions, contact the organization owners at `bgd.cpms@cpintl.org` and `ariful@cpintl.org`, or open an issue in the relevant repository.

## Before You Open a Pull Request

1. **Respect the public-data boundary:** Every repository in `api-cpintl` is public. Do not submit beneficiary records, patient/clinical entries, staff personal contact details, internal grant/voucher documents, OAuth secrets, or credentials.
2. **Check redistribution licenses:** Confirm that third-party reference datasets or clinical terminologies permit public redistribution before adding them. Record attribution in the domain repo's `governance/licensing.md`.
3. **Use prefix-free naming:**
   - Folders, docs, and workflows use lowercase `kebab-case` without numeric prefixes (`governance/`, `spec/`, `schemas/`, `data/`, `validate-pr.yml`).
   - Architecture Decision Records (ADRs) use ISO dates (`YYYY-MM-DD-topic.md`).
   - Static endpoints use `.json` suffixes under major-version paths (`/v1/`, `/v2/`).
   - JSON keys and query parameters use `camelCase`; OpenAPI schema names use `PascalCase`.
4. **Markdown front matter:** Standard documentation files with YAML front matter `title:` blocks plus a `# Heading` are supported by `reusable-validate-docs.yml` (`MD025`).

## Contribution Workflow (Browser or CLI)

You do not need heavy local build tools to contribute — GitHub Actions runs validation automatically:

1. Open an issue using the appropriate template (`new-domain-api`, `schema-change`, or `bug-report`) for non-trivial changes.
2. Edit files in a fork or feature branch via the GitHub web editor, GitHub CLI (`gh`), or Termux/Git.
3. Follow **Conventional Commits** for PR titles and commit messages:
   - `feat(geo): add south-asia regional filter slice`
   - `fix(schemas): quote null type in problem-details schema`
   - `docs(standards): clarify sunset header format`
   - `BREAKING CHANGE:` for changes that require a new `/v2/` major path.
4. Confirm all automated checks pass (`docs`, `contracts`, and `safety`).

## Versioning Rule

- Additive, backward-compatible updates (new optional fields, new paths, refreshed data) update `/v1/` in place and bump minor/patch in `info.version`.
- Breaking changes (removed/renamed fields, type changes, tightened enums) must deploy under a new major path (`/v2/`) alongside `/v1/` with a deprecation notice in `meta.json` and `versions.json`.

## Licensing of Contributions

Unless stated otherwise in a domain repository:

- Code, scripts, and GitHub Actions workflows are contributed under **Apache-2.0**.
- Documentation and public reference data are contributed under **CC-BY-4.0**.
