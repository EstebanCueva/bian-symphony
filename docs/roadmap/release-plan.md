# Release Plan

## Milestones

- `M0 — Project Foundation`: governance, documentation, ADRs, GitHub planning assets, and task context infrastructure.
- `M1 — Symphony Platform Core`: core domain model and orchestration use cases.
- `M2 — End-to-End Generic Orchestration`: issue-to-workspace-to-branch-to-pull-request flow.
- `M3 — BIAN Contract Studio`: BIAN-aligned contract generation workflow.
- `M4 — BIAN Review Studio`: review and approval workflow for BIAN contracts.
- `M5 — Implementation Handoff`: implementation package generation and handoff.
- `M6 — Legacy Facade Generation`: BIAN facade planning for legacy systems.
- `M7 — BIAN Data Modernization`: BIAN-aligned database and migration planning.

## GitHub Project configuration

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

## Labels

Type: `type:feature`, `type:task`, `type:bug`, `type:architecture`, `type:documentation`, `type:security`

Phase: `phase:foundation`, `phase:orchestration`, `phase:bian-contracts`, `phase:bian-review`, `phase:implementation`, `phase:data-migration`

Component: `component:domain`, `component:application`, `component:infrastructure`, `component:api`, `component:web`, `component:github`, `component:codex`, `component:workspace`, `component:bian`

Workflow: `status:needs-context`, `status:ready-for-agent`, `status:agent-running`, `status:human-review`, `status:changes-requested`, `status:approved`, `status:blocked`

Priority and size: `priority:critical`, `priority:high`, `priority:medium`, `priority:low`, `size:xs`, `size:s`, `size:m`, `size:l`, `size:xl`

## Manual setup note

Labels, milestones, and project configuration may require repository or organization administration permissions. If tooling cannot create them, use this document as the exact setup record.
