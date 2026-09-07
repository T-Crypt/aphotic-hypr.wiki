# Architecture

Aphotic's repo mirrors what actually gets installed, plus the machinery that decides what that is. There's no separate "build system" — `install.sh` resolves a plan from declarative TOML data and copies files into place.

> Aphotic was previously known as **Noctis-Hypr**; the CLI, install script, and every path below are the current, renamed project.

## Repo layout

```
Aphotic-Hypr/
├── install.sh / uninstall.sh   Thin orchestrators: flags (or --opt-in wizard) in, resolved plan out
├── aphotic.toml                 Generated on first install: the resolved source of truth
├── lib/
│   ├── install/                 Wizard prompts, AUR helper detection, backups, config linking
│   └── toml/                    Profile + layer merge logic (merge.py)
├── profiles/
│   ├── base/                    minimal.toml, full.toml
│   └── layers/                  gaming.toml, dev.toml, ai.toml, exploit.toml (meta) + exploit-*.toml sublayers
├── themes/                      Swappable theme presets (THEME_SPEC.md documents the contract)
└── Configs/                     Mirrors ~/.config: the configs that land on disk
    ├── systemd/user/              aphotic-shell.service (Restart=on-failure supervision for qs),
    │                                aphotic-agent-usage.service/.timer, aphotic-sddm-sync.service/.timer
    ├── quickshell/aphotic/        Hand-vendored Quickshell shell (see below)
    │   ├── config/                Tokens/Config/GlobalConfig singletons (hand-written, no native plugin)
    │   ├── services/               Colours (wallust-generated), Audio, Hypr, Players, Notifs, ...
    │   │   ├── ai/                   AiConfig/AiKeys/AiProviders: Command Center's AI Chat + Settings → AI backend
    │   │   └── profile/              ProfileEngine (profile lifecycle state machine), ResourceEngine
    │   │                             (cross-domain claim arbitration), GamingProfile, StateSnapshot, ...
    │   ├── components/             Shared UI primitives (StyledText, MaterialIcon, StateLayer,
    │   │                            SettingsRow/SettingsGroup/SettingsToggleRow/SettingsPresetRow, Logo, ...)
    │   └── modules/                bar/ (+ real popouts), launcher/ (apps/clip/emoji/windows/wallpaper),
    │                                areapicker/, notifications/, osd/, lock/, session/,
    │                                dashboard/ (Command Center), settings/ (Control Center, 16 panes)
    │                                -- Agent Graph itself is no longer here, see below
    ├── hypr/                     hyprland.lua, keybinds.lua, custom.lua (never overwritten, see below)
    └── .local/
        ├── bin/aphotic            aphotic CLI entry point, symlinked onto PATH by install.sh
        └── lib/aphotic/           CLI internals: commands/ (one cmd_*.sh per subcommand),
                                     globalcontrol.sh, agent_hook.py/.sh (Claude Code hook worker),
                                     agent_usage.py (token-usage aggregation)
```

## Installation system

`install.sh` is a thin orchestrator, not a script full of hardcoded package arrays. Running it with no flags launches a short wizard (profile, layer presets, theme); flags like `--profile`/`--with`/`--theme` skip the corresponding prompts. Either way it:

- Resolves a package plan at runtime by merging `profiles/base/<profile>.toml` with each selected `profiles/layers/<layer>.toml` and `profiles/custom_apps.lst`, deduplicating as it goes (`lib/toml/merge.py`).
- Detects an AUR helper (`yay` or `paru`), handled by `lib/install/aur.sh`.
- Snapshots your current configs to a timestamped backup before touching anything (`lib/install/backup.sh`), unless `--no-backup` is passed.
- Writes the resolved choice to `aphotic.toml` at the repo root, the source of truth every re-run reads back.
- Copies `Configs/` over `~/.config/` and restarts the shell.

`install.sh` never hardcodes a package list — everything downstream (backups, AUR helper choice, config copying) reads from that one resolved plan. `--dry-run` prints the whole plan and exits before any `sudo` prompt, package install, or filesystem write happens.

### Config resolution order

1. Base profile (`profiles/base/<profile>.toml`)
2. Selected layers (`profiles/layers/<layer>.toml`)
3. Custom apps (`profiles/custom_apps.lst`, still readable at the repo root as a symlink)

All three merge into one deduplicated plan at install time. See [Profiles & Layers](Profiles-and-Layers) for what each profile/layer actually contains.

### Backup system

Every install/update snapshots your current configuration first:

- Stored under `~/.local/state/aphotic/backups/` (`aphotic backup` manages these directly).
- `--keep-backups <N>` controls how many are retained before pruning (default 5).
- Restored automatically by `./uninstall.sh`, which reverses the most recent snapshot on request. Pass `--purge-packages` to also remove what your profile installed.

### `ai` layer wiring

