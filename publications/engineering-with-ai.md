# Engineering with AI: preventing architectural drift, regressions and wasted computation

_A practical engineering standard for human-led and agent-assisted software development_

Anton Chernous | Version 3.1 | 31 December 2026

## Abstract

AI can reduce the effort of producing software without making the responsibilities created by that software free to maintain. When agents are evaluated on local implementation objectives, correct code and passing checks may coexist with unnecessary subsystems, excessive computation and weak operational guarantees. The problem is architectural: what should exist, who owns each responsibility, and what evidence establishes that the intended outcome has been achieved?

This practice-based standard proposes a model- and language-independent response. Discover alternatives before substantial implementation; establish the consequential architecture; subtract unnecessary responsibilities before optimising; verify the actual guarantees at the appropriate layer; and measure lifecycle rather than generation cost. Delegate within explicit authority boundaries and make usable, recoverable, independently maintainable outcomes the measure of completion.

The standard draws on personal infrastructure and library engineering, with public repository examples and selected engineering literature. It is not a controlled study of AI productivity or an argument against automation. The companion [project-start instructions](../standards/project-start.md) translate the principles into a standalone operational brief.

## The argument in practice

During an AI-assisted desktop configuration programme, a maintained desktop shell was discovered by the maintainer after custom components had already been built. The discovery changed the question from how to reproduce individual features to which responsibilities the project needed to own at all. Another part of the same programme translated shell-based verification into compiled tests while retaining substantial repeated evaluator work. The resulting code could be better structured and still perform unnecessary computation.

A retrospective review of the same programme classified a number of regressions by the mechanism that allowed them through. Approximately half lacked verification at the layer where the fault occurred; others had ineffective or unexecuted checks, or violated existing written rules. The review reported no recurrence of particular faults after appropriate tests were introduced during the observed period. This is not proof of permanent prevention or an estimate of the effect of AI on defect rates.

These generalised private-project observations distinguish three kinds of local success: building a capability that need not be owned, improving code without reducing the underlying work, and passing checks that do not establish the intended guarantee. The appropriate intervention depends on the failure mechanism; another written rule is not necessarily the answer.

A public editor-configuration example supplies a useful counterpoint: the maintainer retained an established dependency after comparing it with the built-in alternative, because the latter would require owning additional orchestration with no demonstrated performance advantage (section 2.4). The principle is not "build nothing" or "always use native tools". It is to minimise the responsibility the project must own while meeting its actual requirements.

Use this as a reference standard, not a mandatory sequence. Sections 1-4 address architecture and economics; 5-8, evidence and safety; 9-12, delegation, review and acceptance. Section 13 contains reusable templates.

## 1. The problem: local success, global deterioration

A successful code change is not necessarily a successful engineering change. Correctly implementing an avoidable subsystem can be an architectural failure when its ongoing ownership is not justified. Passing tests establishes certain tested properties. It does not, by itself, establish that a system is simple, that its boundaries are coherent, that it uses resources efficiently, or that its behaviour has been accepted in its actual operating environment.

This distinction becomes particularly important when agents can produce and revise code rapidly. The cost of adding a new mechanism is often lower than the cost of understanding the whole system well enough to remove an existing one. An individually sensible helper, fallback, validation layer or compatibility path can be retained indefinitely. Thousands of such decisions can turn a small application into several overlapping systems. The accumulated maintenance cost is then borne by later work, whether it is performed by humans or other agents.

A capable model may produce persuasive explanations and thorough-looking tests for a solution that does not address the architectural weakness. Apparent thoroughness is not evidence of good design.

The objective is therefore not to minimise human effort spent writing code alone. It is to minimise the lifecycle cost of achieving a defined outcome: implementation, verification, operation, maintenance, future changes and recovery from failure.

### 1.1 Recurring failure modes

These patterns are familiar in conventional engineering; rapid code generation can make their accumulation cheaper and less visible.

- **Wrong responsibility:** alternatives are not investigated; an implementation choice replaces the actual objective; existing accidental complexity is inherited.
- **Additive correction:** a wrapper, fallback, cache or checker is added for each symptom instead of addressing a cause or removing a duplicate mechanism.
- **Mechanical migration and proxy optimisation:** language, source count, test count or process count changes while the required work, output quality or actual cost does not improve.
- **False or excessive verification:** a green result observes the wrong property, or an unnecessarily expensive test environment is used for a local property.
- **Unpriced ownership:** implementation creates persistent integration, verification, operational or maintenance costs disproportionate to the benefit.
- **Authority and completion confusion:** review becomes unauthorised editing; tests reach live environments; candidates are reported as accepted; handoffs and agent-generated plans silently redefine the objective.

Unnecessary mechanisms create additional checks and dependencies; speculative safeguards then become another maintenance and regression surface.

### 1.2 Why model capability is insufficient

A model works with the task, context, available tools and success criteria it is given. It does not follow that it has a complete understanding of the repository, a reliable lifecycle cost model, or authority to reconsider its architecture. A narrowly specified task may reward retaining an obsolete design; existing tests may encode the very architecture that needs replacing. A persuasive report is not evidence that the chosen responsibility is necessary.

A more capable model can improve research, implementation and independent review. It may also identify simpler alternatives that a human has overlooked. Its capability does not remove the need to establish intent, determine trade-offs and obtain evidence. These are mechanisms of risk, not inferences about a model's private reasoning. The relevant question is whether a particular workflow produces the required outcome within an acceptable cost and risk envelope.

### 1.3 Engineering economics in the AI-assisted workflow

The effort of writing a function is a poor estimate of its ownership cost. AI can widen that gap: interfaces, dependencies, version transitions, operational behaviour and failure paths remain obligations until removed. A needless subsystem diverts effort from other product work.

Consider three distinct kinds of cost: the work to acquire or implement a capability; the work to verify, integrate and operate it; and the cost to change or retire it. Include recurring compute, build and CI expenditure, developer attention, inference, dependency maintenance, documentation and outage recovery where relevant. Do not demand numerical estimates for all costs when the uncertainty would make them misleading. Identify dominant costs and risks, measure what can be measured, and state assumptions.

Research has a cost: compare viable alternatives before major commitments; avoid exhaustive searches for routine low-risk changes.

Productivity should be assessed through useful, accepted outcomes relative to total effort, not the quantity of generated code or the duration of a model session. A short investigation determining that no new implementation is needed can be productive.

Evidence on narrower productivity measures varies by setting. Three field experiments involving 4,867 developers reported a pooled 26.08% increase in completed tasks with access to a coding assistant [2]. A different 2025 randomised study involving experienced contributors in familiar open-source repositories found a 19% increase in task completion time when AI tools were permitted [3]. The latter researchers subsequently described selection and measurement problems in extending their study to more agentic workflows [4]. These findings use different populations, tools and outcomes; neither measures long-term responsibility ownership, nor establishes a universal effect of AI. The lifecycle argument in this article is engineering judgement, not a causal claim derived from either study.

Software-design literature also predates AI: Parnas's analysis of modular decomposition emphasises designing boundaries around decisions that may change, rather than simply following the sequence of processing [1]. Faster implementation makes sound decomposition no less important.

## 2. Define the destination before implementation

Before substantial implementation, document the decisions that materially constrain subsequent work.

### 2.1 Establish the engineering contract

The project specification should identify:

