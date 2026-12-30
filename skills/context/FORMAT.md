# Issue Context Format

> v0.0 — The contract for machine-resolvable state and events on the issue tree.

One canonical format so that context gathering, placement and pruning are deterministic instead of judgment calls. This file is the law; the skills in this directory are the procedures that comply with and enforce it.

## 1. State blocks in the issue body

Mutable state lives in exactly one place: marked blocks in the issue body, updated in place. Never in comments.

### Status block — human-readable "now"

```markdown
<!-- status -->
## Current status — <date>
<≤10 lines: what is true now, candidate revision, verdict state, blockers, next action.>
This block supersedes all earlier status text; history lives in comments and snapshot docs.
<!-- /status -->
```

### Pins block — machine-readable "now"

<!-- pins -->
```yaml
status: in_progress       # ready | in_progress | in_review | partial | blocked | done
base: <branch>@<SHA>      # integration base this ticket works from
candidate: <branch>@<SHA>  # latest candidate, when one exists
deps:                     # latest resolved state of each dependency, pulled from the graph
  "owner/repo#123": merged@<SHA>
  "owner/other#44": open
blockers: [<issue refs or short names>]
next: <one line>
```
<!-- /pins -->

Rules:

- Exactly one status block and one pins block per issue. Replace content on change; never append beside it.
- Every material change also appends a one-line delta comment (e.g. `pins updated: base <old> → <new>`) so in-place edits keep a cheap history trail.
- If a comment contradicts the blocks, the blocks win and the conflict is reported; the comment is not silently trusted.
- A ticket is not releasable without a pins block (see [qualify-ticket](../../qualify-ticket/SKILL.md)).

## 2. Typed events

Comments are events, not state. Every substantive comment opens with one typed header; untyped comments are lint findings.

```markdown
<!-- event: <class> | ticket: <owner/repo#123> | <class-specific fields> -->
```

| Class | Written by | Carries |
| --- | --- | --- |
| `handoff` | execution agent | Candidate SHA, changed files, executed verification results, PASS/PARTIAL/BLOCKED, blockers, read-set manifest, links to committed evidence. |
| `review_verdict` | ticket reviewer | Verdict, reviewed SHAs, finding IDs, evidence (see [review-issue-pr](../../review-issue-pr/SKILL.md)). |
| `decision` | owner / authorized orchestrator | Approved decision, revision, affected tickets. A proposal is not a decision. |
| `checkpoint` | reviewer / orchestrator steering | Mid-run guidance. Durable conclusions must also land in state blocks or a decision. |
| `impact_alert` | any, via the escalation path | Invalidated shared assumption, affected work, required suspension/decision. |
| `upstream_unblock` | orchestrator | Dependency that became satisfied, exact revision, affected consumers. |
| `wave_handoff` | wave orchestrator | Wave acceptance, integrated revisions, released next wave. |
| `consolidation` | [consolidate-tree](consolidate-tree/SKILL.md) run | Reconstructed pins, supersedes-stream, snapshot doc link. |

Class-specific metadata goes in the header line (`sha:`, `status:`, `supersedes: <comment-id>`). `supersedes` points at the comment it replaces; readers follow the chain to the terminal comment.

## 3. Placement rules

| Content | Canonical home |
| --- | --- |
| Current status / pins | State blocks, updated in place + one-line delta comment. |
| Own candidate + evidence | Typed `handoff`; evidence as committed artifacts at pinned SHAs, linked not pasted. |
| Working context > ~100 lines | Committed doc (`docs/context/`, `docs/status/`) at a pinned SHA; the comment is one link. |
| Upstream change | One typed event on the source issue (or wave/parent); affected consumers' pins updated. Never pasted into N tickets. |
| Binding decision | Typed `decision` + committed decision record. |
| Review verdict / corrections | Typed `review_verdict` on the exact execution issue. |
| Mid-run steering | Typed `checkpoint`; durable conclusions land in state blocks. |
| History / resolved streams | Committed snapshot docs; originals collapsed to one-line headers. |

## 4. Invariants

1. **Single home:** each fact has one canonical location; everything else links to it.
2. **No broadcast:** identical content on multiple issues is a placement defect, detected and corrected — not maintained.
3. **Derived indexes:** a parent/wave index is regenerated from children's pins blocks; it is a view, never hand-maintained state.
4. **Pull, not push:** consumers resolve dependency state from the graph at their checkpoints; they never rely on pushed copies.
5. **Terminal agreement:** a closed issue's pins block records its accepted terminal state; closed status agrees with accepted outcomes.
6. **Staleness is a gate:** approvals name the revisions they were made against; changed authoritative inputs invalidate affected approvals until revalidated.
