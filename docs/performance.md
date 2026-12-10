# Performance and Evaluation

## Principle

Performance is multi-dimensional. A faster token-generation rate does not necessarily mean a better assistant or a lower end-to-end task cost.

## Metrics to consider

- Time to first token (TTFT)
- Prompt processing throughput
- Generation throughput
- End-to-end request latency
- Peak and steady-state memory use
- CPU/GPU utilization and energy use, when measurable
- Context length and prompt-token count
- Task success, factual correctness, and response completeness
- Tool-call success rate and recovery behavior

## Benchmark requirements

A useful benchmark should document:

- Hardware and operating system
- Model identifier, quantization, and runtime version
- Runtime and generation parameters
- Prompt and context sizes
- Warm-up policy and repetition count
- Workload composition
- Measurement method and known sources of variance

Compare configurations on the same workload. Report distributions or variability, not only a single best run.

## Quality guardrails

Do not accept a performance change solely because it improves tokens per second. Use a fixed representative evaluation set and check whether correctness, reasoning quality, completeness, and tool reliability regress.

## Results

Do not commit private prompts, conversation histories, personal data, or raw machine logs. Publish only sanitized, reproducible benchmark inputs and results.
