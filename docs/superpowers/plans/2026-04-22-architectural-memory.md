# Architectural Memory Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a local Claude Code workflow that turns the brainstorm → plan → implement cycle into a two-way teaching loop backed by byterover, consisting of (1) an always-active `architectural-memory` skill, (2) a `/seed-architecture` slash command, (3) hooks that guarantee `brv query`/`brv curate` triggering.

**Architecture:** Three artifacts collaborate — the **skill** carries behavior-shaping instructions (how to elicit mental model, how to produce decision notes, how to notice in-flight refinements, how to run the quality rubric); **hooks** guarantee triggers that don't require judgment (`brv query` before every prompt, finalize-and-curate on task completion); the **slash command** seeds byterover from an existing codebase on first use. `brv curate` is threaded through every step where new knowledge emerges — during brainstorm (when the user articulates context), at end of brainstorm (decision note), during implementation (in-flight refinements), at task completion (finalized note).

**Tech Stack:** Claude Code skills (markdown + frontmatter), Claude Code slash commands (markdown), `.claude/settings.json` hooks schema, `byterover-cli` (`brv`) with the default ByteRover LLM provider.

**Spec:** [docs/superpowers/specs/2026-04-22-architectural-memory-design.md](../specs/2026-04-22-architectural-memory-design.md)

**Assumed prior knowledge for the implementer:** None about this codebase. Knows markdown and JSON. Does not need to know byterover's internals — `.claude/skills/byterover/SKILL.md` in this repo is the reference.

---

## File Structure

Files this plan creates:

- `.claude/skills/architectural-memory/SKILL.md` — the always-active behavior-shaping skill. Single file. Sections: Purpose, Before brainstorming, During brainstorming, End of brainstorming (decision note), During implementation, Task completion (quality rubric), Trivial-task skip, Interacting with `brv`.
- `.claude/commands/seed-architecture.md` — the `/seed-architecture` slash command. Single file.
- `.claude/settings.json` — Claude Code hooks for this project. Does not currently exist; will be created.
- `.claude/skills/architectural-memory/README.md` — one-page usage doc for the team.

Files this plan does NOT touch: the existing `.claude/skills/byterover/SKILL.md`, any file under `skills/` (the superpowers core skills), anything in `docs/` other than the plan and spec.

---

## Task 0: Prerequisites check and skill scaffolding

**Files:**
- Create: `.claude/skills/architectural-memory/SKILL.md`

- [ ] **Step 1: Verify `brv` is installed and a provider is connected**

Run:
```bash
brv --version && brv status
```

Expected: version string prints; `brv status` shows a connected provider (ByteRover is fine — no API key needed). If `brv` is not installed, run `npm install -g byterover-cli`. If no provider is connected, run `brv providers connect byterover`. Do not proceed until both checks pass.

- [ ] **Step 2: Create the skill directory**

Run:
```bash
mkdir -p .claude/skills/architectural-memory
```

Expected: directory exists and is empty.

- [ ] **Step 3: Create `SKILL.md` with frontmatter + section headings only**

Write the following to `.claude/skills/architectural-memory/SKILL.md` exactly:

```markdown
---
name: architectural-memory
description: Use at the start of any development work that may touch architectural surface. Shapes brainstorming toward eliciting the user's tacit mental model, produces a pre-implementation decision note per task, captures in-flight refinements during implementation, and curates all of it to byterover (brv). Active through the full brainstorm → plan → implement cycle.
---

# Architectural Memory

## Purpose

<!-- filled in Task 1 -->

## Before brainstorming — check prior context

<!-- filled in Task 1 -->

## During brainstorming — elicit, do not just answer

<!-- filled in Task 2 -->

## End of brainstorming — produce the decision note

<!-- filled in Task 3 -->

## During implementation — capture in-flight refinements

<!-- filled in Task 4 -->

## Task completion — quality rubric and curate

<!-- filled in Task 5 -->

## Trivial-task skip

<!-- filled in Task 6 -->

## Interacting with brv

<!-- filled in Task 6 -->
```

