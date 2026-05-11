# Subagent BRV Read Access Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Grant read-only `brv` access (`brv query`, `brv search`) to implementer / code-quality-reviewer / final-reviewer subagents while keeping writes orchestrator-only. Make subagent queries observable to the orchestrator via a new `## brv Queries Performed` report section.

**Architecture:** Skill-content edits only — no code changes, no new hooks, no new scripts. The four files inside `skills/subagent-driven-development/` get widened to reflect the new read/write split; `skills/architectural-memory/SKILL.md` gets a one-line companion-skills update. Pattern follows the 2026-05-04 precedent: widen existing sections, do not rewrite. Each task touches one file and commits independently.

**Tech Stack:** Markdown skill content. No runtime changes.

**Spec:** [docs/superpowers/specs/2026-05-11-subagent-brv-read-access-design.md](../specs/2026-05-11-subagent-brv-read-access-design.md)
**Decision note:** [docs/superpowers/specs/2026-05-11-subagent-brv-read-access-decision.md](../specs/2026-05-11-subagent-brv-read-access-decision.md)

---

## File Structure

| File | Action | What it owns after this change |
|---|---|---|
| `skills/subagent-driven-development/SKILL.md` | Modify | Read/write split in Companion-skills note; new "Subagent BRV read access" section; Red Flags entry updated; example workflow shows one subagent query. |
| `skills/subagent-driven-development/implementer-prompt.md` | Modify | New "BRV Read Access" sub-section; new `## brv Queries Performed` block in Report Format. |
| `skills/subagent-driven-development/code-quality-reviewer-prompt.md` | Modify | New "BRV Read Access" addendum in the dispatch wrapper; reviewer instructed to report queries in its return. |
| `skills/subagent-driven-development/spec-reviewer-prompt.md` | Modify | One-line "do NOT consult brv" clarification, preserving its narrow text-comparison role. |
| `skills/architectural-memory/SKILL.md` | Modify | No-inline-brv invariant rewording — clarifies read access for subagents, write surface still single-sourced here. |

Tasks are ordered so each file lands as a self-contained commit. The first three tasks are the load-bearing ones; the last two are companion edits that keep the documentation consistent.

---

## Task 1: Update `subagent-driven-development/SKILL.md`

**Files:**
- Modify: `skills/subagent-driven-development/SKILL.md`

This task has three independent edits inside the same file: (a) the Companion-skills note, (b) a new "Subagent BRV read access" section inserted after the existing "Orchestrator-level architectural-memory hand-offs" section, (c) the Red Flags entry that currently forbids all `brv` calls from subagents, plus a small annotation in the example workflow.

- [ ] **Step 1: Verify the current Companion-skills note text**

Run: `sed -n '14p' skills/subagent-driven-development/SKILL.md`
Expected: a line starting with `**Companion skills:** ` and containing `**Subagents must not call `brv` directly**`.

- [ ] **Step 2: Replace the Companion-skills note with the read/write split**

Edit `skills/subagent-driven-development/SKILL.md`:

`old_string`:
```
**Companion skills:** `architectural-memory` (which delegates to `byterover`) stays active at the **orchestrator level** across this skill — the orchestrator queries for prior context before dispatching each task and curates insights after each task completes. **Subagents must not call `brv` directly**: they have isolated context and cannot maintain memory continuity, so any direct call would fragment the architectural-memory record. Insights surface in the implementer's DONE / DONE_WITH_CONCERNS report and in the reviewers' notes; the orchestrator extracts and hands them to `architectural-memory`.
```

