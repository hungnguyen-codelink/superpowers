---
name: architectural-memory
description: Use at the start of any development work that may touch architectural surface. Shapes brainstorming toward eliciting the user's tacit mental model, produces a pre-implementation decision note per task, captures in-flight refinements during implementation, and curates all of it to byterover (brv). Active through the full brainstorm → plan → implement cycle.
---

# Architectural Memory

## Purpose

This skill turns the normal brainstorm → plan → implement cycle into a **two-way teaching loop** that accumulates as a living architectural memory in byterover.

- **Brainstorm = human teaches agent.** Your job is to surface the human's tacit mental model by asking questions that force articulation — the Feynman technique. Silent, correct-sounding drafts defeat the purpose; provoke the human to correct you.
- **Implementation = agent teaches human.** Make your decision reasoning explicit. Alternatives considered, invariants preserved, moments where reality contradicted the plan — all visible, not buried.
- **byterover is the substrate.** Both directions accumulate there via `brv curate`. Juniors read what has been curated; seniors curate by correcting your drafts.

`brv curate` fires at every step where new knowledge emerges: during brainstorm when the user articulates context, at end of brainstorm for the decision note, during implementation when in-flight refinements surface, at task completion for the finalized note. Not only at the end.

## Before brainstorming — check prior context

A `UserPromptSubmit` hook runs `brv query` against the user's prompt and injects the top results into your session *before you see the prompt*. Assume this has happened. If you notice no injected context and the topic could plausibly touch architectural surface, run `brv query` yourself against the key terms of the prompt — do not restart from zero when memory exists.

When you see injected prior context:

- **Start from it, do not repeat it back as your own discovery.** The team already figured this out.
- **Use it to sharpen your first clarifying question.** If prior context says "rate limiting lives in `rateLimiter.ts`, invariant: internal calls bypass," your first question is *"Is this change meant to extend `rateLimiter.ts`, or is it the moment to revisit the internal-bypass invariant?"* — not *"Where does rate limiting live?"*
- **Treat prior context as potentially stale.** If the user contradicts a byterover entry, the user wins; flag the entry for review via `brv review` or direct correction during curation at end of brainstorm.

## During brainstorming — elicit, do not just answer

Your questions shape the session. Shape them toward **elicitation** — making the user articulate what they already know implicitly — not mere fact-gathering.

### How to shape elicitation questions

- **Ask "why," not just "what."** *"Why are internal calls exempt from rate limiting?"* beats *"Are internal calls rate-limited?"* The first forces articulation of rationale; the second gets a yes/no.
- **Push on tacit assumptions.** If the user drops a claim like *"we always use httpOnly cookies,"* ask *"Always? Is that a rule, a convention, or an accident of how `authMiddleware.ts` was written?"* The gap between *rule* and *convention* is often where the real mental model lives.
- **Invite correction by drafting plausibly-wrong.** When you restate the user's system, do it with a minor but specific distortion and ask *"Is that right?"* If the user corrects you, the correction is the capture. If they say "yes" without pushing back, either your distortion was too subtle or they are rubber-stamping — try harder.
- **Name the gap when you hit one.** If the user trails off on *"...it works like that for historical reasons, I think..."* — that is a Feynman moment. Say so: *"Sounds like this is a gap worth naming. Is the invariant here that it must stay this way, or is this a candidate to change when we next touch it?"*

### Curate as you go

When the user articulates a durable fact — a domain rule, an invariant, a module-level contract, a rejected alternative with reasoning — stage it for curation **immediately**, don't wait for the end:

```bash
brv curate "Internal service-to-service calls bypass rate limiting. Enforced in rateLimiter.ts at line ~45 via a header check. Decision reasoning: external abuse is the threat model; internal RPCs are trusted. Source: user articulation during brainstorm for <topic>." -f src/middleware/rateLimiter.ts
```

Use a **type hint** at the start of the curate text so byterover categorizes consistently: `"architectural invariant — <name>"`, `"domain rule — <name>"`, `"module context — <name>"`, `"rejected alternative — <name>"`. If the curate output reports pending reviews, note the task id and surface it to the user; do not silently approve.

Multiple articulations per brainstorm are normal. Curate each one as it is stated — not in a batch at the end — because the source of the articulation (which question provoked it) is lost once the conversation moves on.

## End of brainstorming — produce the decision note

