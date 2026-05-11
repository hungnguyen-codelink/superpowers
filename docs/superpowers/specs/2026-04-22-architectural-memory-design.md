# Architectural Memory via ByteRover — Design

**Status:** Draft
**Date:** 2026-04-22
**Scope:** Local workflow. Not intended for upstream contribution to superpowers core.

## Summary

A local set of Claude Code skills, a slash command, and hooks that turns the normal brainstorm → plan → implement cycle into a two-way teaching loop, using ByteRover as the persistent architectural memory substrate. The system helps a team build and maintain a shared mental model of its codebase by:

1. Forcing humans to articulate tacit understanding during brainstorming (human teaches agent).
2. Forcing the agent to make decision reasoning explicit during implementation (agent teaches human).

Byterover accumulates both directions. Juniors onboard by reading what the team has built up. Seniors stay in the driver's seat because their articulation is the main signal the system captures.

## Audience

- **Juniors onboarding** to the codebase — primary consumers of the accumulated memory.
- **Seniors who own the architecture** — primary curators; their corrections of agent drafts are the Feynman mechanism that makes tacit knowledge explicit.

## Principles

1. **Architecture is the primary artifact, not code or git log.** Git logs drift and get polluted on teams; accumulated decision archives turn into archaeology. The living architecture in byterover is the signal.
2. **Teaching is woven into normal work, not a separate session.** Brainstorm = human teaches agent. Implementation = agent teaches human. No dedicated "learning mode."
3. **The Feynman loop is the mechanism.** The senior's mental model is mostly tacit. Articulating it (during brainstorm) and correcting the agent's wrong drafts (during seed, review, and audit) is how the model becomes explicit. A silent, correct agent draft defeats the purpose — wrongness is a feature when it provokes articulation.

## Core loop

A typical task:

1. **Pre-brainstorm.** The user submits their request normally (e.g. *"add rate limiting to the login endpoint"*) — they do nothing special. Before the agent processes the prompt, a `UserPromptSubmit` hook intercepts it, runs `brv query` against the topic, and injects the results into the session alongside the original message. The agent therefore sees the prompt *plus* any prior byterover context about the topic. Pre-brainstorm is entirely mechanical and invisible to the user. Day one this returns little; week four it returns the team's accumulated model — so the agent's first clarifying question is on the inside track of prior decisions (*"rate limiter currently lives in `rateLimiter.ts` — extend it or replace it?"*) instead of restarting from zero.
2. **Brainstorm (human teaches agent).** The `architectural-memory` skill shapes the agent's questions toward *elicitation*: finding gaps in the human's mental model, asking "why," pushing on tacit assumptions. Articulations are staged for curation.
3. **End of brainstorm — two artifacts.** The spec (existing superpowers flow, unchanged in shape) and a **decision note** (Context / Choice / Alternatives rejected / Invariants preserved). The decision note is written *before* the plan, not after implementation. A post-hoc note becomes retroactive justification — the ADR failure mode.
4. **Curation gate.** `brv curate` processes staged context and the decision note. High-impact entries queue in `brv review pending`; the human approves explicitly via `brv review approve`. Friction here is the point — silent approval collapses the Feynman loop.
5. **Plan phase (writing-plans, unchanged).** The plan consumes the decision note's *Invariants preserved* as explicit constraints the plan must satisfy.
6. **Implementation with in-flight decision capture.** The decision note stays open through implementation. Whenever reality contradicts or extends the plan — a wrong assumption, a better approach discovered, a new invariant uncovered, an interface that differs — the agent appends to an **In-flight refinements** section of the note *before* continuing to code. The skill trains the agent to notice these moments; hooks cannot enforce judgment.
7. **Task completion — quality gate + curation.** A `Stop` hook prompts the agent to run the decision note through a quality rubric (see Review Mechanisms). If it passes, the finalized note is curated to byterover via `brv curate`. If it fails, the agent flags the failure and asks the user: revise, curate anyway, or drop.

### Trivial-task skip

For tasks with no architectural surface (typo fix, formatting change), the decision note is skippable. Skipping must be *explicit*: the agent writes a zero-entry line — `No decision note — <reason>, no architectural surface touched` — so skipping is a visible act, not a silent default.

## Components

### A. `/seed-architecture` slash command

One-off bootstrap. Fills the gap that byterover has no codebase-scanning `/init`.

**Does:**
- Imports existing prose — `README.md`, `CLAUDE.md`, `AGENTS.md`, `ARCHITECTURE.md`, `docs/`, `adr/`, `rfcs/` — into byterover via `brv curate` with clear type hints so byterover categorizes them correctly.
- Scaffolds a system map from package manifests (`package.json`, `pyproject.toml`, `go.mod`), top-level directories, and detected entry points. Drafts it.
- Identifies 3–5 repeated code patterns (middleware shapes, handler conventions, test layout). Drafts them.
- Presents drafts to the human **as hypotheses to correct, not facts to accept.** Drafts are framed as potentially wrong in specific ways — wrongness provokes correction, and the correction is the actual mental model entering the system.
- On human correction, curates the corrected version via `brv curate`.

**Does not:**
- Attempt to capture every module, every invariant, every decision. That's the job of the ongoing workflow — seed is whiteboard-level only.
- Clobber existing context tree content. Idempotent: if byterover already has a system map entry, prompts before proceeding.

### B. `architectural-memory` skill

Always-active behavior-shaping skill. Loaded at the start of significant work via a `UserPromptSubmit` hook injecting a reminder (same pattern `using-superpowers` uses).

Skill content covers:
- How to shape brainstorming questions toward elicitation (not just fact-gathering).
- How to construct a decision note (fixed template, below).
- How to notice in-flight decision moments during implementation and append to the note.
- How to run the quality rubric on the note at task end.
- How to interact with `brv query`, `brv curate`, and `brv review` cleanly.

