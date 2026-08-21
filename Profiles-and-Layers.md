# Profiles & Layers

Noctis-Hypr uses a flexible system of profiles and layers to create customizable installations. This approach allows you to build exactly the setup you need without duplicating code or maintaining multiple repositories.

## Profiles

A **profile** defines the base package set for your installation. There are two main profiles:

### Minimal Profile
- Hyprland
- Quickshell (bar, launcher, notifications, OSD, lock, power menu, dashboard)
- Kitty terminal
- awww wallpaper engine
- Rofi (for app launching)

This provides the bare essentials of a tiling desktop environment.

### Full Profile  
- Everything in `minimal`
- Complete Noctis experience:
  - Theming (Pywal, Pywalfox, Dracula GTK/icons)
  - Shell tooling (ZSH, Powerlevel10k, Starship)
  - Media (mpv, Cava, Swappy)
  - File management (Thunar plus archive/GVFS plugins)
  - Bluetooth support
  - SDDM login manager

## Layers

A **layer** is an optional add-on that extends your base profile. Layers are additive and automatically deduplicate against each other:

### Gaming Layer
- GameMode
- MangoHud (both with 32-bit variants)  
- Steam

### Dev Layer
- Neovim
- tmux
- fzf
- ripgrep
- fd
- lazygit

### AI Layer
- Ollama (local AI backend)

## Combining Profiles and Layers

You can combine any profile with any number of layers. For example:

```bash
# Minimal + Dev environment
./install.sh --profile minimal --with dev

# Full + Gaming + Dev
./install.sh --profile full --with gaming,dev

# Full + AI (no extra layers)
./install.sh --profile full --with ai
```

## Custom Apps

Custom applications can be added by editing `profiles/custom_apps.lst`. This file is automatically included in the resolved package list during installation.

## Configuration Structure

The profile and layer system works by merging TOML files:
1. Base profile (`profiles/base/<profile>.toml`) 
2. Selected layers (`profiles/layers/<layer>.toml`)
3. Custom apps (`profiles/custom_apps.lst`)

All packages are deduplicated during the merge process to prevent conflicts.

## File Structure

```
profiles/
├── base/                 # Base profiles
│   ├── minimal.toml      # Minimal package set
│   └── full.toml         # Full package set  
├── layers/               # Optional add-ons
│   ├── gaming.toml       # Gaming tools
│   ├── dev.toml          # Development tools
│   └── ai.toml           # AI tools
└── custom_apps.lst       # Custom application list
```
