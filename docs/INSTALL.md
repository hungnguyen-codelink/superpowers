# Installing Superpowers (this fork)

This guide covers installing the marketplace and plugin from this local development folder.

This is a fork of upstream [superpowers](https://github.com/obra/superpowers), versioned `5.1.2`. It adds an architectural-memory layer on top of the upstream brainstorm → plan → implement cycle (brv-backed prior-context recall and decision-note curation). The fork-specific functionality (hooks) is **Claude Code only** — see "Other harnesses" near the bottom.

## What this fork adds on top of upstream 5.0.7

- **`architectural-memory` skill** at `skills/architectural-memory/` (loaded as `superpowers:architectural-memory`) — turns brainstorming into a two-way teaching loop, produces a decision note per task, captures in-flight refinements during implementation, runs a quality rubric at task completion, and curates everything to byterover.
- **`byterover` skill** at `skills/byterover/` (loaded as `superpowers:byterover`) — wraps the `brv` CLI (query / search / curate / review / version control / swarm).
- **brv hooks** in `hooks/hooks.json` — `UserPromptSubmit` reminds the agent that architectural-memory is active for the session; `Stop` triggers the finalize → curate → review-pending flow at task completion.
- **brainstorming and writing-plans skill edits** at `skills/brainstorming/SKILL.md` and `skills/writing-plans/SKILL.md` — route prior-context recall and curation into `architectural-memory` (no inline `brv` commands; architectural-memory remains the single source of truth for the brv surface).
- **subagent-driven-development and executing-plans skill edits** at `skills/subagent-driven-development/SKILL.md` and `skills/executing-plans/SKILL.md` — orchestrator-level recall before each subagent dispatch (recall result injected into the subagent's prompt) and curate after each completed task. Subagents themselves never call `brv` (isolated context would fragment memory continuity).
- **`/seed-architecture` slash command** at `commands/seed-architecture.md` — one-off bootstrap of byterover's context tree for an existing codebase.

## Prerequisites

1. **Claude Code** installed and working.
2. **byterover CLI**:

   ```bash
   npm install -g byterover-cli
   ```

3. **A configured brv provider** (optional but recommended — `brv query` and `brv curate` need an LLM provider):

   ```bash
   brv providers connect byterover
   ```

   Free default provider, no API key. To use your own (OpenAI, Anthropic, Google), see `brv providers list`.

## 1. Register the marketplace

From inside the repo directory:

```bash
claude plugin marketplace add ./.claude-plugin/marketplace.json
```

Or using an absolute path from anywhere:

```bash
claude plugin marketplace add /absolute/path/to/this/clone/.claude-plugin/marketplace.json
```

> The marketplace name (`superpowers-dev`) is read from `marketplace.json` — do not use the `name@path` syntax for local paths, as Claude Code will treat `name` as a GitHub identifier.

## 2. Verify the plugin is available

Open the plugin browser and go to the **Discover** tab to see plugins from all configured marketplaces (optional):

```bash
claude plugin
```

Then press Tab to navigate to **Discover** and search for `superpowers`.

To confirm the marketplace was registered:

```bash
claude plugin marketplace list
```

You should see `superpowers-dev` in the output.

## 3. (Optional) Remove any existing superpowers installation

If you already have superpowers installed from another source (e.g. the upstream `claude-plugins-official` marketplace), remove it first — both installs use the same plugin name `superpowers` and only one can be active:

```bash
claude plugin uninstall superpowers@<existing-marketplace-name>
```

For example, if you previously installed from the upstream marketplace:

```bash
claude plugin uninstall superpowers@claude-plugins-official
```

## 4. Install the plugin

```bash
claude plugin install superpowers@superpowers-dev
```

## 5. Verify

In Claude Code, run:

```bash
claude plugin list
```

You should see `superpowers@5.1.2`. (Upstream is `5.0.7` at the time of writing — if `claude plugin list` shows `5.0.7`, you're still on the upstream marketplace install; uninstall it first per step 3.)

Then start a new session and ask Claude to help plan a feature or debug an issue. The relevant skill (`brainstorming`, `writing-plans`, etc.) should trigger automatically. The `architectural-memory` skill should auto-activate via the `UserPromptSubmit` hook — you'll see a reminder line on each prompt.

## 6. (Optional) Per-project byterover init

In any project where you want architectural memory active, initialize the context tree once:

```bash
cd /path/to/your/project
brv vc init
```

The context tree lives at `.brv/context-tree/` and is plain Markdown — version-controllable.

---

## Updating

After pulling new changes, update the plugin:

```bash
git pull
claude plugin update superpowers@superpowers-dev
```

If a stale plugin cache survives the update, delete the cached version directory under `~/.claude/plugins/cache/superpowers/<old-version>/` and reinstall.

## Uninstalling

```bash
claude plugin uninstall superpowers@superpowers-dev
claude plugin marketplace remove superpowers-dev
```

To revert to upstream:

```bash
claude plugin install superpowers@claude-plugins-official
```

Your `.brv/context-tree/` data persists per project regardless — uninstalling the plugin doesn't delete curated context.

---

## Other harnesses (Cursor / Codex / OpenCode / Gemini)

The plugin manifests for these harnesses (`.cursor-plugin/plugin.json`, `.codex/INSTALL.md`, `.opencode/INSTALL.md`, `gemini-extension.json`) are bumped to `5.1.2` for parity. The `architectural-memory` and `byterover` skills now live under the plugin's `skills/` directory and ship with the install on every harness, but **the brv hooks (`UserPromptSubmit` / `Stop` reminders) are wired through `hooks/hooks.json`, which is Claude-Code-specific**. On Cursor / Codex / OpenCode / Gemini the skills are discoverable but the hook reminders won't fire automatically.

If you want full functionality on those harnesses, translate `hooks/hooks.json` to the harness equivalent (e.g. Cursor's `hooks-cursor.json` already exists for the upstream session-start hook — extend it with the `UserPromptSubmit` and `Stop` echo commands).

## Troubleshooting

- **`brv: command not found`** — `npm install -g byterover-cli` did not finish; check `npm root -g` and your `PATH`.
- **`No provider connected`** — run `brv providers connect byterover`.
- **Skill changes don't seem to take effect** — Claude Code caches loaded plugin skills under `~/.claude/plugins/cache/superpowers/<version>/`. After updating the fork, delete the cached version directory and reinstall.
- **`claude plugin list` still shows upstream `5.0.7`** — you have both the upstream-marketplace install and this dev-marketplace install registered; uninstall the upstream one (`claude plugin uninstall superpowers@claude-plugins-official`) and reinstall from `superpowers-dev`.
- **`claude plugin marketplace add` treats path as GitHub identifier** — make sure the argument starts with `./` or `/` (a path), and that you point at the `marketplace.json` file, not the directory.