- [ ] **Step 4: Validate the frontmatter**

Run:
```bash
head -5 .claude/skills/architectural-memory/SKILL.md
```

Expected: the first five lines are `---` / `name: architectural-memory` / `description: ...` / `---` / empty line. No typos, no missing delimiters. Skills with broken frontmatter silently fail to load.

- [ ] **Step 5: Commit**

Run:
```bash
git add .claude/skills/architectural-memory/SKILL.md
git commit -m "scaffold architectural-memory skill"
```

---

## Task 1: Write Purpose and "Before brainstorming" sections

**Files:**
- Modify: `.claude/skills/architectural-memory/SKILL.md`

- [ ] **Step 1: Replace the Purpose placeholder**

Replace `## Purpose` section's placeholder comment with this exact content:

```markdown
## Purpose

This skill turns the normal brainstorm → plan → implement cycle into a **two-way teaching loop** that accumulates as a living architectural memory in byterover.

- **Brainstorm = human teaches agent.** Your job is to surface the human's tacit mental model by asking questions that force articulation — the Feynman technique. Silent, correct-sounding drafts defeat the purpose; provoke the human to correct you.
- **Implementation = agent teaches human.** Make your decision reasoning explicit. Alternatives considered, invariants preserved, moments where reality contradicted the plan — all visible, not buried.
- **byterover is the substrate.** Both directions accumulate there via `brv curate`. Juniors read what has been curated; seniors curate by correcting your drafts.

`brv curate` fires at every step where new knowledge emerges: during brainstorm when the user articulates context, at end of brainstorm for the decision note, during implementation when in-flight refinements surface, at task completion for the finalized note. Not only at the end.
```

- [ ] **Step 2: Replace the "Before brainstorming" placeholder**

Replace `## Before brainstorming — check prior context` section's placeholder with:

```markdown
## Before brainstorming — check prior context

A `UserPromptSubmit` hook runs `brv query` against the user's prompt and injects the top results into your session *before you see the prompt*. Assume this has happened. If you notice no injected context and the topic could plausibly touch architectural surface, run `brv query` yourself against the key terms of the prompt — do not restart from zero when memory exists.

When you see injected prior context:

- **Start from it, do not repeat it back as your own discovery.** The team already figured this out.
- **Use it to sharpen your first clarifying question.** If prior context says "rate limiting lives in `rateLimiter.ts`, invariant: internal calls bypass," your first question is *"Is this change meant to extend `rateLimiter.ts`, or is it the moment to revisit the internal-bypass invariant?"* — not *"Where does rate limiting live?"*
- **Treat prior context as potentially stale.** If the user contradicts a byterover entry, the user wins; flag the entry for review via `brv review` or direct correction during curation at end of brainstorm.
```

- [ ] **Step 3: Verify the file still parses**

Run:
```bash
head -5 .claude/skills/architectural-memory/SKILL.md && echo "---" && grep -c "^## " .claude/skills/architectural-memory/SKILL.md
```

Expected: frontmatter intact; `grep -c` returns `8` (eight `## ` section headings remain). If the count is off, a section header was broken.

- [ ] **Step 4: Commit**

```bash
git add .claude/skills/architectural-memory/SKILL.md
git commit -m "skill: Purpose and Before-brainstorming sections"
```

---

## Task 2: Write "During brainstorming" section

**Files:**
- Modify: `.claude/skills/architectural-memory/SKILL.md`

- [ ] **Step 1: Replace the "During brainstorming" placeholder**

Replace `## During brainstorming — elicit, do not just answer` section's placeholder with:

```markdown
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
```

- [ ] **Step 2: Verify the file**

```bash
grep -c "^## " .claude/skills/architectural-memory/SKILL.md
```

Expected: `8`.

