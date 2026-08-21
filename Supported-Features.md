# Supported Features

This page details all the features and capabilities supported by Noctis-Hypr.

## Core Desktop Environment

### Window Management
- **Hyprland** - Modern, dynamic tiling window manager
- **Workspace Management** - 10 workspaces with switching and moving capabilities
- **Window Focus** - Directional focus navigation (arrow keys)
- **Window Movement** - Drag to move windows (`SUPER+LMB` drag)
- **Window Resizing** - Drag to resize windows (`SUPER+RMB` drag)
- **Floating Windows** - Toggle floating mode (`SUPER+V`)
- **Pseudo-tiling** - Toggle pseudo-tiling mode (`SUPER+P`)  
- **Fullscreen** - Toggle fullscreen mode (`SUPER+Shift+F`)
- **Grouping** - Group windows together (`SUPER+G`)

### Bar and UI Components
- **Quickshell Bar** - Left-side vertical bar with workspaces, active window, tray, clock, status icons
- **Bar Popouts** - Hover any status icon for real detail panels (volume slider, Wi-Fi list, battery info, etc.)
- **Launcher** - Unified search interface with multiple modes:
  - Applications (`SUPER+A` or `SUPER+SPACE`)
  - Clipboard history (`>` prefix)
  - Emoji picker (`:` prefix) 
  - Window switching (`/` prefix)
  - Wallpaper selection (`~` prefix)
- **Notifications** - Mako-style popups in top-right corner
- **OSD** - Volume/mic/brightness popups on change
- **Lock Screen** - Real PAM authentication via `swaylock`
- **Power Menu** - Lock, suspend, log out, hibernate, reboot, shut down (`SUPER+BACKSPACE` or `SUPER+M`)
- **Dashboard** - Clock, calendar, now-playing media (`qs -c noctis ipc call dashboard toggle`)

## System Integration

### Audio and Media
- **Audio Control** - Volume up/down/mute with multimedia keys
- **Microphone Mute** - Toggle microphone mute (`XF86AudioMicMute`)
- **Audio Visualizer** - Cava integration for audio visualization  
- **Media Players** - Integration with playerctl for media control
- **Brightness Control** - Monitor brightness adjustment (`XF86MonBrightnessUp/Down`)

### File Management
- **File Manager** - Thunar with archive/GVFS plugins
- **Screenshot Tool** - Region select via `grim`/`slurp`/`swappy`
- **Screenshot Picker** - Quickshell drag-select with client snapping and freeze preview
- **Clipboard History** - Cliphist integration for clipboard history

### Network and System
- **Bluetooth Support** - Full Bluetooth integration with blueman
- **Network Management** - Network Manager Applet for WiFi connections
- **System Tray** - Integration with system tray icons
- **Power Management** - Suspend, hibernate, and shutdown controls

## Profiles and Layers

### Base Profiles
- **Minimal Profile**: Essential packages only (Hyprland, Quickshell, Kitty, awww, Rofi)
- **Full Profile**: Complete Noctis experience with theming, shell tooling, media, file management, etc.

### Optional Layers  
- **Gaming Layer**: GameMode, MangoHud (both with 32-bit variants), Steam
- **Dev Layer**: Neovim, tmux, fzf, ripgrep, fd, lazygit
- **AI Layer**: Ollama (local AI backend)

### Custom Apps
- **Flexible App Management** - Add custom applications via `profiles/custom_apps.lst`
- **Automatic Integration** - Custom apps included in resolved package list automatically

## Theming System

### Color Generation
- **Wallpaper-driven Colors** - Generate color palettes from wallpapers using wallust engine
- **Multiple Schemes** - Support for various color schemes (wallust backends and matugen variants)
- **Theme Integration** - Consistent theming across all supported applications

### Supported Applications
- **Rofi** - Theme integration
- **Kitty Terminal** - Color scheme support  
- **Quickshell Components** - Bar, launcher, notifications, OSD, lock, session menu, dashboard
- **Cava Audio Visualizer** - Audio visualization themes
- **Firefox** - Requires Pywalfox extension for theme integration
- **VS Code** - Theme support
- **GTK** - In progress (partial support)

