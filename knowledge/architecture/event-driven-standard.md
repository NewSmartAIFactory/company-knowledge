# Event-Driven Standard

## Purpose

Events decouple agents and modules so the factory can scale without direct dependencies between roles.

## Event Naming

Use past-tense event names:

- RequirementSubmitted
- SprintPlanned
- TaskAssigned
- AgentBlocked
- DecisionRequested
- DecisionApproved
- TestFailed
- ReleaseApproved

## Event Payload Rules

Every event should include:

- eventId
- eventType
- occurredAtUtc
- correlationId
- source
- projectId when applicable
- payload

## Avoid

- Events that are actually commands
- Large payloads that duplicate full documents
- Hidden side effects without audit logging