# Subagent BRV Read Access — Design

**Date:** 2026-05-11
**Status:** Draft for review
**Related:** [2026-05-04-orchestrator-curation-decision.md](2026-05-04-orchestrator-curation-decision.md), [2026-04-22-architectural-memory-design.md](2026-04-22-architectural-memory-design.md)

## Problem

The v5.1.2 architectural-memory wiring established that subagents do not call `brv` directly — the orchestrator runs `brv query` per task and injects the result into the dispatched subagent's prompt as context. This works *if* the orchestrator's pre-dispatch recall covers every retrieval need the subagent will have. In practice it does not:

- The plan describes a task abstractly; the subagent discovers mid-task that it needs a specific pattern, module contract, or invariant the orchestrator's broad recall did not surface.
- The orchestrator predicts what context will be relevant before work begins; the subagent learns what is actually needed mid-execution.
- The existing escape hatch (`NEEDS_CONTEXT` → re-dispatch) is a heavy round-trip for narrow lookups; subagents end up either guessing or escalating every small unknown, neither of which is good.

The observed symptom: subagents work narrowly from the plan and the orchestrator's pre-injected context, and never independently consult curated architectural memory even when it would have answered their question.

## Choice

Grant **read-only `brv` access** to selected subagent roles. Writes (`brv curate`, `brv review *`) remain orchestrator-only, preserving the continuity and no-fragmentation properties established in the 2026-05-04 decision note.

### Which subagent roles get read access

| Role | Read access? | Reasoning |
|---|---|---|
| Implementer | Yes | Job involves following established patterns and invariants; mid-task lookups are real. |
| Spec reviewer | **No** | Job is narrow text comparison: does the code match the spec it was given? The spec is the source of truth for this role. Granting brv access invites scope creep into code-quality territory. |
| Code quality reviewer | Yes | Its core job is "does this code follow our curated patterns and conventions?" — exactly what brv contains. |
| Final code reviewer (end of plan) | Yes | Same reasoning as code quality reviewer, broader scope. |

### What read access means

Granted roles can issue `brv query "<text>"` (LLM-synthesized) and `brv search "<text>"` (BM25, cheaper) at any point during their task. Frequency is a **discipline matter, not a protocol gate** — agents should consult the orchestrator's injected context block first and only query for genuine gaps. We rely on the orchestrator's downstream visibility (see Report Schema) to make over-querying observable rather than enforcing a hard rule.

Subagents must NOT issue `brv curate`, `brv review approve`, `brv review reject`, or any other state-changing command. Read commands only.

### Report schema change

The implementer report and code-quality-reviewer report each gain a new section:

```markdown
## brv Queries Performed

- **Query:** "<text>"
  **Found:** <one-line summary of relevant findings, or "nothing relevant">
- ...

(Or "None." if no queries were issued.)
```

The orchestrator's existing "extract in-flight refinements / discovered invariants / rejected alternatives" step (per `subagent-driven-development/SKILL.md`) **now also consults this section**. If the subagent queried for X and the query result contradicts the plan, or surfaces an invariant the plan did not state, that becomes a candidate refinement for the architectural-memory curate hand-off.

### What the orchestrator still does

- **Per-task recall and injection remains mandatory.** The orchestrator's recall is backed by session continuity (full plan view, prior brainstorm context, cross-task knowledge). It gives the subagent the framing; subagent queries are additive, not a replacement.
- **All curates still flow through the orchestrator** via the architectural-memory skill. Subagent findings surface in the report; the orchestrator decides what is worth curating, with full session context to reconcile against.

## Scope of skill changes

