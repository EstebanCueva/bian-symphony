# GitHub Administration Setup

This document defines the GitHub configuration required for BIAN Symphony. Use it when repository permissions or GitHub tooling cannot create the configuration automatically.

## Labels

Create the following labels.

| Label | Description |
| --- | --- |
| `type:feature` | User-facing or platform capability |
| `type:task` | Bounded technical task |
| `type:bug` | Incorrect behavior |
| `type:architecture` | Architecture decision or design change |
| `type:documentation` | Documentation-only work |
| `type:security` | Security-sensitive work |
| `phase:foundation` | Project foundation |
| `phase:orchestration` | Generic orchestration platform |
| `phase:bian-contracts` | BIAN contract generation |
| `phase:bian-review` | BIAN review workflow |
| `phase:implementation` | Implementation handoff |
| `phase:data-migration` | Data modernization and migration planning |
| `component:domain` | Domain model and rules |
| `component:application` | Application use cases |
| `component:infrastructure` | Infrastructure adapters |
| `component:api` | API surface |
| `component:web` | Web application |
| `component:github` | GitHub integration |
| `component:codex` | Codex runtime integration |
| `component:workspace` | Workspace lifecycle |
| `component:bian` | BIAN-specific behavior |
| `status:needs-context` | More context is required |
| `status:ready-for-agent` | Ready for agent execution |
| `status:agent-running` | Agent execution is in progress |
| `status:human-review` | Pull request is awaiting human review |
| `status:changes-requested` | Reviewer requested changes |
| `status:approved` | Human approval has been granted |
| `status:blocked` | Work is blocked |
| `priority:critical` | Critical priority |
| `priority:high` | High priority |
| `priority:medium` | Medium priority |
| `priority:low` | Low priority |
| `size:xs` | Extra-small task |
| `size:s` | Small task |
| `size:m` | Medium task |
| `size:l` | Large task |
| `size:xl` | Extra-large task |

## Milestones

Create these milestones:

- `M0 — Project Foundation`
- `M1 — Symphony Platform Core`
- `M2 — End-to-End Generic Orchestration`
- `M3 — BIAN Contract Studio`
- `M4 — BIAN Review Studio`
- `M5 — Implementation Handoff`
- `M6 — Legacy Facade Generation`
- `M7 — BIAN Data Modernization`

## Project

Project name: `BIAN Symphony Delivery`

Views:

- Roadmap
- Current Sprint
- Architecture
- Agent Queue
- Human Review
- BIAN Delivery

Fields:

- Status
- Phase
- Priority
- Size
- Component
- Milestone
- Agent Eligible
- Human Owner
- Blocked By

Status values:

- Backlog
- Ready
- In Progress
- Human Review
- Changes Requested
- Approved
- Done
- Blocked

## Suggested CLI setup

Run label and milestone setup from a repository checkout with appropriate permissions.

```powershell
$repo = "EstebanCueva/bian-symphony"

$labels = @(
  "type:feature","type:task","type:bug","type:architecture","type:documentation","type:security",
  "phase:foundation","phase:orchestration","phase:bian-contracts","phase:bian-review","phase:implementation","phase:data-migration",
  "component:domain","component:application","component:infrastructure","component:api","component:web","component:github","component:codex","component:workspace","component:bian",
  "status:needs-context","status:ready-for-agent","status:agent-running","status:human-review","status:changes-requested","status:approved","status:blocked",
  "priority:critical","priority:high","priority:medium","priority:low",
  "size:xs","size:s","size:m","size:l","size:xl"
)

foreach ($label in $labels) {
  gh label create $label --repo $repo --force
}

$milestones = @(
  "M0 — Project Foundation",
  "M1 — Symphony Platform Core",
  "M2 — End-to-End Generic Orchestration",
  "M3 — BIAN Contract Studio",
  "M4 — BIAN Review Studio",
  "M5 — Implementation Handoff",
  "M6 — Legacy Facade Generation",
  "M7 — BIAN Data Modernization"
)

foreach ($milestone in $milestones) {
  gh api repos/$repo/milestones -f title="$milestone"
}
```

GitHub Projects setup may require owner-level permissions and is often easiest to complete in the GitHub web UI.
