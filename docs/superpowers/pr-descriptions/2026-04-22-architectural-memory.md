# PR: Architectural Memory via ByteRover

**Target:** internal fork / team branch only. **Do not submit to `obra/superpowers` upstream** — see "Is this change appropriate for the core library?" below.

**Branch:** `feat/memory-layer-integration`
**Spec:** [`docs/superpowers/specs/2026-04-22-architectural-memory-design.md`](../specs/2026-04-22-architectural-memory-design.md)
**Plan:** [`docs/superpowers/plans/2026-04-22-architectural-memory.md`](../plans/2026-04-22-architectural-memory.md)

---

## What problem are you trying to solve?

Our team has tacit architectural knowledge that doesn't survive sessions or onboarding. Senior engineers hold mental models — module boundaries, invariants, "why it's done this way" — that are not in code comments, not in git history (polluted by refactor commits), and not in ADRs (which drift and go stale). Juniors who onboard by reviewing agent-generated code never exercise the debugging-and-internalizing loop that built the seniors' intuitions in the first place. We want to capture the senior's articulations as a side effect of normal work, not via a separate "docs session," and give juniors a place to read what the team has built up.

Concrete failure mode this addresses: starting a task with `"add rate limiting to the login endpoint"` today produces a session that restarts from zero — the agent has no memory that we already have a `rateLimiter.ts`, that internal callers bypass via a shared-secret header, or why that shape exists. Decisions made in that session evaporate when the context window closes.

## What does this PR change?

Adds a local Claude Code workflow that threads `brv curate` (byterover CLI) through brainstorming, end-of-brainstorm, implementation, and task-completion: an `architectural-memory` skill (`.claude/skills/architectural-memory/SKILL.md`), a `/seed-architecture` slash command (`.claude/commands/seed-architecture.md`), hooks in `.claude/settings.json`, and a team setup README. The skill shapes agent questioning toward eliciting tacit knowledge during brainstorming and produces a decision note (Context / Choice / Alternatives Rejected / Invariants Preserved / In-flight Refinements) before the plan is written.

## Is this change appropriate for the core library?

**No.** This is explicitly local-only and should not go to the core repo.

Per this repo's `CLAUDE.md`:
- "Skills, hooks, or configuration that only benefit a specific project, team, domain, or workflow do not belong in core. Publish these as a separate plugin."
- "PRs that add optional or required dependencies on third-party projects will not be accepted..."

Per the design spec for this change (`docs/superpowers/specs/2026-04-22-architectural-memory-design.md`, line 142):
> "V1 is local to this user and their team. Not intended for upstream contribution to superpowers core — CLAUDE.md rules out third-party dependencies and domain-specific skills; byterover-cli and this workflow both qualify."

This PR is against our internal fork / team branch only. It should never be opened against `obra/superpowers` upstream.

## What alternatives did you consider?

- **ADR files in-repo.** Drift over time; become retroactive justification rather than captured reasoning; the template cost makes people skip them for small decisions. Rejected as primary substrate.
- **Prose docs (`ARCHITECTURE.md`, `docs/architecture/`).** Go stale; are whiteboard-level; rarely describe invariants at the granularity where they're needed. Kept as an *import source* for seeding, not as the primary substrate.
- **Git log archaeology.** Polluted by refactor/rename commits, merge noise, and AI-generated messages. Bad signal-to-noise.
- **Dedicated "learning mode" session.** Rejected as separate overhead — we wove the Feynman loop into normal brainstorm/implement cycles so the cost is paid while the knowledge is fresh.
- **No memory layer; rely on context window.** Current state; the failure mode this PR addresses.

## Does this PR contain multiple unrelated changes?

No. Single feature (the architectural-memory workflow). 8 commits (Tasks 0–9 in `docs/superpowers/plans/2026-04-22-architectural-memory.md`), all scoped to this workflow.

## Existing PRs

- [ ] I have reviewed all open AND closed PRs for duplicates or prior art — **not applicable; this is against an internal fork, not upstream.** If re-scoped as a standalone plugin, a duplicate-check against existing plugins should happen first.
- Related PRs: none (internal branch only).

## Environment tested

| Harness           | Harness version   | Model    | Model version/ID   |
|-------------------|-------------------|----------|--------------------|
| Claude Code (CLI) | 2.1.118           | Opus 4.7 | `claude-opus-4-7`  |

Environment is where this was **built**, not where it's been functionally validated end-to-end — see Evaluation below.

## Evaluation

- **Initial prompt:** "I want to brainstorm about a memory layer which I prefer here is using byterover as a memory layer for storing all the decision making of the agent... We really want to build the mental model about codebase for our user."
- **Eval sessions run AFTER the change:** **zero.** Tasks 10 (`/seed-architecture` smoke test in a scratch project) and 11 (end-to-end brainstorm → decision note → curate smoke test) were in the plan and skipped per decision during implementation.
- **Outcomes before/after:** Not measured. This PR ships the discipline line; whether the workflow actually produces better mental-model retention for teammates is untested.

**Known non-functional pieces (logged as carryforwards during Task 8/9 review, not yet fixed):**
1. `brv query --limit 3` in `settings.json` — `--limit` is not a flag the installed `brv` CLI accepts. Command exits non-zero; `|| true` suppresses; **no prior context is actually injected.**
2. `$CLAUDE_USER_PROMPT` env var referenced by the hook is not populated by Claude Code (prompts are passed via stdin JSON). Even if flag #1 were fixed, the query string would be empty.
3. `.claude/` is listed in `.gitignore`. All files in this PR were force-added. Teammates pulling the branch will not see them without either removing the gitignore entry or running `git add -f` after clone.
4. README describes "a hook runs `brv query` in the background and injects prior context" — accurate to the plan, inaccurate to the shipped behavior because of #1 and #2.
5. Smaller polish items from Task 7/8/9 code-quality reviews (N=0 blockquote in `/seed-architecture` Step 4; no file-size guardrail on `brv curate -f` imports; ambiguous "per machine vs. per codebase" in README prerequisites).

## Rigor

- [ ] Used `superpowers:writing-skills` + adversarial pressure testing — **no.** The skill content was written against the design spec via `superpowers:writing-plans` + `superpowers:subagent-driven-development`; it has not been adversarially pressure-tested in real sessions.
- [ ] Tested adversarially, not just happy path — **no.** Not tested in a session at all (see Evaluation).
- [x] Did not modify carefully-tuned superpowers core content — correct; this PR only adds files under `.claude/` and `docs/superpowers/`, does not touch any core skill.

## Human review

- [ ] Human has reviewed the complete proposed diff — **pending your review.** Recommend running `git log --oneline <base>..HEAD` and `git diff <base>..HEAD` before merging anywhere.
