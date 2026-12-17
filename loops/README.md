# Feedback Loops

> v0.0 — Algorithm definitions; enforcement is not yet implemented.

| Loop | Trigger | Output |
| --- | --- | --- |
| [Implementation](implementation.md) | Ready ticket / correction | Verified, integrated change |
| [Production](production.md) | Deployment / monitoring | Verified runtime outcome or remediation issue |
| [Maintenance](maintenance.md) | Scheduled / requested audit | Evidence-backed remediation issues |
| [Knowledge](knowledge.md) | Consequential discovery | Verified improvement to factory knowledge or capability |

```mermaid
flowchart TD
    I["Implementation"] --> P["Production"]
    P -->|Regression issue| I
    M["Maintenance"] -->|Remediation issue| I
    I -->|Discoveries| K["Knowledge"]
    P -->|Discoveries| K
    M -->|Discoveries| K
    K -->|Improved context and gates| I
    K -->|Improved checks| P
    K -->|Improved audit criteria| M
```

## Enforcement

1. **Deterministic:** executable tests, contract checks and required CI/merge gates.
2. **Workflow:** required evidence and authorized state transitions before acceptance.
3. **Judgment:** independent AI assessment of correctness, quality, scope and risk, with human decisions where required.

Every loop publishes findings, decisions and handoffs through GitHub issues. Link PRs, evidence and repository artifacts rather than copying context between sessions. Durable findings become stock only after review.

Loops describe the desired behavior, not deployed automation. Start manually; automate recurring checks and transitions as they become reliable. Runtime, scheduling and risk policies remain open.
