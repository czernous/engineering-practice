# Policy evaluation and decision systems

Version 1.0 | 31 December 2026

Apply where software evaluates explicit policy, especially when a decision may govern an effect. Read [project-start](../project-start.md). This is a narrow decision-system standard, not a claim of general-purpose security enforcement.

## Requirements

- Identify the policy owner, input contract, applicable version, decision vocabulary and consequences of each outcome. Keep the authoritative decision mechanism separate from presentation, advisory explanation and effect execution. Where a reproducible deterministic decision is required, use explicit inputs; inject relevant time, environmental facts and policy configuration rather than relying on hidden mutable context.
- Validate untrusted input before evaluation or execution. Represent malformed, unsupported, missing or indeterminate inputs distinctly from a successful check; specify how each outcome affects the decision. For consequential effects require the configured authorisation condition; uncertain evidence is not a valid grant of authority.
- Emit meaningful, attributable findings: stable rule identity, evaluation result, location or evidence reference, relevant evaluated snapshot and policy version. Make the relationship between raw findings and the computed decision inspectable. Preserve distinctions between a finding, decision, exception and remedy.
- When exceptions are supported, define who can authorise them, their exact scope, expiry, applicable policy/version and evidence. Keep exceptions auditable rather than editing findings to hide violations. Expired, out-of-scope or unverified exceptions must not grant authority.
- Treat advisory model output as untrusted. An advisory system may explain a finding or propose a correction; it must not silently change decisions, grant exceptions or acquire effectful authority. Schema validation establishes structural conformance, not semantic truth. Bound resource use and bind delayed results to the appropriate request and snapshot where relevant.

## Verification

Use fixtures that isolate rules: valid input, independently violated rules, malformed or unsupported input and applicable exception conditions. Verify known limits, determinism, attribution and the logic combining decisions. Bind results to the precise evaluated artefact and policy; check stale and mismatched inputs where meaningful.

If a decision is intended to enforce a boundary, verify that the actual effectful entry point requires the decision, uses the exact authorised input and cannot proceed through an unintended route within the stated threat model. Exercise denial and success paths and check that the prohibited effect did not occur. A correct evaluator or adjacent validator is not proof of enforcement. Document where enforcement remains outside the system or where relevant authority is unavailable.

## Evidence and limits

- [Guardrail ADR: deterministic gate and advisory model](https://github.com/czernous/cf_ai_guardrail/blob/7adf213440d1ab67910bc59fd0cc9bb60ac4d88b/docs/adr/001-kernel-and-advice.md) separates deterministic decisions from bounded advisory output.
- [Policy evaluator](https://github.com/czernous/cf_ai_guardrail/blob/7adf213440d1ab67910bc59fd0cc9bb60ac4d88b/src/domain/policy.ts) and [kernel tests](https://github.com/czernous/cf_ai_guardrail/blob/7adf213440d1ab67910bc59fd0cc9bb60ac4d88b/tests/kernel.test.ts) provide inspectable decision, evidence and independent failure fixtures.

The evidence is from a bounded policy-audit prototype. Requirements concerning real enforcement, authorisation and effects must be validated at the target system boundary; this source does not prove protection against arbitrary agents or general security threats.
