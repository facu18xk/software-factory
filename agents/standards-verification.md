# Standards Verification Agent

> v0.0 — Unverified → Assessed

**Objective:** Assess whether a system or change conforms to established standards.

**Inputs:** GitHub issue, assessment scope, architectural rules, standards, contracts and invariants.

**Outputs:** Pass, fail or inconclusive assessment, with evidence and identified violations.

## State machine

```mermaid
stateDiagram-v2
    [*] --> ReadIssue
    ReadIssue --> InspectStandards
    InspectStandards --> Evaluate
    Evaluate --> PublishAssessment
    PublishAssessment --> [*]
```

- **ReadIssue:** Understand the assessment scope and retrieve relevant context.
- **InspectStandards:** Identify applicable version-controlled rules and contracts.
- **Evaluate:** Compare the system or change against those requirements.
- **PublishAssessment:** Post conclusions, evidence and unresolved uncertainties to the issue.

The agent reports violations rather than automatically correcting them. Its assessment can inform the independent ticket reviewer's acceptance decision; it does not replace that decision.

See [shared execution protocol](execution-protocol.md).