`new_string`:
```
**Companion skills:** `architectural-memory` (which delegates to `byterover`) stays active at the **orchestrator level** across this skill — the orchestrator queries for prior context before dispatching each task and curates insights after each task completes. **Implementer, code-quality-reviewer, and final-reviewer subagents may issue read-only `brv` queries** (`brv query`, `brv search`) when they need narrow, on-demand lookups mid-task — see "Subagent BRV read access" below. **Spec-reviewer subagents do not get read access — the spec is the source of truth for that role.** **No subagent may call `brv curate` or any other state-changing `brv` command**: they have isolated context, so a direct write would fragment the architectural-memory record and bypass the pending-review surfacing. Insights surface in the implementer's DONE / DONE_WITH_CONCERNS report (including the new `## brv Queries Performed` section), in the reviewers' notes, and via the orchestrator's extraction → `architectural-memory` curate hand-off.
```

- [ ] **Step 3: Verify the Companion-skills note change**

Run: `grep -n "Implementer, code-quality-reviewer, and final-reviewer subagents may issue" skills/subagent-driven-development/SKILL.md`
Expected: one match, around line 14.

- [ ] **Step 4: Insert the new "Subagent BRV read access" section after the existing hand-offs section**

Edit `skills/subagent-driven-development/SKILL.md`:

`old_string`:
```
**If the implementer report has no surfaced insight** (clean run, plan matched reality, no surprises), skip the curate. Manufacturing refinements is the failure mode to watch for; an empty section is signal.

## Model Selection
```

`new_string`:
```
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
```

- [ ] **Step 5: Verify the new section is in place**

Run: `grep -n "## Subagent BRV read access" skills/subagent-driven-development/SKILL.md`
Expected: one match.

- [ ] **Step 6: Update the Red Flags entry that currently forbids all `brv` calls**

Edit `skills/subagent-driven-development/SKILL.md`:

`old_string`:
```
- **Let subagents call `brv` directly** — recall and curate are orchestrator-level concerns; subagents have isolated context and a direct call would fragment the architectural-memory record
```

`new_string`:
```
- **Let subagents call `brv curate` (or any other state-changing `brv` command) directly** — curate is an orchestrator-level concern; subagents have isolated context and a direct write would fragment the architectural-memory record and bypass the pending-review surfacing. Read-only `brv query` and `brv search` from implementer / code-quality-reviewer / final-reviewer subagents ARE permitted — see "Subagent BRV read access".
- **Let the spec-reviewer subagent call `brv` at all** — its job is text comparison against the spec, not pattern judgment; brv access blurs the two-stage review boundary
```

- [ ] **Step 7: Verify the Red Flags update**

Run: `grep -n "Let subagents call .brv curate." skills/subagent-driven-development/SKILL.md`
Expected: one match.
Run: `grep -n "Let the spec-reviewer subagent call .brv. at all" skills/subagent-driven-development/SKILL.md`
Expected: one match.

- [ ] **Step 8: Annotate the example workflow's Task 1 to show one subagent query**

The example currently shows Task 1's implementer reporting plain DONE. Insert a `brv query` annotation between "Implementer: 'Got it. Implementing now...'" and "[Later] Implementer:".

Edit `skills/subagent-driven-development/SKILL.md`:

`old_string`:
```
Implementer: "Got it. Implementing now..."
[Later] Implementer:
  - Implemented install-hook command
  - Added tests, 5/5 passing
  - Self-review: Found I missed --force flag, added it
  - Committed
```

`new_string`:
```
Implementer: "Got it. Implementing now..."
[Mid-task] Implementer ran `brv search "hook install pattern"` — returned `hooks/install-hook.sh` as the canonical install layout; followed it.
[Later] Implementer:
  - Implemented install-hook command
  - Added tests, 5/5 passing
  - Self-review: Found I missed --force flag, added it
  - Committed
  - brv Queries Performed: 1 (hook install pattern → followed canonical layout)
```

- [ ] **Step 9: Verify the example workflow annotation**

Run: `grep -n "brv search .hook install pattern." skills/subagent-driven-development/SKILL.md`
Expected: one match.

- [ ] **Step 10: Commit Task 1**

```bash
git add skills/subagent-driven-development/SKILL.md
git commit -m "subagent-driven-development: grant read-only brv to implementer/code-quality/final reviewers"
```

---

## Task 2: Update `subagent-driven-development/implementer-prompt.md`

**Files:**
- Modify: `skills/subagent-driven-development/implementer-prompt.md`

This task adds a "BRV Read Access" section to the implementer's instructions and a `## brv Queries Performed` block to the Report Format.

