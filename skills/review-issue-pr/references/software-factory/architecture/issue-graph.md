# Issue Graph

> v0.0 — Control-plane data model. One ownership tree per initiative, overlaid with dependency and context-reference graphs.

An issue is a persistent unit of context or work; an agent is a replaceable execution unit assigned to it. GitHub issues carry the flow; version-controlled files hold durable knowledge.

## 1. Ownership tree

```mermaid
flowchart TD
    E["Initiative / Epic"]
    E --> P["Problem Root"]
    P --> N["Problem Nodes"]
    E --> S["Solution Root: transformation plan"]
    S --> C["Current-state Investigation"]
    S --> W["Wave Reviewer"]
    W --> R1["Ticket Reviewer A"]
    W --> R2["Ticket Reviewer B"]
    R1 --> T1["Implementation Ticket A"]
    R2 --> T2["Research / Verification Ticket B"]
    N -. informs .-> S
    C -. informs .-> S
    T1 -. reads_context .-> N
    R2 -. reads_context .-> C
```

Solid arrows are ownership relationships; dashed arrows are contextual relationships. Waves derive from the transformation plan in Solution Root. Each Ticket Reviewer owns an execution ticket and independently accepts its output.

## 2. Node types

Use one `type:*` label per issue. The body holds the current specification/context; comments hold exploration, evidence, feedback and decisions.

| Type label | Allowed parent | Owner | Body |
| --- | --- | --- | --- |
| `type:epic` | None | Human | Business objective, constraints, budget |
| `type:problem-root` | Epic | Problem orchestrator | Validated problem, requirements, desired outcome |
| `type:problem-node` | Problem Root / Problem Node | Reasoning session | Scoped research and findings |
| `type:solution-root` | Epic | Solution orchestrator | Transformation plan, integration ACs, quality gates |
| `type:investigation` | Solution Root / Investigation | Reasoning session | Current-state question and evidence |
| `type:wave-reviewer` | Solution Root | Wave orchestrator | Shared contracts, wave ACs, coordination |
| `type:ticket-reviewer` | Wave Reviewer | Planner / reviewer | Ticket rationale, ACs and verification strategy |
| `type:impl-ticket` | Ticket Reviewer | Execution agent | Scoped changes and deliverables |
| `type:research-ticket` | Ticket Reviewer | Execution agent | Research question, scope and evidence requirements |
| `type:verification-ticket` | Ticket Reviewer | Execution agent | Assessment scope, standards and evidence requirements |

Problem/investigation nodes may delegate bounded read-only evidence gathering; their parent assesses the findings. They do not authorize implementation. Research and verification tickets within execution waves use the same reviewer separation as implementation tickets.

## 3. Relationships

| Relationship | Direction | Canonical representation |
| --- | --- | --- |
| `parent_of` | Parent → child | Native GitHub sub-issues |
| `depends_on` | Consumer → prerequisite | Native blocked-by relationship |
| `reads_context` | Reader → context source | Explicit issue/artifact references in body metadata |
| `escalates_to` | Child → parent | Typed comment on parent's issue |

Do not duplicate native relationships as editable YAML fields. Derive ancestor, wave and sibling identity from the tree. The intended native mappings must be qualified against the GitHub integration when implemented.

Context references may also point to accepted prerequisite outputs, approved decisions and repository artifacts. Ancestor context is inherited by scope; explicit references select additional relevant knowledge.

## 4. Issue payload

Illustrative implementation ticket:

```yaml
status: ready
context_refs:
  - owner/repo#5
  - owner/repo#9
artifact_refs:
  - path: contracts/data-api.md
    ref: <git-commit>
```

Follow the metadata with Markdown: objective, scope, constraints, ACs and deliverables. The type label, parent and dependency relationships are separate canonical fields, not repeated here. Use repository-qualified references wherever identity would otherwise be ambiguous.

Use one authoritative lifecycle status per node (e.g. blocked, ready, in_progress, in_review, done, escalated); exact transitions remain to be defined. Closed issues must agree with accepted/terminal outcomes.

Example typed escalation on the wave reviewer's issue:

```markdown
<!-- event: impact_alert | from: owner/repo#41 | ticket: owner/repo#42 -->
### Shared contract change proposed
- Affected contract: UserSession
- Impact: required tenantId field
- Affected work: tickets consuming UserSession
- Required action: pause affected work pending decision
```

A discovery or proposed change is not an approved decision.

## 5. Invariants

1. **Tree:** Exactly one root per initiative; every other issue has one parent of an allowed type. No ownership cycles. Each wave ticket has a dedicated reviewer distinct from the execution agent.
2. **DAG:** Dependencies are acyclic. Under the initial wave policy, sibling execution tickets have no dependencies on each other; order dependent work in separate waves. Validate wave and ticket dependencies together, including implied wave prerequisites.
3. **Readiness:** A prerequisite is satisfied only after independent acceptance and integration (where applicable), not merely agent completion.
4. **Authority:** Each relationship, contract and decision has one canonical source. Problem findings are separate from transformation decisions.
5. **Communication:** Local feedback stays on the ticket; cross-ticket discoveries propagate through the reviewer to the wave, then ancestors as needed. No direct sibling coordination. Notify the operator and request suspension when shared assumptions are invalidated.
6. **Revision:** Plans are baselined, not permanently frozen. Record relevant issue/decision revisions and Git commit references for each run. Changed authoritative inputs invalidate affected work/approvals until revalidated.

## 6. Next algorithms

The [context hierarchy and coherence protocol](context-hierarchy.md) defines context traversal/reconstruction, propagation, invalidation and wave acceptance over this graph. Runtime implementation, scheduling algorithms, exact lifecycle transitions and storage serialization remain open.

See [agent execution protocol](../agents/execution-protocol.md) and [implementation loop](../loops/implementation.md).
