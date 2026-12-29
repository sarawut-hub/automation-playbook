# Automation Playbook

A practical, documentation-only toolkit for choosing automation work and
measuring its impact. Teams often prioritize visible tasks instead of work that
saves meaningful time, happens frequently, and can be automated safely.

All examples are synthetic. Replace assumptions with measured data before
making a real decision; never add customer data or secrets to this repository.

## Decision flow

```mermaid
flowchart LR
    A[Identify a candidate] --> B[Estimate time and frequency]
    B --> C[Assess risk and controls]
    C --> D[Score and prioritize]
    D --> E[Record the design decision]
    E --> F[Measure actual impact]
    F --> G[Review and improve]
```

## Start in five minutes

1. List one repetitive process and its owner.
2. Use the [selection guide](selection.md) to estimate savings, frequency,
   risk, and priority.
3. Copy the [impact evaluation template](impact-evaluation.md) and record a
   baseline before implementation.
4. Consult the relevant architecture decision record (ADR):
   - [RPA vs API](adr/001-rpa-vs-api.md)
   - [Build vs low-code](adr/002-build-vs-low-code.md)
   - [RAG vs fine-tuning](adr/003-rag-vs-fine-tuning.md)
5. After release, compare actual outcomes against the baseline and review
   risks with the process owner.

The playbook needs only a Markdown viewer; Mermaid rendering is optional.
To lint the documents, install Node.js and run:

```sh
npx --yes markdownlint-cli2@0.18.1 "**/*.md"
```

## Trade-offs

- The scoring model is transparent and quick, but its weights are judgment
  calls rather than statistical predictions.
- An API-first preference reduces UI fragility, but an approved API may not
  exist. A low-code platform can accelerate delivery but introduces platform
  dependence.
- RAG can update knowledge independently of a model, but requires retrieval
  quality and access-control checks. Fine-tuning requires curated data and
  evaluation.

## Limitations

- Scores support prioritization; they do not replace security, legal, privacy,
  or operational approvals.
- Estimates are uncertain until measured against a comparable baseline.
- Examples are synthetic and are not benchmarks or guarantees.
- This repository contains no automation service, real data, or credentials.

## License

[MIT](LICENSE)
