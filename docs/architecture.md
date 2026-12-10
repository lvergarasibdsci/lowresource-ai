# Architecture

## Status

This document describes architectural principles and candidate boundaries. It is not a claim that all components have been implemented.

## Goals

The framework should make local assistant behavior measurable, modular, and safe to extend on constrained hardware without treating raw token throughput as the sole objective.

## Candidate component boundaries

### Inference

A provider adapter should isolate model-server protocol details from the rest of the framework. Configuration should expose relevant generation and runtime parameters without silently overriding provider defaults.

### Context

Context management should define how system instructions, conversation history, retrieved knowledge, and tool messages are assembled. Any truncation or summarization policy must be explicit and testable.

### Knowledge

Knowledge interfaces should separate source loading from retrieval and prompt assembly. Retrieval strategies should match corpus size and measured need; vector databases or embeddings are not default requirements.

### Tools

Tools should be explicitly registered with schemas, bounded handlers, timeouts, and authorization policies. Arbitrary shell execution is outside the default trust boundary.

### Monitoring

Instrumentation should capture request-level measurements such as prompt size, generation size, time to first token, total latency, throughput, and resource use where available.

### Evaluation

Evaluation should include representative task sets and assess correctness, completeness, tool behavior, and repeatability alongside performance.

## Request lifecycle (conceptual)

1. Receive a user request.
2. Assemble the applicable instructions, history, and knowledge.
3. Send a request through the inference adapter.
4. Validate any proposed tool call against the registry and authorization policy.
5. Execute only permitted tools and return bounded results to the model.
6. Produce the final response.
7. Record privacy-conscious measurements for evaluation.

## Architectural constraints

- Keep the core dependency-light.
- Avoid coupling the framework to one model vendor or one local runtime.
- Make side effects explicit.
- Do not store personal conversation data by default.
- Prefer evidence-driven complexity: add components only when a real use case justifies them.