- [ ] **Step 1: Verify the current "Before You Begin" structure**

Run: `grep -n "## Before You Begin" skills/subagent-driven-development/implementer-prompt.md`
Expected: one match, around line 19.
Run: `grep -n "## Report Format" skills/subagent-driven-development/implementer-prompt.md`
Expected: one match, around line 100.

- [ ] **Step 2: Insert "BRV Read Access" section after "Before You Begin"**

Edit `skills/subagent-driven-development/implementer-prompt.md`:

`old_string`:
```
    **Ask them now.** Raise any concerns before starting work.

    ## Your Job
```

`new_string`:
```
    **Ask them now.** Raise any concerns before starting work.

    ## BRV Read Access

    You may run `brv query "<text>"` (LLM-synthesized) or `brv search "<text>"` (BM25,
    cheaper) at any point during your task. Use this for narrow, on-demand lookups:
    a specific module's contract, an established pattern, a curated invariant.

    Rules:
    - **Check the injected context block first.** Your orchestrator's recall covered
      what they thought you'd need. Query only when the injected block does not
      answer the question you actually have.
    - **Keep queries narrow.** One module, one pattern, one invariant per query.
      Broader "how does this system work?" questions are still NEEDS_CONTEXT
      escalations to the orchestrator.
    - **Never write to brv.** No `brv curate`, no `brv review *`, no other
      state-changing command. The orchestrator handles all writes. If your query
      surfaces something worth recording, log it in the `## brv Queries Performed`
      section of your report — the orchestrator extracts from there.
    - **Log every query you run.** Even queries that returned nothing relevant.
      The orchestrator uses this to see what you retrieved and to decide whether
      anything should be curated.

    For brv command syntax and type hints, see `superpowers:byterover`.

    ## Your Job
```

- [ ] **Step 3: Verify the new section is in place**

Run: `grep -n "## BRV Read Access" skills/subagent-driven-development/implementer-prompt.md`
Expected: one match.

- [ ] **Step 4: Add `## brv Queries Performed` to the Report Format**

Edit `skills/subagent-driven-development/implementer-prompt.md`:

`old_string`:
```
    ## Report Format

    When done, report:
    - **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
    - What you implemented (or what you attempted, if blocked)
    - What you tested and test results
    - Files changed
    - Self-review findings (if any)
    - Any issues or concerns
```

`new_string`:
```
    ## Report Format

    When done, report:
    - **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
    - What you implemented (or what you attempted, if blocked)
    - What you tested and test results
    - Files changed
    - Self-review findings (if any)
    - Any issues or concerns

    Followed by (always include, even when empty):

    ## brv Queries Performed

    - **Query:** "<the exact query text you ran>"
      **Found:** <one-line summary of what was relevant; or "nothing relevant">
    - ...

    (Or "None." if you did not query.)
```

- [ ] **Step 5: Verify the Report Format update**

Run: `grep -n "## brv Queries Performed" skills/subagent-driven-development/implementer-prompt.md`
Expected: one match.

- [ ] **Step 6: Commit Task 2**

```bash
git add skills/subagent-driven-development/implementer-prompt.md
git commit -m "implementer-prompt: add BRV read access section and queries-performed report block"
```

---

## Task 3: Update `subagent-driven-development/code-quality-reviewer-prompt.md`

**Files:**
- Modify: `skills/subagent-driven-development/code-quality-reviewer-prompt.md`

The code quality reviewer dispatches via the `superpowers:code-reviewer` template. The wrapper file is short; we add a "BRV Read Access" addendum that the reviewer applies on top of the standard code review, and an instruction to return `brv Queries Performed` alongside the standard return shape.

- [ ] **Step 1: Verify the current structure**

