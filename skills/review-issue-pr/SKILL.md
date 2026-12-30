---
name: review-issue-pr
description: Independently review a coding agent's candidate PR, branch or commit against its GitHub issue, acceptance criteria, repository standards and current wave context. Use for ticket acceptance, merge-readiness reviews, verification of agent handoffs and re-reviews after corrections. Publish actionable verdicts and evidence on the original execution issue so the coding agent can resume without manual message transfer.
---

# Review issue implementation

## Objective

Determine whether the exact implementation solves the assigned issue, satisfies its acceptance criteria (ACs), preserves system invariants, and is safe to integrate. Act as an independent ticket reviewer, not the implementation agent.

Follow the [context hierarchy](references/software-factory/architecture/context-hierarchy.md), [execution protocol](references/software-factory/agents/execution-protocol.md), and [implementation loop](references/software-factory/loops/implementation.md). The issue and its approved decisions are the specification; the agent's handoff is a claim to verify, not proof. Review is read-only for source/data, with issue-comment publication and applicable upward escalation as the normal output. Do not fix code, change scope or policy, submit a formal PR approval, merge, deploy, or close an issue without separate authority.

## 1. Pin the candidate and acquire context

Resolve the original execution issue (repository-qualified), its reviewer/parent, the PR or candidate branch, current target base, exact candidate SHA, base SHA and merge base. Verify the linkage; do not infer the execution issue from a PR number alone. Read relevant current issue comments, including previous review findings, the latest implementation handoff, decisions and evidence.

Reconstruct the smallest sufficient read set from canonical sources:

| Scope | Retrieve |
| --- | --- |
| L1 — Ticket | Original outcome, ACs, non-goals, constraints, relevant source/tests, complete PR diff, candidate evidence, local decisions and applicable repository instructions. |
| L2 — Wave | Wave objective/ACs, relevant sibling scopes and candidate revisions, dependency outputs, shared contracts and ownership, integration base, impact alerts and approved decisions. Independently retrieve relevant current L2 even if the implementer omitted it. |
| L3 — Initiative/project | Ancestor intent, transformation plan, architecture/ADRs, canonical invariants, prior accepted outcomes, repository standards, compatibility and rollout requirements affecting the change. |

Apply [gather-context](../context/gather-context/SKILL.md) to build this read set: state blocks and latest typed events first, dependency state pulled from the graph. Use source links, artifact paths and pinned revisions instead of copying entire histories; verify the candidate's handoff includes its read-set manifest and current pins — a missing or stale manifest is a review finding. Record a reconstructible read set (issue refs, relevant body/decision/comment content revisions or fingerprints, artifact paths/commits, reviewed candidate and integration base). Refresh authoritative inputs before publishing; material changes invalidate affected checks/approvals. Resolve conflicting requirements from authorized decisions; never accept a weakened requirement introduced by the candidate itself. Escalate unresolved consequential conflicts.

Use a safe isolated checkout at the candidate if running commands; preserve user work, don't execute untrusted code with production credentials, and don't mutate shared fixtures or production. If only remote access is available, inspect source and current CI but explicitly identify unverified gates.

## 2. Map original requirements to actual evidence

Break compound ACs into checkable obligations without changing their meaning. Preserve original IDs or assign stable ones when absent. For each obligation, identify expected observable behavior, actual implementation path, verification method, relevant fixture/dependency, and observed evidence. Include approved non-goals, negative cases, compatibility, live/integration requirements and explicit deferrals with source authority.

Use PASS, FAIL, BLOCKED, or NOT VERIFIED per AC/gate; N/A is only for genuinely inapplicable additional checks, never a way to drop a requirement. Distinguish independently verified, reported-only and unavailable evidence. Check the intended business/user outcome, not just literal edits.

## 3. Inspect the complete change and affected behavior

Read the full base-to-candidate diff and relevant unchanged code/consumers, including changed tests, configuration, dependencies, generated artifacts, migrations, deletions and bypasses. Trace actual behavior through inputs, validation, state/data flow, outputs, errors and side effects.

