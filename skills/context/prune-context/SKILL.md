---
name: prune-context
description: Keep issue streams navigable — verify supersession on every handoff, collapse superseded comments, lint for untyped/duplicate/oversized comments, and at wave transitions fold resolved streams into snapshot docs and regenerate the parent index from children's pins. Use after each handoff or verdict (light mode), at wave transitions (wave mode), and on scheduled audits.
---

# Prune context

## Objective

Enforce the [format](../FORMAT.md) over time so streams stay events-only and indexes stay derived. Two intensities: light (seconds, every handoff) and wave (a consolidation pass at wave boundaries).

## Light mode — after every handoff or verdict

1. **Verify replacement:** the executor edited the state blocks in place; a new full-status comment beside the blocks is a placement defect.
2. **Collapse superseded:** each comment superseded by a `supersedes:` reference carries a one-line history header pointing at the terminal comment.
3. **Lint** and flag on the reviewer/wave issue:
   - substantive comments without a typed `<!-- event:` header;
   - comments over ~30 lines on parent/index issues;
   - identical content appearing on more than one issue (broadcast bug);
   - a pins block contradicting the latest terminal comment.

Collapse, never destroy: edit superseded comments down to a one-line header + link to the terminal comment or snapshot doc.

## Wave mode — at each wave transition

1. **Fold streams:** per ticket, fold the resolved comment stream into a committed snapshot doc (`docs/status/<ticket>-snapshot-<date>.md` at a pinned SHA).
2. **Collapse originals** to one-line headers linking the snapshot.
3. **Regenerate the parent index** from children's pins blocks (wave graph, wave table, dependency pins, next actions). The index is a view — any hand edit is a defect.
4. **Pull cross-repo pins** from their owning repositories' issues, never from local copies.
5. **Post one typed `wave_handoff`** delta on the parent linking the regenerated index.

## Escalate when

- A supersession chain cannot be resolved (two terminal comments, no decision) — escalate to the orchestrator rather than picking one.
- The parent index was hand-edited in conflict with derived pins — flag for review; the derived view wins.
- Lint keeps finding the same defect class — that is a knowledge-loop signal (a skill/format gap), not just one bad run.

## Output

Collapse edits, snapshot docs, the regenerated index, typed delta events, and lint findings with issue links.
