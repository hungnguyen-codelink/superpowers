# Decision Note — Subagent BRV Read Access

**Date:** 2026-05-11
**Spec:** [2026-05-11-subagent-brv-read-access-design.md](2026-05-11-subagent-brv-read-access-design.md)

## Context

The v5.1.2 architectural-memory wiring (see [2026-05-04-orchestrator-curation-decision.md](2026-05-04-orchestrator-curation-decision.md)) made the orchestrator the only entity that calls `brv`. Subagents receive prior architectural context only via the orchestrator's pre-dispatch recall, injected into their prompt as a context block. In real use, this proved insufficient: subagents follow the plan and the injected block narrowly, and never independently consult curated architectural memory even when it would have answered a mid-task question. The existing `NEEDS_CONTEXT` escalation is a heavy round-trip for narrow lookups. The orchestrator cannot predict every retrieval need before work begins. Prior brv context relevant here: the 2026-05-04 note explicitly rejected "subagents call brv directly" as the most direct-looking option, but its reasoning — no session continuity, fragmented record — was specifically about **writes**. The read half of that rejection was implicit and not separately load-bearing.

## Choice

Grant **read-only `brv` access** to subagent roles whose job involves judging against curated patterns — implementer, code quality reviewer, and final code reviewer. Spec reviewer is explicitly excluded; its job is text comparison against the spec, and brv access would invite scope creep into code-quality territory. Writes (`brv curate`, `brv review *`) remain orchestrator-only. Implementer and code-quality-reviewer reports gain a `## brv Queries Performed` section so the orchestrator's existing extract-refinements step has visibility into what was retrieved. Orchestrator's mandatory per-task recall and curate-from-report flow are unchanged — subagent queries are additive, not a replacement.

## Alternatives Rejected

- **Read + write for subagents.** Write from isolated contexts fragments the memory record (one-task evidence windows), kills pending-review notifications (subagent terminates before the user can be informed), and produces curates the orchestrator cannot reconcile against full session state.
- **Read access gated on "injected context is insufficient" (enforced discipline rule).** Hard to enforce, adds cognitive load to subagent prompts; report-schema visibility achieves the same observability without a protocol gate.
- **Approach 3 — make orchestrator recall opportunistic, lean on subagent queries for the bulk of retrieval.** Would invalidate the 2026-05-04 note's continuity reasoning (orchestrator recall is session-state-backed; subagent recall is not). Continuity is the load-bearing property; do not erode it.
- **Include spec reviewer in the read grant.** Blurs the two-stage review boundary; spec compliance should stay a text-comparison role, not a curated-pattern judgment role.
- **Update parallel dispatch (`dispatching-parallel-agents`) in this pass.** Same deferral as 2026-05-04 — parallel raises distinct questions (do all N parallel subagents query the same context? how does the orchestrator deduplicate across parallel reports?) that deserve their own design pass.

## Invariants Preserved

- **Subagent isolation.** A `brv query` is a stateless one-shot lookup, not a session-state operation. No continuity property is being granted to subagents.
- **No fragmentation of the memory record.** Only the orchestrator curates. The 2026-05-04 reasoning holds for writes; reads do not produce records.
- **`architectural-memory` remains the single source of truth for the brv WRITE surface.** No inline `brv curate ...` appears in any skill outside that one.
- **Pending-review surfacing remains orchestrator-only.** Trivially satisfied — subagents cannot trigger pending reviews.
- **Two-stage review (spec compliance, then code quality) unchanged.** No new gates, no reordering.
- **Spec reviewer's narrow scope.** The exclusion of spec reviewer from the read grant is itself an invariant — spec compliance is a text-comparison role.

## In-flight Refinements

None yet — populated during implementation.
