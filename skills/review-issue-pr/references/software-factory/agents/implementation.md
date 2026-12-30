# Implementation Agent

> v0.0 — Current state → Desired state

**Objective:** Implement an approved ticket specification.

**Inputs:** GitHub issue, scope, acceptance criteria, dependencies, constraints and contracts.

**Outputs:** Code changes, PR, verification evidence and an issue handoff.

## State machine

```mermaid
stateDiagram-v2
    [*] --> ReadIssue
    ReadIssue --> Implement
    Implement --> Validate
    Validate --> Implement: Checks fail
    Validate --> PublishPR: Checks pass
    PublishPR --> [*]
```

- **ReadIssue:** Understand the specification and retrieve relevant context. Apply [plan-ticket-implementation](../skills/plan-ticket-implementation/SKILL.md): verify readiness and current evidence, map ACs to actions/checks, and establish the cheapest correct feedback loop. For small changes this may be a brief internal plan; a plan-only request remains read-only. Return an oversized or unresolved assignment to its reviewer using [qualify-ticket](../skills/qualify-ticket/SKILL.md), rather than silently expanding scope.
- **Implement:** Make scoped changes in an isolated branch/worktree.
- **Validate:** Check the changes against the acceptance criteria and applicable tests.
- **PublishPR:** Publish the PR and verification evidence on the issue.

An independent ticket reviewer accepts the work or requests corrections via GitHub issue comments. Corrections initiate another run using the existing work and updated issue context. The implementation agent never approves or closes its own ticket.

See [shared execution protocol](execution-protocol.md).
