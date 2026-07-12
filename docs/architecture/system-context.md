# System Context

BIAN Symphony coordinates human-approved agent work through GitHub.

## Actors

- Human owner: prepares issues, reviews pull requests, approves architectural decisions, and merges changes.
- Agent executor: reads eligible issue context, works in an isolated workspace, creates a task branch, and opens a pull request.
- Reviewer: verifies scope, architecture, security, and acceptance criteria.

## External systems

- GitHub Issues: task control plane.
- GitHub Projects: planning and queue visibility.
- GitHub Pull Requests: human review and approval.
- Codex: agent runtime.
- Repository: approved source of truth after merge.

## Context rule

Agents may use only repository files, issue content, approved artifacts, and explicitly listed dependencies. Chat history is not a valid task dependency.
