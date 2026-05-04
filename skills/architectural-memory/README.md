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

- `skills/architectural-memory/SKILL.md` — the always-active skill (loaded as `superpowers:architectural-memory`)
- `skills/byterover/SKILL.md` — the byterover CLI wrapper (loaded as `superpowers:byterover`)
- `commands/seed-architecture.md` — the `/seed-architecture` slash command
- `hooks/hooks.json` — `UserPromptSubmit` and `Stop` hooks that remind the agent to recall prior context, curate at task completion, and surface review-pending items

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
5. At task completion, the agent runs a quality rubric on the **decision note** and curates the finalized version. `brv review pending` surfaces anything queued for your approval.

## Handling `brv review pending`

High-impact curations queue for explicit approval. Approving silently breaks the Feynman loop; read each one before running `brv review approve <taskId>`. Rejecting is fine — the agent learned something about your standards.

## When to skip the decision note

Only for tasks with no architectural surface: typo fix, formatting-only, local variable rename. The agent must write `No decision note — <reason>, no architectural surface touched.` in place of the note. Silent skipping is the failure mode to watch for.

## Phase 2 (not in V1)

- `/architect-review` — weekly audit command. Lists recent curations, flags drift between byterover entries and current code, surfaces contradictions. Deferred until enough memory has accumulated to audit.
