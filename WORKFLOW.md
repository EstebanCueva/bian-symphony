# BIAN Symphony Workflow

BIAN Symphony uses GitHub Issues as the delivery control plane. The first implementation uses GitHub rather than Linear.

## Issue eligibility

An issue is eligible for agent execution when it has:

- A clear task identifier.
- Acceptance criteria.
- Scope boundaries.
- Required context or a task context file.
- Labels for type, phase, component, priority, size, and workflow status.
- `status:ready-for-agent`.

Issues with `status:needs-context`, `status:blocked`, or unclear acceptance criteria are not eligible.

## Ready for agent

A human owner moves an issue to ready when the issue can be executed without relying on chat history. The task may use only repository files, issue content, approved artifacts, and explicitly listed dependencies as context.

## Workspace and branch naming

- Workspace: one isolated checkout per issue, named with the task identifier and short title when possible.
- Branch: `codex/<task-id>-<short-description>`.
- Base branch: `main` unless an issue explicitly states otherwise.

## Execution rules

- One GitHub issue represents one bounded task.
- One task receives one isolated workspace.
- One task uses one branch.
- One task produces one pull request.
- Do not combine unrelated refactors with feature work.
- Do not modify files outside the stated scope unless required to keep the repository buildable.
- Out-of-scope findings must be proposed as separate follow-up issues.
- Human approval is required before merging architectural or contract changes.

## Retry behavior

Retries must reuse the same issue and preserve the one-task boundary. A retry may use a fresh isolated workspace and may push to the same task branch only when doing so does not overwrite human work. If human commits exist, coordinate through the pull request.

## Pull request creation

Each task branch must produce one pull request targeting `main`. The pull request must summarize scope, validations, assumptions, follow-up issues, and manual administration still required.

## Human review

Humans review pull requests for correctness, scope control, architecture, security, and product fit. Requested changes are handled in the same pull request unless they become a new bounded task.

## Completion conditions

A task is complete when:

- Acceptance criteria are satisfied.
- Required validations are reported.
- The pull request is ready for human review.
- Manual setup steps are documented.
- Follow-up work is proposed separately.

## Cleanup behavior

After merge, the human owner may delete the task branch and archive the isolated workspace. Agent workspaces are not authoritative records after merge.

## Approved artifact rule

An approved artifact must be read from the protected target branch and merge commit, not from an agent workspace. Generated content is not approved content until reviewed and merged.

## Ownership handoff

The agent hands ownership back to the human owner by opening the pull request, reporting validations, and documenting blockers or manual GitHub administration.
