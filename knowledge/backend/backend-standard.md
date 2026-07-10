# Backend Standard

## Stack

- .NET 10 Web API
- Minimal APIs initially
- PostgreSQL for relational persistence
- Redis for cache and short-lived coordination
- RabbitMQ for asynchronous events
- Qdrant for vector search and memory retrieval

## API Rules

- Use `/api/{resource}` paths.
- Return JSON.
- Keep endpoint handlers thin.
- Put business logic into services/domain modules.
- Use explicit request/response models for non-trivial endpoints.

## Error Handling

Return consistent error responses:

```json
{
  "error": "short_code",
  "message": "Human readable message",
  "traceId": "..."
}
```

## Verification

Before handoff:

- `dotnet restore`
- `dotnet build`
- relevant tests when present