- [ ] **Step 3: Commit**

```bash
git add .claude/skills/architectural-memory/SKILL.md
git commit -m "skill: During-brainstorming elicitation guidance"
```

---

## Task 3: Write "End of brainstorming — decision note" section

**Files:**
- Modify: `.claude/skills/architectural-memory/SKILL.md`

- [ ] **Step 1: Replace the "End of brainstorming" placeholder**

Replace `## End of brainstorming — produce the decision note` section's placeholder with:

```markdown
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
```

- [ ] **Step 2: Verify the file**

```bash
grep -c "^## " .claude/skills/architectural-memory/SKILL.md
```

Expected: `8`.

- [ ] **Step 3: Commit**

```bash
git add .claude/skills/architectural-memory/SKILL.md
git commit -m "skill: End-of-brainstorming decision note section"
```

---

## Task 4: Write "During implementation" section

**Files:**
- Modify: `.claude/skills/architectural-memory/SKILL.md`

- [ ] **Step 1: Replace the "During implementation" placeholder**

Replace `## During implementation — capture in-flight refinements` section's placeholder with:

```markdown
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
```

- [ ] **Step 2: Verify the file**

```bash
grep -c "^## " .claude/skills/architectural-memory/SKILL.md
```

Expected: `8`.

- [ ] **Step 3: Commit**

```bash
git add .claude/skills/architectural-memory/SKILL.md
git commit -m "skill: During-implementation in-flight refinements"
```

---

## Task 5: Write "Task completion — quality rubric and curate" section

**Files:**
- Modify: `.claude/skills/architectural-memory/SKILL.md`

- [ ] **Step 1: Replace the "Task completion" placeholder**

Replace `## Task completion — quality rubric and curate` section's placeholder with:

```markdown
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
```

- [ ] **Step 2: Verify the file**

```bash
grep -c "^## " .claude/skills/architectural-memory/SKILL.md
```

Expected: `8`.

- [ ] **Step 3: Commit**

```bash
git add .claude/skills/architectural-memory/SKILL.md
git commit -m "skill: Task-completion quality rubric and curate"
```

---

## Task 6: Write "Trivial-task skip" and "Interacting with brv" sections

**Files:**
- Modify: `.claude/skills/architectural-memory/SKILL.md`

- [ ] **Step 1: Replace the "Trivial-task skip" placeholder**

Replace `## Trivial-task skip` section's placeholder with:

```markdown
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
```

- [ ] **Step 2: Replace the "Interacting with brv" placeholder**

Replace `## Interacting with brv` section's placeholder with:

```markdown
## Interacting with brv

Byterover's CLI is `brv`. The commands this skill uses:

- `brv query "<text>"` — retrieve relevant context. Uses an LLM to synthesize. Hook runs this automatically before every prompt.
- `brv search "<text>"` — BM25 retrieval, no LLM, cheaper. Use when you want file paths to read rather than a synthesized answer.
- `brv curate "<text>" [-f <file>...]` — store knowledge. Always include a type hint at the start of the text so byterover categorizes consistently. Max 5 `-f` flags per command.
- `brv review pending` / `brv review approve <taskId>` / `brv review reject <taskId>` — handle high-impact curations that require human approval. Never auto-approve; always surface the task id to the user.
- `brv locations -f json` — inspect the project's byterover state (paths, active, initialized).

### Categorization is byterover's job, not yours

Do not prescribe the physical layout of `.brv/context-tree/`. `brv curate` uses an LLM to route entries. To keep routing consistent, use **type hints** at the start of the curate text:

- `"decision note for <topic>: ..."` — end-of-brainstorm or end-of-task notes
- `"architectural invariant — <name>: ..."` — invariants discovered or articulated
- `"architectural pattern — <name>: ..."` — paved-path code patterns
- `"module context — <name>: ..."` — knowledge about a specific module
- `"domain rule — <name>: ..."` — business-logic rules
- `"rejected alternative — <topic>: ..."` — things considered and dropped, with reasoning

To inspect what byterover has on a topic, use `brv query` (synthesized) or `brv search` (raw file hits). Do not `ls .brv/context-tree/` — the structure is an implementation detail.

### When an error occurs

Follow the troubleshooting table in `.claude/skills/byterover/SKILL.md`. The common cases:

- `"Not authenticated"` → `brv login` (only needed for remote sync; most commands do not require it).
- `"No provider connected"` → `brv providers connect byterover`.
- `"Token has expired"` → `brv login` again.

Show the user the error and the suggested fix; do not silently retry with different parameters.
```

