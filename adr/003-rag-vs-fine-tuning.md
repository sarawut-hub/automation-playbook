# ADR 003: Choose RAG or fine-tuning by the problem

- Status: Accepted
- Date: 2026-12-29

## Context

A synthetic assistant needs either access to changing reference material or
more consistent task behavior. Retrieval-augmented generation (RAG) and
fine-tuning address different needs and may be combined.

## Decision

Use RAG when answers depend on current, attributable source material.
Consider fine-tuning when evaluated examples show a persistent behavior or
formatting gap that simpler prompting does not resolve. Do not use
fine-tuning as the sole mechanism for current facts or access control.

## Alternatives

- **RAG:** sources can be updated independently and cited, but retrieval
  errors, stale indexes, and unauthorized access can harm results.
- **Fine-tuning:** can improve task-specific behavior, but requires curated
  training data, evaluation, and ongoing model lifecycle management.
- **Both:** may address both needs, with the complexity and cost of each.

## Consequences

Establish a representative evaluation set and compare quality, cost, latency,
and failure modes against a simpler baseline. Enforce source permissions in
retrieval, protect data, and review generated citations. Revisit when evidence
or requirements change.