Select applicable checks by risk and repository policy, not an arbitrary checklist of new requirements:

| Gate | Check |
| --- | --- |
| Functional correctness and regression | Required paths, boundary/negative cases, existing behavior, errors, state changes, non-goals. |
| Architecture and maintainability | Approved interfaces/ownership, shared contracts, source of truth, local patterns, complexity and appropriate reuse. |
| Data and domain integrity | Identity, units, time/window semantics, missing vs zero, aggregation, reconciliation, provenance, tolerances, idempotency and other applicable invariants. |
| Security and reliability | Authorization, input validation, sensitive data, injection, concurrency, resource use, failure recovery. |
| Test integrity | Assertions that detect incorrect behavior, independent oracles, representative fixtures, regression cases; no weakened thresholds, skipped checks, stale snapshots, tautologies or hidden fallback/bypass paths. |
| Runtime and release | Required performance, migration/upgrade, backwards compatibility, rollout and rollback gates. |
| Integration and scope | Compatible prerequisite revisions, consumers, shared/sibling changes, intended integration base, approved scope. |

Prioritize concrete counterexamples and material violations; do not block over subjective preferences. For each finding identify actual expected vs observed behavior and consequence, corroborated by code, evidence or a reproducible test. Distinguish a confirmed defect from a suspicion or missing evidence.

## 4. Independently verify using a cheap-first feedback loop

- Discover actual commands and required checks from repository guidance, manifests, CI and issue contracts. Do not invent commands or assume that green CI proves every AC.
- Start with source/contract checks and the smallest targeted reproduction, then applicable unit/negative/regression tests. Run required integration, real-data, performance, upgrade and other expensive gates when applicable and safe. Use authorized isolated resources; avoid concurrent jobs sharing state/disk or rerunning full suites blindly.
- Prefer independently observed expectations, reference calculations, known-good baselines and defect-sensitive tests. Inspect fixtures and test assertions; where feasible show a negative control that would fail if behavior were wrong. Compare against base when necessary to distinguish pre-existing failures from regressions. A mandatory gate still needs resolution or an authorized exception even if it fails at base.
- Confirm checks belong to the pinned candidate or actual merge result, not stale/skipped CI or another branch. Record commands, exits, counts/skips, fixture/environment versions, evidence links and meaningful results. Distinguish executed, inspected/reported-only and unexecuted checks.
- Verify actual dependency output and compatible revision, not merely whether another issue is closed. Inspect composed changes when relevant to ticket acceptance. The wave orchestrator owns the additional wave integration barrier; ticket approval never substitutes for that barrier.
- Confirm current PR mergeability, required checks and policy/human approval gates. Financial logic, security/data boundaries and cross-machine contracts require the applicable human review under the factory policy; escalate unknown risk. Identify unavailable evidence, exact unblock steps and owner rather than claiming a pass.
- On re-review, read the previous verdict and stable finding IDs; compare the new head to both the target base and previous candidate. Verify corrections independently, preserve unresolved IDs, identify new regressions and rerun invalidated/required checks. Do not repeat accepted work without reason.

## 5. Decide independently

Report two separate outcomes:

- **Issue completion:** COMPLETE (all original mandatory ACs proven), INCOMPLETE (confirmed unmet AC), or UNVERIFIED (necessary acceptance evidence unavailable).
- **Merge recommendation:** APPROVE, REQUEST_CHANGES, or BLOCKED.

**APPROVE:** All mandatory criteria within the authorized candidate scope and applicable merge gates are satisfied with independent evidence. Candidate and relevant context are current. Explicitly authorized partial scope can be approved only if independently safe, the remaining requirements are linked, and the issue cannot incorrectly close; keep the larger issue incomplete. This is a recommendation, not formal merge approval or permission to bypass human or wave gates.

