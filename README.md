# Engineering Practice

Evidence-led software engineering publications and reusable standards for human-led and AI-assisted development, by Anton Chernous.

The objective is to improve correctness, simplicity, maintainability, performance and operational safety together. Engineering decisions should be justified by the responsibilities they introduce, the guarantees they establish and their total lifecycle cost.

## Publications

Human-facing articles explain the rationale, evidence and trade-offs behind the methodology.

- [Engineering with AI: preventing architectural drift, regressions and wasted computation](publications/engineering-with-ai.md) — Version 3.1, 31 December 2026.

## Agent-facing standards

Standards are operational instructions, not copies of the publications. They can be adopted independently.

- [AI-assisted engineering: project-start instructions](standards/project-start.md) — Version 3.1, 31 December 2026.

A project should keep its own agent instructions concise. Reference the reviewed project-start standard at an explicit Git revision and add the project's own objectives, invariants, architecture, verification commands, authority boundaries and applicable specialist standards. Make the referenced documents available to the agent; use a pinned local copy if reliable remote access cannot be assumed. A reference is not evidence that the document was read or that its guarantees are enforced.

### Languages and platforms

- [C#](standards/languages/csharp.md) — language semantics, state and ownership, API usage, and conditional performance guidance.
- [.NET](standards/platforms/dotnet.md) — runtime, build, package, compatibility and deployment contracts.

### Domains

- [Library engineering](standards/domains/library-engineering.md) — consumer contracts, package boundaries, performance targets and verification.
- [Data ingestion and processing](standards/domains/data-ingestion.md) — trust and admission boundaries; workload-specific experimental guidance.
- [Policy evaluation and decision systems](standards/domains/policy-engines.md) — reproducible decisions, evidence, exceptions, advisory separation and enforcement boundaries.
- [System configuration and deployment](standards/domains/system-configuration.md) — desired state, actual execution, verification, authority and recovery.

### Composition and adoption

Select only standards applicable to the actual work. For example, a performance-sensitive C# library can reference project-start, C#, .NET and library engineering at the same reviewed repository revision. A TypeScript policy tool may reference project-start and policy evaluation without importing .NET guidance. Project-specific requirements remain in the project.

Requirements apply within the stated scope and adoption contract; evidence-informed guidance identifies techniques to assess, not universal requirements. A project's adopted constraints and approved exceptions should be explicit. Each specialist document carries its own revision and evidence scope. Pin a shared repository commit when composing multiple documents; do not assume their version numbers are synchronised.

New specialist standards require evidence and a demonstrated need, with no speculative generation framework. The first set deliberately excludes broader architecture templates, platform-specific automation, numerical models and language guidance not yet sufficiently substantiated.

## Evidence and revision policy

- Distinguish an adopted requirement, evidence-informed guidance, an example, reported evidence, independent reproduction and engineering judgement. A successful experiment does not establish an organisation-wide enforced standard.
- Preserve private information and link to public evidence where appropriate.
- Revise standards when material evidence or requirements warrant it; record consequential changes and their rationale.
- Distinguish publication revisions from project-specific decisions. A reviewed Git revision provides a reproducible reference for adoption.
- Keep Markdown as the canonical source; generate other formats when needed.

See [the changelog](CHANGELOG.md) for document revisions.

## Licence

The original documentation in this repository is licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE). Attribute Anton Chernous and link to the relevant source revision when reusing or adapting it. The licence applies only to material for which the licensor has the necessary rights; it does not relicense third-party material or referenced repositories. Any future software or source code will need an explicitly identified software licence.