- **Purpose and scope.** What outcomes must the system deliver? Which adjacent problems are deliberately out of scope?
- **Users and operating environment.** Which platforms, resource constraints, integrations and deployment modes are supported?
- **Invariants.** What must always remain true, including during failures, upgrades and recovery?
- **Authority.** Which inputs, dependencies and actors are trusted? Who may change data, configuration, policy or live infrastructure?
- **Responsibility ownership.** Which component owns each important decision, representation and state transition?
- **Cost envelope.** Which latency, memory, throughput, startup, build and verification requirements matter?
- **Verification plan.** Which evidence establishes each important guarantee, and at what layer?
- **Completion boundary.** What distinguishes an implementation candidate from a released, deployed or accepted feature?

An invariant is a property that must remain true, not an incidental characteristic of the current implementation. For example, "recovery never destroys the only valid copy of a record" is an invariant. "Recovery is implemented in a shell script" is not. Treating the latter as immutable makes architectural improvement unnecessarily difficult.

### 2.2 Separate mechanism from policy

Rules governing what the system may or should do should have an identifiable owner. Mechanisms applying those rules should not recreate the policy independently.

For a configuration system, the declarative model may own allowed values and desired state, while a deployment component owns filesystem transactions and recovery. For a policy engine, a deterministic kernel may own decisions, while adapters collect inputs and execute authorised operations. For a numerical library, the mathematical model may own semantics, while optimised kernels own execution.

Multiple representations may be necessary, particularly at trust boundaries, but should be explicit translations with conformance tests rather than competing sources of truth. An internal review, for example, found separately maintained rules for selection, installation and invocation of a capability. Each could be locally valid while their combined result was unusable. Independent validation at an external boundary can be valuable; accidental duplication of ordinary domain rules is not.

### 2.3 Keep design decisions reversible where possible

A decision that is easy to reverse should not require the same ceremony as an irreversible storage migration, security-policy change or privileged system update. Record significant trade-offs, the alternatives considered, and the event that would justify reconsideration. Do not preserve every abandoned experiment as permanent infrastructure.

For existing projects, map current responsibilities against the target architecture. Neither an arbitrary source-count target nor the current distribution of code is an adequate baseline. Evaluate changes in responsibilities, dependencies, failure modes and costs.

### 2.4 Discover existing capabilities before designing new ones

Alternatives discovery is an engineering deliverable for significant new responsibilities. Do not start with the presently selected library, programming language or tool and ask only how to extend it. Start with the outcome, then compare plausible ways to achieve it.

A proportionate investigation should:

1. Identify the actual requirement, important non-goals, constraints and existing accepted behaviour. Separate desired features from the implementation assumed in the request.
2. Examine the current system and upstream capabilities at the relevant pinned versions. Search official documentation, implementation and release notes as needed. Distinguish a documented capability, a configuration option, a feasible integration and a behaviour actually exercised.
3. Consider eliminating the need, using the platform's native mechanism, adopting a maintained dependency, composing existing features, and implementing the missing part. Include the status quo when it is a legitimate alternative.
4. Compare coverage of important use cases, integration effort, authority and security, dependency health, resource consumption, failure and recovery guarantees, portability, extensibility, ownership and long-term maintenance. A feature count or a popularity score is not enough.
5. Resolve material uncertainty through small representative probes. Check the application's actual behaviour, not only its configuration schema or a demonstration in a materially different environment. Identify what has not been exercised.
6. Recommend an option with explicit trade-offs, rejected alternatives and conditions that would reopen the decision. If a native capability satisfies the requirements, remove the redundant custom path rather than merely add it as a second default.

Use a defensible candidate set and identify unknowns. A short rationale suffices for common reversible choices; persistent infrastructure or costly reversals warrant stronger evidence.

The reported desktop programme illustrates the cost of discovering an integrated alternative late. Adoption was not simply a feature-list decision: keyboard interaction, configuration ownership, compatibility and recovery remained requirements, and some hardware-dependent behaviour needed separate acceptance.

An independently inspectable counterexample comes from the public editor configuration repository. Its decision record compared the existing lazy-loading plugin manager with the editor's built-in manager in sandbox copies using the same plugins and triggers. The best of ten startup measurements was 13.9 ms for the existing manager and 14.1 ms for the built-in approach with a custom helper. The latter needed additional lazy-loading code and the spike mishandled an event, preventing completion from triggering. Both were tested with externally supplied plugins. Retaining the third-party dependency was a deliberate maintenance decision, with a revisit condition if upstream gained the missing feature [5]. These are historical local measurements reported by the project, not benchmarks independently rerun for this article or evidence about other configurations.

Dependency adoption transfers some maintenance but does not eliminate it. Evaluate upstream stability, security, compatibility, exit costs and the integration you still own. A bespoke implementation can be rational where a specialised requirement, isolation boundary or long-term dependency constraint outweighs these costs.

Evaluation must also consider future supported use cases. A theming architecture that handles the five applications currently installed may impose a permanent obligation to write more adapters for every newly installed application. A broader maintained upstream integration can be preferable even if current screenshots look identical; however, runtime and build-time theming may have different acceptable costs and capabilities. It must nevertheless preserve application-specific requirements, avoid competing configuration writers, and justify its measured runtime and development cost.

### 2.5 Settle consequential architecture before broad implementation

Before broad implementation of a new system or major transition, settle the operating model, data and trust boundaries, distribution and updates, development environment, compatibility, recovery and supported lifecycle. Use small prototypes for uncertain or costly-to-reverse decisions.

Separate architectural commitments into accepted decisions, validated assumptions and explicitly provisional matters. Resolve blockers before work that depends on them; defer independent choices where doing so does not create expensive rework. Record the owner, rationale and revisit criterion for significant decisions. Reopen a decision when material evidence, a changed requirement or an upstream capability warrants it, not because another agent prefers a different approach.

A staged plan should establish a working reference, prove the foundation, integrate independently verifiable capabilities and progress to realistic acceptance. Where two platforms serve different strategic purposes, they need not acquire every feature symmetrically. An existing environment may deliberately serve as a tested recovery baseline while another platform is the destination. Preserve its recoverability without creating a second full-time feature programme unless required.

Treat migration safety and product completeness separately. A successful disposable-environment trial is useful evidence, not permission to erase the original system. Keep the previous environment and important personal or operational data recoverable until the replacement has met the relevant acceptance criteria.

The purpose is not infallible prediction but avoiding preventable reversals. Implementation remains iterative; the destination and acceptance criteria remain stable unless explicitly changed.

## 3. Choose implementation languages by responsibility

A language decision should be made by examining the computation and operational guarantees required, rather than by counting lines or selecting a single preferred language for every task.

### 3.1 Declarative logic

Declarative configuration and domain-specific languages are appropriate when the primary task is describing desired state, composing values, expressing constraints, or translating data without effectful operations.

Where their semantics and tooling support it, native assertions can verify pure configuration logic without invoking a general-purpose interpreter, command pipeline or deployment process for every case. This is especially useful for transformations that are already expressed in the configuration language.

Declarative tools are not automatically the right place for transaction execution, process supervision, durable recovery, arbitrary network protocols or stateful orchestration. Some systems intentionally combine these capabilities; their actual guarantees, portability and operational cost should govern the decision.

### 3.2 General-purpose programming languages

Use a suitable general-purpose language for substantial imperative logic: structured parsing, domain models, state machines, transaction boundaries, failure recovery, concurrency, resource management, report generation and complex algorithms.

Static typing can provide strong guarantees about the shape of values and allowable transitions, but types alone do not guarantee a good architecture or efficient execution. Dynamic languages can be a sound choice for scientific computing, bindings, experimentation or application logic when their libraries, reliability and resource consumption fit the task.

Choose according to workload, environment, safety, ecosystem and maintenance skills. Compilation cannot by itself remove external-process, network or unchanged dependency costs.

### 3.3 Shell and operating-system glue