- [ ] **Step 3: Verify the file end-to-end**

```bash
grep -c "^## " .claude/skills/architectural-memory/SKILL.md && wc -l .claude/skills/architectural-memory/SKILL.md
```

Expected: `8` sections; line count roughly 200–260.

- [ ] **Step 4: Verify no placeholders remain**

```bash
grep -n "filled in Task" .claude/skills/architectural-memory/SKILL.md
```

Expected: no output. If any `<!-- filled in Task N -->` comment remains, a section was missed.

- [ ] **Step 5: Commit**

```bash
git add .claude/skills/architectural-memory/SKILL.md
git commit -m "skill: Trivial-task skip and brv-interaction sections"
```

---

## Task 7: Create the `/seed-architecture` slash command

**Files:**
- Create: `.claude/commands/seed-architecture.md`

- [ ] **Step 1: Create the commands directory**

```bash
mkdir -p .claude/commands
```

- [ ] **Step 2: Write the slash command**

Write the following to `.claude/commands/seed-architecture.md` exactly:

```markdown
---
description: One-off bootstrap of byterover's context tree for the current codebase. Imports existing prose, scaffolds a system map, and identifies paved-path patterns — presenting all drafts as hypotheses for the human to correct.
---

# /seed-architecture

You are bootstrapping byterover's architectural memory for a codebase that already exists. The user is likely a senior or the most-informed person on this codebase. Juniors will read what this seed produces; **the value of the seed is the human's corrections of your drafts, not the drafts themselves.**

## Idempotency check (do this first)

Run `brv query "system map"` and `brv query "architectural overview"`. If either returns a substantial result (not just "no entries"), **stop and ask the user** whether to proceed. Proceeding will add to existing entries via `brv curate`; it will not clobber, but redundant entries dilute the signal.

If the user confirms or the queries return nothing, continue.

## Step 1 — Import existing prose, verbatim

Look for these files in the project root and `docs/`:

- `README.md`
- `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`
- `ARCHITECTURE.md`, `ARCHITECTURE/`
- `adr/`, `adrs/`, `decisions/`
- `rfcs/`, `rfc/`
- `docs/architecture/`, `docs/architecture.md`

For each file found, run:

```bash
brv curate "imported prose from <relative path>: <one-line summary>" -f <relative path>
```

Use type hint `"imported prose from <path>"` so byterover keeps these distinct from your drafts. Do up to 5 files per `brv curate` call (the `-f` limit); split into multiple calls if needed.

Report to the user: "Imported N files: <list>." Do not proceed until the import step completes cleanly.

## Step 2 — Scaffold a system map (draft)

Read, in this order:
1. Package manifest: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` (whichever exists).
2. Top-level directories (depth 1).
3. Likely entry points: `main.*`, `index.*`, `app.*`, `cmd/*/main.go`, `src/main.*`.

Draft a system map as a markdown document with this structure:

```markdown
# System Map (DRAFT — for correction)

## Tech Stack
<from manifest>

## Top-level structure
<tree-style list of top-level dirs with a one-line guess of each dir's purpose>

## Entry points
<list of detected entry points with a one-line guess>

## Dependency direction (hypothesis)
<one paragraph guess: "X depends on Y and Z; W appears standalone">

## Known unknowns
<list of things you could not infer from the scan — at least 3 items>
```

