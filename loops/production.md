# Production Loop

**Trigger:** Deployment or runtime monitoring signal.

**Objective:** Verify that integrated changes behave correctly in the deployed system and contain regressions.

```mermaid
flowchart TD
    D["Deploy"] --> V["Smoke checks and observe"]
    V --> Q{"Expected behavior?"}
    Q -->|Yes| M["Record result and monitor"]
    M --> V
    Q -->|No / inconclusive| C["Assess impact and contain if needed"]
    C --> I["Publish regression issue and evidence"]
    I --> R["Implementation loop"]
    R --> D
    I -. consequential discovery .-> K["Knowledge loop"]
```

- Check the deployed revision against expected behavior, critical user journeys, contracts and meaningful runtime signals.
- Record evidence and distinguish confirmed regression from inconclusive signals. Do not assume all metrics should be nonzero.
- Use authorized, risk-appropriate containment (feature flag, rollback or other mitigation) where safe and available. Escalate irreversible or high-risk actions.
- Create an actionable GitHub issue for remediation; verify the fix after deployment.

Production checks belong to the relevant machine or factory-wide [verification](../verification/) scope.
