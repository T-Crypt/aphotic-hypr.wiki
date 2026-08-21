# Getting Started

This guide will help you get started with Noctis-Hypr and set up your desktop environment.

## Prerequisites

Before installing Noctis-Hypr, ensure you have:

1. **Arch Linux or a derivative** - Noctis-Hypr is designed specifically for Arch/AUR
2. **Hyprland installed** - The window manager must be working properly
3. **Internet connection** - For package installation and updates
4. **AUR helper** - Such as `yay`, `paru`, or `pacman` with AUR support

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/T-Crypt/Noctis-Hypr.git
cd Noctis-Hypr
chmod +x install.sh
```

### 2. Run the Installer

#### Interactive Mode (Recommended)

The interactive installer will guide you through selecting:
- Base profile (`minimal` or `full`)
- Optional layers (`gaming`, `dev`, `ai`) 
- Theme selection

```bash
./install.sh
```

#### Automated Installation

For automated setup without prompts:

```bash
# Install with full profile and gaming + dev layers
./install.sh --profile full --with gaming,dev

# Dry run to see what would be installed
./install.sh --profile full --with gaming,dev --dry-run
```

### 3. Configuration

After installation, Noctis-Hypr creates a `noctis.toml` file that stores your configuration choices. This file becomes the source of truth for all future installations and updates.

## Understanding Your Setup

### Profiles

Noctis-Hypr uses profiles to define base package sets:

- **Minimal**: Essential packages only (Hyprland, Quickshell, Kitty, awww, Rofi)
- **Full**: Complete Noctis experience with theming, shell tooling, media, file management, etc.

### Layers

Add-ons that extend your profile:

- **Gaming**: GameMode, MangoHud, Steam
- **Dev**: Neovim, tmux, fzf, ripgrep, fd, lazygit  
- **AI**: Ollama (local AI backend)

### Custom Apps

Add custom applications by editing `profiles/custom_apps.lst`. These are automatically included in your installation.

## Key Features to Explore

### Quickshell Integration

Noctis-Hypr replaces traditional components with a hand-vendored Quickshell shell:

- **Bar**: Left-side vertical bar with workspaces, active window, tray, clock, status icons
- **Launcher**: Search box with mode switching (`>`, `:`, `/`, `~`)  
- **Notifications**: Mako-style popups in top-right corner
- **OSD**: Volume/mic/brightness popups on change
- **Lock Screen**: Real PAM authentication via `swaylock`
- **Power Menu**: Lock, suspend, log out, hibernate, reboot, shut down

### Theming System

The theming system generates colors from wallpapers and applies them consistently:

```bash
# List available themes
noctis theme list

# Apply a specific theme  
noctis theme set <theme-name>

# Cycle through themes
noctis theme next    # Switch to next theme
noctis theme prev    # Switch to previous theme
```

### Keybindings

All keybindings are defined in `Configs/hypr/keybinds.lua`. The default shortcuts include:

- **Launcher**: `SUPER+A` or `SUPER+SPACE`
- **Apps**: `SUPER+T` (Kitty), `SUPER+E` (Thunar), `SUPER+C` (VS Code), `SUPER+F` (Firefox)
- **Window Management**: `SUPER+Q` (quit), `SUPER+V` (toggle floating), workspace switching
- **System**: `SUPER+L` (lock), `SUPER+BACKSPACE` (power menu)

## Updating Your Installation

To update to the latest version:

```bash
cd Noctis-Hypr
git pull
./install.sh
```

The installer will detect your existing configuration and re-resolve it against upstream changes, creating a new backup before applying modifications.

## Uninstalling

If you want to remove Noctis-Hypr and restore your previous configuration:

```bash
./uninstall.sh
```

This will restore your most recent backup. For complete removal including packages:

```bash
./uninstall.sh --purge-packages
```

## Next Steps

1. **Explore the documentation**: Check out the [Installation Guide](Installation), [Profiles & Layers](Profiles-and-Layers), and [Theming](Theming) pages for detailed information.
2. **Customize your setup**: Try different profile/layer combinations to find what works best for you.
3. **Learn keybindings**: Spend time familiarizing yourself with the default shortcuts.
4. **Try terminal games**: Use `noctis play` command to enjoy some fun terminal-based games.
5. **Contribute**: If you have improvements, consider contributing back to the project!

## Troubleshooting

If you encounter issues:

1. Check the [Troubleshooting](Troubleshooting) page for common solutions
2. Review installation logs in `install.log`
3. Run with `--dry-run` first to see what would be installed
4. Report issues on the [GitHub repository](https://github.com/T-Crypt/Noctis-Hypr/issues)

Welcome to Noctis-Hypr - enjoy your customized Hyprland experience!