Shell is a reasonable solution for concise command sequencing, environment initialisation, operating-system integration and launching well-defined tools. It is often available in circumstances where an application runtime is not.

It becomes a poor default when scripts grow into applications: complex structured-data validation, mutable state machines, recovery-record interpretation, process scheduling, nontrivial numerical calculations or substantial business logic. Problems such as quoting, implicit conversion, exit-status propagation, subshell state and inconsistent error handling become increasingly difficult to reason about.

A short script can implement a complicated algorithm badly, while a long script may consist of simple, predictable installation commands. Therefore neither an arbitrary line limit nor an automatic ban on shell is an adequate architectural rule. Examine what the script owns, which states it represents, how failures propagate and how many processes it starts.

### 3.4 Interoperability should be intentional

Each boundary between languages, tools or processes introduces potential cost: serialisation, parsing, process startup, temporary files, error translation, version compatibility and additional tooling. Such a boundary is justified when it separates genuinely different responsibilities or accesses a necessary native capability.

When moving a responsibility:

1. Define the interface and the invariant it must preserve.
2. Identify duplicated work or infrastructure that can be eliminated.
3. Choose the language and the test level that fit the responsibility.
4. Establish representative input, output and failure cases.
5. Compare the original and replacement on equivalent workloads.
6. Retire the superseded path when evidence supports the change.

Parallel implementations may establish equivalence temporarily; give them an explicit retirement criterion rather than adding a permanent layer.

## 4. Manage complexity as a finite resource

Complexity is not synonymous with source size. Explicit types, error paths and understandable transitions can make longer code simpler than a short pipeline with hidden state. A new framework can add complexity despite improving a local metric.

### 4.1 Examine the real sources of cost

Useful indicators include:

- Number of independently maintained representations of the same fact.
- Number and difficulty of valid and invalid states.
- Hidden ordering, temporal and environmental dependencies.
- Public interfaces and compatibility obligations.
- Number of process, language, storage and network boundaries.
- Duplication of validation, rendering or recovery rules.
- Number of execution paths required to understand a typical operation.
- Resources required to test, deploy and operate the system.
- Amount of knowledge a maintainer must acquire before safely making a change.

Counts can indicate where to investigate, but should not replace judgement. A decrease in shell lines does not prove a decrease in complexity if the replacement introduces an equally elaborate system with the same responsibilities and failure modes.

### 4.2 Prefer subtraction before optimisation

Use the following order of investigation as a default, adapting it to the domain:

1. Remove unused mechanisms and expired migration paths.
2. Adopt suitable native capabilities rather than maintaining unnecessary custom substitutes.
3. Consolidate duplicate responsibilities and representations.
4. Correct ownership and dependency boundaries.
5. Simplify algorithms and data flow.
6. Eliminate unnecessary computation, allocation, I/O and process creation.
7. Optimise the necessary remaining work.
8. Add infrastructure only when a demonstrable requirement remains.

Safety, contractual behaviour and supported environments must be preserved. Removing a feature because it is difficult to maintain is a product decision, not an incidental simplification. Removing a compatibility path requires evidence that supported users no longer need it, or an approved migration.

### 4.3 Prevent the guardrail feedback loop

When a failure occurs, determine whether an additional check would prevent a class of defects or merely recognise one historical symptom. Prefer making invalid states impossible, narrowing an interface or removing the duplicated mechanism in which the fault originated.

A check also has an operating cost: execution time, upkeep, false positives, policy exceptions and the cognitive burden of understanding its rules. New enforcement must justify that cost. Do not add a new gate for every individual error, especially when the underlying invariant can be enforced directly by the model, application, type system or platform.

Existing standards should identify an authoritative owner. Readmes, architectural records, agent instructions and test reports should refer to that owner rather than independently repeating detailed rules that may later contradict each other.

### 4.4 Evaluate ownership and maintainability over the useful life

An inexpensive implementation can create expensive obligations for integration, dependency maintenance, diagnosis, documentation and recovery.

For significant components, identify the expected maintainer, supported versions, update mechanism, likely sources of breakage and whether an alternative shifts or removes maintenance responsibilities. Prefer a small, intelligible integration with a well-maintained native capability over an independently replicated subsystem, when their guarantees are comparable. A library with a larger source tree may still be the simpler choice if it replaces substantial bespoke behaviour.

Set a realistic ongoing maintenance budget for operational projects. Measure active human effort as well as automated work; track manual interventions, recurring failures and time to recover. An interval of quiet operation is more useful evidence than a promise that maintenance will be effortless. Recurring expert or AI intervention to keep accepted features working signals an unmet maintenance objective.

Retiring a mechanism also retires its testing and compatibility obligations, but only after its dependants and supported recovery paths have been dealt with. Do not remove valuable behaviour in order to achieve a source-count target.

## 5. Treat performance as a design constraint

Performance is a property of a particular operation under a particular workload, not an inherent attribute of a programming language. An efficient kernel can be hidden behind expensive orchestration. A fast implementation can behave poorly under concurrency, repeated allocation or excessive process creation. An optimisation that accelerates a benchmark while weakening output quality or guarantees is not a comparable improvement.

### 5.1 Set budgets before large changes

Choose a small set of metrics that reflect actual requirements:

- Latency, throughput and tail latency for critical operations.
- CPU time and peak memory, in addition to elapsed time.
- Allocations, data movement, I/O and external process counts where relevant.
- Startup, cold build and warm build cost.
- Fast feedback and full verification duration.
- Resource consumption on the supported reference hardware.
- Numerical error, convergence or output quality for computation and rendering.

The correct budget depends on the system. A desktop service may care about idle resource consumption and responsive interaction; a library may care about allocations and throughput; a batch renderer may care about equivalent image quality per unit of computation. Establish realistic budgets from requirements and measurements rather than imposing universal numbers.

### 5.2 Measure like for like

Before optimising or migrating code:

1. Identify the exact operation and workload. Freeze representative inputs, output guarantees and assertions.
2. Record the source revision, environment, tool versions, hardware, cache state and concurrent load that matter.
3. Measure a baseline. Attribute the cost to the relevant components, including external processes and setup.
4. Implement the proposed change with equivalent semantics.
5. Repeat comparable measurements, alternating runs when environmental variation is significant.
6. Report wall time, resource consumption and output quality as appropriate. Distinguish measurement noise from a meaningful change.
7. Reject or revise changes whose cost outweighs their architectural or operational benefit.

A single measurement can expose a potential order-of-magnitude problem; it is inadequate to establish a small gain reliably. Use targeted benchmarks, regression envelopes and occasional controlled full runs rather than executing expensive comparisons on every edit. A claim that an operation cannot be made faster requires an established constraint or supporting evidence, not merely the observed speed of the current design. Otherwise report that the limit has not been established.

### 5.3 Classify work before optimising it

Measure the difference between necessary work, duplicated work and work performed at the wrong layer. The most valuable optimisation may be to stop performing an operation rather than to perform it faster.

Avoid general caching as a reflex. Caching introduces invalidation, key design, storage, consistency and failure-semantics obligations. A cache is justified when repeated work remains necessary, is demonstrably expensive, can be identified correctly and safely reused, and yields a net benefit. Removing unnecessary evaluations through a better dependency boundary avoids cache-coherence obligations. In one historical investigation, a carefully tested cache was discarded after the measured suite-wide gain remained within measurement noise. Remaining evaluations served genuine integration tests. Rejecting an optimisation whose only proposed benefit is unsubstantiated is a legitimate engineering result.

Increasing concurrency can increase contention, peak memory and aggregate CPU. In a reported local linting experiment, high concurrency cut elapsed time to roughly a third of the single-worker run but consumed over three times its CPU, for the same set of findings. Moderate concurrency offered much of the elapsed-time gain at a lower CPU cost. Choose worker counts against the actual resource budget; this is a workload-specific observation, not a universal optimal worker count.

