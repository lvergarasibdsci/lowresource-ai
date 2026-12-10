# Contributing

Thank you for considering a contribution.

## Current project stage

This project is in its initial design and scaffolding stage. Public interfaces are not stable. Discuss substantial architectural changes before investing in a large implementation.

## Working principles

- Start from a measurable use case and a reproducible baseline.
- Prefer small, independently testable components.
- Do not claim performance improvements without benchmark evidence.
- Evaluate task quality alongside latency and resource consumption.
- Keep provider-specific behavior behind explicit adapters.
- Do not add runtime dependencies without a clear need.
- Do not add arbitrary shell execution or implicit privileged operations.

## Pull requests

A pull request should explain:

1. The problem being addressed.
2. The design and relevant alternatives.
3. Tests and benchmark methodology, where applicable.
4. Hardware, model, and workload details for performance claims.
5. Security and privacy implications.

## Data hygiene

Never commit credentials, access tokens, private profiles, conversation histories, personal datasets, local logs, machine-specific paths, or unredacted diagnostic output. Use synthetic fixtures for tests and examples.
