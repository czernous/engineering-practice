# .NET platform engineering standard

Version 1.0 | 31 December 2026

Apply to projects targeting .NET. Combine with [project-start](../project-start.md), [C#](../languages/csharp.md) for C# code, and the relevant domain standard. Runtime modes, framework versions, platform targets and release requirements must be specified by the project.

## Requirements

- Declare supported SDK and target framework versions, operating systems and runtime/deployment modes. Keep build, test, package and deployment instructions aligned. Verify changes on each affected supported target; do not silently narrow support or extrapolate measurements between runtimes.
- Use the project's authoritative build configuration, dependency versions, analyser and nullability policy. Prefer framework and existing tooling before creating new mechanisms. A new runtime dependency requires a reason and assessment of trust, compatibility, ownership and lifecycle cost; development and test dependencies must not leak into shipped packages unintentionally.
- Separate packages by coherent responsibility, not by arbitrary project counts. Verify important dependency boundaries at the artefact level (assembly references and package metadata where relevant). A successful source build does not establish consumer package correctness.
- Use built-in compiler and platform analysers where they establish the required properties; enforce additional constraints with focused tests or analysers only where justified. Test consequential rules with valid and deliberately violating inputs. Treat a diagnostic suppression as a scoped decision, not an escape from architecture or compatibility.
- If trimming or NativeAOT is a supported deployment contract, assess actual dependencies and dynamic features under that contract. Compile with the corresponding analysers, publish the supported artefact and execute representative consumer or application behaviour using it. A JIT test pass or absence of a warning does not prove that the deployed NativeAOT or trimmed artefact works. Reflection, dynamic activation and runtime code generation need not be prohibited in projects whose deployment contracts allow them.

## Verification and measurement

- Keep unit, integration, consumer-compatibility, package and publication checks distinct. Confirm that the current compiled artefacts are exercised; do not let an earlier build satisfy a later acceptance run. Report build, discovery, execution and packaging failures separately.
- Measure the relevant operation under a representative runtime, configuration and environment; construction, setup and cold paths need separate scenarios when material. Record allocation, CPU, wall time and throughput as appropriate. Use suitable benchmark infrastructure and independent correctness assertions; an empty or failed measurement run is not a passing budget.
- When deterministic allocation budgets are meaningful, enforce them for named operations with coverage of the declared contract. Keep performance targets and accepted regression baselines separate. Do not replace baselines or adjust targets to hide regressions; review legitimate requirements or workload changes explicitly. No absolute allocation, latency or binary-size target applies to every .NET project.
- For packages or deployable applications, validate the produced artefacts in representative consumer environments without assuming the original checkout or development tooling is installed.

## Evidence and limits

- [MonadicTypes.NET dependency policy](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/dependency-policy.md) and [benchmark policy](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/benchmarks.md) describe explicit package, NativeAOT and measurement boundaries; [allocation budget tests](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/tests/MonadicTypes.Architecture.Tests/Allocation/AllocationBudgetTests.cs) implement operation-level checks.
- [SpanGlob.NET](https://github.com/czernous/span-glob-dotnet/blob/461a7ec4763b85add56e0254e1bc0edf7809dcc8/README.md) reports native smoke verification, trimming analysis and differential tests for a small library.

The cited projects impose stronger NativeAOT and allocation constraints than many applications need. Apply obligations according to supported deployment and performance contracts. Source and documentation were inspected; the upstream suites have not been rerun for this standard.