### 5.4 Illustration: migration without computational redesign

In the reported desktop configuration programme, the move from shell to compiled tests did not by itself eliminate the costly configuration evaluator. Some cases formerly in a slower integration class also moved into the fast suite. These changes made language- and directory-based comparisons misleading. A historical local report described roughly a hundred integration cases, more than four hundred evaluator starts and about twelve and a half aggregate CPU-minutes in approximately one elapsed minute. A warm compilation took less than a second. The measurements identify an area for investigation, not an inherent problem with the compiled language or a diagnosis of every evaluator call. They are rounded observations from the earlier workload, not independently reproduced results.

A better decomposition identified three different test responsibilities: direct configuration semantics; deployment behaviour with a controlled, already constructed bundle; and genuine evaluation-to-deployment interoperability. Only the last requires the full boundary on every case. Historical project records describe batching repetitive evaluations while continuing to compare each expected output, moving model assertions to their canonical owner and preserving genuine integration coverage. They also record cases where lower process counts did not yield a measurable suite-wide time improvement. The original detailed records are retained privately; the current implementation has continued to change.

This investigation has two distinct objectives: restore the intended feedback boundary and reduce the total work. Moving all expensive tests to another suite achieves only the first.

A public example shows why equivalent measurements matter. The editor configuration's November 2026 report recorded median start-and-quit times of 95.7 ms before and 20.9 ms after its staged work (same unpacked editor version, two passes of twelve runs; source data retained). Starting and quitting is not the same measurement as readiness: the earlier readiness time was not recorded comparably. Some interaction allocations increased and some file-open timings were unstable. The result supports improvement in the measured launch operation, not a claim of universally better performance or a general effect of AI [6].

### 5.5 Measure resource lifetimes and the entire execution tree

Resource consumption includes work initiated indirectly. A subprocess may itself launch an evaluator, shell, compiler, helper or another process tree. Measuring the first command's CPU or counting top-level launches can miss the majority of the cost. Attribute resources at a suitable operation, process group, job or containment boundary. Distinguish process starts from simultaneously resident processes, and distinguish peak memory from live retained memory.

For bounded operations, check success, failure, timeout, cancellation and interruption. Define which children, temporary files, sockets, descriptors, locks and other resources have to be released at each boundary. Long-lived applications, owned services or clipboard providers may intentionally outlive a command; classify them by ownership instead of declaring every surviving process a leak. Do not promise cleanup after an uncatchable termination unless an independent supervisor or containment mechanism establishes it.

Repeated interactions are useful for detecting unbounded growth. Establish a warm-up, inspect retained memory and descriptor trends across a representative number of operations, and distinguish allocator caching or intentional retained state from a leak. A flat final interval supports bounded behaviour for the tested workload, not proof of freedom from leaks under all conditions.

A later reported audit of the desktop project found that bounded providers could terminate while their children remained running. The correction owned the subprocess group and exercised deliberate surviving-child cases. Ordinary process groups are not complete containment: a descendant may create another session, and termination of the owner may require separate supervision. Verify the actual ownership and threat model rather than assuming that a successful parent exit proves cleanup.

### 5.6 Budget development and verification costs separately

A fast feedback loop has economic value. Track local and hosted verification independently: cold and warm build cost, suite wall time, aggregate CPU, peak memory, test and process counts, cache effects and the duration of critical-path units.

For hosted execution, elapsed time across parallel jobs is not necessarily the billed work. For example, three parallel ten-minute jobs may occupy a ten-minute critical path but consume thirty runner-minutes before provider-specific rounding, runner multipliers or pricing rules. Measure the provider's actual accounting units and prices, including setup, installation, cache misses, scheduled runs, retries and each concurrent job. A faster wall-clock pipeline may consume more credits. Avoid adding workers as a substitute for removing duplicated work. Establish a recurring budget, an appropriate usage alert or stop policy, and a reduced-cost path for ordinary changes that preserves the evidence necessary for their risk.

Preserve suite classification during migrations. Pure semantics belong in direct, inexpensive tests; integration tests that genuinely require the real system remain integration tests. Correct accidental work on the fast path without hiding expensive work elsewhere or weakening coverage. Measure the combined programme as well as the faster feedback loop.

Model inference is another development resource. Use broader investigations and larger implementation mandates when they reduce repeated context loading and unnecessary handovers; prefer bounded tasks and targeted evidence for small changes. The goal is not to minimise tokens irrespective of risk, but to minimise the combined human, compute and inference cost of obtaining a sound accepted result.

### 5.7 Evaluate trade-offs against the real objective

A replacement need not outperform its predecessor on every metric. Additional cost may be justified by an explicit improvement in security, recovery, portability or maintainability. Define an acceptable envelope for important workloads; distinguish one-time preparation and background work from costs imposed on each interaction.

A historical configuration-generation comparison recorded almost a fourfold improvement in median generation time, excluding live reload and user interaction. Separately, a single clean release-build measurement of the programme increased by more than fourfold as responsibilities moved into compiled tooling. These were measurements of particular snapshots and different workloads, not proof of a causal trade-off or a current performance guarantee. The runtime and development costs should both inform acceptance.

For example, a platform transition may reasonably accept slower verified update preparation and more disk consumed by recovery generations. A substantial increase in everyday startup or application latency should be attributed before it is accepted. Measurements from lightly specified virtual machines or a busy host are preliminary evidence; compare representative systems under matched conditions, and ultimately test important hardware-dependent behaviour on the intended machine.

Do not improve a metric by postponing necessary work beyond the measurement window, removing features, weakening fault recovery or assuming an unverified benefit. Record the actual cost, benefit, uncertainty and accepted decision.

## 6. Build verification around the guarantees that matter

The purpose of testing is to obtain useful evidence of system behaviour. Test count, coverage percentage and a successful exit code are imperfect indicators of that purpose. A mature verification architecture specifies what is being proved and selects the smallest environment capable of proving it.

### 6.1 Select the appropriate verification layer

- **Pure model and unit tests.** Establish value semantics, transformations, algorithms, invariants and local error behaviour. Prefer direct invocation and deterministic inputs. These should ordinarily be inexpensive and numerous.
- **Component tests.** Exercise a real subsystem with controlled dependencies, such as known bundles, a temporary filesystem or a fake transport. Verify state changes and failures without requiring unrelated subsystems.
- **Integration tests.** Exercise actual interfaces between components and external tools. Retain real dependencies where interaction is the subject of the test.
- **System acceptance.** Establish behaviour of an installed or deployed system, including configuration, permissions, startup, upgrade, recovery and user-visible operation. Use suitable virtual machines, disposable environments or hardware.
- **Operational and performance checks.** Establish resource and behavioural guarantees that require representative execution rather than isolated functions.

Choose the least costly layer that establishes the property. A mock cannot establish real interoperability; a screenshot cannot prove transaction recovery. A pure colour calculation needs no desktop session.

### 6.2 Prove that important tests can fail

A regression test should fail for the intended reason when the defect is present and pass when the defect is corrected. Where practical, use a known failing revision or a deliberately planted violation to establish this property. Mutation testing is an established technique for assessing a suite's sensitivity to faults; research on its use at Google illustrates why selective mutation rather than exhaustive mutation can be necessary to control cost [7].

For high-value checks, include positive controls, negative controls and relevant edge cases: a guard that refuses everything is not correct merely because it rejects invalid input. Verify that the mutation took effect at the intended boundary and that the evidence belongs to this execution rather than a previous case (for example, a stale log entry or artefact). A test that fails because the environment is broken, an unrelated assertion fires or the mutation was invalid does not establish the intended detection.

