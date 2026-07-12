# SYM-000 Task Context

## Task identifier

`SYM-000`

## Goal

Bootstrap BIAN Symphony as a real GitHub project with governance, workflow, architecture documentation, planning assets, and task context infrastructure.

## Business reason

The project needs a durable foundation before implementation work begins so future agent tasks are bounded, reproducible, reviewable, and safe.

## In scope

- Root agent guidance.
- Repository workflow policy.
- Governance documentation.
- Architecture documentation.
- ADRs.
- GitHub issue and pull request templates.
- CODEOWNERS.
- Contribution and security policies.
- Task context template.
- Initial release plan and task catalog.
- GitHub labels and milestones when permissions allow.

## Out of scope

- Backend implementation.
- Frontend implementation.
- Database code or migrations.
- BIAN functionality.
- GitHub orchestration implementation.
- Codex runtime implementation.
- Any task beyond SYM-000.

## Dependencies

- GitHub issue #1.
- Repository `main` branch.
- GitHub CLI authentication.

## Files expected to change

- `AGENTS.md`
- `WORKFLOW.md`
- `README.md`
- `.github/`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `docs/`

## Architecture constraints

- Use English for repository artifacts.
- Preserve the Apache License 2.0.
- Use `main` as the base branch.
- Use one isolated workspace, one task branch, and one pull request.
- Do not introduce application source code.

## Acceptance criteria

- Required governance and documentation files exist.
- Initial ADRs exist.
- GitHub issue and pull request templates exist.
- Task context template exists.
- Initial roadmap and task catalog exist.
- Issue form syntax and documentation links are validated.
- No application source code is introduced.

## Required validations

- Parse GitHub issue forms as YAML.
- Check internal Markdown links.
- Verify expected template locations.
- Confirm no application source files were introduced.
- Run `git diff --check`.

## Decisions made

- Use issue #1 as the authoritative source for SYM-000 scope.
- Derive the initial task catalog from issue #1 because no separate approved project plan existed in the repository.
- Use exact milestone names with em dashes to match the existing `M0 — Project Foundation` milestone.

## Open risks

- GitHub Projects configuration requires additional token scopes or manual setup.

## Handoff notes

Labels and milestones were configured when permissions allowed. GitHub Project setup should be completed manually or after refreshing GitHub CLI scopes with `project` and `read:project`.
