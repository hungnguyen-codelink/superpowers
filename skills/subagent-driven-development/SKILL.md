---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
---

# Subagent-Driven Development

Execute plan by dispatching fresh subagent per task, with two-stage review after each: spec compliance review first, then code quality review.

**Why subagents:** You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

**Core principle:** Fresh subagent per task + two-stage review (spec then quality) = high quality, fast iteration

**Companion skills:** `architectural-memory` (which delegates to `byterover`) stays active at the **orchestrator level** across this skill — the orchestrator queries for prior context before dispatching each task and curates insights after each task completes. **Implementer, code-quality-reviewer, and final-reviewer subagents may issue read-only `brv` queries** (`brv query`, `brv search`) when they need narrow, on-demand lookups mid-task — see "Subagent BRV read access" below. **Spec-reviewer subagents do not get read access — the spec is the source of truth for that role.** **No subagent may call `brv curate` or any other state-changing `brv` command**: they have isolated context, so a direct write would fragment the architectural-memory record and bypass the pending-review surfacing. Insights surface in the implementer's DONE / DONE_WITH_CONCERNS report (including the new `## brv Queries Performed` section), in the reviewers' notes, and via the orchestrator's extraction → `architectural-memory` curate hand-off.

## When to Use

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**vs. Executing Plans (parallel session):**
- Same session (no context switch)
- Fresh subagent per task (no context pollution)
- Two-stage review after each task: spec compliance first, then code quality
- Faster iteration (no human-in-loop between tasks)

## The Process

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer subagent asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer subagent implements, tests, commits, self-reviews" [shape=box];
        "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [shape=box];
        "Spec reviewer subagent confirms code matches spec?" [shape=diamond];
        "Implementer subagent fixes spec gaps" [shape=box];
        "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [shape=box];
        "Code quality reviewer subagent approves?" [shape=diamond];
        "Implementer subagent fixes quality issues" [shape=box];
        "Mark task complete in TodoWrite" [shape=box];
    }

    "Read plan, extract all tasks with full text, note context,\nrecall prior context per task via architectural-memory,\ncreate TodoWrite" [shape=box];
    "Curate task insights via architectural-memory\n(orchestrator extracts from implementer + reviewer reports)" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Dispatch final code reviewer subagent for entire implementation" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Read plan, extract all tasks with full text, note context,\nrecall prior context per task via architectural-memory,\ncreate TodoWrite" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer subagent asks questions?";
    "Implementer subagent asks questions?" -> "Answer questions, provide context" [label="yes"];
    "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Implementer subagent asks questions?" -> "Implementer subagent implements, tests, commits, self-reviews" [label="no"];
    "Implementer subagent implements, tests, commits, self-reviews" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)";
    "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" -> "Spec reviewer subagent confirms code matches spec?";
    "Spec reviewer subagent confirms code matches spec?" -> "Implementer subagent fixes spec gaps" [label="no"];
    "Implementer subagent fixes spec gaps" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [label="re-review"];
    "Spec reviewer subagent confirms code matches spec?" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="yes"];
    "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" -> "Code quality reviewer subagent approves?";
    "Code quality reviewer subagent approves?" -> "Implementer subagent fixes quality issues" [label="no"];
    "Implementer subagent fixes quality issues" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="re-review"];
    "Code quality reviewer subagent approves?" -> "Mark task complete in TodoWrite" [label="yes"];
    "Mark task complete in TodoWrite" -> "Curate task insights via architectural-memory\n(orchestrator extracts from implementer + reviewer reports)";
    "Curate task insights via architectural-memory\n(orchestrator extracts from implementer + reviewer reports)" -> "More tasks remain?";
    "More tasks remain?" -> "Dispatch implementer subagent (./implementer-prompt.md)" [label="yes"];
    "More tasks remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];
    "Dispatch final code reviewer subagent for entire implementation" -> "Use superpowers:finishing-a-development-branch";
}
```

## Orchestrator-level architectural-memory hand-offs

This skill has two architectural-memory hand-offs, both at the orchestrator level. The subagent never calls `brv` — it has no continuity and cannot maintain the memory record.

**Before the per-task loop:** when extracting tasks from the plan, the orchestrator calls `architectural-memory` to recall prior context for each task's affected files / topic / domain area. The recall result is **injected into the dispatched subagent's prompt as context**, alongside the task text. The subagent receives prior decisions, established patterns, and module contracts as if they were always part of the plan; it does not need to know `brv` exists.

**After each task is marked complete:** the orchestrator reads the implementer's DONE / DONE_WITH_CONCERNS report and the spec/quality reviewers' notes, then extracts:
- **In-flight refinements** — anywhere the implementer reports "the plan said X but Y was actually true"
- **Discovered invariants** — constraints the implementer hit during work that weren't in the plan
- **Rejected alternatives** — paths the implementer considered and dropped (often surfaced in reviewer feedback)

The orchestrator hands these to `architectural-memory` for curation. If `architectural-memory` reports pending reviews, surface the task ids to the user before dispatching the next task — do not silently accumulate a long pending queue.

**If the implementer report has no surfaced insight** (clean run, plan matched reality, no surprises), skip the curate. Manufacturing refinements is the failure mode to watch for; an empty section is signal.

## Subagent BRV read access

Implementer, code-quality-reviewer, and final-reviewer subagents may issue `brv query "<text>"` (LLM-synthesized) and `brv search "<text>"` (BM25, cheaper) at any point during their task. Spec-reviewer subagents may NOT — their job is text comparison against the spec, and consulting `brv` invites scope creep into code-quality territory.

**The rule for granted subagents:**

1. **Check the orchestrator's injected context block first.** The orchestrator's pre-dispatch recall is session-state-backed and usually covers what you need. Query only when the injected block does not answer the question you have.
2. **Keep queries narrow.** One module, one pattern, one invariant. Broader "how does this system work?" questions are still `NEEDS_CONTEXT` escalations.
3. **Never write.** No `brv curate`, no `brv review *`, no other state-changing command. Writes flow through the orchestrator via `architectural-memory`.
4. **Log every query in the report.** The implementer's and code-quality-reviewer's reports each include a `## brv Queries Performed` section (see prompt templates). This is how the orchestrator sees what was retrieved and decides whether anything should be curated.

