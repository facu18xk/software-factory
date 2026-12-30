---
name: qualify-ticket
description: Qualify, create, size, split, or revise engineering tickets for LLM coding agents before scheduling. Use when defining work, reviewing ticket readiness, decomposing an oversized issue, identifying independent work, or organizing dependencies and parallel waves.
---

# Qualify an engineering ticket

## Objective

Produce the smallest coherent, independently verifiable unit of progress that fits the executing agent's actual working budget. Minimize the initiative's critical path without weakening correctness or acceptance.

Operate as the ticket planner/reviewer, using the existing issue graph and project instructions. This is a planning activity, not authority to implement, merge, close, change policy, or relax a gate.

## 1. Establish the actual problem

Read the proposed ticket, current parent/wave objective, applicable repository instructions, relevant decisions, latest evidence and dependency outputs. Inspect the relevant code/contracts/tests read-only when needed. Identify the exact base revision; label missing information and contradictory or stale sources.

Identify:

- Desired observable outcome and current delta; distinguish already accepted work from work still needed.
- Affected contracts, data/identity/financial/security invariants, consumers, ownership boundaries and integration points.
- Which decisions are binding, which can be delegated locally, and which are unresolved consequential decisions.
- Each original acceptance criterion (AC), its expected evidence, and its consumer. Do not silently drop, weaken or duplicate ACs.

Do not start a new discovery cycle for settled architecture unless concrete evidence invalidates an assumption.

## 2. Assess readiness and size before assigning

Rate each dimension as bounded, material, or high/unknown, with evidence. Do not sum a pseudo-precise score.

| Dimension | Examine |
| --- | --- |
| Outcome breadth | Number of independently valuable/accepted outcomes; unrelated contracts or concerns. |
| Working context | Relevant modules, rules, dependency revisions, evidence and decisions the agent must keep consistent. |
| Uncertainty | Unresolved architecture, product policy, unknown current behavior, unfamiliar infrastructure. |
| Coupling | Shared files, schemas, interfaces, versioned contracts, data/permission changes, concurrent consumers. |
| Verification | Edge cases, fixture/setup cost, time per feedback cycle, regression/upgrade/security checks. |
| Risk and recovery | Blast radius, reversibility, ability to checkpoint and independently verify. |

Estimate size as small (local, known, cheap checks), medium (coherent change with bounded dependencies), or large (multiple independent outcomes, high context/uncertainty, expensive feedback, or multiple review boundaries). State confidence and the specific bottleneck, not just a label. These are heuristics, not fixed limits on LOC, files, tokens, or minutes.

Use the actual model/session context limit, tool and wall-time budgets if available, and analogous observed runs; do not invent a model capacity or promise duration. Reserve room for implementation, tool outputs, failures, tests and review, not just source reads. Prefer a bounded context read set and reconstructible checkpoints. If the task cannot be kept coherent through normal context refresh, split or resolve uncertainty before starting. A high-risk cohesive task may remain one ticket when splitting would break an invariant; explicitly bound verification and checkpoint it.

A ticket is **READY** only when:

- One coherent deliverable and its non-goals are observable and objectively testable.
- Critical business/security/interface decisions are approved; local implementation choices are delegated.
- Necessary prerequisites for starting are accepted at the correct granularity.
- Inputs/outputs, compatibility, ownership and integration boundaries are known.
- Acceptance evidence is feasible in the authorized environment and a cheap feedback path exists (or its absence is a stated risk with remediation).
- The ticket body carries [context format](../context/FORMAT.md) state blocks: an initial pins block with base revision, expected dependencies and blockers, so later sessions reconstruct state mechanically.
- Scope fits a bounded agent context and an independent reviewer can assess the candidate.

Return one disposition: READY, SPLIT, NEEDS_DECISION, or BLOCKED. Do not mark a ticket ready simply because it has a detailed body. Unknowns that invalidate correctness or cross-agent work require investigation or owner decision first. Give the smallest action that resolves each blocker.

## 3. Decompose only when it reduces risk or critical path

Split a large ticket at stable contracts, independent observable outcomes, verified prerequisites, or separable implementation and qualification boundaries. Prefer useful vertical slices; use contract-first separation when producer/consumer behavior is defined by an approved interface with examples and compatibility tests. Avoid arbitrary splits by file count, duplicating discovery, or parallel edits to the same coupled invariant.

For each resulting ticket:

- Specify a single reviewable output, scope/non-goals, dependencies, input/output contract, ACs, verification and evidence.
- Allocate every original AC to one responsible ticket or the parent integration/acceptance gate; preserve cross-ticket invariants and final real-system qualification.
- Assign ownership of shared files/contracts and fixture isolation. Mark which work is safe to parallelize without conflicting writes.
- Distinguish a **start dependency** (can't implement safely before a prerequisite is accepted) from a **final acceptance dependency** (can implement against an accepted contract, but cannot claim final behavior until integration/live evidence passes). Do not use an open issue or another ticket's full completion as a proxy for a narrower dependency.
- Verify each hard edge against the actual needed output. Remove a false edge only with evidence and authorized replanning. A stable accepted contract may enable downstream implementation; fixtures may validate interface behavior but are never final live evidence.
- Construct an acyclic execution DAG. Keep genuinely dependent work ordered and independent work in parallel under the existing wave policy. Identify the critical path, bottleneck and next independently runnable tickets. If the current wave policy unnecessarily serializes independent work, propose an explicit plan/gate revision; do not bypass it.

Do not split a single coherent, readily verifiable change into needless coordination tickets. When uncertainty itself is the bottleneck, define a short evidence/decision ticket instead of guessing at an implementation.

## 4. Produce the ticket or decomposition proposal

For a ready ticket, supply the specification below. For a split, supply the parent outcome, child specifications and dependency diagram/table. For a blocked ticket, supply the observed blocker, owner, evidence and smallest unblocking action. Keep the result concise and source-linked.

```markdown
Objective / observable deliverable:
Relevant current behavior and accepted base:
Scope / non-goals:
Required inputs / outputs and approved decisions:
Start prerequisites and exact outputs:
Final acceptance dependencies (if different):
Pins block (initial status, base, deps, blockers — see context FORMAT.md):
Ownership / affected consumers:
Acceptance criteria (numbered, observable):
Verification (cheap-first; real/negative/compatibility checks where relevant):
Evidence / handoff:
Remaining unknowns / escalation:
```

For decomposition, include an original-AC → child/integration-gate coverage map, explicit dependency edges with the output each requires, parallel execution groups, shared ownership conflicts, and the order of the critical path.

Use the existing issue bodies, native dependencies, parent/reviewer hierarchy and canonical repository artifacts. Do not create a parallel tracker or write GitHub changes unless asked/authorized. Never change existing acceptance gates without explicit authority.

## 5. Learn from execution

If observed runs show repeated review rework, context exhaustion, or expensive retries, compare the prediction to actual scope and verification cost. Record the evidence on the existing ticket/parent. Propose the smallest durable correction to the applicable skill, contract, test harness or rule through the project's knowledge loop. Do not create new policy from a single anecdote without reviewing it.