Selecting the `ai` layer enables the `aphotic-agent-usage.timer` systemd user unit (token-usage aggregation for the bar's agent icon) and installs Ollama + `llmfit`. It does **not** wire any harness's agent hooks anymore — as of the modular plugin architecture (v2.0.0), Claude Code/Codex/OpenCode hook wiring and Agent Graph are each their own opt-in plugin (`claude-hooks`/`codex-hooks`/`opencode-hooks`/`agent-graph`, installed via `aphotic plugin install <name>`), not something `install.sh` touches. See [Agentic Workflows](Agentic-Workflows) for that plugin's own contract, and the main README's [Plugin System](https://github.com/T-Crypt/Aphotic-Hypr#plugin-system) section for how the plugin mechanism itself works.

### Config sync only

`--config-only` skips the wizard, package installs, and `aphotic.toml` entirely — it just backs up, copies `Configs/` over `~/.config/`, and restarts the shell. Most day-to-day updates (Quickshell QML, Hyprland config, keybinds) have no package churn behind them, so this is the fast path; `aphotic update` runs the same sync after a `git pull` from anywhere on the system.

## Configuration files

### `Configs/hypr/`

- `hyprland.lua` — main Hyprland configuration that loads the other Lua files.
- `keybinds.lua` — all keybindings, grouped logically.
- `custom.lua` — **never overwritten by the installer once it exists.** Put your own Hyprland tweaks here and a re-run or `aphotic update` won't clobber them — the same idea as ML4W's protected `custom.conf`.

### `Configs/quickshell/aphotic/`

The Quickshell shell is hand-vendored — it isn't an installed dependency, the QML lives directly in the repo, and no native C++ plugin is required to run it:

- `config/` — `Tokens`, `Config`, `GlobalConfig` singletons (hand-written, no native plugin).
- `services/` — `Colours` (wallust-generated), `Audio`, `Hypr`, `Players`, `Notifs`, `AgentProviders`, `InstallProfile`, plus the `ai/` subfolder backing AI Chat and Settings → AI and the `profile/` subfolder (ProfileEngine, ResourceEngine, GamingProfile, StateSnapshot), among many others.
- `components/` — shared UI primitives (`StyledText`, `MaterialIcon`, `StateLayer`, the `SettingsRow`/`SettingsGroup` family, `Logo`, ...).
- `modules/` — one directory per surface: `bar/`, `launcher/`, `areapicker/`, `notifications/`, `osd/`, `lock/`, `session/`, `agentgraph/`, `dashboard/` (Command Center), `settings/` (Control Center).

`Colours.qml` reads wallust's generated palette; Quickshell doesn't bring its own theming engine. See [Theming](Theming) for the full pipeline.

## Key design principles

### Declarative over hardcoded

Package sets live as data (`profiles/*.toml`) rather than bash arrays buried in an install script. Changing what ships means editing a TOML file, not doing surgery on `install.sh`.

### Composable, not monolithic

A base profile (`minimal` or `full`) plus any combination of layers (`gaming`, `dev`, `ai`, `exploit` and its sublayers) resolve into one merged package list at install time. Adding a layer doesn't require touching the base, and layers dedupe against each other automatically.

### Safe to run twice

Every run snapshots configs before making changes. Re-running the installer detects your saved `aphotic.toml` and re-resolves profile/layers against upstream changes instead of asking the same questions again.

### Reversible

`./uninstall.sh` restores your most recent backup on request — trying Aphotic doesn't require burning your current setup down first.

### Protected customization

`~/.config/hypr/custom.lua` is the one file the installer never touches once it exists.

## CLI integration

The `aphotic` CLI (`Configs/.local/bin/aphotic`, symlinked onto `PATH` by `install.sh`) is a single entry point over `Configs/.local/lib/aphotic/commands/`, one `cmd_*.sh` file per subcommand — the list is auto-discovered, so `aphotic --help` can't drift out of sync with what's actually implemented. Highlights:

- **Config**: `theme`, `scheme`, `wallpaper`, `bar`, `sddm`, `plugin`, `vpn`, `config`
- **Core**: `agent`, `doctor`, `reload`, `shell`
- **Lifecycle**: `backup`, `restore`, `report`, `update`
- **AI**: `ai`
- **Fun**: `play`

See [Supported Features](Supported-Features) for the full command list, and [Theming](Theming) for the theme/scheme/wallpaper subcommands specifically.

## See also

- [Profiles & Layers](Profiles-and-Layers) — the base-profile/layer merge system in detail
- [Theming](Theming) — the wallpaper-driven color pipeline
- [Agentic Workflows](Agentic-Workflows) — what the `ai` layer wires up and what it collects
- [Resource Engine](Resource-Engine) — the cross-domain claim arbitration this diagram's `profile/` folder implements
- [Supported Features](Supported-Features) — everything shipped, at a glance
