# Module Boundaries

BIAN Symphony will use a modular monolith before considering distributed services.

## Planned modules

- Task intake: interprets eligible GitHub Issues and task context files.
- Workspace management: creates and cleans isolated workspaces.
- Source control: manages branches and pull request creation.
- Review workflow: tracks human review, requested changes, and approval.
- Artifact registry: records approved artifacts from protected branch merge commits.
- BIAN domain modules: future modules for BIAN contracts, review, implementation handoff, facades, and data modernization.

## Boundary rules

- Platform orchestration modules must not encode BIAN semantics.
- BIAN modules must not bypass human approval.
- Infrastructure adapters must depend inward on application contracts, not on domain internals.
- Generated artifacts are proposals until approved and merged.
