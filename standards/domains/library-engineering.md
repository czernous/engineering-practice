# Library engineering standard

Version 1.0 | 31 December 2026

Apply to independently consumed libraries, packages and shared public APIs. Read [project-start](../project-start.md) and the applicable language and platform standards. The same responsibilities apply regardless of implementation language.

## Requirements

- Identify actual consumers, the library's purpose, non-goals, support status, compatibility commitments and expected use cases. Keep the public API driven by demonstrated requirements. Public types, overloads, extension points and dependencies create continuing obligations; do not add them merely for completeness or symmetry.
- Define behavioural contracts before implementation: valid and invalid inputs, outputs, ownership, failure semantics, determinism, thread-safety where promised, and representation invariants. Keep incidental internals private. Changes to public behaviour, contracts or dependency surfaces require assessment against the declared compatibility policy; pre-release status does not make unreported breaking changes acceptable.
- Separate the foundational package from optional integration and tooling where that reduces consumer responsibility. Assert important package boundaries on actual compiled or packaged artefacts as appropriate. Do not put a framework or host dependency in a portable core solely for a convenience API.
- Document public guarantees and ordinary usage alongside the change. Where feasible, derive API references from authoritative declarations rather than maintaining competing sources. Test examples using realistic consumer syntax, including error paths, overload selection and supported configurations. Do not document features as delivered before the relevant artefact exists.

## Verification of library contracts

- Use direct semantic tests for public behaviour, edge cases, invalid states and failure propagation. Verify exact compatibility or reference equivalence when promised; document intentional differences. Test specialised paths against a common semantic contract.
- Define relevant performance targets before a new operation is accepted. Keep architectural acceptance targets separate from measured regression baselines. Distinguish construction, cold initialization, steady-state work, owned output and borrowed output. Use representative inputs and adversarial scaling where the domain warrants it.
- Enforce deterministic resource budgets where feasible. If a public operation is subject to an allocation, complexity or other measurable contract, establish that the appropriate probe exists and is actually exercised; consider a manifest-to-test coverage check when the surface is large. The manifest itself must accurately reflect public operations. A budget pass is not correctness evidence.
- Verify supported package installation, tooling and consumer usage with the distributed artefact. Check material dependency and compatibility changes. Review test discovery and exercise important guards with relevant positive and negative controls.

## Evidence-informed guidance

Prefer small cohesive APIs and the simplest representation meeting semantic, compatibility and measured cost requirements. A convenient wrapper or specialised dispatch may be warranted, but compare usage, maintenance and cost before adding it. A measured optimisation is a legitimate exception to a simpler default only when it preserves the declared contract and offers sufficient benefit. Do not mandate zero allocations, no dependencies or one specific testing framework for every library.

## Evidence and limits

- [MonadicTypes.NET allocation contract](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/adr/0006-success-paths-allocate-zero-bytes.md) and [allocation budget coverage tests](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/tests/MonadicTypes.Architecture.Tests/Allocation/AllocationBudgetCoverageTests.cs) demonstrate declared budgets and checks linking listed public operations, probes and budgets.
- [MonadicTypes.NET's dependency policy](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/dependency-policy.md) documents narrow runtime ownership, optional integrations and tooling separation.
- [SpanGlob.NET's verification scope](https://github.com/czernous/span-glob-dotnet/blob/461a7ec4763b85add56e0254e1bc0edf7809dcc8/README.md) describes compiled matching, differential tests and adversarial dimensions.

These projects are experimental and their compatibility policies are specific to them. The transferable standard concerns explicit, testable guarantees, not replication of their API or measured thresholds.
