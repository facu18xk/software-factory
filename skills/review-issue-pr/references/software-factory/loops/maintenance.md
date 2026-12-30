# Maintenance Loop

**Trigger:** Periodic or explicitly requested audit, independent of feature work.

**Objective:** Detect architectural drift, technical debt and verification gaps before they become incidents.

```mermaid
flowchart TD
    A["Scheduled or requested audit"] --> I["Inspect against current standards"]
    I --> F{"Actionable finding?"}
    F -->|No| E["Publish assessment and finish"]
    F -->|Yes| P["Assess impact and prioritize"]
    P --> T["Create scoped remediation issue"]
    T --> L["Implementation loop"]
    L --> V["Verify remediation"]
    V -->|Resolved| E
    V -->|Unresolved| T
    F -. material discovery .-> K["Knowledge loop"]
```

- Audit applicable architecture, contracts, security controls, dependencies, dead code and duplication.
- Separate evidence-backed violations from subjective improvement proposals.
- Create scoped, prioritized tickets with acceptance criteria. Do not silently change unrelated code or bypass integration gates.
- Publish assessment and remaining risks on the audit issue.

See [standards verification agent](../agents/standards-verification.md). Scheduling and audit scope are configurable implementation decisions.
