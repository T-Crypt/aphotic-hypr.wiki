# Supported Features

Everything below is real and shipped — not a roadmap. See [Project Status](Project-Status) for what's still open.

## Window Management (Hyprland)

- Dynamic tiling with directional focus (<kbd>Super</kbd>+arrows), floating (<kbd>Super</kbd>+<kbd>V</kbd>), pseudo-tiling (<kbd>Super</kbd>+<kbd>P</kbd>), fullscreen (<kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd>), pinning (<kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>F</kbd>), and grouping (<kbd>Super</kbd>+<kbd>G</kbd>).
- 10 workspaces, switch/move with <kbd>Super</kbd>+<kbd>0-9</kbd> / <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>0-9</kbd>, scroll to cycle, jump-to-empty.
- Special (scratchpad) workspace cycling.
- Move/resize via <kbd>Super</kbd>+drag.

Full reference: [Keybindings](Keybindings).

## The Quickshell Shell

A single hand-vendored [Quickshell](https://quickshell.org) shell — not an installed dependency, the QML is checked into the repo — fully replaces Waybar, Mako, Swaylock, and Rofi.

### Bar (five swappable styles)

- **Full** — the original bar, dockable to any edge, pill or square background, real hover popouts on every status icon.
- **Dock** — a floating macOS-inspired app dock with pinned + running apps and hover-scale magnification.
- **Taskbar** — a Windows-style grouped task list with a start button.
- **Minimal** — an Omarchy-style single-accent-color icon strip.
- **Capsule** — a single self-sizing floating pill of modular pieces (workspaces, clock, status icons, an optional media chip) instead of an edge-spanning strip.

Switch live from Settings → Bar (with real live-scaled previews), `aphotic bar style <full|dock|taskbar|minimal|capsule>`, or cycle with <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>. See [Bar Styles](Bar-Styles) for the full per-style option reference.

**Bar popouts** — hover any status icon, the tray, or the active window pill for a real detail panel: volume, Wi-Fi, Bluetooth, VPN, battery/power profile, agent sessions, host info, Pomodoro, window title, keyboard layout, lock state, live resource meter.

### The Notch

A collapsed strip that sits against whichever edge the bar is docked to and expands on click. Two tiles ship with the base shell and every install has them:

- **Processes** — a live, sortable process list (CPU, memory, or per-process GPU VRAM on NVIDIA hardware), fixed-height rows so the notch doesn't resize as processes come and go.
- **Commands** — a command palette over your own pinned action slots (Settings → Bar → Command palette), resolved against every action the core shell and your installed plugins currently offer. Empty until you pin something; nothing shows up here that isn't explicitly added.

Any plugin that declares a `[ui.notch_tile]` surface — the Agent Notch Tile and Dev Notch Tile plugins, for two — adds its own tile alongside these, with no edit needed here. A switcher strip to move between tiles only appears once there's more than one.

### Workspace host

A plugin-hosted, full-screen plane for workspace-shaped tools — the kind of surface a to-do tracker, a work-graph view, or a run-evidence inspector needs, distinct from a Command Center tab or a notch tile. <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>W</kbd> opens it, but the bind only exists at all while an installed plugin actually registers one — with none installed there is nothing to open and no key is bound, so it never shows up in the keybind cheatsheet on a bare install. The **Agent Audit** plugin (see [Agentic Workflows](Agentic-Workflows)) is the first thing built on this host.

### Launcher

One search box (<kbd>Super</kbd>+<kbd>A</kbd> or <kbd>Super</kbd>+<kbd>Space</kbd>), mode switched by a prefix character:

| Prefix | Mode |
|:--:|---|
| *(none)* | Search & launch installed apps, sorted by actual usage |
| `>` | Clipboard history (`cliphist`, with pinning) |
| `:` | Emoji picker |
| `/` | Switch to an open window |
| `~` | Change wallpaper |
| `@` | Jump to a project — opens a terminal running `claude` plus an editor |

### Notifications, OSD, Lock, Session

- **Notifications** — real popup toasts, top-right, with a full history view. <kbd>Super</kbd>+<kbd>N</kbd> toggles history, <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> clears everything.
- **OSD** — volume/mic/brightness popups on change, configurable enable flags and hide-delay.
- **Lock screen** — a real `ext-session-lock-v1` surface with real PAM auth (<kbd>Super</kbd>+<kbd>L</kbd>).
- **Session/power menu** — lock, suspend, log out, hibernate, reboot, shut down (<kbd>Super</kbd>+<kbd>Backspace</kbd>).

### Command Center (Dashboard)

<kbd>Super</kbd>+<kbd>D</kbd> opens a tabbed overlay:

- **Dashboard** — clock, calendar, now-playing media, a Pomodoro card, Wi-Fi/Bluetooth/DND quick toggles, a live weather card.
- **Performance** — live CPU/GPU/memory/storage/network cards.
- **Workspaces** — a numbered grid, click to jump.
- **Wallpapers** — cycle/pick within the active theme live, without opening Settings.
- **AI Chat** — see below.

### Settings (Control Center)

<kbd>Super</kbd>+<kbd>I</kbd> opens a full-screen panel with a searchable category rail:

| Category | Covers |
|---|---|
| Appearance | Theme grid, wallpaper picker (active theme + browse-all), picker layout, slideshow |
| Theme Creator | Build a static custom theme with a full palette editor |
| Personalization | Accent color, cursor theme + size, icon theme, per-status-icon color overrides |
| Language | Keyboard layouts, input |
| Bar | Style picker (live previews), position, density, per-style options, command palette slots |
| Launcher | Results style |
| Displays | Live per-monitor info (read-only — live resolution/scale editing isn't wired up yet) |
| Clock / Date | 12/24-hour format, desktop clock, weather location + units |
| OSD / Notifications | Show/hide, sliders, timeouts |
| AI | Active provider, Ollama host/model manager, API keys, Hardware Advisor, Assistant status |
| Power & Security | Power profile switcher, idle/lock/suspend timeouts, lockout info |
| Network | VPN config path, auto-connect, live status/connect |
| Workspace Profiles | Named, one-key launch groups |
| Plugins | Installed list + a live-filterable **Browse available** list |
| System | Live `aphotic doctor` output, Overview, Hardware, on-demand package check |
| About | Version, repo link, wallpaper credits |

### Intelligence

<kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd> opens a right-docked quick-chat popout, distinct from the Command Center's AI Chat tab — persisted, independently switchable session history that survives a shell restart, its own per-session provider/model.

### AI Chat

Both AI Chat (in the Command Center) and Intelligence share the same backend and talk to four providers behind one interface:

- **Claude** (via the `claude` CLI), **Ollama** (local/LAN, no key needed), **Gemini**, **ChatGPT** — each shows a clear inline message if unconfigured instead of failing silently.
- **Ollama model manager** (Settings → AI) — live/idle status, VRAM usage, one-click set-active/delete/pull.
- **Aphotic Assistant** (opt-in, NVIDIA only) — a local chatbot with a fixed persona, installed via `install.sh --with-assistant`. Shows up as a fifth provider once installed.
- **Agent module** (bar icon) — tracks whichever harnesses (Claude Code, Codex, OpenCode) you've installed the matching `<harness>-hooks` plugin for: left-click for a session/usage panel, right-click launches the harness in a new terminal, middle-click cycles between them. Ollama isn't a harness and doesn't appear here.
- **Agent Graph tab, Agent Audit, and the Agent Notch Tile** — a live, zoomable node graph of a harness session's tool calls as they happen with a replay transport for finished runs (Agent Graph), a workspace-hosted run inspector over the same run history (Agent Audit), and a notch tile carrying waiting-for-input/phase/token status (Agent Notch Tile). Each needs the `ai` layer plus its own plugin install — see [Agentic Workflows](Agentic-Workflows) and [Plugin System](Plugin-System) for how the opt-ins work and exactly what's collected.

### Other bar icons

- **Host info** — click to copy your LAN IP, hover for hostname + IP.
- **Pomodoro timer** — 25/5 cycle, click to start/pause, auto-engages Do Not Disturb during focus.
- **VPN** — status for NetworkManager-managed VPN connections.
- **Do Not Disturb** — <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>.

### Screen capture

- <kbd>Super</kbd>+<kbd>S</kbd> — plain `grim`/`slurp`/`swappy` region select.
- <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> (and variants) — the real Quickshell picker: drag-select with live client-window snapping and a freeze-mode preview.
- <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> — eyedropper, click a pixel to copy its hex color.

## Plugin System

Aphotic base is the shell, rice/theming, Settings, and core Quickshell modules — everything else, including all AI capabilities, is an independently installable and removable plugin distributed from a separate [`aphotic-plugins`](https://github.com/T-Crypt/aphotic-plugins) repo. See [Plugin System](Plugin-System) for the manifest format, the full capability model (`theme-hook`, `project-hook`, `workspace-hook`, `harness-hook`, `ui-surface`, `cli`, `profile`, `profile-hook`, `agent-event-hook`, `action`), and the current plugin roster.

## Theming

Wallpaper-driven color generation via `wallust`, applied live across Kitty, Quickshell (the entire shell), Cava, Firefox (needs the Pywalfox extension), VS Code (needs the Wal Theme extension), and GTK.

<kbd>Super</kbd>+<kbd>W</kbd> opens the wallpaper picker over the desktop, in one of three layouts (coverflow, grid, dock) chosen in Settings. Video files work as wallpapers too: Aphotic derives the palette from an extracted frame and shows that still, and the optional Live Wallpapers plugin plays the video over it. See [Theming](Theming).

```bash
aphotic theme list              # 8 built-in themes
aphotic theme set <name>
aphotic theme next / prev       # or Super+./,
aphotic wallpaper --next        # real ordered cycle through the theme's wallpapers
aphotic wallpaper --random      # random pick instead
aphotic wallpaper -f <path>     # a specific file
aphotic theme list --remote     # browse themes available for download
aphotic theme download <name>   # download a community theme
```

The 8 built-in themes: Gruvbox, Nordic, Rosé Pine, Tokyo Night, Catppuccin Latte, Lofi, HackTheBox, Windows 11. Each ships its own curated wallpaper set, matching Papirus folder-icon accent, and (for Latte) a light-mode variant. See [Theming](Theming) for the full pipeline.

## Terminal Games

```bash
aphotic play snake    # board sizes to your actual terminal, speeds up with score
aphotic play hangman  # word-guessing, tracks a win/loss record
aphotic play guess    # number guessing, tracks your best (fewest) attempts
```

All three persist their stats to `~/.local/state/aphotic/game-scores.json`.

## `aphotic` CLI

Run `aphotic --help` for the full, always-current list — commands are auto-discovered, so this list can't drift silently. Highlights:

- **Core**: `agent`, `doctor`, `reload`, `shell`
- **Config**: `bar`, `config`, `plugin`, `scheme`, `sddm`, `theme`, `vpn`, `wallpaper`
- **Lifecycle**: `backup`, `report`, `restore`, `update`
- **AI**: `ai`
- **Build**: `iso`
- **Fun**: `play`

## Profiles & Layers

See [Profiles & Layers](Profiles-and-Layers) for the full breakdown. In short: a **profile** (`minimal` or `full`) is the base package set; a **layer** (`gaming`, `dev`, `ai`, `exploit` and its sublayers) is an optional add-on merged on top. Custom apps go in `profiles/custom_apps.lst`.

When two of these layers' workloads compete for the same GPU (a local model and a game, most commonly), the [Resource Engine](Resource-Engine) is what notices and asks which one yields instead of letting one crash.

## Installation Safety

- **Declarative** — package sets are TOML data (`profiles/*.toml`), not bash arrays.
- **Snapshotted** — every install/update backs up your current configs first (`~/.config-backup/`, restored automatically by `./uninstall.sh`); a separate `aphotic backup` CLI (`~/.local/state/aphotic/backups/`) covers manual, on-demand dotfile snapshots — see [Installation](Installation#backup-system).
- **Dry-run** — `--dry-run` prints the entire plan and touches nothing.
- **Reversible** — `./uninstall.sh` restores your most recent backup.
- **No telemetry** — nothing here phones home.

## Compatibility

- Arch Linux / AUR-based distros only — no other distro is supported or planned.
- Wayland-native throughout; requires Hyprland.
- An AUR helper (`yay` or `paru`) for AUR-sourced packages.

See [Compatibility](Compatibility) for the detailed breakdown.
