# Shared Agent Execution Protocol

> v0.0 — Applies to every execution agent

## Three layers

| Layer | Responsibility |
| --- | --- |
| State machine | Fundamental lifecycle of an agent type |
| Execution protocol | Communication, escalation, blocking and termination |
| Skills | How individual states are performed effectively |

State machines describe individual execution runs, not the entire ticket lifecycle. Skills and protocols can evolve without redesigning the fundamental lifecycle.

## Communication

All agent-to-agent assignments, clarifications, progress, findings, feedback and handoffs flow through GitHub issues and comments. Humans do not manually transfer messages between sessions.

- Build and refresh the assigned ticket's bounded context using [gather-context](../skills/context/gather-context/SKILL.md) and the [context hierarchy and coherence protocol](../architecture/context-hierarchy.md): state blocks and latest typed events first, never whole comment streams. Record relevant source revisions and refresh at its checkpoints; do not proceed or approve against stale authoritative inputs.
- Resolve local decisions within scope; report blockers to the assigned issue.
- Know the scope of concurrent work. Publish cross-cutting discoveries on the assigned issue for its reviewer; the reviewer escalates to the parent wave issue, and the wave escalates broader conflicts to the appropriate ancestor. Do not coordinate directly with sibling agents.
- If a shared assumption is invalidated, stop affected local work, identify impacted tickets, and use the upward escalation path to notify the responsible orchestrator and human operator through GitHub; request suspension of affected work.
- Distinguish proposals from approved decisions. Do not silently alter scope or shared contracts.
- Publish an outcome on the issue before ending a run, routed by [place-context](../skills/context/place-context/SKILL.md): a typed handoff comment with candidate revision, context read set and any unresolved impact alerts. Link supporting evidence, PRs and durable repository artifacts as applicable.
- Do not self-accept or self-close assigned tickets.

## Run outcomes

| Outcome | Meaning |
| --- | --- |
| Successful | Assigned output and evidence published for independent review. |
| Blocked | External dependency or consequential decision prevents progress; publish the blocker and required action. |
| Failed | Execution could not complete; publish the failure, evidence and remaining work where possible. |

These outcomes apply across all agent types. Blocking and failure may interrupt any normal state; they are not repeated in every role-specific diagram. A successful run is distinct from ticket acceptance.

The runtime mechanism for starting, resuming and recovering runs remains an open implementation decision.

See [issue graph](../architecture/issue-graph.md) for node types, relationships and invariants.
