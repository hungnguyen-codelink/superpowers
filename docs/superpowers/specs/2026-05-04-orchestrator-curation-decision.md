# Decision Note — orchestrator-level architectural-memory hand-offs in subagent execution

**Date:** 2026-05-04
**Spec:** No formal spec — this is a reference-only skill edit for v5.1.2 of the fork. See [RELEASE-NOTES.md](../../../RELEASE-NOTES.md) v5.1.2 entry and [docs/INSTALL.md](../../INSTALL.md) for the user-facing surface.

## Context

In v5.1.0-am.1, brv recall and curate were wired into the **planning-phase** skills (`brainstorming` and `writing-plans`). That covered the moments where the orchestrator is doing its own thinking. It did not cover the **execution** phase, where the orchestrator dispatches per-task subagents (`subagent-driven-development`) or runs the plan itself (`executing-plans`). The result: prior architectural context recorded during planning was correctly recalled at brainstorm time, but the per-task subagent dispatches saw none of it — each implementer subagent started fresh with only the task text and whatever context the orchestrator happened to put in the prompt by hand. Symmetrically, in-flight refinements that surfaced during implementation (the implementer reporting "the plan said X but Y was actually true") were captured in the implementer's DONE / DONE_WITH_CONCERNS report and then discarded as the orchestrator moved to the next task.

Two design constraints frame this fix:

1. **Subagents have isolated context.** They cannot call `brv` directly because their queries would not be backed by the session's accumulated state, and their curates would not be visible to the next subagent or to the orchestrator's later reasoning. Memory continuity is a session-level property; subagents are not session-level entities.
2. **The orchestrator is the only entity with continuity** across a full plan-execution. It already reads every implementer report and every reviewer note. Adding `architectural-memory` hand-offs there is non-disruptive — the orchestrator was already deciding when each task was done.

Prior byterover context relevant to this change: the v5.1.0-am.1 `brainstorming` / `writing-plans` edits established the reference-only pattern (no inline `brv` commands; companion-skills note + widened existing steps + closing curate hand-off). This change deliberately mirrors that pattern in the execution skills.

## Choice

Make architectural-memory hand-offs explicit at two orchestrator-level moments inside `subagent-driven-development`:

- **Before the per-task loop:** when the orchestrator extracts tasks from the plan, it also runs `architectural-memory` recall per task and **injects the recall output into each dispatched subagent's prompt** as task context. The subagent receives prior decisions and established patterns as if they were in the plan; it does not need to know `brv` exists.
- **After each task is marked complete:** the orchestrator extracts in-flight refinements / discovered invariants / rejected alternatives from the implementer's DONE / DONE_WITH_CONCERNS report and from the reviewer notes, then hands them to `architectural-memory` for curate. If `architectural-memory` reports pending reviews, surface the task ids before dispatching the next task — do not silently accumulate a long queue.

In `executing-plans` (the no-subagent-support fallback), apply the same logic at smaller scale: prior-context recall is a step inside Step 1 (Load and Review Plan); curate is a per-task closing step inside Step 2 (Execute Tasks), gated on the task actually surfacing a refinement.

Both skills get a "Companion skills" header note pinning architectural-memory to the orchestrator level and explicitly forbidding subagents from calling `brv`. No inline `brv ...` commands appear in either skill — architectural-memory remains the single source of truth for the brv surface.

## Alternatives Rejected