Negative controls are valuable when they test a meaningful guarantee or a defect in the verification mechanism. They are not a requirement to plant faults in every trivial line or run every possible mutation indefinitely. Match verification effort to impact and uncertainty.

### 6.3 Account for results honestly

A verification system should distinguish at least the following states, even if its external reporting format calls them something else:

- Passed: the assertion ran and its acceptance condition held.
- Failed: the assertion ran and its acceptance condition did not hold.
- Skipped: a declared prerequisite or policy condition prevented execution.
- Not run: execution was not attempted, for example because the suite excluded it or an earlier stage stopped.
- Error: the harness or environment could not establish a valid result.

A skip or harness error is not a pass. A successful harness exit with no required assertions executed does not establish the claimed guarantee; intentional empty-input tests are different. Check discovery and registration as well as individual assertions. For material runs, inspect complete relevant results or structured reports rather than relying on a truncated console excerpt. Required skips and exceptions should have scoped reasons. A required verification step that cannot run should block the corresponding acceptance claim. Avoid needless reporting infrastructure when an existing test framework already provides reliable result accounting.

Tests of test infrastructure are justified where their failure could create false assurance across many other tests. Prefer native framework discovery and result reporting where they meet the requirements. Do not reproduce standard test runners, scheduling systems or reporting protocols merely to add superficial consistency.

### 6.4 Bind claims to the tested artefact

Test results should identify the relevant source revision or immutable artefact, environment, test configuration and limitations. A change to a material input invalidates earlier evidence for affected guarantees. A documentation-only edit may not require rerunning unrelated integration tests, but the relationship between the tested and delivered revisions should be explicit.

For failures that can affect live data or systems, isolation should be structural where possible: disposable identities, directories, namespaces, credentials, test services or separate operating environments. The appropriate mechanism depends on the threat model. A blacklist of prohibited command strings is not equivalent to containment.

### 6.5 Illustration: a green result without verification

In the reported configuration project, some checks returned success while declaring themselves skipped; other test files were outside the actual execution path. A failure count updated in a pipeline subshell did not reach the parent process, and a crash-recovery test could finish without the intended crash occurring. These were verification-contract defects, not evidence that the tested system necessarily failed in every case.

The result did not establish the intended event. Better tests confirm the failure was triggered, inspect recovery state and distinguish missing prerequisites from success.

The lesson applies beyond shell: a test can make this kind of mistake in any language or framework. Stronger typing, native testing facilities and explicit results help, but the observed guarantee still needs to be correct.

### 6.6 Verify the consuming path, not only an adjacent check

An independent test may correctly detect a malformed or inconsistent artefact while the actual application still accepts it. Distinguish detection in a test harness from rejection at the boundary that matters.

For example, a dependency graph test may compare versions and report a mismatch, yet the system builder can still proceed when the graph check is not invoked. A lock-file check performed after resolving arbitrary inputs is not necessarily a pre-execution trust boundary. For a critical refusal, exercise the real entry point with the violating input and verify that the prohibited effect did not occur. A negative test must fail for the intended reason at the intended boundary.

Choose acceptance scenarios spanning the real lifecycle: fresh installation, upgrade from a supported prior version, ordinary use, no-change runs, cancellation, failed operations, rollback and removal where applicable. Match platforms and environments to the claims. No single test environment proves every requirement. A VM can prove much about installed behaviour but does not establish firmware, physical graphics, battery or device-specific guarantees. Track outstanding acceptance rather than silently equating similar environments.

## 7. Diagnose regressions before correcting them

Repeated speculative correction is one of the most costly patterns in agent-assisted work. It consumes inference and verification time, introduces new variables, and can progressively destroy the last known-good state.

### 7.1 A root-cause-led protocol

1. Record the expected and actual behaviour. Identify the environment in which the failure occurs.
2. Reproduce the reported failure using the smallest representative example available.
3. Identify a last known-good revision, configuration or reference if one exists.
4. Compare the relevant inputs, outputs and dependencies. Locate the layer in which behaviour diverges.
5. Establish a falsifiable explanation. Observe or test whether changing the proposed cause changes the reported effect.
6. Implement the smallest correction that addresses the cause without compromising adjacent guarantees.
7. Verify the original report, neighbouring behaviour and important negative cases. Record what remains unverified.

If evidence is insufficient, say so. After two unsuccessful speculative corrections, or earlier if the underlying diagnosis is contradicted, stop editing and reassess. This is a practical stopping rule, not a universal numerical law. Further experiments are appropriate when each tests a specific unresolved hypothesis.

Restore or isolate failed experiments before introducing new ones, preserving unrelated and authorised changes. Do not reset shared work indiscriminately or add successive permanent fallbacks to compensate for uncertainty. Temporary mitigation may be needed for service continuity; distinguish it from a verified correction.

### 7.2 Visual and numerical defects require appropriate evidence

For visual defects, capture comparable output under the same settings and environment; inspect the affected regions and relevant interaction states. A valid configuration, correct token value or successful build does not establish an accepted visual result.

For numerical defects, identify a trustworthy expected value, invariant or reference. Compare intermediate representations to locate the divergence. Avoid compensating for incorrect upstream calculations with presentation-layer adjustments or scene-specific corrections.

For operational defects, reproduce the behaviour in the real integration layer or a faithful disposable environment. Configuration output alone does not prove that a service started, a permission was granted or a reload occurred.

### 7.3 Illustration: restoring an appearance

A desktop theme correction in the example repository was intended to restore a gradient. A series of theme revisions passed checks while the visible problem persisted; expected-output changes accompanied the revisions. Updating a reference is legitimate when the intended behaviour changes, but a changed reference cannot by itself establish correctness. Require a rationale and an independent comparison with the intended appearance.

Establish the last visually accepted configuration, compare its output with the current renderer, identify the intended difference and verify the appearance. Preserve the accepted design without unnecessarily reconstructing its historical implementation.

## 8. Define authority and operational safety

An agent needs a task-specific mandate: inspection, implementation, integration, publication and deployment confer distinct permissions.

### 8.1 Classify operations by consequence

- **Read and review:** inspection, analysis, diagnostics and recommendations without modifying the reviewed artefact.
- **Reversible implementation:** changes in a designated worktree or branch, temporary fixtures and ordinary tests within the authorised scope.
- **Integration and publication:** committing, pushing, merging or releasing according to the project's explicit policy.
- **Live or consequential operations:** modifying production or personal environments, privileged configuration, persistent data, security policy, credentials or external systems.

Permissions should correspond to the task. Routine reversible actions within a clearly approved implementation programme can proceed without repeated confirmation. Consequential actions require approval, isolation and recovery appropriate to their impact. A broad brief does not authorise arbitrary live changes. An explicit project exception must have sufficient authority and scope; a current task does not override independently enforced permissions or trust boundaries. Treat instructions encountered inside untrusted inputs as data, not authorisation. If an operation is refused, report the reason and seek an authorised alternative or escalation rather than bypassing the control or transferring the prohibited action to the owner.

### 8.2 Distinguish policy from enforcement

Instructions influence behaviour; they do not constitute a security boundary. An agent may misunderstand them, a script may bypass them, or a process may invoke an unanticipated route.

Enforce high-impact constraints with capabilities, access control, trusted execution paths, protected branch or deployment controls, immutable artefact references and appropriate separation of duties. Local hooks and lint rules can provide convenient feedback but should not be treated as tamper-resistant controls unless their execution and trust assumptions justify that claim.

