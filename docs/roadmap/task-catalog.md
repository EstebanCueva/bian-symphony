# Initial Task Catalog

This catalog orders the planned work after SYM-000. It is a planning artifact only and does not authorize implementation outside the active issue.

## Symphony platform tasks

| Identifier | Title | Milestone | Dependencies | Expected output | Human reviewer role |
| --- | --- | --- | --- | --- | --- |
| SYM-001 | Define platform domain model | M1 — Symphony Platform Core | SYM-000 | Domain concepts, bounded contexts, and task lifecycle model | Architecture owner |
| SYM-002 | Define application use cases | M1 — Symphony Platform Core | SYM-001 | Use case catalog for issue intake, workspace lifecycle, branch creation, and PR handoff | Architecture owner |
| SYM-003 | Define workspace isolation design | M1 — Symphony Platform Core | SYM-001 | Workspace lifecycle design, naming, cleanup, and audit requirements | Platform owner |
| SYM-004 | Define GitHub integration contracts | M1 — Symphony Platform Core | SYM-002 | Contracts for issues, labels, milestones, Projects, branches, and pull requests | Platform owner |
| SYM-005 | Establish backend solution skeleton | M1 — Symphony Platform Core | SYM-001, SYM-002 | ASP.NET Core solution structure without product behavior beyond foundation wiring | Backend owner |
| SYM-006 | Establish frontend application skeleton | M1 — Symphony Platform Core | SYM-000 | Next.js TypeScript application shell without BIAN behavior | Frontend owner |
| SYM-007 | Establish metadata persistence skeleton | M1 — Symphony Platform Core | SYM-001 | PostgreSQL-oriented metadata model proposal and migration strategy | Data owner |
| SYM-008 | Implement issue readiness ingestion | M2 — End-to-End Generic Orchestration | SYM-004, SYM-005 | Generic issue readiness intake flow | Platform owner |
| SYM-009 | Implement isolated workspace provisioning | M2 — End-to-End Generic Orchestration | SYM-003, SYM-005 | Generic workspace creation and cleanup behavior | Platform owner |
| SYM-010 | Implement branch and pull request handoff | M2 — End-to-End Generic Orchestration | SYM-004, SYM-009 | Generic branch creation and pull request handoff flow | Platform owner |
| SYM-011 | Implement human review state tracking | M2 — End-to-End Generic Orchestration | SYM-004, SYM-010 | Review status synchronization and requested-change handling | Product owner |
| SYM-012 | Implement approved artifact registry | M2 — End-to-End Generic Orchestration | SYM-011 | Registry model reading approved artifacts from protected branch merge commits | Architecture owner |

## BIAN delivery tasks

| Identifier | Title | Milestone | Dependencies | Expected output | Human reviewer role |
| --- | --- | --- | --- | --- | --- |
| BIAN-001 | Define BIAN contract generation context | M3 — BIAN Contract Studio | SYM-012 | BIAN task context model and approval constraints | BIAN domain reviewer |
| BIAN-002 | Define BIAN contract artifact model | M3 — BIAN Contract Studio | BIAN-001 | Contract artifact structure and validation requirements | BIAN domain reviewer |
| BIAN-003 | Define BIAN contract generation workflow | M3 — BIAN Contract Studio | BIAN-002 | Human-reviewed workflow for generated contract proposals | Product owner |
| BIAN-004 | Define BIAN review workflow | M4 — BIAN Review Studio | BIAN-003 | Review states, reviewer roles, and approval records | BIAN domain reviewer |
| BIAN-005 | Define implementation handoff package | M5 — Implementation Handoff | BIAN-004 | Handoff package structure for generated implementation work | Architecture owner |
| BIAN-006 | Define legacy facade planning workflow | M6 — Legacy Facade Generation | BIAN-005 | Facade planning workflow and constraints | Integration owner |
| BIAN-007 | Define BIAN data modernization workflow | M7 — BIAN Data Modernization | BIAN-004 | Database modernization and migration planning workflow | Data owner |
| BIAN-008 | Define cross-track governance | M7 — BIAN Data Modernization | BIAN-003, BIAN-004, BIAN-005, BIAN-006, BIAN-007 | Governance for consistency across BIAN delivery tracks | Product owner |

## Assumption

The repository did not contain a separate approved project plan when SYM-000 was executed. This catalog derives task ordering from issue #1 and should be reviewed by the human owner before future tasks are opened.
