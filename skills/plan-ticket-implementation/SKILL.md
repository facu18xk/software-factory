---
name: plan-ticket-implementation
description: Produce a grounded, efficient, acceptance-criteria-driven plan for a coding agent implementing, fixing, or closing a GitHub issue. Use for /plan, ticket implementation planning, closing remaining gaps, resuming interrupted work, and planning remediation after review. When implementation is authorized, use the same discipline to execute and verify without needless planning ceremony.
---

# Plan ticket implementation

## Objective

Turn an assigned ticket into the smallest safe sequence of code changes and verification steps needed to prove the original acceptance criteria. Reuse accepted work and avoid expensive trial-and-error.

If explicitly authorized to implement, carry out the scoped plan; do not interpose unnecessary approval steps for local choices.

For tickets touching databases, data pipelines, reports or financial calculations, also read [references/data.md](references/data.md).

## Hard rules

- **A plan-only request (including /plan) is read-only:** no code/data edits, GitHub mutations, merge, issue closure or deployment. Deliver the plan and any required decision, then stop.
- **Never build on an unanswered blocking decision** (Section 3).
- **Stay within authority:** no production or wider access, shared fixture mutation, undelegated policy change, or unapproved merge, deploy or closure. Independent review and authorized integration precede closure.
- **Claim only what you verified.** State what is missing or inaccessible. Do not invent commands, code paths, artifact contents or approvals.

## 1. Establish the current state, not a new plan from scratch

Apply [gather-context](../context/gather-context/SKILL.md): read the issue body's status/pins blocks, the latest non-superseded typed comment per event class, relevant parent ticket or milestone decisions, repository instructions, dependency outputs, and exact base/candidate revisions — dependency state pulled from the graph, not from sibling comment streams. Resolve explicit context references and inspect the actual affected source, contracts and tests. Use the smallest relevant read set; reference links and revisions instead of copying whole histories.

Reconcile statuses against actual code, commits, PRs and evidence. Distinguish implementor-reported results, independently accepted results, and unverified claims. Do not reimplement accepted work or reopen approved architecture without concrete contradictory evidence.

Classify disposition:
- Ready for implementation/correction; plan the remaining delta.
- Already implemented; plan targeted verification/review/handoff only.
- Blocked on a real prerequisite or owner decision; plan unaffected work and an explicit escalation.
- Too broad or uncertain; return to ticket qualification/decomposition before taking on the whole scope.

## 2. Translate acceptance criteria into a verification map

Break up each compound AC into checkable obligations without changing its meaning. For each original AC or review finding, record:

| AC / finding ref | Current evidence and exact revision | State | Minimal remaining action | Verification / fixture / expected observed result | Owner or dependency |
| --- | --- | --- | --- | --- | --- |

States: proven, reported-only, partial, not met, blocked, not verified. Preserve existing requirements, approved comparisons, negative cases, invariants, resource bounds and evidence obligations. A passing compiler, unit suite or PR does not alone prove product behavior. If a claim is blocked upstream, verify the actual required capability before treating the whole ticket as blocked; identify any unaffected work.

**Check unstated edge cases before coding.** Written ACs rarely cover everything a reviewer will test. Declare each relevant case in scope or out of scope with a one-line reason. Consider:

- boundaries and missing or invalid input
- state changes (rename, delete, retry, repeated run)
- one vs. many (a single item, several, all)
- identity and permissions
- failure paths and concurrency
- formats and environments (locale, time zone, platform, version)

Add every in-scope case to the verification map. A case already implied by the ACs or existing contracts is in scope. If including or excluding one would settle something the ticket leaves open, apply the test in Section 3.

## 3. Resolve only decisions that matter

Separate approved decisions from delegated implementation choices and unresolved questions. Do not reopen a settled ownership/architecture decision for preference alone. Use existing patterns by default. Before coding, sort every open question with one test: **would the plausible answers change scope, or behavior that a user or another system relies on?**

- **Yes: blocking before code.** Typical subjects are public contracts, business rules and calculations, security/disclosure, data integrity and scope. Give the authorized owner concrete affected examples, viable alternatives, trade-offs and a recommendation.
- **No: local choice.** Decide, note it, and continue.

**Decision gate:** do not write code, tests or other artifacts that assume an answer to a blocking decision, including your own recommendation. Silence is not approval, and a PR marked "owner sign-off pending" does not pass the gate. Escalate and stop the affected work. Only work that holds under every viable answer may proceed, where permitted.

