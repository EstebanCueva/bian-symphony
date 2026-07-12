# AGENTS.md

BIAN Symphony is a production-oriented external agent orchestration platform. It will use GitHub Issues as the control plane, isolated workspaces for execution, branches for source control, pull requests for review, and Codex as the agent runtime. Future BIAN delivery features must remain grounded in approved project artifacts and must not invent BIAN semantics.

## Repository layout

- `.github/`: GitHub issue forms, pull request template, and code ownership.
- `docs/adr/`: Architecture Decision Records.
- `docs/architecture/`: Product architecture, boundaries, and dependency rules.
- `docs/governance/`: Delivery policies and definitions of ready/done.
- `docs/product/`: Product direction.
- `docs/roadmap/`: Milestones, release plan, and task catalog.
- `docs/tasks/`: Task context template and future task context files.

## Commands

No application source exists yet. Until implementation tasks add toolchains, use:

- Documentation link check: `pwsh -NoProfile -File scripts/validate-doc-links.ps1` after the script exists.
- Issue form syntax check: parse `.github/ISSUE_TEMPLATE/*.yml` with a YAML parser.
- Git review: `git status --short`, `git diff --check`, and `git diff --name-only`.

If a required command, tool, permission, or secret is unavailable, stop and report the blocker instead of inventing a workaround.

## Architecture boundaries

- Planned backend: ASP.NET Core with modern .NET.
- Planned backend architecture: Clean Architecture, Domain-Driven Design, modular monolith.
- Planned frontend: Next.js with TypeScript.
- Planned persistence: PostgreSQL for platform metadata unless changed by ADR.
- GitHub orchestration, Codex runtime behavior, BIAN generation, and BIAN approval workflows are separate concerns.
- Do not introduce backend, frontend, database, BIAN, GitHub orchestration, or Codex runtime implementation unless the current issue explicitly authorizes it.

## Naming conventions

- Task branches: `codex/<task-id>-<short-description>`.
- Task identifiers: `SYM-###` for platform tasks and `BIAN-###` for BIAN delivery tasks.
- ADRs: `docs/adr/NNNN-title.md`.
- Task context files: `docs/tasks/<TASK-ID>-context.md`.
- Labels follow `type:*`, `phase:*`, `component:*`, `status:*`, `priority:*`, and `size:*`.

## Dependency rules

- Prefer standard platform dependencies and documented architectural choices.
- Do not add runtime dependencies without an issue-scoped reason and human review.
- Do not replace an approved technology without an ADR.
- Do not treat generated content as approved content.

## Testing expectations

- Validate the smallest relevant surface for the task.
- For documentation-only changes, validate links, template syntax, expected file locations, and absence of application source.
- Future source changes must include tests appropriate to the affected layer.

## Pull request expectations

- One GitHub issue represents one bounded task.
- One task receives one isolated workspace.
- One task uses one branch.
- One task produces one pull request.
- Read the current issue and its task context before editing files.
- Keep changes inside the stated scope. Propose out-of-scope findings as follow-up issues.
- Do not silently expand the task.
- Human approval is required before merging architectural or contract changes.

## Security constraints

- Do not commit secrets, tokens, credentials, or unapproved environment variables.
- Do not request privileged access unless the issue requires it.
- Stop and report a blocker when required information, permissions, or secrets are missing.