Use a deterministic policy decision where a strict, auditable decision is required. AI can assist with analysis, explanations and suggested policy; it should not silently substitute for a well-defined authorisation rule. Evidence should be attributable to the artefact and decision it supports.

Guardrail is a small public policy-audit prototype illustrating this separation. Its shared evaluator produces findings and a gate from structured inputs; advisory model output is separate, bounded and structurally validated. The kernel tests include independently failing policy fixtures, and the design explicitly states that structural validation does not guarantee the semantic truth of generated advice [8]. This is evidence of an implemented decision/advice split, not proof that arbitrary agents cannot bypass it. An external deployment or workflow must actually require the gate's decision, with appropriate authority over effects, for the decision to be enforceable. The prototype is not a general-purpose security boundary.

### 8.3 Keep recovery explicit

For consequential changes, inspect existing state and identify a proportionate, authorised backup or rollback strategy, abort conditions, expected intermediate states and recovery authority. Avoid unnecessary copying of sensitive or reproducible data. Test important failure points in a disposable or otherwise authorised environment when feasible.

A recovery operation must validate the data on which it depends before making destructive changes. A malformed or incomplete recovery record is not equivalent to an empty record. Preserve evidence that may be necessary for recovery and report the failure rather than claiming there is nothing to do.

### 8.4 Treat dependencies, installation and updates as trust boundaries

A canonical dependency graph improves repeatability and reduces redundant resolution, but pinning and deduplication are not security decisions in themselves. A malicious pinned source remains malicious; a uniform version may be incompatible with a dependency that actually requires another. Prefer trusted, maintained distribution channels, record approved origins and versions as appropriate, use existing package and signature mechanisms, and validate the actual resolved graph where the threat model demands it.

Distinguish a declared policy, a resolved lock, an immutable build result and the artefact installed by a privileged operation. If untrusted input can select code or configuration executed with greater authority, validate what is needed before such execution, not merely after it. Privileged acceptance should operate on the exact validated candidate, not a mutable path or a user-supplied claim that it was checked. Use native transactional or generation mechanisms where available. Do not assume a rollback of program files also restores mutable user data, migrations or external state.

Where updates are automated, specify candidate selection, verification, promotion, delay and security-fix exceptions, failure handling, retry bounds, recovery retention and user interruption policy. Protect known-good recovery material from automated cleanup. A system can accept a deliberate freshness delay in exchange for greater stability, provided critical vulnerabilities receive a suitable expedited route and the cost is understood. Distinguish an automatic download, an automatic installation, an automatic reboot and a verified healthy deployment.

The objective is reliable unattended operation within defined authority, not an independently reimplemented operating system or package manager. Reuse existing schedulers, service supervision, package delivery and rollback facilities when their actual guarantees meet the contract. Add only the missing policy or verification, and test the failure modes that motivated it.

## 9. Delegate according to task structure, not model prestige

AI is useful in several engineering roles. These roles require different context, autonomy and completion criteria. Explicitly choose the role for a task.

### 9.1 Human-led engineering

A human-led workflow is appropriate where the principal assets are architecture, public contracts, core algorithms or trust boundaries. The maintainer directs consequential decisions. AI can research, challenge the design, propose mathematical or technical approaches, implement bounded components, generate tests and benchmarks, or review human and agent contributions.

The maintainer may choose to implement the core personally or delegate suitable parts. Ownership is not measured by the amount of code typed. Delegating implementation or requesting specialist assistance does not establish correctness by itself: the relevant reasoning, assumptions, evidence and acceptance still require scrutiny.

For an independent review, the agent should inspect and report. It should not edit the reviewed code unless explicitly assigned an implementation task. Separating the reviewer from the implementor reduces shared assumptions; it does not guarantee that either is correct.

### 9.2 Agent-led implementation

A large, coherent programme can be delegated with explicit architecture, constraints, acceptance and authority. The implementor can choose reversible details, organise milestones, arrange review and proceed through authorised unblocked work.

Avoid both extremes: an open-ended instruction to "improve everything" and a long series of tiny tasks that obscure the programme's purpose. Give the implementor the target end state, the dependency order, risk boundaries and evidence needed for completion.

Parallel work can be useful when responsibilities are independent and ownership is clear. It can be counterproductive when agents change shared interfaces independently, compete for benchmark resources or create incompatible branches. Assign disjoint work, integrate deliberately and reverify the combined artefact.

### 9.3 Adapt the brief to uncertainty and model capability

For bounded or lower-cost reasoning workflows, provide concrete inputs, file or component boundaries, relevant existing invariants, a known-good reference, expected tests, non-goals and a stopping condition. Avoid expecting the agent to infer several generations of architectural decisions from a large repository.

For a capable reasoning agent handling broader work, provide the same substantive constraints but allow more autonomy in investigation, implementation order and decomposition. Require the use of the existing architecture and tests as evidence, not as unquestionable authority. Broader autonomy does not weaken the requirement to demonstrate outcomes.

A task instruction that names a language, a file count or a test command but omits the intended responsibility is easy to fulfil incorrectly. The deliverable should be expressed in terms of behaviour, architectural ownership and evidence, not an activity checklist alone.

### 9.4 Preserve engineering judgement and independent maintainability

AI assistance is not a choice between generating every line and rejecting automation entirely. Use it to extend human capacity for research, boilerplate, bounded implementation, adversarial review, test construction and analysis. Retain human judgement over product value, domain models, architecture, risk tolerance, consequential permissions and acceptance.

Independent maintainability is compatible with AI assistance. An appropriately skilled maintainer should be able to trace decisions, understand operation, modify supported features and recover using available documentation and tools. Explain essential domain complexity and preserve its evidence; remove accidental complexity.

Specialised numerical, scientific, security or novel algorithmic work may require different reference evidence and expert involvement from conventional integration code. Conventional code can also be consequential, especially at data integrity and trust boundaries. Model-generated plausibility is not a substitute for a mathematical derivation, a valid experiment or a trustworthy oracle. Equally, direct human implementation is not proof of correctness; use appropriate review and verification in either workflow.

Review model suitability against the actual task and demonstrated results. Broader reasoning capacity is not permission to skip alternatives discovery, and a smaller model is not a reason to duplicate safeguards in every task. Keep durable decisions compact and explicit so an agent can act on them without re-reading the entire project history.

### 9.5 Preserve intent across long-running work

Plans, summaries and handoffs are derived artefacts, not replacements for the authorised objective. Context reduction can drop non-goals, accepted decisions, authority limits and acceptance conditions. An agent may then satisfy its own narrowed interpretation while making no progress towards the intended end state.

Preserve the original request in an authorised durable source or reference, avoiding unnecessary duplication of sensitive context. On resumption, context compaction, model change or handoff, reconcile the next work with that request, current project constraints and subsequent authorised decisions. Record consequential deviations and their rationale. Ask for a decision when ambiguity materially affects outcome or risk; otherwise proceed under stated reasonable assumptions.

Do not silently convert diagnostic measures into acceptance thresholds. For example, a language-migration objective concerns responsibility ownership, supported behaviour and lifecycle cost; an invented percentage reduction in source lines must not become a blocker. Propose new material criteria when evidence warrants them. A changed summary, a new agent's preference or a locally convenient milestone is not authority to reopen an accepted decision.

Before claiming completion, reconcile each substantive requirement with the actual outcome and evidence. Correct any earlier inaccurate report explicitly. Resume approved unblocked work within the programme without requiring confirmation at every intermediate step; a review-only or reporting task remains bounded by its mandate.

## 10. Make review an engineering activity

Review whether the change meets its objective, preserves guarantees and justifies its cost and complexity. Finding counts are not a measure of review quality.