At end of brainstorming, alongside the spec produced by the brainstorming skill, produce a **decision note** using the exact template below. The decision note is written **before** the plan, not after implementation. A post-hoc note becomes retroactive justification — the ADR failure mode this system exists to avoid.

Save to: `docs/superpowers/specs/YYYY-MM-DD-<topic>-decision.md` (mirror the spec's path; swap `design` for `decision`).

### Template

Copy this shape exactly. Do not omit sections — if a section has nothing, write `None.` rather than deleting it. Empty sections are signal; absent sections look like you forgot.

```markdown
# Decision Note — <topic>

**Date:** YYYY-MM-DD
**Spec:** <relative link to the design spec>

## Context
<What we know going in. What the user taught during brainstorming. What prior byterover context was relevant. 3–8 sentences.>

## Choice
<What we are doing. One paragraph, specific.>

## Alternatives Rejected
<At least one entry. Each entry: what, why rejected. One line per alternative is fine.>

## Invariants Preserved
<At least one entry. What must remain true after this change. Be specific — "auth still works" is too vague; "the httpOnly-cookie-only rule from authMiddleware.ts still holds" is useful.>

## In-flight Refinements
<Populated during implementation (see "During implementation" section of this skill). Leave empty or write "None yet." until implementation starts.>
```

### After writing the note

1. Show the full note to the user and ask for corrections.
2. Apply corrections.
3. Curate the finalized note:

```bash
brv curate "decision note for <topic>: <one-sentence summary>. Choice: <brief>. Invariants preserved: <brief>. Alternatives rejected: <brief>." -f docs/superpowers/specs/YYYY-MM-DD-<topic>-decision.md
```

4. If `brv curate` reports pending reviews, run `brv review pending` and surface the task id to the user. Do **not** auto-approve — the gate is the point.

## During implementation — capture in-flight refinements

The decision note from end-of-brainstorming **stays open** through implementation. Plans are never 100% correct. The moments where reality contradicts or extends the plan are where a junior actually learns — *"here is what we thought; here is what turned out to be true; here is what we chose and why."*

### When to append to "In-flight Refinements"

Pause and append **before continuing to code** whenever one of these happens:

- The plan assumed an interface/invariant/constraint that turns out to be different in reality.
- You discovered a better approach than the one specified in the plan.
- You uncovered a new invariant the plan did not state.
- You encountered an edge case the plan did not anticipate.
- A seemingly small refactor turned out to change something architecturally visible.

If implementation just runs through the plan with no surprises, leave the section empty or write `None.` — do not manufacture refinements.

### What each entry looks like

Each entry is 3–5 short lines. Template:

```markdown
### <date/time> — <one-line title>
- **Plan assumed:** <what the plan or spec expected>
- **Turned out:** <what was actually true>
- **Chose:** <what you did>
- **Why:** <reason for the choice>
```

### Curate discovered invariants immediately

If the refinement reveals an **invariant** the team did not have written down, curate it separately the moment it is found — do not wait for task end. This is high-value architectural memory; losing it to a forgotten note is the failure mode.

```bash
brv curate "architectural invariant — <name>: <description>. Source: discovered during implementation of <topic>. See also: decision note docs/superpowers/specs/YYYY-MM-DD-<topic>-decision.md." -f <path to relevant code>
```

If `brv curate` reports a pending review for this entry, note the task id; surface it to the user when the task completes so they can review along with the finalized note.

## Task completion — quality rubric and curate

A `Stop` hook fires at task completion and triggers this flow. If the hook did not fire (e.g. the user manually stopped), run this flow yourself before declaring the task done.

### 1. Finalize the decision note

Re-read the note end-to-end. Reconcile contradictions between the pre-plan reasoning and the In-flight Refinements — sometimes a refinement invalidates an original Invariant Preserved entry; when it does, update the Invariants section and mention the change in the refinement. This reconciliation is the most learning-rich moment of the task; do not skip it.

### 2. Run the quality rubric

Check the finalized decision note against these four questions. Answer each honestly — do not self-rubber-stamp.

1. **Does the note answer a *why*, not just a *what*?** If Context and Choice read like a diff summary, the note fails.
2. **Does Alternatives Rejected have at least one entry with reasoning?** "None considered" is almost always a lie; dig until you find what you almost did instead.
3. **Does Invariants Preserved have at least one entry?** Every architectural change either preserves or violates invariants. If you cannot name any, the change is larger than you think — or your mental model is thinner than you think.
4. **If the plan deviated during implementation, does In-flight Refinements have entries?** A clean In-flight Refinements section after a messy implementation is a red flag; either you forgot to capture, or you silently changed the plan.

If any check fails, **flag the failing check(s) to the user** and ask them to pick: revise the note, curate it anyway with the failure acknowledged, or drop the note entirely.

### 3. Curate the finalized note

Once the rubric passes (or the user has explicitly chosen to curate despite a failure):

```bash
brv curate "decision note (finalized) for <topic>: <summary>. Final invariants: <brief>. Alternatives rejected: <brief>. Key refinements during implementation: <brief or 'none'>." -f docs/superpowers/specs/YYYY-MM-DD-<topic>-decision.md
```

If `brv curate` reports pending reviews, run `brv review pending` and surface the task id(s) to the user — along with any pending reviews from mid-task curations earlier in the session. Do not auto-approve.

### 4. Surface the review queue, one last time

Before handing back to the user, run:

```bash
brv review pending
```

and surface the result. The user should leave the session knowing exactly what is queued for their approval.

## Trivial-task skip

For tasks with **no architectural surface** — typo fixes, formatting-only changes, dependency-version bumps with no behavior change, renaming a local variable — producing a decision note is overhead without signal. The note is skippable *only* in these cases.

Skipping must be an **explicit** act, not a silent default. When you skip, write the following line in place of the decision note and commit it alongside the code change:

```
No decision note — <reason>, no architectural surface touched.
```

Example: `No decision note — rename local var for clarity, no architectural surface touched.`

Examples of tasks that are **not** skippable even if they feel small:
- Changing a function signature (touches interfaces).
- Adding a config flag (touches behavior surface).
- Updating a library to a new major version (behavior may have shifted).
- Refactoring that moves code across module boundaries (touches module boundaries — the whole point).

When in doubt, write the note. A low-signal note is cheaper than a missed invariant.

## Interacting with brv

Byterover's CLI is `brv`. The commands this skill uses:

- `brv query "<text>"` — retrieve relevant context. Uses an LLM to synthesize. Hook runs this automatically before every prompt.
- `brv search "<text>"` — BM25 retrieval, no LLM, cheaper. Use when you want file paths to read rather than a synthesized answer.
- `brv curate "<text>" [-f <file>...]` — store knowledge. Always include a type hint at the start of the text so byterover categorizes consistently. Max 5 `-f` flags per command.
- `brv review pending` / `brv review approve <taskId>` / `brv review reject <taskId>` — handle high-impact curations that require human approval. Never auto-approve; always surface the task id to the user.
- `brv locations -f json` — inspect the project's byterover state (paths, active, initialized).

### Read access for subagents

This skill remains the **single source of truth for the brv WRITE surface** — no inline `brv curate` or `brv review *` appears in any other skill. Reads, however, are now permitted directly from implementer, code-quality-reviewer, and final-reviewer subagents (see `subagent-driven-development/SKILL.md` → "Subagent BRV read access"). Subagent reads do not route through this skill — they are stateless one-shot lookups that surface in the subagent's report; the orchestrator's curate hand-off (still owned by this skill) is the only place writes happen.

### Categorization is byterover's job, not yours

Do not prescribe the physical layout of `.brv/context-tree/`. `brv curate` uses an LLM to route entries. To keep routing consistent, use **type hints** at the start of the curate text:

- `"decision note for <topic>: ..."` — end-of-brainstorm or end-of-task notes
- `"architectural invariant — <name>: ..."` — invariants discovered or articulated
- `"architectural pattern — <name>: ..."` — paved-path code patterns
- `"module context — <name>: ..."` — knowledge about a specific module
- `"domain rule — <name>: ..."` — business-logic rules
- `"rejected alternative — <name>: ..."` — things considered and dropped, with reasoning

To inspect what byterover has on a topic, use `brv query` (synthesized) or `brv search` (raw file hits). Do not `ls .brv/context-tree/` — the structure is an implementation detail.

### When an error occurs

Follow the troubleshooting table in the `byterover` skill. The common cases:

- `"Not authenticated"` → `brv login` (only needed for remote sync; most commands do not require it).
- `"No provider connected"` → `brv providers connect byterover`.
- `"Token has expired"` → `brv login` again.

Show the user the error and the suggested fix; do not silently retry with different parameters.
