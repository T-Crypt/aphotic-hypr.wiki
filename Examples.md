# Examples

This page provides practical examples of how to use Noctis-Hypr and its features in real-world scenarios.

## Installation Examples

### Basic Installation

Install with default interactive setup:
```bash
./install.sh
```

### Automated Installation

Install with specific configuration:
```bash
# Install full profile with gaming and dev layers
./install.sh --profile full --with gaming,dev

# Install minimal profile with AI layer
./install.sh --profile minimal --with ai

# Dry run to see what would be installed
./install.sh --profile full --with gaming,dev --dry-run
```

### Advanced Installation Options

```bash
# Skip backup creation (not recommended)
./install.sh --profile full --with gaming,dev --no-backup

# Keep only 3 backups instead of default 5
./install.sh --profile full --with gaming,dev --keep-backups 3

# Install without AUR helper confirmation prompts
./install.sh --profile full --with dev --assume-yes
```

## Profile and Layer Combinations

### Developer Setup

For a developer-focused environment:
```bash
./install.sh --profile full --with dev
```

This combination provides:
- Full desktop experience
- Development tools (Neovim, tmux, fzf, etc.)
- Shell enhancements (ZSH, Powerlevel10k, Starship)
- Terminal and file management tools

### Gaming Rig

For a gaming-focused setup:
```bash
./install.sh --profile full --with gaming
```

This combination includes:
- Full desktop experience  
- GameMode for performance optimization
- MangoHud for performance monitoring
- Steam for game management

### AI Workbench

For an AI-focused environment:
```bash
./install.sh --profile full --with ai
```

This setup provides:
- Full desktop experience
- Ollama for local AI model execution
- Terminal and command-line tools for AI workflows

### Hybrid Setup

For users wanting multiple capabilities:
```bash
# Full with gaming, dev, and AI
./install.sh --profile full --with gaming,dev,ai

# Minimal with dev and gaming
./install.sh --profile minimal --with dev,gaming
```

## Theme Examples

### Setting Themes

```bash
# List available themes
noctis theme list

# Apply a specific theme
noctis theme set dracula

# Cycle through themes
noctis theme next    # Switch to next theme
noctis theme prev    # Switch to previous theme

# Set wallpaper and theme together
noctis wallpaper -f ~/Pictures/wallpaper.jpg
noctis theme set solarized
```

### Theme Management

```bash
# Get current theme info
noctis theme list | grep "*"

# Apply color scheme manually
noctis scheme set -n gruvbox

# Random wallpaper selection
noctis wallpaper --random
```

## Keybinding Examples

### Customizing Keybindings

Add custom keybindings by editing `~/.config/hypr/custom.lua`:
```lua
-- Example custom bindings
bind = $mod, Return, exec, kitty
bind = $mod, F1, exec, firefox
bind = $mod, Shift, Q, killactive
```

### Launcher Usage

The launcher supports multiple modes:
```bash
# Launch launcher (default)
SUPER+A or SUPER+SPACE

# Clipboard history  
> 

# Emoji picker
: 

# Window switching
/ 

# Wallpaper selection
~ 
```

## Quickshell Integration Examples

### Dashboard Access

```bash
# Toggle dashboard
qs -c noctis ipc call dashboard toggle

# Open specific module
qs -c noctis ipc call bar open
qs -c noctis ipc call launcher open
```

### Notification Management

```bash
# Clear all notifications
makoctl dismiss-all

# Get notification status
noctis shell "notify-send 'Status' 'Notifications working'"
```

## Terminal Games

### Playing Games

```bash
# Play hangman
noctis play hangman

# Play snake  
noctis play snake

# Play number guessing
noctis play guess
```

### Game Features

All games support:
- Keyboard controls
- Score tracking
- Exit via `q` or `ESC`
- Integration with system keyboard layout

## Backup and Recovery Examples

### Backup Management