- **Have subagents call `brv` directly.** Rejected: subagents have isolated context; their `brv query` would not be backed by the session's accumulated state, and their `brv curate` would not be visible to the next subagent. Memory continuity is a session-level property and orchestrators are the only session-level entity here. This was the most direct-looking option and was the one to reject explicitly to anchor the design.
- **Edit the implementer / spec-reviewer / code-quality-reviewer prompt templates to mention `architectural-memory`.** Rejected for v5.1.2: the existing DONE / DONE_WITH_CONCERNS schema already gives the orchestrator enough surface to extract insights. Adding brv-aware language to subagent prompts would (a) leak the `brv` surface into subagent context unnecessarily, (b) tempt the subagent to call brv against the design, (c) duplicate language that lives in `architectural-memory` itself. Revisit if real-world use shows orchestrators dropping insights that the implementer report did surface.
- **Edit `dispatching-parallel-agents`.** Out of scope for v5.1.2 — parallel dispatch has different ordering concerns (when do you recall? per-task? once for the whole batch? curate in-flight or after all branches join?). Defer until the simpler sequential case has shipped and the design space is clearer.
- **Add a `Stop`-hook-driven auto-curate at end of execution.** Considered but rejected as redundant: the existing `Stop` hook from v5.1.0-am.1 already reminds the agent at task completion. Adding orchestrator-level curate steps gives finer granularity (per task, not per session), and the per-task version captures refinements that would otherwise be lost between tasks.

## Invariants Preserved

- **Architectural-memory remains the single source of truth for the brv surface.** No inline `brv ...` commands appear in `subagent-driven-development` or `executing-plans`. Both skills route through architectural-memory. This is the same invariant established in v5.1.0-am.1's brainstorming / writing-plans edits.
- **Subagents do not inherit session context.** The change does not alter the fundamental contract that subagents start fresh with exactly the context the orchestrator constructs. The recall result is *injected* into the subagent's prompt — it is one more context block, not a leaked session.
- **Two-stage review (spec compliance, then code quality) is unchanged.** The new curate node is appended *after* the existing `Mark task complete in TodoWrite` step. It does not reorder or replace any review gate.
- **No skill content is rewritten — only widened.** The pattern from v5.1.0-am.1 holds: existing steps get more responsibility, the dot graphs get one or two new nodes, and a "Companion skills" note appears at the top. The Red Flags and Integration sections gain entries; nothing in them was removed or reworded.
- **Empty-curate-is-signal rule is honored.** Both skills explicitly say: do not manufacture refinements from a clean run. This mirrors `architectural-memory`'s own "skip the decision note for trivial tasks" rule and prevents the failure mode of manufactured architectural memory.

## In-flight Refinements

### 2026-05-04 — `executing-plans` Step 1 needed a renumber, not just an inline addition
- **Plan assumed:** I could insert "recall via architectural-memory" as a sub-bullet of step 2 (the existing "Review critically" step), since recall is part of reviewing the plan.
- **Turned out:** recall is a distinct action (it produces output that may itself become a concern to surface in step 2), so making it a peer step reads more cleanly. Original step 4 ("Create TodoWrite") becomes step 5; the renumber was minimal.
- **Chose:** insert recall as new step 3, push old steps 3/4 to 4/5.
- **Why:** keeps each numbered step a single action, mirrors `subagent-driven-development`'s pattern of adding peer nodes to the dot graph rather than nesting them.

### 2026-05-04 — example-workflow needed both a skip case and a curate case
- **Plan assumed:** add one curate annotation to the example workflow (after Task 2) and call it done.
- **Turned out:** showing only the curate case implies curate-every-task, which contradicts the "empty is signal" rule. Without a skip example, a reader could reasonably believe the orchestrator must curate after every task.
- **Chose:** added a *skip* annotation after Task 1 (clean run, no surprise) and a *curate* annotation after Task 2 (refinement surfaced + reviewer-flagged invariant).
- **Why:** shows both branches of the per-task decision — skip when clean, curate when something surfaced. The example now teaches the discrimination, not just the action.

### 2026-05-04 — `dispatching-parallel-agents` deferred; documented the deferral
- **Plan assumed:** quietly leave `dispatching-parallel-agents` alone.
- **Turned out:** silent omission risks future contributors assuming parallel dispatch follows the same shape. The parallel case has real design questions (recall once per batch vs. per task; curate in-flight or after join) that deserve a future decision note rather than a blind copy of the sequential pattern.
- **Chose:** explicit "out of scope" line in this note's Alternatives Rejected section, with the open design questions named.
- **Why:** future contributors (including future me) can see why parallel was skipped and what would need to be decided to pick it back up.
