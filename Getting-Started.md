# Getting Started

This guide gets you from a fresh clone to a working, themed Hyprland desktop, then points you at what's worth trying first.

## Prerequisites

1. **Arch Linux or a derivative** — Aphotic assumes Arch/AUR throughout the installer; no other distro is supported.
2. **Hyprland installed** — the window manager must already be working.
3. **Internet connection** — for package installation.
4. **An AUR helper** — `yay` or `paru`.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/T-Crypt/Aphotic-Hypr && cd Aphotic-Hypr
chmod +x install.sh
```

### 2. Run the Installer

```bash
./install.sh
```

Running with no flags installs the daily-driver setup (`full` profile, no optional layers) with zero prompts — it writes that choice to `aphotic.toml` and you're done. Want the interactive wizard instead (base profile, optional layers, a theme, the optional Aphotic Assistant)?

```bash
./install.sh --opt-in
```

Or skip straight to a specific setup without any prompts at all:

```bash
./install.sh --profile full --with gaming,dev --dry-run   # preview first
./install.sh --profile full --with gaming,dev             # then actually install
```

Full flag reference is on the [Installation](Installation) page — including how to select an `exploit` layer non-interactively, which needs an extra disclaimer flag.

### 3. Configuration

Aphotic writes your resolved choices to `aphotic.toml` at the repo root. Every future `./install.sh` or `aphotic update` re-resolves against that file instead of re-asking any questions.

## Understanding Your Setup

### Profiles

| Profile | What you get |
|---|---|
| `minimal` | Hyprland, Quickshell, Kitty, awww, plus what the always-loaded Quickshell shell itself needs (wallust, grim/slurp/swappy, brightnessctl, swaylock-effects) — a bare tiling desktop. |
| `full` | Everything in `minimal`, plus the complete Aphotic experience: theming, shell tooling (ZSH, Powerlevel10k, Starship), media, file management, Bluetooth, SDDM, and more. |

### Layers

| Layer | Adds |
|---|---|
| `gaming` | GameMode, MangoHud, Steam |
| `dev` | Neovim, tmux, fzf, ripgrep, fd, lazygit |
| `ai` | Ollama + llmfit hardware-aware model recommendations |
| `exploit` | Offensive-security/CTF tooling, split into sublayers — see [Security](Security) |

Layers are additive and dedupe against the base and each other — combine whatever fits.

### Custom Apps

Add your own applications to `profiles/custom_apps.lst`. They're folded into the resolved package list automatically, no separate prompt.

## Key Features to Explore

### The Quickshell Shell

Aphotic replaces Waybar, Mako, Swaylock, and Rofi with one hand-vendored Quickshell shell:

- **Bar** — five swappable styles: **Full** (dockable, pill/square background), **Dock** (floating macOS-style app dock), **Taskbar** (Windows-style grouped task list), **Minimal** (thin single-accent icon strip), **Capsule** (a single floating modular pill). Switch live via Settings → Bar, `aphotic bar style <name>`, or cycle with <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>.
- **Launcher** (<kbd>Super</kbd>+<kbd>A</kbd>) — one search box, mode switched by a prefix: nothing for apps, `>` clipboard history, `:` emoji, `/` window switching, `~` wallpaper, `@` jump to a project.
- **Notifications** — real popup toasts, top-right, cleared with <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd>.
- **Lock screen** — a real `ext-session-lock-v1` surface with real PAM auth, <kbd>Super</kbd>+<kbd>L</kbd>.
- **Command Center** (<kbd>Super</kbd>+<kbd>D</kbd>) — clock/calendar/media, Pomodoro, weather, Wi-Fi/Bluetooth/DND toggles, live performance cards, an AI Chat tab.
- **Settings** (<kbd>Super</kbd>+<kbd>I</kbd>) — a full-screen control center covering appearance, personalization, bar style, displays, AI, power, plugins, and more.
- **Intelligence** (<kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>) — a fast, always-ready AI quick-chat popout with its own persisted session history.

See [Supported Features](Supported-Features) for the full list.

### Theming

Colors are generated from your wallpaper and applied across the whole stack live:

```bash
aphotic theme list          # see the 8 built-in themes
aphotic theme set <name>    # apply one
aphotic theme next          # cycle forward (Super+.)
aphotic theme prev          # cycle backward (Super+,)
aphotic wallpaper --next    # advance to the next wallpaper within the active theme
aphotic wallpaper --random  # pick a random one instead
```

See [Theming](Theming) for how the pipeline actually works.

### Keybindings

All keybinds live in `Configs/hypr/keybinds.lua`. A few to start with:

- <kbd>Super</kbd>+<kbd>A</kbd> / <kbd>Super</kbd>+<kbd>Space</kbd> — launcher
- <kbd>Super</kbd>+<kbd>T</kbd> / <kbd>E</kbd> / <kbd>C</kbd> / <kbd>F</kbd> — Kitty / Thunar / VS Code / Firefox
- <kbd>Super</kbd>+<kbd>D</kbd> — Command Center, <kbd>Super</kbd>+<kbd>I</kbd> — Settings
- <kbd>Super</kbd>+<kbd>Q</kbd> — close window, <kbd>Super</kbd>+<kbd>V</kbd> — toggle floating
- <kbd>Super</kbd>+<kbd>L</kbd> — lock, <kbd>Super</kbd>+<kbd>Backspace</kbd> — power menu

Full reference: [Keybindings](Keybindings).

### Terminal Games

```bash
aphotic play snake
aphotic play hangman
aphotic play guess
```

Snake's board sizes to your actual terminal window and speeds up as your score climbs; all three track a persisted best score/win record.

## Updating

```bash
cd Aphotic-Hypr
git pull
./install.sh
```

Or just `aphotic update` from anywhere once installed — it does the pull and re-deploy for you. Either way, your current configs are snapshotted first.

> [!WARNING]
> **Upgrading from 1.x to 2.0.0?** Agent tracking and Agent Graph are no longer automatic — they are separate, opt-in plugins. After updating, run:
> ```
> aphotic plugin install claude-hooks     # or codex-hooks / opencode-hooks
> aphotic plugin install agent-graph
> ```
> Without this, the bar's agent icon and the Agent Graph tab will be absent.

## Uninstalling

```bash
./uninstall.sh
```

Restores your most recent backup. Add `--purge-packages` to also remove what your profile installed (behind its own confirmation).

## Next Steps

1. **Read the docs** — [Installation](Installation), [Profiles & Layers](Profiles-and-Layers), [Theming](Theming), [Architecture](Architecture).
2. **Try different profile/layer combinations** — profiles and layers are just TOML, nothing stops you from forking one.
3. **Learn the keybindings** — see [Keybindings](Keybindings) for the complete reference.
4. **Explore Settings** (<kbd>Super</kbd>+<kbd>I</kbd>) — every category is worth a look, especially Personalization and Bar.
5. **Contribute** — see [Contributing](Contributing).

## Troubleshooting

If something doesn't work:

1. Check [Troubleshooting](Troubleshooting) for common issues.
2. Review `install.log` at the repo root.
3. Run `./install.sh --dry-run` to see the plan without changing anything.
4. Run `aphotic doctor` for a live dependency/config-drift check.
5. Open an issue on [GitHub](https://github.com/T-Crypt/Aphotic-Hypr/issues).
