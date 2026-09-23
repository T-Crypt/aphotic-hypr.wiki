# Profiles & Layers

Aphotic-Hypr uses a flexible system of profiles and layers to create customizable installations. This approach allows you to build exactly the setup you need without duplicating code or maintaining multiple repositories.

> Aphotic was previously known as **Noctis-Hypr**; the CLI, install script, and every setting listed below are the current, renamed project.

## Profiles

A **profile** defines the base package set for your installation. There are two main profiles:

### Minimal Profile
- Hyprland
- Quickshell (bar, launcher, notifications, OSD, lock, power menu, dashboard)
- Kitty terminal
- awww wallpaper engine
- The binaries the always-loaded Quickshell shell itself needs (wallust, grim/slurp/swappy, brightnessctl, pamixer for the volume keys, swaylock-effects, cava)
- The shell's fonts: Material Symbols for every icon, Inter, JetBrainsMono Nerd Font
- The default look: Papirus icons (recoloured per theme by papirus-folders), the Bibata cursor, adw-gtk3 for GTK apps
- The network and Bluetooth tray applets the bar opens (network-manager-applet, blueman)

This provides the bare essentials of a tiling desktop environment.

### Full Profile  
- Everything in `minimal`
- Complete Aphotic experience:
  - Firefox with Pywalfox theming, and VS Code
  - Shell tooling (ZSH, Powerlevel10k, Starship)
  - Media (mpv, pavucontrol, playerctl, btop)
  - File management (Thunar plus archive/GVFS plugins)
  - GTK settings tools (nwg-look, lxappearance)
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
- Ollama (local AI backend) plus [llmfit](https://github.com/AlexsJones/llmfit) hardware-aware model recommendations
- Enables a 15-minute local usage-tracking timer (aggregate token counts for the bar's agent popout)
- Unlocks (but doesn't itself install) the Agent Graph tab, AI Chat, Intelligence, and the bar's agent icon — off means those surfaces are absent, not just idle. Live per-session tracking and the Agent Graph tab are separate, opt-in **plugins** on top of this layer, not automatic — see [Plugin System](Plugin-System) and [Agentic Workflows](Agentic-Workflows) for exactly what's collected and how to turn each one on
- De-selecting this layer on a re-run disables the usage timer and stops Ollama/`llmfit` from being reinstalled — it doesn't touch any plugin you've installed, since those are opted into (and out of) independently

### Exploit Layer (and sublayers)
- Offensive-security tooling, most of it backed by the BlackArch repo, gated behind an explicit authorized-use disclaimer at install time — see [Security](Security)
- The bare `exploit` layer is a default bundle (recon + web + network); hand-pick instead with the focused sublayers: `exploit-recon`, `exploit-web`, `exploit-network`, `exploit-passwords` (with an optional, always-separate `exploit-wordlists` fetch), `exploit-reversing`, `exploit-forensics`, `exploit-reporting`

## Combining Profiles and Layers

You can combine any profile with any number of layers. For example:

```bash
# Minimal + Dev environment
./install.sh --profile minimal --with dev

# Full + Gaming + Dev
./install.sh --profile full --with gaming,dev

# Full + AI (no extra layers)
./install.sh --profile full --with ai

# Full + everything, including the default exploit bundle
./install.sh --profile full --with gaming,dev,ai,exploit
```

Running `./install.sh` with no flags at all installs the daily-driver setup (`full` profile, no optional layers) with zero prompts. Want the interactive wizard instead (a preset menu — `Everything` / `Daily driver` / `Cherry-pick` — falling through to per-layer prompts if you pick cherry-pick)? Add `--opt-in`.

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
├── base/                    # Base profiles
│   ├── minimal.toml         # Minimal package set
│   └── full.toml            # Full package set
├── layers/                  # Optional add-ons
│   ├── gaming.toml
│   ├── dev.toml
│   ├── ai.toml
│   ├── exploit.toml         # Default bundle: recon + web + network
│   ├── exploit-recon.toml
│   ├── exploit-web.toml
│   ├── exploit-network.toml
│   ├── exploit-passwords.toml
│   ├── exploit-wordlists.toml
│   ├── exploit-reversing.toml
│   ├── exploit-forensics.toml
│   └── exploit-reporting.toml
└── custom_apps.lst          # Custom application list
```
