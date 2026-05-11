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

### 2026-05-11 — Task 1: Companion-skills note density
- **Plan assumed:** the prescribed `new_string` for the Companion-skills note (five bold-marked claims in a single paragraph) would land cleanly.
- **Turned out:** the code-quality reviewer flagged it as a "wall of bold text" — the dedicated `## Subagent BRV read access` section already carries the full detail, so the note was duplicating downstream content.
- **Chose:** tightened the note to a three-bold structure that points forward to the dedicated section. Kept the spec-is-source-of-truth rationale for the spec-reviewer exclusion (which is NOT repeated in the dedicated section's wording).
- **Why:** the Companion-skills note should be a pointer/orientation block, not a self-contained explanation. The dedicated section is where the rules live; the note signposts.

### 2026-05-11 — Task 1: Red Flags pure-prohibition convention (discovered invariant)
- **Plan assumed:** the Red Flags bullet for `brv curate` could include a trailing "but reads ARE permitted — see ..." affirmation inline.
- **Turned out:** every other Red Flag in this skill is a pure prohibition with no inline affirmations of allowed behavior (e.g., "Skip reviews", "Make subagent read plan file"). The inline affirmation broke that convention.
- **Chose:** trimmed the affirmation from the Red Flags bullet; left it as a pure prohibition with reasoning. The affirmation lives in three other places (Companion-skills note, dedicated section, the second Red Flags bullet's spec-reviewer-specific exclusion).
- **Why:** consistency with the skill's existing pattern. **New invariant to preserve in this skill: Red Flags entries are pure "never do this" statements; affirmations of allowed behavior live in other sections.** Curated separately.

### 2026-05-11 — Task 3: Reviewer-wrapper terse-delegation convention (discovered invariant)
- **Plan assumed:** the code-quality-reviewer-prompt's BRV addendum could enumerate the implementer rules verbatim ("check injected context first, keep narrow, never curate, log every query") for symmetry with the implementer prompt.
- **Turned out:** the code-quality-reviewer-prompt is structurally a *terse dispatch wrapper* — it dispatches via `superpowers:code-reviewer` template and does not restate the standard code-review job. The plan-prescribed addendum already follows this style by citing 3 of the 4 implementer rules via the delegation phrase "Same rules as the implementer:" rather than re-stating them. The code-quality reviewer flagged the missing 4th rule ("log every query") as an inconsistency and recommended adding it inline.
- **Chose:** kept the addendum as-prescribed. The "Same rules as the implementer:" phrase delegates the canonical rule set by reference; the return-shape requirement (`each query + one-line summary; or "None."`) is the load-bearing mechanism that makes logging observable. Adding inline duplication breaks the wrapper-as-pointer convention.
- **Why:** the wrapper file's terseness is intentional — it serves a different purpose than the implementer prompt (dispatching vs. instructing). **New invariant to preserve in this skill: reviewer-wrapper prompt templates delegate canonical rules to the implementer prompt via "Same rules as ..." rather than duplicating them inline; observability of behavior happens through return-shape requirements, not redundant rule statements.** Curated separately.