**Deliberately frame at least one guess as plausibly wrong.** Example: if `src/services/` contains 10 subdirectories you cannot distinguish, say *"I guess `src/services/billing` depends on `src/services/auth` for the user context, but I am not sure — is that right?"* Do not polish this draft. Polished drafts invite approval; wrong drafts invite correction.

Show the draft to the user and ask: *"Which of these is wrong? Which is roughly right but missing the real reason? What am I missing entirely?"*

Iterate with the user until the map reflects their actual mental model. Then curate:

```bash
brv curate "system map for <project name>: <one-sentence summary>. Tech stack: <brief>. Main modules and their roles: <brief>. Dependency direction: <brief>. Source: /seed-architecture with corrections from <user>." -f <path to draft if saved, or omit>
```

## Step 3 — Identify paved-path patterns (drafts)

Scan the codebase for 3–5 **repeated patterns** — not one-offs, things that appear across many files. Examples to look for:

- Middleware or decorator conventions (auth middleware, request logger, rate limit).
- API handler shape (request parsing → validation → business logic → response).
- Test layout (fixtures, setup/teardown conventions).
- Error handling shape.
- Data-access patterns (repository, DAO, ORM usage).

For each pattern, produce a short draft:

```markdown
## Pattern: <name>
- **Where it appears:** <3 example file paths>
- **Shape:** <pseudocode or snippet, 5–10 lines>
- **When to use:** <guess>
- **Known exceptions:** <guess — or "none found">
```

Present all 3–5 drafts together and ask: *"Which of these is a real convention we expect new code to follow? Which is a historical accident I should not mislead a junior about? Which is wrong?"*

Iterate. Then curate one entry per confirmed pattern:

```bash
brv curate "architectural pattern — <name>: <description>. Used in: <file paths>. Shape: <brief>. When to use: <brief>. Source: /seed-architecture with corrections from <user>." -f <one example file>
```

## Step 4 — Explicitly mark what was NOT captured

Seed is whiteboard-level, not exhaustive. Tell the user, verbatim:

> Seed complete. This captured: (1) existing prose, (2) a corrected system map, (3) N paved-path patterns. It did NOT capture: per-module deep architecture, every invariant, every decision. Those will accumulate via the normal brainstorm → plan → implement flow. If you want a specific area seeded now, ask — otherwise byterover will grow from here.

## Step 5 — Surface pending reviews

Run `brv review pending` and surface the result. If there are high-impact items, tell the user: "The seed produced N high-impact curations queued for your review. Run `brv review approve <taskId>` or `brv review reject <taskId>` when ready."

## Anti-patterns to avoid during seed

- **Silent imports.** Do not `brv curate` files without reporting to the user what was imported.
- **Polished drafts.** Polished-looking drafts get approved without correction. Draft rough.
- **Scanning too deep.** Do not walk into every file and try to describe it. Top-level + entry points + pattern scan is the scope. Deep module knowledge accumulates via normal work.
- **Auto-approving `brv review pending`.** The review gate is the point.
```

- [ ] **Step 3: Validate the command frontmatter**

```bash
head -3 .claude/commands/seed-architecture.md
```

Expected: the first three lines are `---`, `description: ...`, `---`. Slash commands with malformed frontmatter do not appear in the `/` menu.

- [ ] **Step 4: Commit**

```bash
git add .claude/commands/seed-architecture.md
git commit -m "add /seed-architecture slash command"
```

---

## Task 8: Configure `.claude/settings.json` hooks

**Files:**
- Create: `.claude/settings.json`

- [ ] **Step 1: Confirm `.claude/settings.json` does not already exist**

```bash
ls .claude/settings.json 2>/dev/null && echo "EXISTS" || echo "does not exist — safe to create"
```

Expected: `does not exist — safe to create`. If the file already exists, stop and read it — the engineer must merge hooks into the existing config rather than overwriting. This plan assumes fresh creation; if that assumption is false, abort and re-plan the hooks task.

- [ ] **Step 2: Write the hooks file**

Write the following to `.claude/settings.json` exactly. `$CLAUDE_USER_PROMPT` is the canonical env var Claude Code exposes to `UserPromptSubmit` hook commands; if it does not exist in the current Claude Code version, check the documented hooks schema and adjust the variable name — but the shape of the config stays the same.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "brv query \"$CLAUDE_USER_PROMPT\" --limit 3 2>/dev/null | sed 's/^/[byterover prior context] /' || true"
          },
          {
            "type": "command",
            "command": "echo 'Reminder: architectural-memory skill is active for this session. At brainstorm end, produce a decision note; during implementation, capture in-flight refinements; at task completion, run the quality rubric and curate.'"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Task complete. The architectural-memory skill should now: (1) finalize the decision note, (2) run the quality rubric, (3) curate via brv, (4) run brv review pending and surface the queue. If the decision note was skipped because the task had no architectural surface, the commit should already include the No-decision-note line.'"
          }
        ]
      }
    ]
  }
}
```

