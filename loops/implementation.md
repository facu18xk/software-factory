# Implementation Loop

**Trigger:** A specified ticket with satisfied dependencies, or an authorized correction.

**Objective:** Deliver an independently verified change that satisfies its acceptance criteria and remains compatible with the system.

```mermaid
flowchart TD
    T["Ticket: scope, ACs, deliverables"] --> A["Execution agent"]
    A --> P["PR + evidence on issue"]
    P --> C{"Required checks pass?"}
    C -->|No: feedback on issue| A
    C -->|Yes| R{"Independent review passes?"}
    R -->|No: corrections on issue| A
    R -->|Yes| H{"Human approval required?"}
    H -->|Yes| D{"Human decision"}
    D -->|Corrections on issue| A
    D -->|Approved| G["Revalidate revision and merge"]
    H -->|No| G
    G -->|Relevant revision changed| C
    G -->|Integrated| F["Close ticket and hand off to parent"]
    F --> K["Knowledge loop if warranted"]
```

## Reviewer context

| Dimension | Source |
| --- | --- |
| Business alignment | Initiative and ancestor issues |
| Functional correctness | Ticket, scope, ACs and deliverables |
| Architectural consistency | Architecture, ADRs and constraints |
| Compatibility | Canonical local and shared contracts |
| Code quality | Applicable standards and skills |
| Evidence | Exact PR diff, test/CI results and required artifacts |

The ticket reviewer retains the planning rationale but independently retrieves current authoritative context.

## Acceptance rules

- Verify against the exact PR commit, relevant contract/standard revisions and integration base as applicable. Revalidate affected checks and approvals if these change.
- Classify risk by blast radius; changes to financial logic, security/data boundaries or cross-machine contracts require human review under the proposed initial policy. Unknown risk must be escalated. Low-risk fast-track requires an explicitly approved policy and passing gates.
- Request corrections, clarifications and escalations via GitHub issues. Block rather than guess when shared assumptions or requirements are unresolved.
- The execution agent cannot self-accept, self-close or self-merge. The authorized reviewer/integrator merges only after gates pass and publishes the outcome to the parent issue.

See [implementation agent](../agents/implementation.md), [standards verification agent](../agents/standards-verification.md) and [execution protocol](../agents/execution-protocol.md).
