# Knowledge Loop

**Trigger:** Consequential discovery, recurring agent error, review finding, regression or audit result.

**Objective:** Improve the factory's ability to produce and verify future changes.

```mermaid
flowchart TD
    D["Discovery or recurring failure"] --> R["Analyze root cause"]
    R --> Q{"Durable improvement warranted?"}
    Q -->|No| E["Record decision on issue"]
    Q -->|Yes| C["Select knowledge, skill, contract or check"]
    C --> P["Propose version-controlled change"]
    P --> V{"Independent review and validation"}
    V -->|Corrections| P
    V -->|Accepted| I["Integrate canonical artifact"]
    I --> N["Notify affected work via issues"]
    N --> F["Observe future outcomes"]
    F -->|Failure persists| R
```

- Determine whether the root cause is missing knowledge, ambiguous intent, a deficient skill, a contract or a missing executable constraint.
- Prefer an executable invariant over repeated prompt instructions where feasible. Update the appropriate machine or factory-wide artifact; avoid duplication and prune stale guidance.
- Use the implementation loop for proposed changes, with acceptance criteria and validation against the original failure where feasible.
- Escalate contract or architectural changes that invalidate active work; only approved changes become authoritative.

Repository files hold durable knowledge; GitHub issues retain the discovery, rationale, review and references.
