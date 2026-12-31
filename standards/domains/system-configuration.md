# System configuration and deployment engineering

Version 1.0 | 31 December 2026

Apply to configuration generation, system installation, activation, upgrades and operational recovery. Read [project-start](../project-start.md). This standard concerns responsibilities and acceptance; platform-specific mechanisms must match the supported environment.

## Requirements

- Identify the authoritative source of each setting and the intended representation, transformation, destination and owner. Treat generated or deployed output as derived: do not silently feed it back into the model or edit it as a second source of truth. When adopting existing user configuration, reconcile the intended values explicitly before replacement.
- Separate desired-state computation and validation from effectful application, activation and recovery where that reduces coupling. Choose native facilities, declarative models, scripting or general-purpose code according to the responsibility and actual guarantees. Avoid translating an accidental execution graph mechanically; inspect repeated evaluation, parsing, process creation and hidden state.
- Specify supported installations, upgrades and removal, including no-change operations. Define idempotency or other relevant repeat-operation semantics, compatibility, ownership of generated files and preservation of unrelated user state. Validate candidate output before consequential application; bind activation to the exact validated artefact.
- Identify privileged effects, dependency origins, trust transitions and recovery authority. Prefer suitable existing package, service-supervision and transactional mechanisms. Distinguish preparation, activation, health verification, rollback and cleanup. Preserve tested known-good recovery material and distinguish program rollback from data or configuration recovery.
- Isolate tests away from real users, live sessions and persistent state. Use representative disposable environments for installed behaviour and failure scenarios; obtain explicit authority for live operations. Verify cancellation, timeouts and task-owned resource cleanup where relevant; account for effects on existing processes and deliberate long-lived services.

## Verification

Use direct assertions for pure desired-state computation; test actual effects through the applicable execution boundary. Exercise representative fresh installation, no-change reapplication, supported migrations, activation, failure, rollback and removal. A valid configuration file, successful generation or accepted package build does not establish running behaviour.

Distinguish validation, installed-system behaviour, operational verification and required target-hardware acceptance. For visible or interactive changes compare relevant actual output and interactions; for performance measure the complete operation, including external processes, setup, retained resources and delayed work. Preserve required features and recovery rather than reducing source lines, command counts or build time as ends in themselves.

When transition requires a fallback or reference installation, give it an explicit responsibility and retirement condition. Do not create a second full product programme by default. Keep documented clean-machine setup and independent recovery usable by the intended maintainer.

## Evidence and limits

- [Engineering with AI](../../publications/engineering-with-ai.md) describes generalised retrospective system-configuration observations: responsibility ownership, verification-layer failures, repeated evaluator work and runtime-versus-build cost. The underlying records remain private; these are historical reported findings.
- [Neovim configuration: plugin-manager decision](https://github.com/czernous/nvim-cfg/blob/45aa64b80c621ab26efd1130f1c3931dc1597f7f/docs/adr/0001-plugin-manager.md) and [stage 2a performance report](https://github.com/czernous/nvim-cfg/blob/45aa64b80c621ab26efd1130f1c3931dc1597f7f/docs/perf/results.md) provide public examples of capability comparison, supported offline use and operation-specific measurements.

This standard does not prescribe a Linux distribution, configuration language, deployment mechanism or privileged implementation. Strong platform-specific claims require the corresponding evidence, including actual recovery and hardware tests where applicable.
