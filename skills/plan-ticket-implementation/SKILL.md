---
name: plan-ticket-implementation
description: Produce a grounded, efficient, acceptance-criteria-driven plan for a coding agent implementing, fixing, or closing a GitHub issue. Use for /plan, ticket implementation planning, closing remaining gaps, resuming interrupted work, and planning remediation after review. When implementation is authorized, use the same discipline to execute and verify without needless planning ceremony.
---

# Plan ticket implementation

## Objective

Turn an assigned ticket into the smallest safe sequence of code changes and verification steps needed to prove the original acceptance criteria. Reuse accepted work and avoid expensive trial-and-error.

For a plan-only request (including /plan), remain read-only: no code/data edits, GitHub mutations, merge, issue closure or deployment. Deliver the plan and any required decision. If explicitly authorized to implement, carry out the scoped plan; do not interpose unnecessary approval steps for local choices.

## 1. Establish the current state, not a new plan from scratch

Read the issue body, latest substantive comments/handoff/review, relevant parent/wave decisions, repository instructions, dependency outputs, and exact base/candidate revisions. Resolve explicit context references and inspect the actual affected source, contracts and tests. Use the smallest relevant read set; reference links and revisions instead of copying whole histories.

Reconcile statuses against actual code, commits, PRs and evidence. Distinguish implementor-reported results, independently accepted results, and unverified claims. Do not reimplement accepted work or reopen approved architecture without concrete contradictory evidence. If access or an authoritative input is missing, state the limitation and do not claim it was verified.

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

## 3. Resolve only decisions that matter

Separate approved decisions from delegated implementation choices and unresolved high-impact questions. Do not reopen a settled ownership/architecture decision for preference alone. Use existing patterns by default; for material changes to public contracts, financial meaning, security/disclosure, data integrity or scope, provide concrete affected fixtures, viable alternatives, trade-offs and a recommendation for the authorized owner. Escalate only the affected work; preserve approved boundaries and proceed with independent work where permitted.

If a contract can be agreed and accepted separately, identify that early handoff and downstream work that can start against it. Do not waive full consumer, live or integration acceptance.

## 4. Plan the cheapest correct feedback loop

For each step, state the scoped action (actual files/symbols when verified), dependency, expected output, check, and stop condition. Group by coherent changes, not arbitrary file edits. Separate design, implementation and qualification where this shortens the critical path. Avoid unrelated cleanup, speculative generic engines and unnecessary full-system requalification.

Design validation before editing:

1. **Fast checks:** inspect source/contracts, verify signatures/columns/types, compile, static/schema checks, small unit tests or minimal SQL reproduction. Fail fast before expensive runs.
2. **Focused behavior:** smallest realistic synthetic fixture exercising positive, negative, missing, boundary and identity/permission cases that apply. Make assertions match documented behavior, not guesses. Reuse isolated test environment or safe reset/transaction mechanism when feasible.
3. **Targeted real evidence:** affected real-data cases, relevant identity/publication/version/authorization context, numeric or behavioral comparison with independently observed expectations. Keep synthetic results separate from live results.
4. **Integration/upgrade/regression:** run required broad checks on a stable candidate after cheap gates pass. Prove backward compatibility and actual in-place upgrade where required; a fresh install is not upgrade proof. Rerun only affected evidence after a change when permitted; preserve mandatory final gates.

Confirm authorized fixture, base revision, commands, environment, isolation, resource limits and temp paths before expensive jobs. If independent DB restores or suites contend for disk/CPU or share state, schedule them separately or use safe per-agent resources; never parallelize conflicting work. Do not mutate shared/persistent fixtures to accelerate tests.

Plan by prerequisites and output evidence, not by speculative line counts or model timing. Estimate each major step and its verification cost only as far as evidence permits. State which independent steps can overlap safely and which must wait, with ownership. Establish a checkpoint after each substantial change; record exact revision/read set, completed ACs, evidence and next action so another agent can resume without the previous conversation.

## 5. During authorized implementation, control retries and scope

- Start with the smallest failing case. Before rerunning a costly suite, inspect its actual failure fingerprint and test assumptions, isolate the failure, and choose a correction that specifically addresses it.
- Two consecutive attempts with the same failure fingerprint, repeated environment/setup errors, or unexpectedly expensive feedback are a trigger to stop the brute-force retry loop. Reproduce cheaply, repair the harness/fixture within scope, or escalate with evidence and the smallest next action. Do not keep launching full restores or broad suites to debug simple errors.
- If a plan assumption proves false or a shared constraint changes, pause affected work, refresh authoritative context, and propose a narrow revision with impact. Continue unaffected work only when authorized. Never solve an external blocker by silently broadening scope or violating policy.
- Preserve a clean isolated worktree, exact base and candidate revisions, safety rules and legitimate existing work. No production/wider access, shared fixture mutation, undelegated policy change, unapproved merge/deploy or closure.
- Report meaningful progress at checkpoints, not after every command. Use the existing GitHub issue and evidence artifacts for handoff rather than a parallel plan store.
- Before handoff, audit every AC against actual executed tests, counts/skips, failures, output and revision. Distinguish PASS, PARTIAL, BLOCKED and not verified; do not report partial success as acceptance. Publish the exact candidate/PR and evidence via the authorized path. Independent review and authorized integration precede closure.

## 6. Return an executable plan

Use this compact structure, proportional to scope:

1. **Current verdict:** what is already done, what's missing, exact base/candidate and material blockers.
2. **AC coverage matrix:** original obligation → evidenced status → remaining action → verification and owner.
3. **Execution sequence:** numbered steps, dependency/parallel groups, scoped changes and cheap-first gates.
4. **Decisions:** only consequential unresolved choices, exact impact and recommendation.
5. **Acceptance/handoff:** required commands or discoverable test targets, concrete expected evidence and remaining externally owned items. Stop before implementation for /plan.

Do not manufacture a code change to justify a plan when the remaining work is review or a policy decision. Do not invent commands, code paths, artifact contents or approvals; identify what needs discovery if unavailable.