**Why the orchestrator still recalls.** The orchestrator's per-task recall stays mandatory. It is backed by session continuity (full plan view, prior brainstorm context, cross-task knowledge) — subagent recall is not. Subagent queries are additive, not a replacement.

## Model Selection

Use the least powerful model that can handle each role to conserve cost and increase speed.

**Mechanical implementation tasks** (isolated functions, clear specs, 1-2 files): use a fast, cheap model. Most implementation tasks are mechanical when the plan is well-specified.

**Integration and judgment tasks** (multi-file coordination, pattern matching, debugging): use a standard model.

**Architecture, design, and review tasks**: use the most capable available model.

**Task complexity signals:**
- Touches 1-2 files with a complete spec → cheap model
- Touches multiple files with integration concerns → standard model
- Requires design judgment or broad codebase understanding → most capable model

## Handling Implementer Status

Implementer subagents report one of four statuses. Handle each appropriately:

**DONE:** Proceed to spec compliance review.

**DONE_WITH_CONCERNS:** The implementer completed the work but flagged doubts. Read the concerns before proceeding. If the concerns are about correctness or scope, address them before review. If they're observations (e.g., "this file is getting large"), note them and proceed to review.

**NEEDS_CONTEXT:** The implementer needs information that wasn't provided. Provide the missing context and re-dispatch.

**BLOCKED:** The implementer cannot complete the task. Assess the blocker:
1. If it's a context problem, provide more context and re-dispatch with the same model
2. If the task requires more reasoning, re-dispatch with a more capable model
3. If the task is too large, break it into smaller pieces
4. If the plan itself is wrong, escalate to the human

**Never** ignore an escalation or force the same model to retry without changes. If the implementer said it's stuck, something needs to change.

## Prompt Templates

- `./implementer-prompt.md` - Dispatch implementer subagent
- `./spec-reviewer-prompt.md` - Dispatch spec compliance reviewer subagent
- `./code-quality-reviewer-prompt.md` - Dispatch code quality reviewer subagent

## Example Workflow