- [ ] **Step 3: Validate the JSON parses**

```bash
python3 -c "import json; json.load(open('.claude/settings.json')); print('ok')"
```

Expected: `ok`. If a JSON error prints, fix the syntax before continuing — a broken settings.json disables Claude Code hooks silently.

- [ ] **Step 4: Smoke-test the `brv query` command directly**

```bash
brv query "rate limiting" --limit 3
```

Expected: either a synthesized answer or a "no relevant entries" message — the important thing is exit code 0 and no crash. If the command errors (missing provider, etc.), fix that before relying on the hook.

- [ ] **Step 5: Commit**

```bash
git add .claude/settings.json
git commit -m "add settings.json hooks for brv query/curate triggers"
```

---

## Task 9: Write the team README

**Files:**
- Create: `.claude/skills/architectural-memory/README.md`

- [ ] **Step 1: Write the README**

Write the following to `.claude/skills/architectural-memory/README.md` exactly:

```markdown
# architectural-memory — team setup and usage

A local Claude Code workflow that captures the team's tacit architectural knowledge into byterover as a natural side effect of brainstorming and implementation. Juniors read what accumulates; seniors curate by correcting the agent's drafts.

See `docs/superpowers/specs/2026-04-22-architectural-memory-design.md` for the design rationale.

## Prerequisites

One-time per machine:

```bash
npm install -g byterover-cli
brv providers connect byterover   # free, no API key needed
```

Verify: `brv status` should show a connected provider.

## What's installed

- `.claude/skills/architectural-memory/SKILL.md` — the always-active skill
- `.claude/commands/seed-architecture.md` — the `/seed-architecture` slash command
- `.claude/settings.json` — hooks that trigger `brv query` on every prompt and remind the agent to curate at task completion

## First-time use

Run once per codebase:

```
/seed-architecture
```

This bootstraps byterover with (a) any existing prose in the repo, (b) a corrected system map, (c) 3–5 paved-path patterns. **The value is your corrections of the agent's drafts, not the drafts themselves** — engage, do not rubber-stamp.

## Ongoing use

Just work normally. The skill is always active. On every task:

1. You submit your request. A hook runs `brv query` in the background and injects prior context.
2. The agent brainstorms with you, asking "why" questions that force you to articulate tacit knowledge. Articulations are curated as they happen.
3. At end of brainstorm, a **decision note** is produced alongside the spec. You review and correct; it is curated to byterover.
4. During implementation, the agent captures in-flight refinements (plan assumption → what turned out to be true → choice) as they surface.
5. At task completion, the agent runs a quality rubric on the decision note and curates the finalized version. `brv review pending` surfaces anything queued for your approval.

## Handling `brv review pending`

High-impact curations queue for explicit approval. Approving silently breaks the Feynman loop; read each one before running `brv review approve <taskId>`. Rejecting is fine — the agent learned something about your standards.

## When to skip the decision note

Only for tasks with no architectural surface: typo fix, formatting-only, local variable rename. The agent must write `No decision note — <reason>, no architectural surface touched.` in place of the note. Silent skipping is the failure mode to watch for.

## Phase 2 (not in V1)

- `/architect-review` — weekly audit command. Lists recent curations, flags drift between byterover entries and current code, surfaces contradictions. Deferred until enough memory has accumulated to audit.
```

