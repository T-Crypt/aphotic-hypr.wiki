# Architecture

Noctis-Hypr's architecture is designed around declarative configuration and composability, making it easy to customize while maintaining a consistent structure.

## Core Components

### Installation System
The installation process is handled by `install.sh`, which:
- Resolves profiles and layers at runtime
- Merges TOML configuration files 
- Creates backups before any changes
- Handles AUR helper detection
- Manages package installations

### Configuration Resolution
Rather than hardcoding package lists, Noctis-Hypr uses a declarative approach:
1. Base profile (`profiles/base/<profile>.toml`)
2. Selected layers (`profiles/layers/<layer>.toml`)  
3. Custom apps (`profiles/custom_apps.lst`)

All these are merged into a single resolved plan at install time.

### Backup System
Every installation creates a timestamped backup of your current configuration:
- Stored in `~/.config-backup/`
- Automatically detected and reused on re-runs
- Restored by `uninstall.sh`

## Directory Structure

```
Noctis-Hypr/
├── install.sh / uninstall.sh   # Thin orchestrators - wizard or flags in, resolved plan out
├── noctis.toml                 # Generated on first install: the resolved source of truth
├── lib/                        # Core libraries
│   ├── install/                # Wizard prompts, AUR helper detection, backups, config linking  
│   └── toml/                   # Profile + layer merge logic
├── profiles/                   # Package definitions (profiles and layers)
│   ├── base/                   # Base profiles
│   └── layers/                 # Optional layers
├── themes/                     # Swappable theme presets
├── Configs/                    # Actual configuration files that get installed
│   ├── quickshell/noctis/      # Hand-vendored Quickshell shell
│   ├── hypr/                   # Hyprland configurations
│   └── .local/                 # Local binaries and libraries
└── scripts/                    # Utility scripts
```

## Configuration Files

### Configs/hypr/
The `Configs/hypr/` directory contains Hyprland configuration files:
- `keybinds.lua` - All keybindings grouped logically
- `custom.lua` - Never overwritten by installer (for custom tweaks)
- `hyprland.conf` - Main Hyprland configuration that loads the Lua files

### Configs/quickshell/noctis/
The Quickshell shell is hand-vendored and contains:
- `config/` - Tokens, Config, GlobalConfig singletons
- `services/` - Colours (wallust-generated), Audio, Hypr, Players, Notifs, ...
- `components/` - Shared UI primitives  
- `modules/` - Bar, launcher, area picker, notifications, OSD, lock, session menu, dashboard

## Key Design Principles

### Declarative Over Hardcoded
Package sets live as data (TOML files) rather than bash arrays buried in install scripts. This makes configuration more maintainable and less error-prone.

### Composable, Not Monolithic
Profiles and layers can be combined freely without conflicts. Adding a layer doesn't require modifying base profiles.

### Safe to Run Twice
Every installation is snapshotted before changes are made. Re-running the installer detects existing configurations and reuses them instead of asking questions again.

### Reversible
The uninstall script restores your most recent backup automatically, making trying Noctis safe without permanent commitment.

### Protected Customization
`~/.config/hypr/custom.lua` is never touched by the installer once it exists. This allows you to add your own Hyprland tweaks without them being overwritten by updates or re-runs.

## TOML Merging Logic

The system uses a custom merging algorithm that:
1. Combines base profile with selected layers
2. Deduplicates packages across all sources  
3. Maintains package order and dependencies
4. Handles conflicts gracefully

This approach ensures that you can easily customize your installation without worrying about complex merge conflicts.

## CLI Integration

Noctis provides a command-line interface (`noctis`) for various tasks:
- Theme management (`noctis theme list`, `set`, `next`, `prev`)
- Wallpaper management (`noctis wallpaper -f <path>`, `--random`)
- Color scheme management (`noctis scheme set -n <scheme-name>`)
- Shell control (`noctis shell <ipc-call>`)

This CLI integrates with the Quickshell system to provide a unified interface for managing your desktop environment.