```
You: I'm using Subagent-Driven Development to execute this plan.

[Read plan file once: docs/superpowers/plans/feature-plan.md]
[Extract all 5 tasks with full text and context]
[Recall prior context per task via architectural-memory — capture the recall output to inject into each subagent's prompt]
[Create TodoWrite with all tasks]

Task 1: Hook installation script

[Get Task 1 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: "Before I begin - should the hook be installed at user or system level?"

You: "User level (~/.config/superpowers/hooks/)"

Implementer: "Got it. Implementing now..."
[Mid-task] Implementer ran `brv search "hook install pattern"` — returned `hooks/install-hook.sh` as the canonical install layout; followed it.
[Later] Implementer:
  - Implemented install-hook command
  - Added tests, 5/5 passing
  - Self-review: Found I missed --force flag, added it
  - Committed
  - brv Queries Performed: 1 (hook install pattern → followed canonical layout)

[Dispatch spec compliance reviewer]
Spec reviewer: ✅ Spec compliant - all requirements met, nothing extra

[Get git SHAs, dispatch code quality reviewer]
Code reviewer: Strengths: Good test coverage, clean. Issues: None. Approved.

[Mark Task 1 complete]

[Implementer's report had no surfaced refinement — plan matched reality. Skip curate for this task.]

Task 2: Recovery modes

[Get Task 2 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: [No questions, proceeds]
Implementer:
  - Added verify/repair modes
  - 8/8 tests passing
  - Self-review: All good
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ❌ Issues:
  - Missing: Progress reporting (spec says "report every 100 items")
  - Extra: Added --json flag (not requested)

[Implementer fixes issues]
Implementer: Removed --json flag, added progress reporting

[Spec reviewer reviews again]
Spec reviewer: ✅ Spec compliant now

[Dispatch code quality reviewer]
Code reviewer: Strengths: Solid. Issues (Important): Magic number (100)

[Implementer fixes]
Implementer: Extracted PROGRESS_INTERVAL constant

[Code reviewer reviews again]
Code reviewer: ✅ Approved

[Mark Task 2 complete]

[Implementer report flagged the magic-number → constant refactor and the spec reviewer flagged a missing progress invariant.
 Orchestrator hands both to architectural-memory for curation.
 architectural-memory reports 1 pending review; surface task id to user before dispatching Task 3.]

...

[After all tasks]
[Dispatch final code-reviewer]
Final reviewer: All requirements met, ready to merge

Done!
```

## Advantages

**vs. Manual execution:**
- Subagents follow TDD naturally
- Fresh context per task (no confusion)
- Parallel-safe (subagents don't interfere)
- Subagent can ask questions (before AND during work)

**vs. Executing Plans:**
- Same session (no handoff)
- Continuous progress (no waiting)
- Review checkpoints automatic

**Efficiency gains:**
- No file reading overhead (controller provides full text)
- Controller curates exactly what context is needed
- Subagent gets complete information upfront
- Questions surfaced before work begins (not after)

**Quality gates:**
- Self-review catches issues before handoff
- Two-stage review: spec compliance, then code quality
- Review loops ensure fixes actually work
- Spec compliance prevents over/under-building
- Code quality ensures implementation is well-built

**Cost:**
- More subagent invocations (implementer + 2 reviewers per task)
- Controller does more prep work (extracting all tasks upfront)
- Review loops add iterations
- But catches issues early (cheaper than debugging later)

## Red Flags

**Never:**
- Start implementation on main/master branch without explicit user consent
- Skip reviews (spec compliance OR code quality)
- Proceed with unfixed issues
- Dispatch multiple implementation subagents in parallel (conflicts)
- Make subagent read plan file (provide full text instead)
- Skip scene-setting context (subagent needs to understand where task fits)
- Ignore subagent questions (answer before letting them proceed)
- Accept "close enough" on spec compliance (spec reviewer found issues = not done)
- Skip review loops (reviewer found issues = implementer fixes = review again)
- Let implementer self-review replace actual review (both are needed)
- **Start code quality review before spec compliance is ✅** (wrong order)
- Move to next task while either review has open issues
- **Let subagents call `brv curate` (or any other state-changing `brv` command) directly** — curate is an orchestrator-level concern; subagents have isolated context and a direct write would fragment the architectural-memory record and bypass the pending-review surfacing. Read-only `brv query` and `brv search` from implementer / code-quality-reviewer / final-reviewer subagents ARE permitted — see "Subagent BRV read access".
- **Let the spec-reviewer subagent call `brv` at all** — its job is text comparison against the spec, not pattern judgment; brv access blurs the two-stage review boundary
- Manufacture in-flight refinements when the implementer's report had nothing surprising — empty is signal, not a gap to fill

**If subagent asks questions:**
- Answer clearly and completely
- Provide additional context if needed
- Don't rush them into implementation

**If reviewer finds issues:**
- Implementer (same subagent) fixes them
- Reviewer reviews again
- Repeat until approved
- Don't skip the re-review

**If subagent fails task:**
- Dispatch fix subagent with specific instructions
- Don't try to fix manually (context pollution)

## Integration

**Required workflow skills:**
- **superpowers:using-git-worktrees** - REQUIRED: Set up isolated workspace before starting
- **superpowers:writing-plans** - Creates the plan this skill executes
- **superpowers:requesting-code-review** - Code review template for reviewer subagents
- **superpowers:finishing-a-development-branch** - Complete development after all tasks
- **superpowers:architectural-memory** - Orchestrator-level recall before each dispatch and curate after each task completes (subagents do not invoke this skill)

**Subagents should use:**
- **superpowers:test-driven-development** - Subagents follow TDD for each task

**Alternative workflow:**
- **superpowers:executing-plans** - Use for parallel session instead of same-session execution