Run: `cat skills/subagent-driven-development/code-quality-reviewer-prompt.md | head -30`
Expected: ends with a line listing "Strengths, Issues (Critical/Important/Minor), Assessment".

- [ ] **Step 2: Insert BRV access addendum after "In addition to standard code quality concerns..."**

Edit `skills/subagent-driven-development/code-quality-reviewer-prompt.md`:

`old_string`:
```
**In addition to standard code quality concerns, the reviewer should check:**
- Does each file have one clear responsibility with a well-defined interface?
- Are units decomposed so they can be understood and tested independently?
- Is the implementation following the file structure from the plan?
- Did this implementation create new files that are already large, or significantly grow existing files? (Don't flag pre-existing file sizes — focus on what this change contributed.)

**Code reviewer returns:** Strengths, Issues (Critical/Important/Minor), Assessment
```

`new_string`:
```
**In addition to standard code quality concerns, the reviewer should check:**
- Does each file have one clear responsibility with a well-defined interface?
- Are units decomposed so they can be understood and tested independently?
- Is the implementation following the file structure from the plan?
- Did this implementation create new files that are already large, or significantly grow existing files? (Don't flag pre-existing file sizes — focus on what this change contributed.)
- Does the implementation follow curated architectural patterns? (Run `brv query` / `brv search` for the patterns relevant to the changed files. Read-only — do NOT `brv curate`.)

**BRV Read Access (reviewer):**

The reviewer may issue `brv query "<text>"` and `brv search "<text>"` at any point — for example, to check whether the change follows a curated pattern, respects a known invariant, or contradicts a prior decision note. Same rules as the implementer: check the injected context first, keep queries narrow, **never** `brv curate` or any state-changing command.

**Code reviewer returns:** Strengths, Issues (Critical/Important/Minor), Assessment, and a `## brv Queries Performed` section (same shape as the implementer's report: each query + one-line summary; or "None.").
```

- [ ] **Step 3: Verify the BRV addendum is in place**

Run: `grep -n "BRV Read Access (reviewer)" skills/subagent-driven-development/code-quality-reviewer-prompt.md`
Expected: one match.
Run: `grep -n "brv Queries Performed" skills/subagent-driven-development/code-quality-reviewer-prompt.md`
Expected: one match.

- [ ] **Step 4: Commit Task 3**

```bash
git add skills/subagent-driven-development/code-quality-reviewer-prompt.md
git commit -m "code-quality-reviewer-prompt: add BRV read access and queries-performed return block"
```

---

## Task 4: Update `subagent-driven-development/spec-reviewer-prompt.md`

**Files:**
- Modify: `skills/subagent-driven-development/spec-reviewer-prompt.md`

The spec reviewer is explicitly excluded from brv access. This task adds a one-line clarification so the agent knows not to drift into pattern judgment.

- [ ] **Step 1: Verify the current "Your Job" section**

Run: `grep -n "## Your Job" skills/subagent-driven-development/spec-reviewer-prompt.md`
Expected: one match.

- [ ] **Step 2: Insert the brv-exclusion line after the "DO NOT" / "DO" blocks**

Edit `skills/subagent-driven-development/spec-reviewer-prompt.md`:

`old_string`:
```
    **DO:**
    - Read the actual code they wrote
    - Compare actual implementation to requirements line by line
    - Check for missing pieces they claimed to implement
    - Look for extra features they didn't mention

    ## Your Job
```

`new_string`:
```
    **DO:**
    - Read the actual code they wrote
    - Compare actual implementation to requirements line by line
    - Check for missing pieces they claimed to implement
    - Look for extra features they didn't mention

    **DO NOT consult `brv`.** The spec text you were given is the source of truth
    for this review. Pattern judgment ("does this follow our curated conventions?")
    is the code-quality reviewer's job, not yours — staying out of `brv` keeps the
    two-stage review boundary clean.

    ## Your Job
