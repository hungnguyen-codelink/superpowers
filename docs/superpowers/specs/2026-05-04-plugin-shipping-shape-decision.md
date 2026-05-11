# Decision Note — move custom skills/commands/hooks into the plugin's own directories

**Date:** 2026-05-04
**Spec:** No formal spec — this is a packaging fix for the v5.1.0-am.1 fork. See [docs/INSTALL.md](../../INSTALL.md) and [RELEASE-NOTES.md](../../../RELEASE-NOTES.md) v5.1.0-am.1 entry for the user-facing surface.

## Context

The fork's three custom additions — `architectural-memory` skill, `byterover` skill, and `/seed-architecture` slash command — were originally authored under `.claude/skills/` and `.claude/commands/` while developing in this repo as a project. That layout works because Claude Code auto-discovers project-local `.claude/` skills when you run a session inside the repo. It does **not** work when the same repo is consumed as a plugin via `claude plugin install superpowers@superpowers-dev` from a different working directory: the plugin loader only reads the plugin's own `skills/`, `commands/`, and `hooks/` trees (rooted at `${CLAUDE_PLUGIN_ROOT}`), and ignores anything under `.claude/` inside the plugin source. The bug surfaced as `Skill(superpowers:architectural-memory) Error: Unknown skill` after a fresh install. The same packaging boundary applies to the brv hooks (`UserPromptSubmit` echo + `Stop` echo): they were registered in `.claude/settings.json`, which the plugin loader does not import. Prior byterover context relevant to this change: none — the context tree was empty (`brv query` returned no hits), so this is a first-time architectural decision rather than a refinement of one already on file.

## Choice

Relocate the three additions into the plugin's canonical layout: `skills/architectural-memory/`, `skills/byterover/`, `commands/seed-architecture.md`. Merge the `UserPromptSubmit` and `Stop` matchers from `.claude/settings.json` into the plugin's existing `hooks/hooks.json`, alongside the upstream `SessionStart` matcher. Delete `.claude/skills/`, `.claude/commands/`, and `.claude/settings.json` so the development-time and shipping-time layouts are the same repo state. Skill IDs become `superpowers:architectural-memory` and `superpowers:byterover` (the plugin namespace prefix is automatic once the file lives under the plugin's `skills/`). Update path references in `docs/INSTALL.md`, `RELEASE-NOTES.md`, and `skills/architectural-memory/{SKILL.md,README.md}` so users following the install guide see paths that match what they actually receive.

## Alternatives Rejected

- **Symlink `.claude/skills/*` from `skills/*`** — keeps both layouts working at once, but doubles the surface area and the tracked-vs-untracked state diverges across symlinks. The cost of "developer can run the repo as a project" is not worth the install-time confusion.
- **Keep skills under `.claude/` and document a manual copy step** — pushes plugin packaging onto every user. Defeats the point of `claude plugin install`.
- **Merge hooks into a separate plugin-level `settings.json`** — the plugin format does not load a top-level `settings.json`; hooks belong in `hooks/hooks.json`. Considered briefly because the original file was named `settings.json`; rejected once the loader contract was confirmed.

## Invariants Preserved

- The brv flow remains routed through `architectural-memory` (which delegates to `byterover`); brainstorming and writing-plans still hold no inline `brv` commands. The single-source-of-truth rule from the v5.1.0-am.1 brainstorming/writing-plans changes is unaffected — only the skills' physical location moved.
- The upstream `SessionStart` hook (`run-hook.cmd session-start`) is preserved verbatim in `hooks/hooks.json`. The fork's two new matchers are appended; nothing upstream was reordered or replaced.
- The decision-note workflow (rubric, curate-as-you-go, review-pending surfacing) is unchanged. The content of `architectural-memory/SKILL.md` was edited only at the `.claude/skills/byterover/SKILL.md` cross-reference (now an unqualified "byterover skill" reference) — the rubric, templates, and trivial-task skip rule are byte-identical to the pre-move version.
- The plugin name and version (`superpowers` @ `5.1.0-am.1`) and the marketplace identifier (`superpowers-dev`) are unchanged. Existing installs update in place via `claude plugin update`; no fresh install/uninstall dance is required for users on the fork.

## In-flight Refinements

### 2026-05-04 — `git mv` failed for untracked source dirs
- **Plan assumed:** `git mv` would handle all three relocations uniformly.
- **Turned out:** `skills/byterover/` and `commands/seed-architecture.md` were never `git add`-ed under `.claude/` (their pre-move location was untracked). `git mv` errored with `source directory is empty` because the index had nothing to move.
- **Chose:** plain `mv` for the two untracked items; `git mv` only for the one tracked dir (`architectural-memory`).
- **Why:** preserves rename detection for the tracked files (so `git log --follow` keeps working on `SKILL.md`/`README.md`) without inventing a fake commit just to get the others into the index first.

### 2026-05-04 — INSTALL.md "Other harnesses" caveat narrowed
- **Plan assumed:** non-CC harnesses would still be skill-blind after the move (the original caveat said the skills "live under `.claude/skills/`" so other harnesses don't see them).
- **Turned out:** once the skills live under the plugin's `skills/` tree, every harness that loads superpowers gets them — only the **hook reminders** remain CC-specific (the `UserPromptSubmit` and `Stop` echoes are wired through `hooks/hooks.json`, which non-CC harnesses don't read).
- **Chose:** rewrote the "Other harnesses" section in `docs/INSTALL.md` to reflect the new boundary — skills ship everywhere, hooks are CC-only.
- **Why:** the original text would have under-promised on Cursor/Codex/OpenCode/Gemini and confused users who saw the skills appear without the hook reminders.

### 2026-05-04 — `architectural-memory/README.md` "What's installed" extended
- **Plan assumed:** the README's "What's installed" list only needed path updates.
- **Turned out:** the original list omitted the byterover skill entirely (it was treated as an internal dependency, not a separately-loaded skill). After the move, both skills are visible to users as `superpowers:architectural-memory` and `superpowers:byterover`, so users will reasonably look for the byterover entry.
- **Chose:** added a fourth bullet for the byterover skill and called out the `superpowers:` namespace prefix on both.
- **Why:** keeps the README honest about what a user gets after install. A user who sees `Skill(superpowers:byterover)` in their session needs to be able to find the file in the README's "What's installed" list.