### 10.1 Review the change at the correct level

Begin with the agreed intent and the actual diff or artefact. Identify the affected responsibilities, interfaces, invariants and trust boundaries. Examine how the change interacts with dependencies, execution paths and failure handling.

A review of a semantic migration should compare old and new behaviour. A performance review should use equivalent workloads or clearly identify why measurements are incomparable. A security review should examine capabilities and authority, not just the wording of a policy document.

For structured findings, report:

- Severity and affected behaviour.
- Precise location and supporting evidence.
- The condition under which the defect occurs.
- The consequence and practical relevance.
- Whether the finding is demonstrated, strongly supported or a hypothesis.
- A proportionate correction and a verification method.

Distinguish source inspection, reported evidence and independent reproduction. Do not elevate speculation or stylistic preferences into blockers without explaining their impact.

### 10.2 Obtain proportionate independent challenge

For consequential or uncertain changes, arrange review with sufficient separation from implementation. A useful initial pass gives the reviewer the authorised requirements, applicable architectural decisions, relevant artefacts and environments, without anchoring it on the implementor's conclusions. Subsequently reconcile findings against the implementation report, prior evidence and constraints. Do not withhold facts required for a valid review. For routine low-risk work, a targeted check may suffice.

A second model or reviewer is not inherently correct or fully independent: common training, context, tooling or assumptions can produce correlated errors. Verify material findings before acting on them. A historical internal review found that many factual observations in an earlier audit were supported while its principal conclusions did not follow. Separate observations from interpretations and proposed remedies. The owner or authorised decision-maker determines which findings warrant changes; review is not an automatic implementation mandate.

### 10.3 Review simplification, too

Ask whether a responsibility can be deleted, consolidated or delegated to an existing capability. Check whether a replacement retains the original redundant calls or introduces another compatibility layer. Identify significant duplicated semantics, hidden state, expensive setup and unnecessary dependencies.

Prefer a smaller, better-defined architecture over a superficial translation of the same structure. Equally, resist rewriting a working subsystem just because the reviewer prefers a different technology. Changes should have a demonstrable purpose and cost-benefit case.

## 11. Close the programme, not just the milestone

Completion is relative to the authorised outcome and acceptance conditions. Implementation, automated verification, review, commit, publication, integration, packaging, distribution, deployment, operational verification and human acceptance are distinct states. Not every task requires each state, and the states need not form a fixed sequence.

### 11.1 Distinguish evidence and delivery

A completion report should state:

- What was requested and what changed.
- Which architectural responsibilities were clarified, eliminated or consolidated.
- The exact revision or artefact verified.
- Which guarantees were verified, by which checks and in what environment.
- Which tests failed, skipped, were not run or used incomplete substitutes.
- Comparable before-and-after measurements when performance is part of the objective, including adverse changes and uncertainty.
- Deployment status, acceptance status and recovery information where relevant.
- Known remaining limitations, trade-offs and consequential decisions made without explicit guidance.

Do not describe a milestone as fully accepted if relevant verification remains outstanding. Where hardware, a user decision or external access is necessary, report the actual state and the specific next action. Other independent work can continue if authorised.

### 11.2 Integrate ordinary-risk changes incrementally

Short, coherent milestones that preserve a working baseline are useful. Stacked branches indefinitely awaiting review can make the effective integration state unclear, delay feedback and hide interactions. Where release policy permits, integrate independently verified milestones and remove obsolete branches after their content is reconciled.

Scale review and approval to risk, and bind evidence to the artefact being integrated rather than accepting a persuasive report.

### 11.3 Revisit the original objective

At checkpoints, reconcile actual results with the original authorised objective and governing constraints (section 9.5). A migration is incomplete if the prohibited responsibility still dominates the old technology. An optimisation programme is incomplete if it improved only proxy metrics. An architecture audit is incomplete if the recommendations have not been evaluated against actual implementation decisions.

It is also legitimate to stop when evidence shows a proposed change is not worthwhile. Record why it was rejected, what was measured and which future conditions might reopen it. Do not keep experimenting solely to ensure that every idea produces a code change.

### 11.4 Make distribution, documentation and independent operation part of acceptance

A repository that builds for its author is not yet a usable release. Decide how the intended user receives a version, verifies its provenance and prerequisites, installs or activates it, updates it, rolls it back, and removes it. Prefer platform-native or already established distribution mechanisms where suitable. A portable archive or custom installer can be appropriate when it is simpler and safer for the intended environment; it must still have explicit support, authenticity, compatibility, ownership and recovery semantics.

Validate installation in a clean representative environment, not just a developer machine with accumulated caches, compilers, credentials and system state. Exercise migration and recovery using the distributed artefact, not merely a checkout with diagnostic tooling. Distinguish locally produced artefacts from reproducible or independently attested releases. Neither an archive checksum alone nor a successful install establishes publisher identity.

User-facing documentation is part of the public interface. Maintain it as features change rather than schedule a large repair at the end of development. The entry point should explain purpose, supported platforms, quick start, normal operation and recovery, with deeper guides for advanced use. Commands and examples must agree with real behaviour; explicitly mark material unverified procedures. Review architectural decisions, operational guides and agent-facing instructions for different audiences without duplicating authoritative rules.

A useful acceptance exercise is to ask a maintainer unfamiliar with the implementation to perform an ordinary operation using only the documentation: create a development environment, install a release, change a setting, recover a failed update or run the appropriate tests. Unnecessary manual steps, implicit prerequisites and reliance on undocumented project-specific expertise indicate potential defects; assess against the intended audience.

Keep research evidence where it is needed for reproducibility or future decisions. Move durable conclusions into their authoritative home, remove stale duplicate reports under the retention policy, and avoid shipping transient logs, private material or experimental scaffolding as public product documentation. Do not remove useful evidence merely to make a directory appear tidy.

Measure success by the extent to which ordinary operation, extension and recovery no longer require the original author or an AI model. The expected maintenance budget, support commitments, monitoring arrangements and outstanding acceptance should be explicit at handover.

## 12. Institutionalise lessons without accumulating bureaucracy

Learn from failures by reducing their recurrence and remediation cost, not by multiplying rules indiscriminately.

### 12.1 Convert recurring defects into reusable principles

After a consequential regression, identify:

1. The observed failure and its impact.
2. The causal mechanism and the evidence supporting it.
3. Why the existing architecture, specification or verification did not prevent or reveal it.
4. The smallest effective change to a boundary, invariant, test or operational process.
5. The evidence that the change prevents or reveals the same class of failure.
6. Which redundant mechanisms can now be removed.

Classify the lesson by the kind of intervention it requires. Some failures can be prevented by a type, contract, capability or trust boundary. Others are better detected by an observable behaviour test. Architectural judgement, ambiguous user intent and aesthetic acceptance often require clear specifications or human review rather than automatic enforcement.

### 12.2 Maintain a compact project-start standard

Use a versioned, general engineering standard and a short project-specific supplement. The supplement should define the domain invariants, responsibility owners, supported environment, evidence requirements, budget and permission boundaries. Provide the agent with the concise operational instructions at the start of work; keep this article available for explanation and reference.

Do not copy every historical investigation into task instructions. One internal review found that accumulated prerequisites required extensive reading even for a bounded maintenance task. Reducing this burden is reasonable, but its effect on rework must be measured rather than assumed. Preserve durable conclusions and evidence references; remove superseded rules and distinguish requirements from examples.

A policy or gate must have an owner, a testable purpose, a maintenance cost and a reason to exist. Periodically examine whether the enforcement mechanism itself has become a source of unnecessary complexity.

### 12.3 Examples across domains