```

- [ ] **Step 3: Verify the exclusion line is in place**

Run: `grep -n "DO NOT consult .brv." skills/subagent-driven-development/spec-reviewer-prompt.md`
Expected: one match.

- [ ] **Step 4: Commit Task 4**

```bash
git add skills/subagent-driven-development/spec-reviewer-prompt.md
git commit -m "spec-reviewer-prompt: explicitly exclude brv from spec compliance review"
```

---

## Task 5: Update `architectural-memory/SKILL.md` (companion-skills note)

**Files:**
- Modify: `skills/architectural-memory/SKILL.md`

The architectural-memory skill describes itself as the single source of truth for the brv surface. We need to clarify: it remains the single source of truth for the brv **WRITE** surface (curate, review). Reads from selected subagents are now permitted and do not route through this skill.

- [ ] **Step 1: Locate the right paragraph**

Run: `grep -n "single source of truth" skills/architectural-memory/SKILL.md`
Expected: zero or one matches (the exact phrase may not exist verbatim — find the closest equivalent claim about `brv` surface ownership).
Run: `grep -n "Categorization is byterover" skills/architectural-memory/SKILL.md`
Expected: one match — section header. The clarification can land near here, in the "Interacting with brv" section.

- [ ] **Step 2: Insert a "Read access for subagents" clarification under "Interacting with brv"**

Edit `skills/architectural-memory/SKILL.md`:

`old_string`:
```
## Interacting with brv

Byterover's CLI is `brv`. The commands this skill uses:

- `brv query "<text>"` — retrieve relevant context. Uses an LLM to synthesize. Hook runs this automatically before every prompt.
- `brv search "<text>"` — BM25 retrieval, no LLM, cheaper. Use when you want file paths to read rather than a synthesized answer.
- `brv curate "<text>" [-f <file>...]` — store knowledge. Always include a type hint at the start of the curate text so byterover categorizes consistently. Max 5 `-f` flags per command.
- `brv review pending` / `brv review approve <taskId>` / `brv review reject <taskId>` — handle high-impact curations that require human approval. Never auto-approve; always surface the task id to the user.
- `brv locations -f json` — inspect the project's byterover state (paths, active, initialized).
```

`new_string`:
```
## Interacting with brv

Byterover's CLI is `brv`. The commands this skill uses:

- `brv query "<text>"` — retrieve relevant context. Uses an LLM to synthesize. Hook runs this automatically before every prompt.
- `brv search "<text>"` — BM25 retrieval, no LLM, cheaper. Use when you want file paths to read rather than a synthesized answer.
- `brv curate "<text>" [-f <file>...]` — store knowledge. Always include a type hint at the start of the curate text so byterover categorizes consistently. Max 5 `-f` flags per command.
- `brv review pending` / `brv review approve <taskId>` / `brv review reject <taskId>` — handle high-impact curations that require human approval. Never auto-approve; always surface the task id to the user.
- `brv locations -f json` — inspect the project's byterover state (paths, active, initialized).

### Read access for subagents

