# Machine: <name>

> Reusable machine template. Copy this directory to `machines/<name>/` and complete the fields.

## Responsibility

- **Purpose:** What does the subsystem own and produce?
- **Boundary:** What is explicitly outside its responsibility?
- **Source repositories and paths:** Where does the relevant implementation live?
- **Dependencies:** What other machines or services does it consume?
- **Environment:** How can an agent inspect, run and verify the subsystem?

## Context entry points

| Folder | Responsibility |
| --- | --- |
| [architecture/](architecture/) | Local structure, constraints and decisions |
| [knowledge/](knowledge/) | Subsystem-specific domain and technical knowledge |
| [contracts/](contracts/) | Local interfaces and invariants; references to shared contracts |
| [skills/](skills/) | Specialized capabilities and procedures |
| [verification/](verification/) | Local correctness checks |

Reference applicable factory-wide architecture, knowledge, contracts, skills and verification. Load only the context relevant to the assigned issue. Keep durable knowledge here; use GitHub issues for assignments, coordination and evidence.
