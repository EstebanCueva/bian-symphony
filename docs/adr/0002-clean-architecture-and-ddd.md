# ADR 0002: Clean Architecture and Domain-Driven Design

Date: 2026-07-12

## Status

Accepted

## Context

The platform will coordinate tasks, workspaces, reviews, approvals, and future BIAN capabilities. These concepts need stable domain language and testable application behavior independent of infrastructure.

## Decision

Use Clean Architecture and Domain-Driven Design for the backend. Domain and application code must remain independent of infrastructure adapters.

## Consequences

The project gains clearer boundaries and testability. Contributors must resist placing workflow rules directly in web, database, or integration adapters.