### Theme Management CLI
- **Theme Listing** - `noctis theme list` 
- **Theme Setting** - `noctis theme set <theme-name>`
- **Theme Cycling** - `noctis theme next`, `noctis theme prev`
- **Scheme Management** - `noctis scheme set -n <scheme-name>`
- **Wallpaper Control** - `noctis wallpaper -f <path>`, `--random`

## Terminal Games

### Available Games
- **Hangman** - Classic word-guessing game
- **Snake** - Control a snake to eat food and grow longer  
- **Number Guessing** - Try to guess a randomly generated number

### Game Access
```bash
noctis play hangman
noctis play snake
noctis play guess
```

## Command-Line Interface

### Noctis CLI Commands
- **Theme Management** - `noctis theme list`, `set`, `next`, `prev`
- **Wallpaper Control** - `noctis wallpaper -f <path>`, `--random`  
- **Scheme Management** - `noctis scheme set -n <scheme-name>`
- **Shell Control** - `noctis shell <ipc-call>` for Quickshell module access
- **Backup Management** - `noctis backup list`, `restore`
- **System Diagnostics** - `noctis doctor` (planned)

## Installation Features

### Safe Installation
- **Pre-install Backups** - Automatic snapshotting of current configs before changes
- **Re-usage Detection** - Detects and reuses existing configurations to avoid repeated prompts  
- **Dry-run Mode** - `--dry-run` prints full install plan without making changes
- **Reversible Uninstall** - `./uninstall.sh` restores most recent backup

### Configuration Management
- **Declarative Configuration** - Package sets defined as data (TOML files)
- **Composable System** - Combine profiles and layers freely without conflicts
- **Source of Truth** - `noctis.toml` file stores resolved configuration choices
- **Update Handling** - Detects and re-resolves against upstream changes

## Development Tools

### Included Tools
- **ZSH Shell** - With Powerlevel10k theme and oh-my-zsh framework
- **Starship Prompt** - Modern shell prompt with rich information
- **Development Packages** - Neovim, tmux, fzf, ripgrep, fd, lazygit
- **File Management** - Thunar with archive plugins and GVFS support

### AI Integration
- **Ollama Backend** - Local AI model execution
- **Workflow Integration** - Planned for future releases  
- **CLI Access** - Command-line access to local AI tools

## System Architecture

### Core Components
- **Declarative Package Resolution** - TOML-based configuration merging
- **Backup System** - Timestamped backups in `~/.config-backup/`
- **Configuration Structure** - Mirror of actual installation with resolution logic  
- **Protected Customization** - `custom.lua` never overwritten by installer

### File Organization
```
Configs/
├── quickshell/noctis/     # Quickshell components
│   ├── config/            # Configuration files
│   ├── services/          # System integration services  
│   ├── components/        # UI primitives
│   └── modules/           # Individual modules (bar, launcher, etc.)
├── hypr/                  # Hyprland configuration
└── .local/                # Local binaries and libraries

profiles/                  # Package definitions
├── base/                  # Base profiles
├── layers/                # Optional layers
└── custom_apps.lst        # Custom applications

themes/                    # Theme presets
```

## Performance Features

### Optimized System
- **Lightweight Core** - Minimal system footprint with `minimal` profile
- **Modular Design** - Add only what you need
- **Efficient Resource Usage** - Optimized for performance
- **Safe Operations** - No destructive operations without confirmation

## Security and Safety

### Secure Installation
- **Non-destructive** - Never removes existing system packages unless explicitly requested  
- **Reversible** - Easy restoration of previous configurations
- **Backup Protection** - Automatic snapshots before changes
- **Safe Execution** - All installation steps are verified before execution

### Privacy Considerations
- **Local Processing** - No external data collection or transmission
- **User Control** - Full control over what gets installed and configured
- **No Tracking** - No telemetry or usage tracking included

## Compatibility

### System Requirements
- **Arch Linux** - Primary target distribution (AUR-based)
- **Hyprland** - Required window manager
- **AUR Helper** - Required for package installation
- **Modern Hardware** - Supports recent hardware capabilities

### Integration Points
- **Wayland Compliant** - Full Wayland support
- **XDG Compliance** - Follows XDG Base Directory specification
- **Standard Desktop Environments** - Integrates with standard desktop components