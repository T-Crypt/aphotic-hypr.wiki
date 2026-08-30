# Agent Graph & the Agentic Workflow

Aphotic can render a live, zoomable graph of what your Claude Code sessions are actually doing — every tool call landing as a node the moment it happens, with a replay transport to scrub back through a finished run. This page covers what it is, how it turns on, and exactly what it does and doesn't collect. Everything here is **opt-in** — none of it installs, runs, or touches your Claude Code configuration unless you explicitly select the `ai` layer.

## What you get

- **Agent Graph tab** (Command Center, `SUPER+D`) — a live node graph of the active session(s): tool calls, subagent spawns, and their parent/child relationships, rendered as they happen. Pan, zoom, and a detail level that thins out as the graph grows so it stays legible on modest hardware.
- **Replay** — every finished run is archived, so you can scrub through it after the fact with the same transport controls (play/pause/seek), not just watch live.
- **Agent bar icon** — a switchable bar icon covering Claude Code, Codex, and Ollama: left-click for a session/token-usage panel (or loaded-models for Ollama), right-click launches the provider in a new terminal, middle-click cycles providers.
- **`aphotic whatsnew`** — the release-banner mechanism this feature shipped alongside. Hyprland-native (`hyprctl notify`), shown once automatically the first time you land on a new Aphotic version.

## Turning it on

This is all gated behind the installer's **`ai` layer** — see [Profiles & Layers](Profiles-and-Layers) for the layer system in general.

**Interactively:** running `./install.sh` with no flags launches the wizard, which now leads with a preset menu:

```
Layer presets:
  1) Everything       -- gaming, dev, ai, and the default exploit bundle
  2) Daily driver     -- none of the above; a clean Hyprland desktop
  3) Cherry-pick      -- choose each layer yourself
```

Pick `1` for everything, or `3` and answer `y` to "Enable ai layer?" — the wizard tells you exactly what that answer does before you commit to it:

> Enable ai layer? Adds the agent graph, AI chat and live Claude Code session tracking — wires hooks into `~/.claude/settings.json` and enables a usage-tracking timer

**Scripted:** skip the prompts entirely with `--with`:

```bash
./install.sh --with ai
./install.sh --with gaming,dev,ai
```

**Already installed?** Re-run `install.sh` and change your answer (or edit `aphotic.toml`'s `[install] layers` list directly and re-run) — layer selection is idempotent in both directions. See [Installation](Installation) for the full flag reference.

## What "on" actually does

Selecting `ai` makes `install.sh` do two concrete things, both reversible:

1. **Wires Claude Code's hooks** into `~/.claude/settings.json`, merged in with `jq` — your existing hooks are never overwritten, only extended. This is what feeds the live graph and the bar's per-session status.
2. **Enables a systemd user timer** (`aphotic-agent-usage.timer`) that runs every 15 minutes to refresh aggregate token-usage numbers for the bar's usage panel.

On the shell side, `services/InstallProfile.qml` reads `aphotic.toml`'s resolved layer list and gates every AI-related surface on it — the Agent Graph tab, AI Chat, Intelligence, and the bar's agent icon are **absent**, not just idle, when the layer is off. A fresh `git clone` with no `aphotic.toml` yet (i.e. you haven't run `install.sh` at all) is treated as "on," so cloning the repo and running `qs -c aphotic` directly still shows the full shell for evaluation.

## Turning it off

De-select `ai` on a re-run of `install.sh` (or drop it from `aphotic.toml`'s layers list and re-run) and the installer **removes the hook entries it previously added** and disables the timer — nothing is left half-wired. This is symmetric: whatever installing the layer added, removing it takes back out.

## What's actually collected

Short version: tool-call metadata, never conversation content.

- The hook forwards **tool name, duration, session/tool-call id, and subagent parentage** — enough to draw the graph and show "Bash, 340ms" in a popout row.
- **Prompts and responses are never read, stored, or transmitted.** The usage-tracking timer separately scans local transcript files for aggregate token counts only (`aphotic agent usage-update`) — same rule, no message content.
- Everything stays local: a rotating event log, a per-session snapshot file, and a per-run replay archive, all under `~/.local/state/aphotic/`. Nothing leaves your machine.

If you're extending this (wiring up a second provider, changing the event schema, adding a consumer), the full technical contract — file formats, event names, what each of the three sink files is for — lives in [`docs/AGENT_TRACKING.md`](https://github.com/T-Crypt/Aphotic-Hypr/blob/main/docs/AGENT_TRACKING.md) in the repo.

## See also

- [Profiles & Layers](Profiles-and-Layers) — the full layer system this feature is gated behind
- [Supported Features](Supported-Features) — where Agent Graph fits among everything else
- [Security](Security) — the project's broader stance on what is and isn't collected