```bash
# View backup status
ls -la ~/.config-backup/

# Restore from specific backup
./uninstall.sh --backup-name 2026-08-15_14-30-45

# List available backups
noctis backup list
```

### Uninstallation

```bash
# Standard uninstallation (restores most recent backup)
./uninstall.sh

# Uninstall and remove packages
./uninstall.sh --purge-packages

# Force uninstall without confirmation
./uninstall.sh --force
```

## Advanced Configuration Examples

### Custom Package List

Add custom applications by editing `profiles/custom_apps.lst`:
```bash
# Add to profiles/custom_apps.lst
code
obs-studio
qbittorrent
```

Then install with:
```bash
./install.sh --profile full --with dev
```

### System Monitoring

```bash
# Monitor system resources
btop

# Check package installations
pacman -Q | grep -E "(kitty|rofi|hyprland)"

# View current configuration
cat ~/.config/hypr/hyprland.conf
```

## Performance Examples

### Resource Usage Monitoring

```bash
# Monitor CPU and memory
htop

# Detailed resource monitoring  
btop

# Check disk usage
df -h

# Monitor network
nethogs
```

### Optimization Tips

```bash
# Use minimal profile for better performance
./install.sh --profile minimal

# Disable unnecessary layers
./install.sh --profile full --with dev

# Clean system cache regularly
sudo pacman -Sc
```

## Troubleshooting Examples

### Common Issues and Solutions

#### Keybindings Not Working
```bash
# Check configuration file syntax
cat ~/.config/hypr/keybinds.lua

# Restart Hyprland
SUPER+Shift+Q

# Reinstall with backup restoration
./uninstall.sh && ./install.sh --profile full --with dev
```

#### Theme Issues
```bash
# Reset theme to default
noctis theme set default

# Clear cache and reapply
rm -rf ~/.cache/wallust/
noctis theme next
```

#### Installation Failures
```bash
# Check logs
cat install.log

# Run with verbose output
./install.sh --verbose

# Dry run to see plan
./install.sh --dry-run
```

## Integration Examples

### With Other Tools

#### Firefox Theming
```bash
# Install Pywalfox extension for Firefox theming
# Then use:
noctis theme set solarized
```

#### VS Code Integration
```bash
# Themes are automatically applied to VS Code
# Check that the "Dracula" or other themes are installed in VS Code
```

### Workflow Examples

#### Development Workflow
1. Install: `./install.sh --profile full --with dev`
2. Start coding: `code` 
3. Use terminal: `kitty`
4. Monitor performance: `btop`

#### Gaming Workflow  
1. Install: `./install.sh --profile full --with gaming`
2. Launch Steam: `steam`
3. Monitor performance: `mangohud`
4. Toggle fullscreen: `SUPER+Shift+F`

#### AI Workflow
1. Install: `./install.sh --profile full --with ai`
2. Start Ollama: `ollama serve`
3. Use CLI tools: `noctis play guess` 
4. Monitor resources: `htop`

## Customization Examples

### Personalizing Your Setup

#### Custom Keybindings
Add to `~/.config/hypr/custom.lua`:
```lua
-- Add custom application launcher
bind = $mod, F12, exec, alacritty -e zsh

-- Add volume control shortcuts
bind = , XF86AudioRaiseVolume, exec, pactl set-sink-volume @DEFAULT_SINK@ +5%
bind = , XF86AudioLowerVolume, exec, pactl set-sink-volume @DEFAULT_SINK@ -5%
```

#### Custom Themes
Create a custom theme in `themes/`:
```bash
# Create theme directory
mkdir themes/mytheme

# Add wallpaper files
cp ~/Pictures/wallpaper.jpg themes/mytheme/

# Test with:
noctis theme set mytheme
```

These examples provide practical guidance for using Noctis-Hypr in various scenarios. Each example demonstrates real-world usage patterns and helps users understand how to customize their setup for specific needs.