| Skill | Change |
|---|---|
| `subagent-driven-development/SKILL.md` | Update the "no `brv` from subagents" rule to "no `brv` *writes* from subagents." Reword the Companion-skills note. Update Red Flags (the bullet that currently says "Let subagents call `brv` directly" becomes "Let subagents `brv curate` directly"). Update the example workflow to show one subagent `brv query` → finding surfaced in report → orchestrator curate. |
| `subagent-driven-development/implementer-prompt.md` | Add a "BRV Read Access" section after "Before You Begin." State: read-only, check injected context first, query for gaps. Add the new `## brv Queries Performed` section to the Report Format. Point to `superpowers:byterover` for query/search syntax — do not duplicate. |
| `subagent-driven-development/code-quality-reviewer-prompt.md` | Same as implementer prompt, scoped to "does this follow curated patterns?" use cases. |
| `subagent-driven-development/spec-reviewer-prompt.md` | Add a one-line clarification: spec reviewer does NOT consult `brv`; the spec is the source of truth for this review. Prevents drift into code-quality concerns. |
| `architectural-memory/SKILL.md` | Companion-skills note update where it references `subagent-driven-development`: subagents have read access; write access remains orchestrator-only. |

No code in this repo runs `brv` programmatically as far as I have seen — these are skill-content edits only. No new hooks, no new scripts.

## Non-goals

- **Parallel subagent dispatch (`dispatching-parallel-agents`).** Out of scope. The read-only rule is *consistent* with parallelism (no fragmentation possible from reads), but the practical questions — do all N parallel subagents each query for the same context? How does the orchestrator deduplicate across parallel reports? — deserve their own design pass. This matches the 2026-05-04 note's explicit deferral.
- **`executing-plans` (no-subagent fallback).** Not affected — there are no subagents in that path; the orchestrator both queries and curates already.
- **Widening `NEEDS_CONTEXT` escalation.** Still exists for architectural-scope questions ("the plan contradicts a curated invariant — which wins?"). Subagent queries handle narrow lookups; `NEEDS_CONTEXT` handles judgment escalations the subagent cannot make alone.
- **A query-count limit per subagent.** Not for v1. Let observed data shape any future ceiling.

## Invariants preserved

- **Subagent isolation.** No session continuity for subagents. A `brv query` is a stateless one-shot lookup, not a session-state operation.
- **No fragmentation of the memory record.** Only the orchestrator curates. The 2026-05-04 reasoning holds for writes; reads do not produce records.
- **`architectural-memory` remains the single source of truth for the brv WRITE surface.** No inline `brv curate ...` appears anywhere outside that skill.
- **Pending-review surfacing remains an orchestrator responsibility.** Trivially satisfied because subagents cannot trigger pending reviews.
- **Two-stage review (spec compliance, then code quality) unchanged.** No new review gates, no reordering.
- **Spec reviewer's narrow scope.** The exclusion of spec reviewer from brv access is itself an invariant — keeps spec compliance a text-comparison job, not a curated-pattern judgment.

## Alternatives considered

- **Read + write for subagents.** Explored during brainstorm and rejected. Write from isolated contexts fragments the memory record across one-task evidence windows, kills pending-review notifications (subagent terminates before the user can be informed), and produces curates that the next subagent and the orchestrator cannot reconcile.
- **Read access only when injected context is insufficient (enforced discipline).** Considered and dropped. Enforcement is hard, adds cognitive load to the subagent prompt, and the report-schema visibility achieves the same end (over-querying becomes observable to the orchestrator and the user).
- **Approach 3 — make orchestrator recall opportunistic, lean on subagent queries.** Considered and rejected. Would invalidate the 2026-05-04 decision note's continuity reasoning (orchestrator recall is backed by full session state; subagent recall is not). Keep orchestrator recall mandatory; subagent queries are additive.
- **Include spec reviewer in the read grant.** Considered. Rejected: spec compliance is a text-comparison role, not a pattern-judgment role. Letting the spec reviewer cite curated invariants outside the spec text invites scope creep into code-quality territory and blurs the two-stage review boundary.

## Open questions

- **Phrasing guidance.** Should the implementer prompt give explicit guidance on how to phrase brv queries (type hints, narrow scope)? The `superpowers:byterover` skill already covers this. Plan to *point* to that skill from the implementer prompt, not duplicate.
- **Cost ceiling.** Without a limit, a pathological subagent could issue many queries. We rely on the report-schema visibility for v1; revisit if real usage produces high query counts per task.
