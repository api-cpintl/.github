# Security Policy

## Reporting a Vulnerability or Accidental Data Exposure

**Do not open a public GitHub issue** for security vulnerabilities, exposed credentials, or accidentally committed private/sensitive data.

Report concerns privately to both organization owners:

- **Emails:** `bgd.cpms@cpintl.org` and `ariful@cpintl.org`
- **Subject line:** `[SECURITY][api-cpintl] <repo-name> — brief summary`

Include in your report:

1. The affected repository and file path, URL, or workflow run link.
2. A short description of the issue or potential exposure.
3. Steps to reproduce (without copying live credentials or personal data into the email body if avoidable).

## Response Targets

- **Acknowledgment:** Typically within 2 business days.
- **Triage and containment (revoking secrets / scrubbing exposure):** Prioritized immediately upon verification.
- **Remediation notice:** Shared once fixed or mitigated.

## Scope

In scope for `api-cpintl`:

- Public JSON/YAML endpoints and OpenAPI 3.1.2 specs hosted on `api-cpintl.github.io`.
- Reusable GitHub Actions workflows and templates in `api-cpintl/.github`.
- Accidental commits of tokens, keys, personal contact details, or non-public humanitarian/beneficiary records.

Because public static endpoints are served via GitHub Pages with open read-only CORS (`*`), please report any unexpected executable content, broken integrity references, or unauthorized repository dispatch triggers.

## Public-Data Rule

Deleting a sensitive file in a new commit does **not** remove it from Git history. If sensitive data is pushed to a public repository, rotate any affected credentials immediately and notify `bgd.cpms@cpintl.org` and `ariful@cpintl.org` so maintainers can purge Git history and contact GitHub Support if cached.
