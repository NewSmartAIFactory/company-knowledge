# Architecture Standard

## Starting Style

NewSmartAIFactory starts as a modular monolith:

- One deployable API
- Clear domain modules
- Independent boundaries inside the codebase
- Option to split into services later

## Core Modules

- Identity
- Agent Management
- Workflow
- Project Management
- Task Management
- Memory
- Communication
- Notification
- Approval
- Reporting
- Knowledge
- Integrations

## Architecture Rules

- Domain rules should not depend on infrastructure details.
- External integrations should be isolated behind interfaces/adapters.
- Workflow orchestration should be event-driven where practical.
- Important architecture changes require an ADR.

## ADR Required When

- Introducing new infrastructure
- Changing data storage
- Changing API contract strategy
- Changing security model
- Adding recurring cloud cost
- Splitting a module into a separate service