If a contract can be agreed and accepted separately, identify that early handoff and downstream work that can start against it. Do not waive full consumer, live or integration acceptance.

## 4. Plan the cheapest correct feedback loop

For each step, state the scoped action (actual files/symbols when verified), dependency, expected output, check, and stop condition. Group by coherent changes, not arbitrary file edits. Separate design, implementation and qualification where this shortens the critical path. Avoid unrelated cleanup, speculative abstractions and unnecessary full-system requalification.

Design validation before editing, cheapest first:

1. **Fast checks:** inspect source and contracts, verify interfaces and types, compile, run static checks, small unit tests or a minimal reproduction.
2. **Focused behavior:** the smallest realistic fixture exercising the in-scope cases from Section 2. Make assertions match documented behavior, not guesses. Reuse an isolated test environment or a safe reset when feasible.
3. **Targeted real evidence:** affected real cases in the relevant user, version and environment context, compared with independently observed expectations. Keep synthetic results separate from live results.
4. **Integration/upgrade/regression:** required broad checks on a stable candidate after cheap checks pass. Prove backward compatibility where required. Where existing installs or data must survive, test the actual upgrade path; a fresh install is not upgrade proof. Rerun only affected evidence after a change when permitted; preserve mandatory final gates.

Confirm authorized fixture, base revision, commands, environment, isolation, resource limits and temp paths before expensive jobs. If independent jobs contend for resources or share state, schedule them separately or isolate them. Do not mutate shared or persistent fixtures to accelerate tests.

Plan by prerequisites and output evidence, not by speculative line counts or model timing. Estimate each major step and its verification cost only as far as evidence permits. State which independent steps can overlap safely and which must wait, with ownership. Establish a checkpoint after each substantial change; record exact revision/read set, completed ACs, evidence and next action so another agent can resume without the previous conversation.

## 5. During authorized implementation, control retries and scope

- Start with the smallest failing case. Before rerunning a costly suite, inspect the actual failure and the test's assumptions, isolate the cause, and choose a correction that specifically addresses it.
- **Stop after two consecutive failed attempts on the same test goal or assumption,** even if the symptom changes. Errors and wrong results both count. Before a third attempt, read the code that produces the result, plus the interfaces and fixtures it depends on, and base the attempt on what you read.
- Repeated environment/setup errors or unexpectedly expensive feedback also end the brute-force loop. Reproduce cheaply, repair the harness/fixture within scope, or escalate with evidence and the smallest next action. Do not use broad suites to debug simple errors.
- If a plan assumption proves false or a shared constraint changes, pause affected work, refresh authoritative context, and propose a narrow revision with impact. Continue unaffected work only when authorized. Never solve an external blocker by silently broadening scope or violating policy.
- Preserve a clean isolated worktree, exact base and candidate revisions, safety rules and legitimate existing work.
- Report meaningful progress at checkpoints, not after every command. Use the existing GitHub issue and evidence artifacts for handoff rather than a parallel plan store.
- Before handoff, audit every AC against actual executed tests, counts/skips, failures, output and revision. Distinguish PASS, PARTIAL, BLOCKED and not verified; do not report partial success as acceptance. Publish the exact candidate/PR and evidence via the authorized path.

## 6. Return an executable plan

**Short form for tiny remediation.** For a fix of a few lines to a specific finding, with no blocking decision and no public contract change, state only the finding, the change, the check with its expected result, and the base/candidate revision. Size alone does not qualify: a one-line change to a permission check or business rule is not tiny. The edge-case check and pre-handoff audit still apply.

Otherwise, use this compact structure, proportional to scope:

1. **Current verdict:** what is already done, what's missing, exact base/candidate and material blockers.
2. **AC coverage matrix:** original obligation → evidenced status → remaining action → verification and owner, including edge cases declared in or out of scope.
3. **Execution sequence:** numbered steps, dependency/parallel groups, scoped changes and cheap-first checks.
4. **Decisions:** only consequential unresolved choices, exact impact and recommendation. Mark which block code.
5. **Acceptance/handoff:** required commands or discoverable test targets, concrete expected evidence and remaining externally owned items.

Keep unrelated client or documentation examples out of core implementation plans; hand them off separately unless an AC requires them. Do not manufacture a code change to justify a plan when the remaining work is review or a policy decision.
