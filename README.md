# Software Factory

> v0.0 — Foundational operating model

A GitHub-native, human-directed system for turning business intent into verified software through context-aware agents, explicit planning and independent verification.

The goal is to improve an existing engineering workflow incrementally, not build an autonomous platform upfront.

## 1. Knowledge model: stock and flow

| Stock — repository files | Flow — GitHub issues and comments |
| --- | --- |
| Architecture and ADRs | Initiatives and investigations |
| Domain knowledge and contracts | Execution plans and tickets |
| Skills, conventions and invariants | Discoveries, decisions and feedback |
| Tests and verification procedures | Progress, evidence and handoffs |

Issues coordinate active work. Durable engineering knowledge belongs in version-controlled files, linked to the issues and PRs that produced it. Completed work should improve both the software and the knowledge available for future work.

## 2. Context hierarchy

An **initiative** is an outcome-oriented root issue, not an implementation ticket. It owns the business problem, objectives, constraints, budget and desired outcome.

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

- Each node owns its local context and shares relevant context with descendants.
- Orchestrator sessions branch from their parent; retrieve relevant ancestor decisions and repository knowledge on demand.
- Current-state investigation informs the transformation plan. Waves and their tickets are derived from that plan, not independent of it.
- Each ticket has a dedicated planner / reviewer session branched from the wave orchestrator. This session retains the planning rationale, independently verifies and accepts the implementation; the coding agent receives a focused, actionable specification.
- Discoveries and compressed handoffs propagate upward. Siblings communicate through comments on their common parent, rather than exchanging entire execution histories.

## 3. Initiative lifecycle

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

**Context sufficiency:** investigate until the intent, relevant system behavior, required changes, dependencies, invariants and verification strategy are understood. Resolve uncertainties that could invalidate the plan or affect multiple tickets before parallel execution. Delegate local uncertainties to implementers; escalate business decisions to the owner.

## 4. Execution dependency graph

The context tree defines knowledge and responsibility. A separate directed acyclic graph (DAG) defines execution order. Each ticket node represents the full implementation–review–acceptance cycle, not just coding.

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

Illustrative: B and C can run concurrently after A is accepted and integrated. D waits for both. Agents know the scope of concurrent work. Waves group related work; explicit dependencies determine readiness.

## 5. Roles and ticket lifecycle

| Role | Responsibility |
| --- | --- |
| Initiative orchestrator | Business intent, global plan and cross-wave decisions |
| Wave orchestrator | Shared contracts, ticket coordination and dependencies |
| Ticket planner / reviewer | Specify the ticket, preserve rationale, independently verify, accept and integrate |
| Coding agent | Investigate locally, implement, test and publish evidence |

```mermaid
flowchart TD
    W["Wave orchestrator"] --> R["Branch session: ticket planner / reviewer"]
    R -->|Issue: scope, constraints, ACs| A["Coding agent"]
    A -->|PR and evidence| V{"Independent review"}
    R --> V
    V -->|Corrections via issue comments| A
    V -->|Accepted| M["Merge and close ticket"]
    M -->|Outcome and relevant discoveries| W
    M --> K["Update durable knowledge when needed"]
```

Each ticket specifies its scope, relevant context, dependencies, constraints and testable acceptance criteria (ACs). Implementation occurs in isolated branches/worktrees. Acceptance requires evidence, not the implementer's assertion alone.

## 6. Communication and escalation

| Scope | Channel | Action |
| --- | --- | --- |
| Local | Ticket comments | Resolve or request corrections |
| Shared | Parent wave comments | Publish findings and coordinate affected tickets |
| Cross-wave / business | Ancestor issue comments | Escalate to the responsible orchestrator or owner |

If a discovery invalidates a shared assumption or contract, identify affected agents, notify the human operator and request suspension of impacted work until resolved. Distinguish proposed changes from approved decisions. Preserve architectural decisions in repository files.

## 7. Factory and machine structure

This repository is a reusable factory blueprint. Instantiate it for a product and create machines from the [machine template](templates/machine/README.md). A machine owns a bounded subsystem; an initiative may span multiple machines.

| Area | Factory-wide responsibility |
| --- | --- |
| [agents/](agents/) | Execution roles, state machines and shared protocol |
| [architecture/](architecture/) | System topology, boundaries and cross-machine decisions |
| [knowledge/](knowledge/) | Shared business and domain knowledge |
| [contracts/](contracts/) | Cross-machine interfaces, ownership and invariants |
| [skills/](skills/) | Reusable engineering capabilities |
| [verification/](verification/) | Integration and system-wide correctness |
| [machines/](machines/) | Product-specific machine instances |

Each machine has its own README, architecture, knowledge, contracts, skills and verification. Its README identifies the subsystem, source repositories, boundaries, dependencies and entry points for the agent's context.

- **Local correctness:** each machine satisfies its own responsibilities and contracts.
- **Global correctness:** independently produced changes remain compatible and jointly satisfy the initiative.
- **Authority:** define shared knowledge and contracts once, with a clear owner. Reference them rather than copy them.
- **Asynchronous execution:** use versioned contracts, explicit ticket dependencies, isolated work and integration checks. Escalate changes that invalidate assumptions through the relevant GitHub issue before affected work continues.

GitHub issues remain the flow of work; this structure holds the stock of project knowledge. Do not duplicate live ticket state in repository files.

## 8. Initial implementation direction

- **v0.0:** formalize the existing workflow.
- **v0.1:** minimal frontend to navigate initiatives, issue trees, dependency graphs, agent sessions and execution state; GitHub remains the persistent backend.
- **v0.2+:** automate context retrieval, coordination and repetitive transitions as real bottlenecks emerge.

Session management, state synchronization, agent runtimes and automation boundaries remain open implementation decisions.

**Principle:** build the factory around real engineering friction. Preserve what works, automate what repeatedly costs time, and let project knowledge compound.
