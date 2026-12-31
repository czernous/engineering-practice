# Data ingestion and processing guidance

Version 1.0 | 31 December 2026

Apply where external or initially untrusted data is acquired, transformed and admitted for subsequent use. Read [project-start](../project-start.md). The requirements below concern correctness and trust boundaries; implementation techniques are evidence-informed guidance, not prescribed architecture.

## Requirements

- Define the input contract: source identity and provenance, schema or format version, encoding, units, size and resource limits, required fields, null/missing-value treatment, malformed records and duplicate semantics. Treat parsing success as distinct from domain integrity.
- Give acquisition, decoding/parsing, validation, transformation and admission identifiable responsibilities. They need not be separate services, classes or passes. Make it clear where untrusted input becomes eligible for the next operation. Do not treat a cached value as valid merely because it exists.
- Define admission and failure semantics according to the use case: reject the batch, quarantine invalid records, accept a validated subset, or retain a previous valid generation. Make partial acceptance observable and ensure downstream consumers know the contract. Avoid publishing partially initialised state as complete.
- Specify consistency and ownership of accepted data. If validated data is reused without repeated checks, establish the trust boundary, immutability or controlled mutation, version and invalidation policy. Define concurrency, cancellation, retry and refresh behaviour at relevant boundaries. Do not promise single-flight loading or atomic publication without evidence.
- Test malformed, missing, duplicated, oversized and adversarial inputs according to the format and threat model; exercise relevant interruption, concurrency, partial-failure and recovery paths. Compare the actual admitted data and downstream results with trusted fixtures or a reference where feasible.

## Measurement and implementation guidance

Measure acquisition, parsing, materialisation, integrity validation, admission and end-to-end work separately enough to locate the dominant cost. Distinguish cold loads, warm reuse, allocations and retained data. Compare equivalent input, output and error handling: a faster parser that accepts different records is not an equivalent replacement.

Bind repeated schema lookups once where safe, avoid unnecessary numeric or string conversions, and reduce intermediate materialisation. Buffering, streaming, specialised parsing, pooling and caching are alternatives to evaluate, not universal rules. Choose according to workload, memory envelope, input lifetime, failure semantics and measured results. Reuse trusted libraries where suitable; a custom path needs a demonstrated benefit and an equivalence test.

Avoid moving expensive work into undocumented setup or a later request. Preserve the ability to reject malformed records even when the fastest isolated parser would omit that work. Report rejected experiments and the trade-offs of the accepted approach.

## Evidence and limits

The public stress-testing application supplies a focused investigation, not an organisation-wide architectural or governance reference:

- [CSV parser case study](https://github.com/czernous/strees-test-excercise/blob/f62ff50a5833490dc343fd7c6730acd22f3be20a/docs/csv-parser-case-study.md) records experiments, rejected optimisations and the measured cost attribution.
- [Historical Linux benchmark comparison](https://github.com/czernous/strees-test-excercise/blob/f62ff50a5833490dc343fd7c6730acd22f3be20a/docs/benchmarks/latest-linux-comparison.md) distinguishes cold and warm operations; some performance dimensions improved and others did not.
- [Market-data benchmark harness](https://github.com/czernous/strees-test-excercise/blob/f62ff50a5833490dc343fd7c6730acd22f3be20a/StressTestApp.Server/Benchmarks/MarketDataStoreBenchmarks.cs) and [integrity contract](https://github.com/czernous/strees-test-excercise/blob/f62ff50a5833490dc343fd7c6730acd22f3be20a/StressTestApp.Server/Shared/Contracts/IIntegrityContract.cs) provide inspectable examples of distinct measurements and explicit validation.

The findings are workload-specific; neither parser choice nor cache structure is prescribed. Requirements for other formats, transactional stores or distributed ingestion must be established separately. Measurements are reported historical evidence, not independently reproduced for this document.
