# ADR 0001: Modular Monolith Before Microservices

Date: 2026-07-12

## Status

Accepted

## Context

BIAN Symphony needs clear domain boundaries, but the platform is still in foundation planning. Microservices would add deployment, network, data ownership, and operational complexity before the core orchestration model is proven.

## Decision

Use a modular monolith as the initial architecture. Modules will have explicit boundaries and dependency rules so they can be extracted later if product and operational needs justify it.

## Consequences

The project can move faster while preserving architectural discipline. Future service extraction remains possible, but cross-module shortcuts are not allowed.
