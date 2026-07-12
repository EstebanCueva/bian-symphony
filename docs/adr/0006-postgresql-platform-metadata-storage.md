# ADR 0006: PostgreSQL as Platform Metadata Storage

Date: 2026-07-12

## Status

Accepted

## Context

The platform will need durable metadata for tasks, workspaces, pull requests, audit state, and integration records.

## Decision

Use PostgreSQL as the planned platform metadata store unless a future ADR approves an alternative.

## Consequences

Future data modeling should target PostgreSQL capabilities. No database schema or migration is introduced by this ADR.