- [ ] **Step 2: Commit**

```bash
git add .claude/skills/architectural-memory/README.md
git commit -m "add team README for architectural-memory"
```

---

## Task 10: Smoke test — `/seed-architecture` in a scratch project

This task is a manual validation. Document what happens; do not ship a permanent test artifact.

- [ ] **Step 1: Create a scratch project**

```bash
mkdir -p /tmp/arch-mem-smoke/src/middleware /tmp/arch-mem-smoke/docs
cd /tmp/arch-mem-smoke
git init -q
cat > README.md <<'EOF'
# Sample Service

A sample HTTP service. Auth uses JWT in httpOnly cookies, rate limiting per-IP for external callers, internal service-to-service calls bypass rate limiting via a shared-secret header.
EOF
cat > src/middleware/rateLimiter.ts <<'EOF'
// Per-IP rate limiter. Bypasses internal callers if X-Internal-Secret matches.
export function rateLimit(req, res, next) { /* ... */ }
EOF
cat > package.json <<'EOF'
{ "name": "sample", "version": "0.1.0", "dependencies": { "express": "^4" } }
EOF
git add -A && git commit -q -m "scratch"
```

- [ ] **Step 2: Open Claude Code in this scratch directory and run `/seed-architecture`**

Launch Claude Code in `/tmp/arch-mem-smoke`. Run `/seed-architecture`. Observe:

1. The idempotency check runs `brv query "system map"` — should return "no entries" or similar.
2. The import step finds `README.md` and calls `brv curate` on it. The agent reports what was imported.
3. The system map draft mentions `src/middleware`, identifies Express as the stack, guesses dependencies, and flags known unknowns.
4. The draft is deliberately rough — at least one guess framed as possibly wrong.
5. The agent invites you to correct; correct something obviously (e.g., specify what `rateLimiter.ts` actually does).
6. After correction, the agent curates via `brv curate` with a type hint.
7. Pattern detection finds at most 1 pattern (the scratch is tiny) or reports "not enough repetition to identify paved-path patterns."
8. The agent surfaces `brv review pending` at the end.

- [ ] **Step 3: Verify byterover has entries for this scratch project**

```bash
cd /tmp/arch-mem-smoke
brv query "what do we know about rate limiting?"
```

Expected: returns content that includes the user's correction from step 2, not just the imported README text. If it only returns the README, the correction was not curated — bug in the slash command's Step 2.

- [ ] **Step 4: Document the observations and any adjustments needed**

In the plan's working directory (not `/tmp/arch-mem-smoke`), append a short note to `.claude/skills/architectural-memory/README.md` under a new section `## Smoke test notes (initial)` capturing anything that needed adjustment. If no adjustments were needed, write `Initial smoke test passed on <date>; no adjustments.`

- [ ] **Step 5: Commit**

```bash
cd <project root>
git add .claude/skills/architectural-memory/README.md
git commit -m "smoke: /seed-architecture initial validation"
```

---

## Task 11: Smoke test — end-to-end task flow

This task validates the full brainstorm → plan → implement cycle in a real session. It also catches mismatches between the hook config and the skill's expectations.

- [ ] **Step 1: Pick a genuinely-trivial real change in this repo**

Example candidates: tightening one sentence in a superpowers doc; adding a comment to one helper. Must be truly trivial (expected outcome: the decision note is **skipped** with the zero-entry line). This tests the skip path; Step 2 tests the full path.

