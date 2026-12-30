---
name: consolidate-tree
description: Remediate an already-polluted issue tree into the context format with independent verification — BFS survey of all nodes, per-ticket DFS resolution (classify comments, resolve supersession, write state blocks, snapshot history), reviewer verification against ground truth, then regenerate the parent index as a derived view. Use when onboarding a polluted tree, on scheduled audits, or when state drift is discovered.
---

# Consolidate a tree

## Objective

Convert every ticket on an existing tree from "chat log + improvised supersession" into the [format](../FORMAT.md): state blocks, typed events, collapsed history, derived index — with each unit independently verified. This is the concrete remediation algorithm for the [maintenance loop](../../loops/maintenance.md).

## Phases

### 1. Survey (BFS, shallow, read-only)

Walk every node: root, sub-issues, cross-repo dependencies. Read only state, labels, body length, comment count, and the first line of each comment — enough to class-mix it (handoff / verdict / decision / broadcast / history / steering). Never open full comment bodies in this phase.

Output: a remediation plan — per ticket: class mix, live/frozen/dormant, supersession-chain length, terminal-SHA candidates, and run order.

### 2. Plan the order

- **Live tickets first, in dependency order** — active work benefits immediately.
- **Closed tickets next** — frozen; their pins record the accepted terminal state. Parallel-safe.
- **Dormant tickets last** — template pins blocks with forward dependencies.
- Cross-repo dependency state is resolved from the owning repo, never from local copies.

### 3. Resolve (DFS, one bounded run per ticket)

1. Classify all comments into event classes (legacy headings map: review-like → `review_verdict`, handoff-like → `handoff`, owner-delta → `decision`, collapsed → history; identical content on several issues → broadcast).
2. Resolve every supersession chain to its terminal comment.
3. Extract canonical state from terminal comments plus ground truth (`gh api` merge SHAs, accepted evidence docs) — not from the most recent prose.
4. Write the status + pins blocks into the issue body.
5. Collapse superseded comments to one-line headers; fold full history into `docs/status/<ticket>-snapshot-<date>.md`.
6. Post one typed `consolidation` event: reconstructed pins, supersedes-stream, snapshot link.

### 4. Verify (independent, per ticket)

A reviewer other than the resolving run checks the reconstructed pins against ground truth:

- merge/accepted SHAs are real (`gh api`) and match the pins;
- pins agree with accepted evidence artifacts;
- closed statuses match accepted terminal outcomes;
- no blocker or decision was lost in the collapse.

Mismatch → correction run on the same ticket, same loop as implementation corrections. Drift caught here is the norm, not the exception — prose state always drifts; that is why it is being replaced.

### 5. Rebuild the parent index (derived, last)

With every child holding canonical pins: regenerate the parent body (wave graph, dependency pins, next actions) from children's pins blocks. Pull cross-repo pins from their owning repos. Post one typed delta comment. The index is never hand-written again.

### 6. Activate steady state

Declare the format active for the tree: every subsequent session runs [gather-context](../gather-context/SKILL.md) on claim/resume, every publish runs [place-context](../place-context/SKILL.md), and [prune-context](../prune-context/SKILL.md) runs at handoffs and wave transitions.

## Output

Per ticket: state blocks, a `consolidation` event, a snapshot doc. Per tree: the remediation plan, regenerated parent index, verification verdicts, and the steady-state activation note on the root.
