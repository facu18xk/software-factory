# Shared Skills

Reusable procedures and tools for work across machines.

Describe when a skill applies, its inputs, execution steps, required tools/environment and expected output. Keep subsystem-specific skills in the appropriate machine and reference shared skills rather than duplicating them.

Agent lifecycles and communication rules live in [agents/](../agents/).

## Ticket lifecycle skills

```mermaid
flowchart LR
    Q["Qualify ticket"] --> G["Gather context"]
    G --> P["Plan implementation"]
    P --> I["Implement"]
    I --> C["Place handoff"]
    C --> R{"Review issue PR"}
    R -->|Corrections on issue| P
    R -->|Approved| M["Merge gates"]
    R -->|Blocked| B["Resolve blocker"]
    B --> R
    M --> N["Prune at wave close"]
```

| Skill | Apply before |
| --- | --- |
| [Qualify ticket](qualify-ticket/SKILL.md) | Creating, sizing, splitting, scheduling or releasing a proposed ticket. |
| [Plan ticket implementation](plan-ticket-implementation/SKILL.md) | Starting/resuming implementation, preparing a `/plan`, or correcting a ticket after review. |
| [Review issue implementation](review-issue-pr/SKILL.md) | Accepting or re-reviewing a ticket candidate, deciding merge readiness, and publishing corrections on its execution issue. |

Use the relevant `SKILL.md` as instructions in the agent's session. The project stays the source of truth for decisions, constraints and evidence; the skills provide reusable procedure, not additional state or authority.

For agents running in other repositories, provide a local path or a pinned accessible reference to the skill. Do not assume a runtime discovers this directory automatically.

## Context engineering

The issue-tree context layer lives in [context/](context/README.md): [gather-context](context/gather-context/SKILL.md) (read), [place-context](context/place-context/SKILL.md) (write), [prune-context](context/prune-context/SKILL.md) (maintain) and [consolidate-tree](context/consolidate-tree/SKILL.md) (remediate a polluted tree), governed by one [format contract](context/FORMAT.md). Gather before planning; place before every publish; prune at wave close.