- [ ] **Step 2: Open Claude Code and submit the request**

Observe:

1. The `UserPromptSubmit` hook fires. Prior context from `brv query` appears in the injected hook output (or "no entries" if byterover is empty for this topic).
2. The skill reminder from the second `UserPromptSubmit` hook command also appears.
3. The agent brainstorms briefly. Given the triviality, it should recognize this has no architectural surface.
4. The agent writes the `No decision note — <reason>, no architectural surface touched.` line in the commit or in a dedicated location, explicitly marking the skip.
5. Implementation proceeds; no In-flight Refinements.
6. `Stop` hook fires at completion. The agent runs `brv review pending` and reports the (likely empty) queue.

- [ ] **Step 3: Pick a real non-trivial task and run the full path**

Example: adding a new helper function to an existing skill, or a small enhancement to one of the superpowers commands. This should exercise brainstorm-with-elicitation, decision note creation, curate-as-you-go during brainstorm, and final quality rubric.

Observe:

1. Brainstorm asks "why" questions that push on tacit assumptions.
2. At least one `brv curate` call fires during brainstorming when you articulate a durable fact.
3. A decision note is produced with all five sections populated (In-flight Refinements may be empty initially).
4. The note is curated at end of brainstorm.
5. If implementation deviates at all from the plan, the agent pauses and appends to In-flight Refinements **before continuing to code**.
6. At task end, the agent runs the four-check quality rubric and reports pass/fail for each.
7. The finalized note is curated; `brv review pending` is surfaced.

- [ ] **Step 4: Inspect byterover's final state**

```bash
brv query "what did we decide in the most recent task?"
brv query "invariants for <module you touched>"
brv curate view --since 1h --detail
```

Expected: The first query summarizes the decision note's Choice + Invariants. The second returns invariants you articulated or refined. The third shows each `brv curate` call made during the session.

- [ ] **Step 5: Document any drift between spec and reality**

If the actual behavior differed from the spec's Core Loop (steps 1–7), append notes to `.claude/skills/architectural-memory/README.md` under `## End-to-end smoke test notes` with specifics. Common mismatches to check:

- Hook env var name (`$CLAUDE_USER_PROMPT` vs actual) — adjust `settings.json`.
- Skill not auto-loading from the reminder — the description frontmatter may need to be sharper.
- `brv curate` LLM categorizing entries inconsistently — tighten the type hints.

Do not silently work around differences; capture them in the README so follow-up work is visible.

- [ ] **Step 6: Commit**

```bash
git add .claude/skills/architectural-memory/README.md
git commit -m "smoke: end-to-end task flow validation"
```

---

## Self-review checklist (run after all tasks pass)

- **Spec coverage:** every item in the spec's Core Loop (steps 1–7) is implemented by at least one task above. Every component in the spec's Components section (A–D for V1, E stubbed) is either built or explicitly marked as Phase 2.
- **Placeholder scan:** `grep -rn "TBD\|TODO\|FIXME\|<fill in\|placeholder" .claude/` returns only content that is itself a deliberate template placeholder inside the skill (e.g. `<topic>` in the decision note template). No engineering placeholders remain.
- **Type consistency:** type hints used in `brv curate` calls match between the skill, the slash command, and the README (`"decision note for ..."`, `"architectural pattern — ..."`, `"architectural invariant — ..."`, `"module context — ..."`, `"domain rule — ..."`, `"rejected alternative — ..."`, `"imported prose from ..."`).
- **Idempotency:** the `/seed-architecture` command has an explicit idempotency check before any curation.
- **Review gate:** every `brv curate` call site has a matching instruction to surface `brv review pending` rather than auto-approve.
- **Skip path:** the trivial-task skip has a concrete literal string for the commit line (`No decision note — <reason>, no architectural surface touched.`) — not a description of what the line should say.
