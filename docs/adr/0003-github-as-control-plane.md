# ADR 0003: GitHub as the Control Plane

Date: 2026-07-12

## Status

Accepted

## Context

The product direction calls for GitHub Issues to coordinate agent work, GitHub Projects to expose queue state, and pull requests to handle human review.

## Decision

Use GitHub Issues and GitHub Projects as the initial control plane for tasks, planning, and workflow status.

## Consequences

The platform can align with existing developer workflows. GitHub integration behavior must be modeled explicitly and should not be mixed into core domain rules.
