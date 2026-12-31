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

Language-, stack-, platform- and domain-specific standards belong here when there is sufficient evidence and a demonstrated need. They should supplement the project-start standard rather than repeat it. No generation framework or speculative standards are included at this stage.

## Evidence and revision policy

- Distinguish a requirement, an example, reported evidence, independent reproduction and engineering judgement.
- Preserve private information and link to public evidence where appropriate.
- Revise standards when material evidence or requirements warrant it; record consequential changes and their rationale.
- Distinguish publication revisions from project-specific decisions. A reviewed Git revision provides a reproducible reference for adoption.
- Keep Markdown as the canonical source; generate other formats when needed.

See [the changelog](CHANGELOG.md) for document revisions.
