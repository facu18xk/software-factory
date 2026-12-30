---
name: gather-context
description: Rebuild the bounded working context for one assigned ticket from authoritative sources — state blocks first, latest non-superseded typed comment per event class, dependency states resolved from the graph — and emit a reconstructible read-set manifest. Use when a session claims, resumes or reviews a ticket, before posting a verdict, and before releasing a wave.
---

# Gather context

## Objective

Reconstruct the smallest sufficient working context for one ticket from canonical sources only, so a fresh or replacement session never reads a whole issue stream. The output is bounded, deterministic, and auditable via its read-set manifest.

## Hard rules

- State blocks win over comments. A contradicting comment is a reported conflict, not trusted state.
- Dependency state is pulled from the graph (the dependency issue's pins block), never from sibling comment streams or pushed copies.
- Record the read-set manifest; without it a reviewer cannot check staleness.

## Algorithm

1. **Resolve scope.** Read the assigned issue body below the state blocks: objective, scope, ACs, non-goals, constraints.
2. **Load state.** Read the status block and pins block ([FORMAT.md](../FORMAT.md)). This is the "now": status, base, candidate, deps, blockers, next action. A missing pins block is a finding — report it to the reviewer; the ticket predates or violates the format.
3. **Resolve events.** For each class you need (latest `review_verdict`, latest `decision`, latest `handoff`), scan newest → oldest and stop at the first non-superseded comment of that class. Skip: collapsed one-line history headers; comments pointed at by a later `supersedes:`; notices whose content is already recorded at their source issue (broadcasts).
4. **Resolve dependencies.** For each entry in `deps`, pull the dependency issue's pins block (or the parent/wave index). Never trust a consumer-side copy of an upstream notice.
5. **Retrieve on demand.** Open linked artifacts only at their pinned SHAs, and only the sections the task touches. Budget: stop scanning a class at its first non-superseded hit; do not read entire streams "for background".
6. **Emit the read-set manifest.** The issue refs, comment IDs/SHAs actually read, artifact paths + pinned commits, base and candidate revisions. Record it in your run output/handoff so the reviewer can re-resolve it.

## Block when

- The pins block is absent and current state cannot be reconstructed from the body.
- An authoritative input is unreachable, or a material conflict between state blocks and terminal comments cannot be resolved.
- A supersession chain is unresolvable (two terminal comments for the same class with no decision between them).

Report the blocker on the assigned issue with the smallest resolving action; do not silently fall back to reading everything.

## Output

Working context (scope + state + latest events per class + dependency states) and the read-set manifest. A session that later publishes must run [place-context](../place-context/SKILL.md) before posting.