**REQUEST_CHANGES:** A confirmed material defect, regression, unmet criterion, incompatible contract, invalid test/gate, unauthorized scope change or missing required deliverable needs correction. If external blockers also exist, list them separately.

**BLOCKED:** No confirmed blocking implementation defect, but an authoritative requirement, verification environment, prerequisite, approval, integration evidence or material decision is missing. State the exact condition required to resume. Never convert unknown into PASS.

Assign stable finding IDs (R1, R2, …); mark each blocking or nonblocking and severity by consequence (P0 critical, P1 material, P2 actionable, P3 optional). For a blocking finding include exact file/line or symbol at the reviewed SHA, related AC/contract, expected/observed behavior, evidence, impact, minimum repair and concrete re-verification. Do not demand speculative refactors.

## 6. Publish the reviewer-to-agent handoff on the original issue

GitHub is the communication channel, not chat or a parallel tracker. Before ending each normal review run (including REQUEST_CHANGES, BLOCKED or APPROVE), post one substantive top-level comment on the exact original execution issue, not just the PR or parent. Use the available GitHub integration or authenticated `gh issue comment <issue-number> --repo <owner/name> --body-file <file>`; verify the issue identity first. Do not perform the write if the user requested a dry run or read-only assessment without publication.

Refresh candidate/decision revisions immediately before posting. If a material input changed, revalidate or state that the verdict is blocked/stale for the old SHA, never approved for the new SHA. Check existing comments to avoid duplicate identical handoffs on retries; preserve the review history, and post the new review when the candidate or evidence changes. Verify the published comment URL/ID. If posting is impossible, return the complete comment body, error/limitation and exact destination; do not claim communication succeeded.

Use this concise, actionable Markdown format (the header follows the existing typed issue-comment convention):

```markdown
<!-- event: review_verdict | ticket: owner/repo#123 | candidate: <SHA> -->
## Independent review — APPROVE / REQUEST_CHANGES / BLOCKED

- Issue completion: COMPLETE / INCOMPLETE / UNVERIFIED
- PR / branch: <link or ref>
- Reviewed head / base / merge base: <exact SHAs>
- Context read set: <source revision links or linked evidence>
- Summary: <decision and why>

### Acceptance criteria
| AC | Status | Evidence |
| --- | --- | --- |

### Blocking corrections / unresolved findings
- [ ] R1 [P1] <defect> — <file:line at SHA / AC>
  - Expected / observed / impact:
  - Required correction:
  - Done when: <observable acceptance and verification>

### Verification
| Gate / command | Result | Evidence / limitation |
| --- | --- | --- |

### External blockers / decisions / impact alerts
- <blocker, owner, evidence, unblock condition or escalation link; distinguish from defects>

### Next action
<Ordered correction steps or acceptance recommendation; note remaining human/wave/merge gates.>

For corrections: preserve finding IDs, push the repaired candidate, and post a reply here with the new SHA/PR, finding-by-finding resolution, changed files, exact executed verification results and remaining blockers. Request independent re-review; do not self-accept or close.
```

Keep required repairs separate from optional improvements and external decisions. On re-review list resolved, remaining and new findings. For APPROVE, replace the correction request with the exact recommended next integration action and residual limitations. For BLOCKED, give the next unblock action and identify its responsible owner.

If a shared assumption, dependency or contract is invalidated, use the existing upward escalation path: publish the local verdict on the execution issue, then a typed impact alert on the appropriate reviewer/wave issue with evidence, affected revisions/tickets and required decision or suspension. Link it from the local issue and notify the operator as required by the protocol. Do not send direct sibling messages or invent a new issue hierarchy.

Return the verdict, exact reviewed SHA, principal findings/blockers, and the verified issue comment link to the requester. The coding agent retrieves the comment at its next checkpoint/resume and uses [plan-ticket-implementation](../plan-ticket-implementation/SKILL.md) for the minimal correction delta. A comment is durable communication, not a guarantee of instant agent wake-up or automatic execution.
