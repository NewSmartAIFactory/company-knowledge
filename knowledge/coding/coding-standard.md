# Coding Standard

## Principles

- Prefer simple, readable code over clever code.
- Keep changes scoped to the task.
- Use existing project patterns before adding new abstractions.
- Add abstractions only when they remove real duplication or isolate real complexity.
- Avoid unrelated refactors during feature work.

## Naming

- Use clear domain names.
- Avoid vague names such as `data`, `manager`, `helper`, or `utils` unless the scope is truly generic.
- API DTOs should use request/response naming when they cross service boundaries.

## Comments

- Comment why a non-obvious decision exists.
- Do not comment what straightforward code already says.

## Verification

Every completed engineering task should report:

- Files changed
- Build/test commands run
- Result
- Known risks or gaps