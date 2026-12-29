# ADR 001: Prefer an API over RPA when suitable

- Status: Accepted
- Date: 2026-12-29

## Context

A synthetic workflow must exchange data with another application. Integration
can use a supported API or robotic process automation (RPA) through its UI.

## Decision

Prefer a documented, authorized API when it supports the required operations,
access controls, and service levels. Use RPA when no suitable API exists and
the application owner approves UI automation.

## Alternatives

- **API:** explicit contracts and easier monitoring, but requires access,
  compatible features, and version management.
- **RPA:** can use an existing UI, but is vulnerable to layout changes,
  interactive authentication, and environment differences.

## Consequences

For either choice, use least-privilege access, protect credentials outside this
repository, handle failures, and define ownership and recovery. For RPA, add
UI-change monitoring and a fallback. Revisit when API capabilities or
application constraints change.
