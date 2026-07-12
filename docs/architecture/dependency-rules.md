# Dependency Rules

## Technology direction

- Backend: ASP.NET Core and modern .NET.
- Backend architecture: Clean Architecture, Domain-Driven Design, modular monolith.
- Frontend: Next.js with TypeScript.
- Persistence: PostgreSQL for platform metadata.
- Work tracker: GitHub Issues and GitHub Projects.
- Source control and reviews: GitHub branches and pull requests.
- Agent runtime: Codex.

## Architecture rules

- Domain logic must not depend on infrastructure.
- Application use cases coordinate domain behavior through interfaces.
- Infrastructure implements external adapters.
- Web/API layers depend on application contracts.
- Cross-module access must use explicit contracts.

## Change control

Replacing an approved technology or dependency direction requires an ADR and human approval.
