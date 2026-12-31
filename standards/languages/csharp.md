# C# engineering standard

Version 1.0 | 31 December 2026

Apply when C# is an implementation language. Read the [project-start standard](../project-start.md) and the [.NET platform standard](../platforms/dotnet.md) where applicable. Use these instructions to preserve the project's contracts, not to impose a single programming style.

## Requirements

- Use the project's supported compiler version, nullable reference-type policy and enforced formatting conventions. Do not enable a newer language feature or suppress a diagnostic merely to make a candidate compile; resolve the compatibility or analysis requirement.
- Model valid states explicitly. Choose a class, record, struct or enum according to identity, semantics, lifetime and size. Use immutable values where identity is not required and mutation would undermine an invariant; do not mechanically turn every object into a value type. For value types, define what default initialization means and ensure equality, hashing and accessors agree with the active representation. Test invalid and boundary states.
- Keep expected domain failures distinguishable from programming defects, cancellation and infrastructure failures. Use the project's explicit result/error contracts where those are established. Throw exceptions where the API contract or runtime semantics require them; avoid using exceptions as routine branches on measured hot paths. Translate failures at their proper boundaries without losing material information.
- Make ownership and lifetimes explicit when using spans, pooled resources, disposable objects and asynchronous work. Do not allow a view or borrowed buffer to outlive its backing storage; ensure each rented resource is returned exactly once, including error paths. Do not hide cancellation or convert it silently into ordinary success.
- Prefer clear, idiomatic consumer APIs. Check overload inference, nullability, conversions and generic constraints using ordinary consumer calls, including negative compile cases where appropriate. Do not add overload families or abstractions by symmetry alone.

## Evidence-informed performance guidance

When allocation or latency matters, identify the exact operation and measure representative calls. Inspect captures, boxing, copying of large values, repeated enumeration, materialisation and unnecessary asynchronous state before tuning. Use a noncapturing `static` callback where it fits; consider caller-state overloads or alternative dispatch only when consumer needs and measurements justify the API cost. Use spans, pooling, vectorisation, specialised loops and source generation where they address a demonstrated cost and preserve correctness. Do not assume they are universally faster.

Separate construction, cold paths, borrowed views and owned outputs from steady-state execution. A zero-allocation contract must name its supported paths, runtime and exceptions; it is not a universal C# rule. Prefer existing framework operations when their semantics are equivalent and their lifecycle cost is lower.

## Verification

Prove state and failure behaviour through public-facing tests. Test significant ownership and asynchronous failure paths, and compile representative consumer calls under supported targets. Use targeted allocation or timing probes for declared budgets; report measurements rather than inferring speed from syntax. Preserve the project's analyser rules and scrutinise any material suppression.

## Evidence and limits

- [MonadicTypes.NET: coding style and engineering ethos](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/coding-style.md), [caller-state overload decision](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/adr/0004-delegate-taking-operations-offer-caller-state-overloads.md), and [Result tests](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/tests/MonadicTypes.Tests/ResultTests.cs) demonstrate project-specific contracts, including selected zero-allocation and invalid-default semantics.
- [SpanGlob.NET benchmark policy](https://github.com/czernous/span-glob-dotnet/blob/461a7ec4763b85add56e0254e1bc0edf7809dcc8/docs/benchmarks.md) separates matching from construction.

These are inspected source contracts and reported experiments, not independently rerun benchmarks or evidence that every C# application needs the same representation or API strategy.
