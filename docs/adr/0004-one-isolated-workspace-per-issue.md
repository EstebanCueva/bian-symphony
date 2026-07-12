# ADR 0004: One Isolated Workspace per Issue

Date: 2026-07-12

## Status

Accepted

## Context

Agent tasks must be bounded, reproducible, and safe to review. Reusing workspaces across unrelated issues risks hidden context, accidental file changes, and unclear provenance.

## Decision

Each eligible issue receives one isolated workspace, one task branch, and one pull request.

## Consequences

Task execution is easier to audit and clean up. Shared context must be captured in repository files or approved artifacts rather than relying on local workspace history.
