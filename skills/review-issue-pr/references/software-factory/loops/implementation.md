# Implementation Loop

**Trigger:** A specified ticket with satisfied start prerequisites, or an authorized correction. The ticket planner/reviewer applies [qualify-ticket](../skills/qualify-ticket/SKILL.md) before releasing work; distinguish true start prerequisites from final acceptance obligations, preserving the existing dependency and wave policy. The execution agent applies [plan-ticket-implementation](../skills/plan-ticket-implementation/SKILL.md) on claim/resume. No final acceptance gate is waived by an earlier implementation start.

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
| Wave compatibility | Current L2 wave scope, shared decisions, sibling changes and evidence relevant to acceptance |

The ticket reviewer retains the planning rationale but independently retrieves current authoritative context. Apply [review-issue-pr](../skills/review-issue-pr/SKILL.md) to verify the exact candidate, record its reviewed revision/read set, and publish the verdict and actionable corrections on the original execution issue. On a correction run, the execution agent reads that same issue and returns the revised candidate and evidence there.

## Acceptance rules

- Verify against the exact PR commit, relevant contract/standard revisions and integration base as applicable. Revalidate affected checks and approvals if these change.
- Classify risk by blast radius; changes to financial logic, security/data boundaries or cross-machine contracts require human review under the proposed initial policy. Unknown risk must be escalated. Low-risk fast-track requires an explicitly approved policy and passing gates.
- Request corrections, clarifications and escalations via GitHub issues. Block rather than guess when shared assumptions or requirements are unresolved.
- The execution agent cannot self-accept, self-close or self-merge. The authorized reviewer/integrator merges only after gates pass and publishes the outcome to the parent issue.

## Wave completion

Ticket acceptance is not wave acceptance. The existing wave orchestrator checks the composed candidate set and actual integrated revisions against wave ACs and shared contracts, resolves impact alerts, and records integration evidence before dependent waves proceed. Revalidate affected approvals when relevant inputs or the composition change. Follow the [context hierarchy and coherence protocol](../architecture/context-hierarchy.md) for the detailed barrier.

See [implementation agent](../agents/implementation.md), [standards verification agent](../agents/standards-verification.md) and [execution protocol](../agents/execution-protocol.md).
