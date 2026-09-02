# Plugin System

Aphotic base is the shell, rice/theming, Settings, and core Quickshell modules — everything else, AI capabilities included, is an independently installable and removable plugin. This page covers the manifest format, what each capability actually does, and the current plugin roster. For the day-to-day commands, see [CLI Reference](CLI-Reference)'s Plugins section.

## The manifest (`plugin.toml`)

A plugin is a directory with a `plugin.toml` manifest declaring what it is and what it touches. Manifest versions are additive — a v1 plugin (just `[plugin]` + a theme hook) parses and behaves identically under v2 or v3, nothing needed a migration.

```toml
[plugin]
name = "example"
display_name = "Example Plugin"
description = "..."
version = "1.0.0"
author = "..."
category = "ai"                    # dev | security | mobile | ai | theming | productivity
capabilities = ["theme-hook"]      # see Capabilities below -- a plugin can declare more than one

[requires]
binaries = ["some-binary"]         # checked before enabling; warns and no-ops, never blocks

[hooks]
on_theme_change = "hooks/on_theme_change.sh"

[owns]
config_keys = ["someSettingKey"]           # Settings.qml keys this plugin is the sole consumer of
external_config = ["~/.some/foreign.conf"] # a foreign program's config file this plugin touches

[ui.dashboard_tab]
id = "example"
icon = "extension"
label = "Example"
component = "qml/ExampleTab.qml"

[harness]
wire = "hooks/wire.sh"     # see the harness-hook capability below
unwire = "hooks/unwire.sh"
```

`category` drives filtering in `aphotic plugin list --remote` and Settings → Plugins. Security-category plugins live in a separate index that stays untrusted (and unfetched) until `aphotic plugin trust-security-index` is run once — the same "opt into the riskier stuff explicitly" pattern as the `exploit` layer's BlackArch confirmation.

## Capabilities

A plugin declares one or more capability tags in `[plugin].capabilities`. Each unlocks a different mechanism:

| Capability | What it does | Example |
|---|---|---|
| `theme-hook` | Fires `[hooks].on_theme_change` on every theme apply, with the resolved palette (background/foreground/cursor + 16 ANSI colors) as positional hex args or JSON on stdin. Fire-and-forget, 5-second timeout — a slow or broken hook can't stall the theme switch it's piggybacking on. | **OpenRGB Sync** |
| `project-hook` | Fires `[hooks].on_project_open` (one arg: the project's absolute path) when the launcher's `@` mode opens a project. | **direnv Notice** |
| `workspace-hook` | Fires `[hooks].on_workspace_launch` (one arg: the profile name) when a Workspace Profile launches. | **Workspace Session Log** |
| `harness-hook` | For a plugin that wires itself into a *different* program's own config instead of reacting to an Aphotic event. Install/enable runs `[harness].wire`; disable/remove runs `[harness].unwire` — both receive one argument, the shell's own `lib/aphotic` directory, so a plugin's translator script never has to guess a fixed clone path. This is the one capability where disable/enable actively rewrite external state rather than just gating a symlink, since the "enabled" flag lives in the harness's own config file, not something Aphotic can check from its own side. | **claude-hooks**, **codex-hooks**, **opencode-hooks** |
| `ui-surface` | Contributes a real Command Center tab via `[ui.dashboard_tab]`, loaded dynamically at runtime (`Loader.source`, not a compiled-in import) and gone the instant the plugin is disabled or removed — no shell rebuild, no leftover UI. | **Agent Graph** |

`[owns]` is informational, not an auto-revert list: `config_keys`/`external_config` show up in `aphotic plugin list --json` and Settings → Plugins so a plugin's footprint stays auditable, but removing a plugin doesn't reset those keys to their built-in defaults — a stale `agentGraphQuality` value, for instance, causes no dead UI or drift on its own, and a reinstall just picks the same value back up. Files and UI surfaces *do* get removed symmetrically on `aphotic plugin remove` — that part is a hard guarantee, not just a convention.

## Current plugin roster

All distributed from the separate [`aphotic-plugins`](https://github.com/T-Crypt/aphotic-plugins) repo — `aphotic plugin install <name>` clones it locally the first time, then just copies the one plugin out of it.

| Plugin | Category | Capabilities | What it does |
|---|---|---|---|
| **Agent Graph** | ai | `ui-surface` | The live tool-call graph + replay transport (`SUPER+D`'s Command Center tab). Activates only once the `ai` layer is enabled *and* a harness is actually configured — a bare Ollama-only setup has nothing for it to render. See [Agent Graph](Agent-Graph). |
| **claude-hooks** | ai | `harness-hook` | Wires Claude Code's own hook payload straight into `~/.claude/settings.json` — no translator needed, its payload already matches the shared `agent_hook.py` sink's expected shape. |
| **codex-hooks** | ai | `harness-hook` | Wires a translator (Codex's tool-name aliases and event-field names differ slightly from Claude's) into `~/.codex/hooks.json`. |
| **opencode-hooks** | ai | `harness-hook` | Symlinks a translator into OpenCode's plugin auto-discovery directory (`~/.config/opencode/plugins/`) — no config-file edit needed, OpenCode loads any `.js`/`.ts` file dropped there. |
| **OpenRGB Sync** | theming | `theme-hook` | Sets RGB lighting to the active theme's accent color on every theme change. |
| **direnv Notice** | dev | `project-hook` | Notifies you when a project opened from the launcher's `@` mode has an `.envrc`, so you know to review/allow it. |
| **Workspace Session Log** | productivity | `workspace-hook` | Keeps a local, timestamped log of when each Workspace Profile launches. |

Installing all three harness-hook plugins for the harnesses you actually use, plus `agent-graph`, reproduces the exact live-tracking behavior that used to be bundled automatically into the `ai` layer before the plugin architecture landed (v2.0.0) — see [Agent Graph](Agent-Graph)'s "Turning it on" section for the one-time setup.

## CLI

```bash
aphotic plugin list [--remote] [--json] [--category <name>]   # installed, or browse the remote index
aphotic plugin install <name> [--link]                        # clone (or symlink, for local dev) a plugin
aphotic plugin update <name>                                  # refresh a plugin's files from the repo
aphotic plugin enable|disable <name>
aphotic plugin remove <name>
aphotic plugin trust-security-index / untrust-security-index  # opt into (or back out of) the security-category index
```

`aphotic plugin list` flags installed files that have drifted from the registry — if the on-disk version of a plugin doesn't match what `plugins.json` records, it shows a drift indicator so you know an update is available.

Settings → Plugins covers the same ground with a GUI: an **Installed** list (enable/disable/remove, missing-dependency warnings, capability chips, a "Wires: …"/"Uses settings: …" disclosure for `[owns]`) and a **Browse available** list pulled live from the registry's index, filterable by category.

## See also

- [Agent Graph](Agent-Graph) — the flagship `ui-surface` plugin and the three `harness-hook` plugins it pairs with
- [Supported Features](Supported-Features) — where the plugin system fits among everything else
- [CLI Reference](CLI-Reference) — full command syntax
