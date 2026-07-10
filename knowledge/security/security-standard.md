# Security Standard

## Principles

- Secure by default.
- Least privilege.
- No secrets in source code.
- Every approval, decision, and agent action should be auditable.

## Must Review

- Authentication and authorization
- API endpoints that mutate data
- Secrets and environment variables
- External webhooks
- File uploads
- Agent tool permissions
- Production deployment changes

## Dependency Policy

- Prefer established packages.
- Avoid abandoned packages.
- Review vulnerability reports before release.
- Do not blindly run force-fix commands that introduce breaking changes.

## Secrets

- Local development secrets go in ignored `.env` files or user secrets.
- Production secrets belong in a secret manager.