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
