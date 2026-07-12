# ADR 0005: Separate Agent Generation from Human Approval

Date: 2026-07-12

## Status

Accepted

## Context

Agents can generate changes quickly, but the project requires human control over architecture, contracts, and approved artifacts.

## Decision

Agent-generated content is only a proposal until human review approves and merges it through a pull request.

## Consequences

The protected target branch and merge commit are the source of approved truth. Agent workspaces and unmerged branches must not be treated as approved artifacts.
