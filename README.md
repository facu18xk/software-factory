# Software Factory

> v0.0 — Reusable, GitHub-native engineering operating model.

Transform business intent into verified software through scoped context, independent execution, verification and continuous improvement.

## Knowledge model

- **Stock:** version-controlled architecture, domain knowledge, contracts, skills and verification.
- **Flow:** GitHub issues and comments carry initiatives, plans, decisions, assignments, feedback and handoffs.
- GitHub issues are the communication channel; no manual transfer of messages between agents.

## Operating model

An **initiative** owns the business problem, desired outcome, constraints and budget. Investigate the current state, map the transformation, define tickets with acceptance criteria and explicit deliverables, then execute according to dependencies.

<details>
<summary>Context hierarchy</summary>

```mermaid
flowchart TD
    I["Initiative: business intent"]
    I --> P["Problem space"]
    P --> P1["Research / jobs to be done"]
    P --> P2["Requirements / desired outcome"]
    I --> S["Solution space"]
    S --> C["Current-state investigation"]
    S --> M["Transformation plan and ticket map"]
    C -. informs .-> M
    M --> W1["Wave 1: orchestrator"]
    M --> W2["Wave 2: orchestrator"]
    W1 --> T1["Ticket A: planner / reviewer"]
    W1 --> T2["Ticket B: planner / reviewer"]
    W2 --> T3["Ticket C: planner / reviewer"]
    W2 --> T4["Ticket D: planner / reviewer"]
    T1 --> A1["Coding agent A"]
    T2 --> A2["Coding agent B"]
    T3 --> A3["Coding agent C"]
    T4 --> A4["Coding agent D"]
```

Context flows downward on demand; discoveries and compressed handoffs flow upward. Waves derive from the transformation plan. A ticket planner / reviewer retains the planning rationale and delegates bounded work to execution agents.

</details>

<details>
<summary>Initiative lifecycle and planning gate</summary>

```mermaid
flowchart TD
    A["Understand the problem"] --> B["Define desired state"]
    B --> C["Investigate current state"]
    C --> D["Map the delta"]
    D --> E{"Enough context?"}
    E -->|No| C
    E -->|Yes| F["Specify tickets, acceptance criteria and dependencies"]
    F --> G["Execute and independently verify"]
    G --> H["Integrate and consolidate knowledge"]
    H --> J["Verify initiative outcome"]
```

Context is sufficient when intent, relevant current behavior, changes, dependencies, invariants and verification are understood. Resolve uncertainties that could invalidate shared work before parallel execution; delegate local uncertainties and escalate business decisions to the owner.

</details>

<details>
<summary>Execution dependency DAG</summary>

```mermaid
flowchart LR
    subgraph W1["Wave 1"]
        A["Ticket A"]
    end
    subgraph W2["Wave 2"]
        B["Ticket B"]
        C["Ticket C"]
    end
    subgraph W3["Wave 3"]
        D["Ticket D"]
    end
    A --> B
    A --> C
    B --> D
    C --> D
```

The context tree defines knowledge and responsibility; the DAG defines execution order. Each node includes implementation, review and acceptance. B and C can run concurrently after A is accepted and integrated; D waits for both.

</details>

<details>
<summary>Roles, permissions and communication</summary>

| Role | Responsibility |
| --- | --- |
| Initiative orchestrator | Business intent, global plan, cross-wave decisions |
| Wave orchestrator | Shared context, dependencies, cross-ticket coordination |
| Ticket planner / reviewer | Specification, independent review and acceptance |
| Execution agent | Bounded investigation, implementation or standards assessment |

Reasoning sessions should use read-only code access; execution agents get only the permissions needed for their assignment. Merge/integration authority is separate from implementation. Use isolated branches/worktrees.

- Ticket issue: local decisions, progress, evidence and corrections.
- Parent wave issue: discoveries affecting siblings.
- Ancestor issue: cross-wave conflicts or business decisions.

If a shared assumption is invalidated, identify affected work, notify the human and request suspension until resolved. Distinguish proposals from approved decisions. See [execution protocol](agents/execution-protocol.md).

</details>

## Feedback loops

| Loop | Trigger | Purpose |
| --- | --- | --- |
| [Implementation](loops/implementation.md) | Ticket / PR | Implement, verify, correct and accept |
| [Production](loops/production.md) | Deployment / monitoring | Detect and remediate regressions |
| [Maintenance](loops/maintenance.md) | Periodic audit | Detect drift and create remediation work |
| [Knowledge](loops/knowledge.md) | Consequential discovery | Improve future execution |

<details>
<summary>How loops are enforced</summary>

Use executable constraints where possible, required workflow transitions where necessary, and LLM judgment for non-deterministic assessments. Gate integrations by risk, verify the exact revision being accepted, and revalidate affected approvals when assumptions change. The [loop protocol](loops/README.md) describes the connections and enforcement model; automation is not implemented yet.

</details>

## Factory structure

| Area | Ownership |
| --- | --- |
| [agents/](agents/) | Execution roles and state machines |
| [architecture/](architecture/) | System topology and decisions |
| [knowledge/](knowledge/) | Shared business/domain knowledge |
| [contracts/](contracts/) | Cross-machine interfaces and invariants |
| [skills/](skills/) | Reusable capabilities |
| [verification/](verification/) | System-wide correctness |
| [loops/](loops/) | Feedback and verification algorithms |
| [machines/](machines/) | Product-specific subsystems |
| [templates/machine/](templates/machine/) | Reusable machine blueprint |

Each machine owns local architecture, knowledge, contracts, skills and verification. A machine README identifies its boundary, implementation repositories, dependencies and context entry points.

**Local correctness is not global correctness.** Use canonical versioned contracts, explicit dependencies, isolation and integration checks to preserve compatibility during asynchronous work. Reference authoritative knowledge instead of duplicating it.

<details>
<summary>Iteration roadmap</summary>

- **v0.0:** formalize the operating model.
- **v0.1:** minimal frontend for issue trees, dependency graphs, sessions and execution state.
- **v0.2+:** automate recurring coordination and verification bottlenecks.

Session management, state synchronization, agent runtimes and automation boundaries remain open decisions.

</details>

Build the factory around real engineering friction and let project knowledge compound.
