# ADR 002: Choose build or low-code by operating needs

- Status: Accepted
- Date: 2026-12-29

## Context

A synthetic team needs to automate a workflow and can write a custom service
or use an approved low-code platform.

## Decision

Start with low-code when approved connectors, access controls, testing,
observability, and lifecycle management meet the requirements. Build a custom
service when they do not, or when complexity and scale make the platform a
poor fit. Record total ownership cost and an exit path before committing.

## Alternatives

- **Low-code:** faster assembly for supported workflows, but licensing,
  platform limits, and portability can constrain operations.
- **Custom build:** more control and testability, but requires engineering,
  deployment, maintenance, and incident-response capacity.

## Consequences

Both options need an owner, versioned changes, monitoring, recovery, and
security review. Revisit if usage, costs, compliance requirements, or available
platform capabilities materially change.
