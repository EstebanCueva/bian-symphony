# Task Context Strategy

Each future task must create or update a task context file under `docs/tasks/`.

## Purpose

Task context files make execution reproducible without agent chat history. They capture the bounded scope, business reason, dependencies, constraints, acceptance criteria, validations, decisions, risks, and handoff notes for a task.

## Required template

Use [TASK-CONTEXT-TEMPLATE.md](../tasks/TASK-CONTEXT-TEMPLATE.md).

## Context sources

Valid context sources are:

- Repository files.
- Current GitHub issue content.
- Approved artifacts from protected target branch merge commits.
- Explicitly listed dependencies.

Invalid context sources include unmerged agent workspace artifacts, private chat history, and generated content that has not been approved.