Existing superpowers skills (`brainstorming`, `writing-plans`, `executing-plans`) are **unchanged**. This skill runs alongside them, shaping agent behavior in each phase.

### C. Hooks in `settings.json`

Hooks provide trigger guarantees. They do not shape reasoning.

- **`UserPromptSubmit` — context injection:** runs `brv query` against the user's prompt (top 3 results, concise), injects into session. Fires on every prompt — false positives are cheap, false negatives hurt onboarding.
- **`UserPromptSubmit` — skill reminder:** injects a brief reminder that the `architectural-memory` skill is active so the agent loads it.
- **`Stop` — task completion:** prompts the agent to finalize the decision note, run the quality rubric, curate on pass.

### D. Decision note template

Fixed shape. Lives in `docs/superpowers/specs/YYYY-MM-DD-<topic>-decision.md` alongside the spec. Also curated to byterover via `brv curate` with type hint `"decision note for <topic>"`.

```markdown
# Decision Note — <topic>

**Date:** YYYY-MM-DD
**Spec:** <link to spec>

## Context
<What we know going in. What the user taught during brainstorming. What prior byterover context was relevant.>

## Choice
<What we are doing.>

## Alternatives Rejected
<What we considered and rejected, with reasoning. At least one entry.>

## Invariants Preserved
<What must remain true after this change. At least one entry.>

## In-flight Refinements
<Populated during implementation. Each entry: what the plan assumed, what turned out to be true, what was chosen, why.>
```

### E. `/architect-review` slash command — Phase 2

Periodic audit command. **Not built in V1**; stubbed in the spec for reference.

Intended behavior: weekly or on-demand, lists recent curations (`brv curate view --since 1w`) and decision notes, samples entries, cross-references against current code for drift, surfaces contradictions, produces a report (entries added / potentially stale / contradictory / low-signal). Human reviews and prunes.

V1 rationale for deferral: without accumulated memory there is nothing meaningful to audit. Ship the discipline line first; add the audit line once the memory is populated enough to need it.

## Review Mechanisms

### (a) Per-task quality gate — V1 required

Triggered by the `Stop` hook at step 7, before curation. The `architectural-memory` skill runs the decision note through this rubric:

- Does the note answer a *why*, not just a *what*?
- Does **Alternatives Rejected** have at least one entry with reasoning?
- Does **Invariants Preserved** have at least one entry?
- If the plan deviated during implementation, does **In-flight Refinements** exist?

On failure, the agent flags the failing check(s) and asks the user: revise, curate anyway, or drop. This is the discipline line — it fires every task.

### (b) Periodic architecture audit — V1 deferred

The `/architect-review` command described above. Phase 2.

## ByteRover Integration

- **Physical layout is owned by ByteRover, not this design.** `brv curate` uses an LLM to categorize entries into the context tree. This design does **not** prescribe folder structure.
- **Content conventions instead of path prescription.** Decision notes follow a fixed template. Curation text includes a type hint (e.g. `"decision note for <topic>"`, `"architectural pattern — <name>"`, `"module context — <name>"`) so byterover routes entries consistently.
- **Trust byterover's categorization.** Inspect with `brv locations`, `brv search`, and `brv query` rather than reasoning about paths.
- **Use byterover's review workflow as the gate.** High-impact curations land in `brv review pending` and require explicit `brv review approve`. This is the technical gate against rubber-stamping.
- **Use byterover's version control (`brv vc`).** The context tree gets history for free. Team sync is optional (`brv vc push`/`pull`); V1 does not require it.

## Scope

- V1 is **local to this user and their team.** Not intended for upstream contribution to superpowers core — CLAUDE.md rules out third-party dependencies and domain-specific skills; byterover-cli and this workflow both qualify.
- Distribution: skill file in `.claude/skills/architectural-memory/SKILL.md`, command file in `.claude/commands/seed-architecture.md`, hooks in `.claude/settings.json` (or user-level equivalent).
- Prerequisite: `npm install -g byterover-cli`, then `brv providers connect byterover` once.

## Risks and mitigations

1. **Rubber-stamping via `brv review`.** The largest risk. Humans approve curations without reading; the Feynman loop collapses into agent-generated slop. Mitigation: high-impact flag is explicit; skill tells the agent to mark entries it is uncertain about so the human is pulled toward those. The remaining risk is cultural, not technical.
2. **Seed drift.** `/seed-architecture` captures a wrong baseline and everything builds on it. Mitigation: drafts are framed as hypotheses to correct; skill biases drafts toward plausibly-wrong to provoke correction rather than polished-right to invite approval.
3. **Skip-creep.** "Skippable for trivial tasks" becomes always-skipped. Mitigation: the explicit zero-entry commit line makes skipping a visible act. If a phase-2 `/architect-review` shows skips dominating, revisit skip criteria.
4. **Hook fatigue.** Every prompt triggering `brv query` pollutes the session. Mitigation: cap injected context at top-3 concise results. Revisit if users turn hooks off.
5. **Plan deviation judgment.** Agent must notice "reality contradicted the plan" moments; hooks cannot enforce this. Mitigation: the skill trains for it; per-task quality gate catches cases where In-flight Refinements is suspiciously clean given a large implementation.

## Open questions (resolved during plan phase)

- Exact content of the `architectural-memory` skill's instructions for each phase — requires iteration once tested against real sessions.
- Exact wording of the quality rubric prompt at step 7 — needs to be firm but not punishing.
- Prompt shape for `/seed-architecture` — balance between "scan everything" and "scan enough to provoke useful correction."
- How to concisely summarize `brv query` results for injection (raw vs. synthesized).