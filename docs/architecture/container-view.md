# Container View

This is a target architecture view only. No containers are implemented in M0.

## Planned containers

- Web application: Next.js with TypeScript for human workflows.
- API application: ASP.NET Core for orchestration and platform APIs.
- Platform metadata store: PostgreSQL for tasks, workspaces, pull requests, audit state, and integration metadata.
- Agent workspace runner: execution boundary responsible for isolated workspace lifecycle.
- GitHub integration adapter: integration boundary for issues, labels, projects, branches, and pull requests.

## Review boundary

Generated outputs must flow through pull requests and human approval before becoming approved artifacts.
