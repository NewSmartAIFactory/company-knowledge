# Database Standard

## Primary Database

PostgreSQL is the default relational database.

## Naming

- Tables: plural snake_case, for example `projects`, `agent_runs`
- Columns: snake_case
- Primary key: `id`
- Timestamps: `created_at_utc`, `updated_at_utc`

## Data Rules

- Store decisions and audit logs immutably where practical.
- Avoid deleting business-critical history.
- Prefer explicit status fields over ambiguous nullable timestamps.

## Migration Rules

- Every schema change must be reviewable.
- Destructive migrations require approval.
- Include rollback guidance for high-risk migrations.