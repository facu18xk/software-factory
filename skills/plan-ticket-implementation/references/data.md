# Data, database and reporting tickets

Read with [SKILL.md](../SKILL.md) when a ticket touches databases, data pipelines, reports or financial calculations. These add to the core checks; apply only the ones relevant to the ticket.

## Edge cases

- Identity churn: rename, merge, reassignment.
- Grain: single vs. pooled entities, one category vs. all.
- Missing data, including interior periods; missing vs. zero.
- Rounding, precision and units.
- Wire and locale parsing, such as dates under non-default settings (e.g., `DateStyle`).

## Usually blocking decisions

Rounding and math rules, financial meaning, result grain, and which published version or identity context a query sees.

## Verification

- **Fast checks:** verify signatures, columns and types; reproduce with minimal SQL.
- **Real evidence:** record identity, publication, version and authorization context; compare numbers with independently observed values.
- **Retries:** before a third attempt, read the resolver SQL, function signature or fixture definition behind the result.
- **Cost:** do not launch full restores to debug simple errors. Schedule restores and suites separately when they contend for disk or CPU or share state.
- **Upgrades:** prove the in-place upgrade where required.