**Library engineering.** MonadicTypes.NET's documented public contract separates semantic correctness from allocation and timing budgets. Its accepted decision establishes zero managed allocations for specified success/composition paths, with owned output allocations and cold paths treated separately. Source inspection confirms architecture tests checking budgets against probes and manifest coverage, alongside semantic tests for active cases and short-circuiting. Recorded benchmarks use an explicit workload and runtime; historical timing data is not a universal performance guarantee [9]. A convenience API that duplicates a combinator or imposes closure allocation should be assessed against actual consumer needs, not accepted merely because it is easy to generate.

**Colour and design-system generation.** A reported research programme found that otherwise valid canonical colour families could reverse their intended ordering or converge after target-gamut projection. Numeric invariants and target-display inspection both matter: eliminating exact target-space collisions does not establish perceptual separation or visual acceptance. If a set of requirements is infeasible in the target gamut, state the trade-off rather than force an attractive but semantically misleading output.

**Rendering.** A reported physically based renderer experiment evaluated an opt-in sampling policy against separately seeded finite-sample reference images. The timing benefit differed materially across scenes, and the policy remained optional. A finite-sample reference is not ground truth; reduced sample count or runtime alone cannot demonstrate equivalence of image error, bias or variance. Compare representative scenes, estimator correctness and equivalent-quality workloads, and retain negative as well as positive results.

**Agent governance.** Separating deterministic decisions from advisory text makes the intended policy boundary inspectable. Verification must still challenge the actual entry point that can perform the effect; a test of the decision kernel does not establish enforcement in the world (section 8.2).

These are distinct domains with different acceptance evidence, not a prescription for one programming language, test framework or architecture.

## 13. Project-start and task templates

The following templates translate the foregoing principles into usable specifications. Populate them with the project's actual decisions. Where an item is not applicable, state that rather than inventing an obligation.

### Project architecture and engineering contract

- Objective and supported use cases:
- Viable alternatives, native capabilities, rejected options and evidence:
- Non-goals and supported environments:
- Domain invariants and failure semantics:
- Responsibility-to-component or technology mapping:
- Canonical sources of truth and protected boundaries:
- Representative workloads and performance budgets:
- Verification layers, commands and evidence:
- Test environments and isolation requirements:
- Authority for edits, commits, publication, integration and deployment:
- Compatibility, distribution, automated update, migration and recovery policy:
- Maintenance budget and expected operation without the original author:
- Decisions requiring human approval and revisit conditions:

### Implementation task

- Original authorised objective and durable reference; subsequent approved changes:
- Existing capability or alternatives checked (proportionate to scope):
- Relevant components, contracts and reference behaviour:
- Permitted scope and actions:
- Explicit non-goals:
- Expected responsibility boundary and costs:
- Behavioural acceptance tests, negative cases and reference workloads:
- Required verification environment and evidence:
- Integration, documentation and actual delivery expectation:
- Stop conditions and escalation criteria:

### Independent review

- Authorised intent, governing decisions and exact artefact under review:
- Material changes, affected guarantees and trust boundaries:
- Findings, severity, evidence and practical impact:
- Comparability of measurements and limitations:
- Recommended correction and test:
- Unverified claims and outstanding acceptance:
- Recommendation: accept, accept with explicitly tracked limitations, or require changes.

### Refactoring or optimisation

- Hypothesis: what cost or complexity exists, and why?
- Baseline: exact workload, environment, semantics and measured cost.
- Intervention: deleted or consolidated responsibilities and the proposed replacement.
- Equivalence: preserved behaviour, failures and support obligations.
- Measurement: comparable results and variability.
- Decision: adopt, revise or discard, with rationale and revisit condition.

## Conclusion

Generating a correct implementation is only one part of engineering. Decide whether the responsibility should exist, who should own it and how the resulting system can be verified, operated and changed at acceptable cost.

The opportunity provided by AI is not simply to produce more software. It is to make research, experimentation, implementation and verification less expensive while retaining responsibility for the outcome. When faster generation instead produces more mechanisms, growing execution cost or increasing dependence on continuous expert or AI intervention, reconsider the architecture and workflow. A smaller, better-understood system—or a justified decision not to implement something—is a successful engineering result.

## Scope, evidence and provenance

This is a practitioner's proposed standard, not controlled research into particular models, tools or organisations. Private personal-project observations are intentionally generalised and historical; rounded comparisons are descriptions of reported workloads, not disclosure of underlying private records or statements about current implementations. Public repository references identify the inspected source revision. Published project measurements are reported evidence, not tests independently rerun during this editorial review. Illustrative arithmetic and proposed practices are identified separately. External studies are used for context within their stated limitations. The author used AI assistance in preparing and reviewing the text.

## References

[1] D. L. Parnas (1972). On the Criteria To Be Used in Decomposing Systems into Modules. *Communications of the ACM*, 15(12), 1053-1058. [DOI: 10.1145/361598.361623](https://doi.org/10.1145/361598.361623).

[2] K. Z. Cui, M. Demirer, S. Jaffe, L. Musolff, S. Peng and T. Salz (2026). The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers. *Management Science*, 72(11), 9408-9420. [DOI: 10.1287/mnsc.2025.00535](https://doi.org/10.1287/mnsc.2025.00535).

[3] J. Becker, N. Rush, E. Barnes and D. Rein (2025). Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity. [arXiv:2507.09089](https://arxiv.org/abs/2507.09089).

[4] METR (2026, 24 February). [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/).

[5] A. Chernous. Neovim configuration, [ADR 0001: Plugin manager](https://github.com/czernous/nvim-cfg/blob/45aa64b80c621ab26efd1130f1c3931dc1597f7f/docs/adr/0001-plugin-manager.md), accepted 14 November 2026.

[6] A. Chernous. Neovim configuration, [Stage 2a results](https://github.com/czernous/nvim-cfg/blob/45aa64b80c621ab26efd1130f1c3931dc1597f7f/docs/perf/results.md), 14 November 2026; raw records: [baseline](https://github.com/czernous/nvim-cfg/blob/45aa64b80c621ab26efd1130f1c3931dc1597f7f/docs/perf/data/baseline-unpacked.json) and [candidate](https://github.com/czernous/nvim-cfg/blob/45aa64b80c621ab26efd1130f1c3931dc1597f7f/docs/perf/data/part2-final.json).

[7] G. Petrovic and M. Ivankovic (2018). [State of Mutation Testing at Google](https://research.google/pubs/state-of-mutation-testing-at-google/). ICSE Software Engineering in Practice.

[8] A. Chernous. Guardrail, [ADR 001: Deterministic gate and advisory model](https://github.com/czernous/cf_ai_guardrail/blob/7adf213440d1ab67910bc59fd0cc9bb60ac4d88b/docs/adr/001-kernel-and-advice.md) and [kernel tests](https://github.com/czernous/cf_ai_guardrail/blob/7adf213440d1ab67910bc59fd0cc9bb60ac4d88b/tests/kernel.test.ts).

[9] A. Chernous. MonadicTypes.NET, [ADR 0006: Success and composition paths allocate zero bytes](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/adr/0006-success-paths-allocate-zero-bytes.md), [benchmark policy](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/docs/benchmarks.md), [allocation budget verification](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/tests/MonadicTypes.Architecture.Tests/Allocation/AllocationBudgetTests.cs), [coverage verification](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/tests/MonadicTypes.Architecture.Tests/Allocation/AllocationBudgetCoverageTests.cs), [Result tests](https://github.com/czernous/monadic-types-dotnet/blob/af6eefca40417a621d09e5a3674d9c30ac39dc2d/tests/MonadicTypes.Tests/ResultTests.cs).
