# Agent Graph & the Agentic Workflow

Aphotic can render a live, zoomable graph of what your Claude Code, Codex, or OpenCode sessions are actually doing — every tool call landing as a node the moment it happens, with a replay transport to scrub back through a finished run. This page covers what it is, how it turns on, and exactly what it does and doesn't collect. Everything here is **opt-in at two levels**: the `ai` layer at install time, and then the **Agent Graph plugin** itself (`aphotic plugin install agent-graph`) — see [Plugin System](Plugin-System) for why it's a plugin rather than a base-shell feature.

## What you get

- **Agent Graph tab** (Command Center, `SUPER+D`, the `agent-graph` plugin) — a live node graph of the active session(s): tool calls, subagent spawns, and their parent/child relationships, rendered as they happen. Pan, zoom, and a detail level that thins out as the graph grows so it stays legible on modest hardware.
- **Replay** — every finished run is archived, so you can scrub through it after the fact with the same transport controls (play/pause/seek), not just watch live.
- **Agent bar icon** — a switchable bar icon covering whichever harnesses you've installed the matching plugin for (Claude Code, Codex, OpenCode): left-click for a session/token-usage panel, right-click launches the harness in a new terminal, middle-click cycles between them. Ollama isn't a harness and never gets a tab here — see [Plugin System](Plugin-System). Each harness's icon only appears once its own `<harness>-hooks` plugin is installed and enabled, not merely because the harness is running.
- **`aphotic whatsnew`** — the release-banner mechanism this feature shipped alongside. Hyprland-native (`hyprctl notify`), shown once automatically the first time you land on a new Aphotic version.

## Turning it on

Two separate opt-ins, both required:

> [!IMPORTANT]
> If you're upgrading an existing install from before v2.0.0, agent tracking and Agent Graph are **no longer automatic** — they were split out of the `ai` layer into opt-in plugins. Skip straight to step 2 and run the plugin installs below to restore the behavior you had.

**1. The `ai` layer**, at install time — see [Profiles & Layers](Profiles-and-Layers) for the layer system in general.

```bash
./install.sh --with ai              # scripted, no prompts
./install.sh --opt-in               # or the interactive layer picker
```

Running `install.sh` with no flags at all installs the daily-driver setup (no optional layers) with zero prompts — `ai` has to be picked explicitly, one way or the other.

**2. The plugin(s) you actually want**, any time after that, not just during install:

```bash
aphotic plugin install agent-graph          # the Dashboard tab + replay
aphotic plugin install claude-hooks         # live per-session tracking, per harness --
aphotic plugin install codex-hooks          # install only the ones matching
aphotic plugin install opencode-hooks       # the harness(es) you actually use
```

Each is independent: `agent-graph` alone gives you the tab and replay for whatever presence data is already available; the `<harness>-hooks` plugins are what upgrade a harness from bar-icon presence into full live per-session detail in both the bar and the graph. See [Plugin System](Plugin-System) for the full capability model.

## What "on" actually does

Selecting `ai` at install time does two concrete things, both reversible by de-selecting it on a re-run:

1. **Installs Ollama + `llmfit`** and enables a systemd user timer (`aphotic-agent-usage.timer`) that refreshes aggregate token-usage numbers every 15 minutes.
2. Unlocks (but doesn't itself install) the AI-related shell surfaces — `services/InstallProfile.qml` reads `aphotic.toml`'s resolved layer list and gates every one of them on it. The Agent Graph tab, AI Chat, Intelligence, and the bar's agent icon are **absent**, not just idle, when the layer is off.

It does **not** wire any harness's hooks and does **not** install the Agent Graph tab — those are the separate plugin opt-in from the previous section. A fresh `git clone` with no `aphotic.toml` yet (i.e. you haven't run `install.sh` at all) is treated as "`ai` on," so cloning the repo and running `qs -c aphotic` directly still shows the full shell for evaluation — though with zero plugins installed, that means no agent bar icon and no Agent Graph tab until you install some.

## Turning it off

`aphotic plugin remove <name>` reverses a plugin symmetrically: for a `harness-hook` plugin, that means the `unwire` step actually edits the harness's own config back out (e.g. removing this plugin's entries from `~/.claude/settings.json`) before deleting the plugin's files; for `agent-graph`, the Dashboard tab disappears the instant it's disabled or removed, no leftover UI. De-selecting the `ai` layer itself on a re-run of `install.sh` just disables the usage timer and stops Ollama/`llmfit` from being reinstalled on the next run — it doesn't touch any plugin you've installed, since plugins are opted into (and out of) independently of the layer now.

## What's actually collected

Short version: tool-call metadata, never conversation content.

- The hook forwards **tool name, duration, session/tool-call id, and subagent parentage** — enough to draw the graph and show "Bash, 340ms" in a popout row.
- **Prompts and responses are never read, stored, or transmitted.** The usage-tracking timer separately scans local transcript files for aggregate token counts only (`aphotic agent usage-update`) — same rule, no message content.
- Everything stays local: a rotating event log, a per-session snapshot file, and a per-run replay archive, all under `~/.local/state/aphotic/`. Nothing leaves your machine.

If you're extending this (wiring up a second provider, changing the event schema, adding a consumer), the full technical contract — file formats, event names, what each of the three sink files is for — lives in the `agent_hook.py` source in the repo (`Configs/.local/lib/aphotic/agent_hook.py`).

## See also

- [Plugin System](Plugin-System) — the `harness-hook`/`ui-surface` capability model this feature is built on, and the full plugin roster
- [Profiles & Layers](Profiles-and-Layers) — the `ai` layer this feature also needs
- [Supported Features](Supported-Features) — where Agent Graph fits among everything else
- [Security](Security) — the project's broader stance on what is and isn't collected
