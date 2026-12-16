# Context Gathering Agent

> v0.0 — Unknown → Known

**Objective:** Reduce uncertainty about the current state of the system.

**Inputs:** GitHub issue, investigation scope, research questions and required context.

**Outputs:** Evidence-backed findings, relevant file/code references and unresolved uncertainties, published on the issue.

## State machine

```mermaid
stateDiagram-v2
    [*] --> ReadIssue
    ReadIssue --> Investigate
    Investigate --> ConsolidateFindings
    ConsolidateFindings --> PublishFindings
    PublishFindings --> [*]
```

- **ReadIssue:** Understand the investigation scope and retrieve relevant context.
- **Investigate:** Inspect the system and collect evidence.
- **ConsolidateFindings:** Distinguish established facts, assumptions and remaining unknowns.
- **PublishFindings:** Post actionable findings and evidence to the assigned issue.

The agent does not modify production code or make architectural decisions. Completion of a run does not imply acceptance of its findings.

See [shared execution protocol](execution-protocol.md).
