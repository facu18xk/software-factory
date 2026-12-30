---
name: place-context
description: Route every published artifact to its one canonical location before posting — state changes into in-place body blocks, handoffs and verdicts into typed comments, upstream events once at their source, large working context into committed docs at pinned SHAs. Use immediately before any GitHub write: handoff, verdict, decision, notice or status update.
---

# Place context

## Objective

Ensure the correct context lands in the correct space, so streams stay events-only and state stays single-home. Run this before every publish; it is small enough to be a habit, and it is what keeps [gather-context](../gather-context/SKILL.md) deterministic.

The law is [FORMAT.md](../FORMAT.md); this skill is its decision procedure.

## Procedure

Classify what you are publishing, then route:

| You are publishing | Route |
| --- | --- |
| New current status / pins of your ticket | Edit your body's state blocks in place; append a one-line delta comment (`pins updated: …`). Never restate full status as a comment. |
| Your candidate + evidence | Typed `handoff` comment: candidate SHA, changed files, executed verification, PASS/PARTIAL/BLOCKED, blockers, read-set manifest. Evidence as committed artifacts at pinned SHAs — linked, not pasted. |
| Working context over ~100 lines | Commit as a doc (`docs/context/<ticket>-<date>.md` or the repo's status docs) at a pinned SHA; the comment is one link. |
| Something about another ticket / an upstream change | One typed event on the source issue (or wave/parent). Then update affected consumers' pins. Never paste the notice into N tickets. |
| An owner-approved decision | Typed `decision` comment + committed decision record; link both. Label proposals explicitly; a proposal is not a decision. |
| A review verdict / corrections | Typed `review_verdict` on the exact execution issue (see [review-issue-pr](../../review-issue-pr/SKILL.md)). |
| Mid-run steering | Typed `checkpoint`, but its durable conclusion must also land in state blocks or a decision; chat is not state. |

## Consistency check before posting

- The same notice text appearing on more than one issue is a broadcast defect — convert it to one source event + pins updates, and stop.
- Mutable state never goes in a comment; if you are about to write "current status" in prose, it belongs in a state block.
- Every superseded handoff you know about gets a one-line collapse header pointing at the terminal comment (or delegate to [prune-context](../prune-context/SKILL.md) at the next checkpoint).
- In-place block edits ship with their one-line delta comment.

## Block when

- You catch yourself broadcasting identical content to multiple tickets — post once at the source and update pins instead.
- A placement would create a second home for a fact that already has one — link instead.

## Output

The post, plus updated state blocks and delta comments as routed. The reviewer runs [prune-context](../prune-context/SKILL.md) checks on receipt.
