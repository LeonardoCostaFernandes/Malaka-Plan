# Security Policy

## Scope

LABI is at an early planning stage. This file describes intended handling practices; it is not a claim that a production security programme or certification is already in place.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue. Contact the repository owner privately through GitHub's security reporting mechanism, if enabled, or request a private contact channel.

Include affected component, impact, reproduction steps and any suggested mitigation. Do not include real customer secrets or personal data in the report.

## Sensitive information

Never commit:
- API keys, passwords, tokens or private keys
- Client documents, exports or database backups
- Personal data or confidential business information
- Production configuration or private deployment details

If a secret is committed, revoke or rotate it immediately. Removing it from the latest commit does not guarantee that it is gone from Git history or forks.

## Security design expectations

- Enforce tenant isolation and least privilege.
- Store credentials outside source control.
- Validate all tool inputs and external content.
- Treat retrieved content as untrusted.
- Require approval for consequential external actions.
- Apply rate limits, quotas and budget limits.
- Maintain audit events without unnecessarily recording sensitive content.
- Test backup restoration and deletion workflows.
- Document data flows, subprocessors and retention.

## Responsible disclosure

Give maintainers reasonable time to investigate and fix a report before public disclosure.