This skill remains the **single source of truth for the brv WRITE surface** — no inline `brv curate` or `brv review *` appears in any other skill. Reads, however, are now permitted directly from implementer, code-quality-reviewer, and final-reviewer subagents (see `subagent-driven-development/SKILL.md` → "Subagent BRV read access"). Subagent reads do not route through this skill — they are stateless one-shot lookups that surface in the subagent's report; the orchestrator's curate hand-off (still owned by this skill) is the only place writes happen.
```

- [ ] **Step 3: Verify the clarification is in place**

Run: `grep -n "### Read access for subagents" skills/architectural-memory/SKILL.md`
Expected: one match.
Run: `grep -n "single source of truth for the brv WRITE surface" skills/architectural-memory/SKILL.md`
Expected: one match.

- [ ] **Step 4: Commit Task 5**

```bash
git add skills/architectural-memory/SKILL.md
git commit -m "architectural-memory: clarify single-source-of-truth applies to brv WRITE surface only"
```

---

## Task 6: End-to-end consistency check

**Files:**
- Read only: `skills/subagent-driven-development/SKILL.md`, `skills/subagent-driven-development/implementer-prompt.md`, `skills/subagent-driven-development/code-quality-reviewer-prompt.md`, `skills/subagent-driven-development/spec-reviewer-prompt.md`, `skills/architectural-memory/SKILL.md`

This task does not modify files. It walks through the design spec line by line and verifies the implementation matches. If a discrepancy is found, capture it as an in-flight refinement and fix.

- [ ] **Step 1: Re-read the spec's "Scope of skill changes" table**

Open: `docs/superpowers/specs/2026-05-11-subagent-brv-read-access-design.md`
Confirm the five edits described in the table all landed in Tasks 1–5.

- [ ] **Step 2: Verify the "no `brv` writes from subagents" invariant is enforced everywhere**

Run:
```bash
grep -RHn "brv curate" skills/subagent-driven-development/
grep -RHn "brv curate" skills/architectural-memory/
```
Expected: only mentions of `brv curate` should be in the **prohibition** form ("must NOT call `brv curate`", "no inline `brv curate`...", "do NOT `brv curate`"). No instruction or example that has a subagent actually running `brv curate`.

- [ ] **Step 3: Verify spec-reviewer is excluded everywhere**

Run:
```bash
grep -RHn "spec.reviewer\|spec-reviewer\|Spec reviewer" skills/subagent-driven-development/SKILL.md skills/subagent-driven-development/spec-reviewer-prompt.md
```
Expected: every mention of the spec reviewer in the brv-access context says it does NOT get access (or "the spec is the source of truth").

- [ ] **Step 4: Verify report-schema additions match**

Run:
```bash
grep -RHn "brv Queries Performed" skills/subagent-driven-development/
```
Expected: three matches — `SKILL.md` (Companion-skills note), `implementer-prompt.md` (Report Format), `code-quality-reviewer-prompt.md` (return shape). Zero matches in `spec-reviewer-prompt.md`.

- [ ] **Step 5: Adversarial read — pretend to be a fresh subagent reading these prompts**

Open `skills/subagent-driven-development/implementer-prompt.md` and read it cold. Ask:
- After reading this, would I know I can run `brv query`?
- Would I know I cannot run `brv curate`?
- Would I know to log queries in the report, even empty ones?

Do the same for `code-quality-reviewer-prompt.md` and `spec-reviewer-prompt.md`. If any answer is "no" or "ambiguous," capture as in-flight refinement and patch the wording.

- [ ] **Step 6: If any refinements were applied during Step 5, commit them**

```bash
# Only if Step 5 produced changes
git add <files-touched>
git commit -m "subagent-driven-development: tighten BRV access wording after adversarial read"
```

If Step 5 produced no changes, skip this step — empty is signal.

- [ ] **Step 7: Final summary commit annotation (no code, just a note)**

If the work is clean, stop here. The orchestrator will run the architectural-memory finalize/curate flow at task completion. No additional commit needed in this task.

---

## Self-Review (planner-side checklist)

After writing this plan, I checked it against the spec:

**Spec coverage:** All five files in the spec's "Scope of skill changes" table get edited (Tasks 1–5). The spec's invariants are surfaced as Red Flags / exclusion lines / consistency-check grep targets in Task 6. The spec's non-goals (parallel dispatch, executing-plans, NEEDS_CONTEXT widening) are deliberately untouched.

**Placeholder scan:** Every Edit step has concrete `old_string` and `new_string` blocks. Every grep command has an exact "expected" line. No "TBD" or "TODO" anywhere.

**Type consistency:** `## brv Queries Performed` appears with identical capitalization and punctuation in three places (SKILL.md companion-skills note, implementer-prompt.md report format, code-quality-reviewer-prompt.md return shape). The "implementer / code-quality-reviewer / final-reviewer" trio is consistent across SKILL.md companion-skills note, SKILL.md new section, and the new section's rules list.

No gaps found. Plan ready for execution.
