# Context hierarchy and coherence

> v0.0 — Runtime-independent protocol; automation is not implemented.

Context scope follows the [issue graph](issue-graph.md), not the number of agents or their conversation history. The cache analogy describes working context, not a new persistence layer. GitHub issues/comments remain the flow; version-controlled artifacts remain the stock.

## 1. Context levels

| Level | Scope | Owner | Working context |
| --- | --- | --- | --- |
| L1 | One execution ticket / session | Execution agent | Ticket specification, relevant code, local decisions, test evidence and selected inherited context |
| L2 | One wave | Wave orchestrator | Wave objective, all ticket scopes and ACs, shared contracts, ownership boundaries, candidate revisions, cross-ticket discoveries, decisions and blockers |
| L3 | Initiative / project | Solution orchestrator; canonical artifact owners | Business intent, transformation plan, prior integrated outcomes, architecture, invariants and relevant durable knowledge |

L1 is the agent's bounded working context. L2 and L3 are logical views reconstructed from existing authoritative sources, not additional issue types or editable copies. The ticket reviewer is a separate session: it retains its ticket rationale and retrieves current L2 context (including sibling changes and evidence relevant to acceptance). The wave orchestrator owns coherence and integration across all tickets. Agents are replaceable; losing a session must not lose an approved decision.

```mermaid
flowchart TD
    A["Agent A — L1"] --> RA["Reviewer A"]
    B["Agent B — L1"] --> RB["Reviewer B"]
    C["Agent C — L1"] --> RC["Reviewer C"]
    RA <--> W["Wave orchestrator — L2"]
    RB <--> W
    RC <--> W
    W <--> I["Initiative / project — L3"]
    I <--> S["Canonical GitHub issues + Git artifacts"]
```

Arrows express context access and upward escalation through issue relationships, not direct agent messaging. A reviewer can read shared context without loading every sibling's full conversation or diff.

## 2. Build and refresh context

1. Before launching a wave, establish its objective and ACs, dependency readiness, approved shared interfaces, ticket scopes and ownership boundaries, and repository base revisions. Resolve uncertainties that could invalidate parallel work; serialize tickets with hard intra-wave dependencies.
2. For each ticket, resolve its parent chain, explicit context references, accepted prerequisite outputs and applicable repository artifacts. Select what is relevant to its scope; include mandatory constraints even when not explicitly referenced. Supply a summary of concurrent scopes and shared contracts, with source links. Retrieve deeper evidence on demand rather than copying entire ancestor histories.
3. Record a reconstructible read set in run evidence: repository-qualified issue references, the observed body/decision revisions, relevant comment IDs or revisions, artifact paths and pinned Git commits, integration base and the candidate commit under review (when present). A changed decision or edited comment must be detectable; a timestamp or latest comment ID alone is insufficient. Generated snapshots are disposable, read-only views, never competing authoritative state.
4. On starting, resuming, receiving an escalation, reaching a consequential contract boundary or publishing an output, refresh the relevant read set against authoritative sources. Retrieve changed context and record the revision used. If an authoritative input cannot be retrieved or a material conflict cannot be resolved, block the affected work rather than silently using stale context.
5. A restarted or replacement agent reconstructs its scope and read set from the assigned issue, ancestor decisions, refs and latest handoff; it does not rely on the previous conversation. Rerun any evidence invalidated by changed inputs.

## 3. Coherence and escalation

Ordinary progress stays local. Escalate only discoveries affecting another ticket, a shared contract, integration, an approved assumption or initiative intent.

| Event | Required action |
| --- | --- |
| Local implementation or test finding | Publish evidence on execution issue; no wave-wide broadcast |
| Proposed shared change / scope conflict | Execution agent reports to its reviewer; reviewer escalates on the wave issue with affected refs, evidence and requested decision |
| Invalidated shared assumption | Stop affected local work, notify operator through the escalation path; wave orchestrator identifies impacted consumers and requests suspension of affected work |
| Approved change | Authorized owner records decision and revision at its canonical source; orchestrator links the decision to impacted tickets, identifies stale inputs/approvals and unblocks only after revalidation |
| Ticket candidate ready or repaired | Publish exact candidate commit and evidence; reviewer refreshes L2 before accepting; wave candidate set and affected reviews become stale if relevant inputs changed |

Use the typed issue-comment and state-block conventions defined in [the context format](../skills/context/FORMAT.md). An impact alert identifies the originating ticket/reviewer, affected contract or decision, old revision, proposed change/evidence, affected tickets (or unknown impact), and next action. A resolution links the authorized decision, new revision, affected tickets and required revalidation. A proposal is not approval.

The wave orchestrator uses dependency edges, contract consumers, context references and changed scopes to determine impact. Escalate uncertain blast radius rather than assuming isolation. Affected work remains blocked until the applicable new context is read and affected verification is rerun; unaffected tickets may continue. Link the acknowledgement and refreshed evidence on the affected ticket. Do not broadcast whole contexts or have siblings coordinate directly.

This is checkpoint-based coherence, not an assumption that running agents receive instant messages. Automated/polling delivery, cancellation and snapshot serialization are future runtime decisions. Until then, the operator and reviewers enforce suspension and refresh at the stated checkpoints. No approval may bypass a stale-context gate.

## 4. Review and integration barrier

- Each ticket reviewer evaluates its exact candidate revision against local ACs, current relevant L2 and L3 constraints, and the applicable checks. It records its verdict and read set on the existing issue; an execution agent cannot self-accept.
- Before integrating a wave, the wave orchestrator assesses the current candidate set against shared wave ACs, contract compatibility, outstanding alerts, overlapping changes and integration base. Check the composed result, not just individual PRs, using required integration/contract tests and authorized human gates where applicable.
- Integrate via the existing authorized reviewer/integrator path. If a candidate, contract or integration base changes materially, invalidate affected approvals and checks and revalidate the revised composition. A failed gate returns targeted corrections to the relevant ticket.
- A wave is accepted only when required tickets have independent acceptance, are integrated where applicable, and the actual integrated revision passes wave-level gates with no unresolved consequential conflicts. Later dependent waves wait for this result. Record the final integrated revision(s), verdict and evidence on the existing wave issue.
- Keep transient run evidence linked to issues; promote only reviewed durable decisions, contracts, knowledge or checks through the [knowledge loop](../loops/knowledge.md). Later waves inherit accepted outcomes and retrieve relevant stock on demand.

## 5. Example

If ticket A discovers that a shared session contract needs a new required field, it must not silently change that contract while ticket B implements a consumer. A reports the proposed change to its reviewer; the reviewer escalates to the wave. The orchestrator identifies consumers, suspends affected work and seeks the authorized decision. If approved, the contract revision and affected ticket contexts are updated, B refreshes its inputs, and reviewers revalidate the affected candidates before the wave integration gate. No new role, issue tree or canonical store is needed.

See [execution protocol](../agents/execution-protocol.md) and [implementation loop](../loops/implementation.md).
