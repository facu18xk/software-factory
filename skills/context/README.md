# Context Engineering

> v0.0 — The issue tree's context layer: state has one home, comments are events, consumers pull.

Skills here keep the correct context in the correct space so a fresh agent session can cold-start on any ticket cheaply and deterministically. The law is [FORMAT.md](FORMAT.md): state blocks (status + pins) in the issue body, typed comments for everything else. Every skill below assumes and enforces it.

## Skills

| Skill | Responsibility | Owner | Trigger |
| --- | --- | --- | --- |
| [gather-context](gather-context/SKILL.md) | Rebuild the bounded working context for one ticket from authoritative sources; emit the read-set manifest | Execution agent, reviewer, orchestrator | Claim/resume a ticket; before a verdict; before wave release |
| [place-context](place-context/SKILL.md) | Route every published artifact to its one canonical location | Anyone publishing | Immediately before every post |
| [prune-context](prune-context/SKILL.md) | Enforce supersession and dedup; regenerate derived indexes | Reviewer, wave orchestrator | Every handoff (light); wave transition (wave); scheduled audit |
| [consolidate-tree](consolidate-tree/SKILL.md) | Remediate an already-polluted tree with independent verification | Orchestrator + reviewers | Polluted tree; onboarding; audit; discovered drift |

## Lifecycle

```mermaid
flowchart LR
    G["gather-context<br/>(read)"] --> P["Plan / implement"]
    P --> C["place-context<br/>(typed handoff)"]
    C --> R["review-issue-pr"]
    R -->|Corrections on issue| P
    R -->|Accepted| M["Merge gates"]
    M --> N["prune-context<br/>(wave mode)"]
```

`consolidate-tree` is the onboarding/audit path into this steady state:

```mermaid
flowchart LR
    S["Survey (BFS, shallow)"] --> D["Resolve per ticket (DFS)"]
    D --> V["Verify (independent)"]
    V --> B["Rebuild derived index"]
    B --> G["Steady state"]
```

## When X happens, run Y

| Event | Skill |
| --- | --- |
| Agent claims/resumes a ticket | gather-context → plan-ticket-implementation |
| Agent finishes a run | place-context (`handoff`); reviewer runs prune-context light |
| Upstream ticket accepted/changed | place-context once at the source; consumers update pins; consumers run gather-context at their next checkpoint |
| Shared assumption invalidated | place-context (`impact_alert`); suspend affected work |
| Reviewer accepts/rejects | gather-context → review-issue-pr → place-context (`review_verdict`) |
| Wave completes | prune-context (wave mode) → wave gate → release next wave |
| New ticket created | qualify-ticket + initial pins block |
| Tree polluted / scheduled audit / drift found | consolidate-tree |
| Owner makes a binding decision | place-context (`decision` + committed record) |

## Usage from other repositories

Point the agent session at this directory at a pinned ref, e.g.:

> Read `skills/context/README.md` at `<owner/repo@ref>`; treat `FORMAT.md` and the relevant `SKILL.md` as session instructions.

Agents running elsewhere need a local path or pinned accessible reference; do not assume runtime discovery (see the [shared skills README](../README.md)).
