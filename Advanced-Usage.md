# Advanced Usage

This page covers advanced features and customization options for experienced users of Noctis-Hypr.

## Custom Configuration Files

### Customizing Hyprland Settings

The `~/.config/hypr/custom.lua` file is never overwritten by the installer, making it safe for customizations:

```lua
-- Add your own Hyprland bindings here
-- This file is loaded after the main configuration
```

You can add:
- Custom keybindings
- Window rules
- Workspace configurations
- Additional module configurations

### Extending Quickshell Components

Quickshell components can be extended by modifying files in `Configs/quickshell/noctis/`:

- `modules/` - Add or modify existing modules
- `services/` - Extend service integrations  
- `components/` - Customize UI primitives

## Advanced Theming

### Creating Custom Themes

To create a custom theme:
1. Create a new directory in `themes/`
2. Add your wallpaper files 
3. Configure color generation settings
4. Test with `noctis theme set <your-theme-name>`

### Theme State Management

The system tracks:
- Current theme name and wallpaper path
- Last used color schemes  
- Theme switching history
- Wallpaper directory structure

Use `noctis` CLI commands to manage this state effectively.

## Performance Optimization

### Package Selection Strategy

Choose packages based on your usage patterns:

```bash
# For minimal usage (developer focused)
./install.sh --profile minimal --with dev

# For gaming focus  
./install.sh --profile full --with gaming

# For AI workloads
./install.sh --profile full --with ai
```

### Resource Management

Monitor resource usage with:
- `htop` for system monitoring
- `btop` for detailed resource visualization (included in `full` profile)
- Quickshell performance metrics through the dashboard

## Automation and Scripting

### Using the CLI Tools

The `noctis` command provides powerful automation capabilities:

```bash
# Batch operations
noctis theme set dark
noctis wallpaper --random
noctis scheme set -n solarized

# Integration with other scripts
noctis shell "notify-send 'Theme changed' 'New theme applied'"
```

### Custom Scripts

Create custom scripts in `~/.local/bin/` that integrate with Noctis:

```bash
#!/bin/bash
# Example: backup current theme and wallpaper
echo "Current theme: $(noctis theme list | grep '*')"
echo "Current wallpaper: $(noctis wallpaper --status)"
```

## Development Environment Setup

### Dev Layer Integration

The `dev` layer provides comprehensive development tools:

- Neovim with plugins
- tmux for terminal multiplexing  
- fzf for fuzzy finding
- ripgrep for fast searching
- fd for file finding
- lazygit for Git interface

### AI Layer Integration

The `ai` layer sets up local AI capabilities:

- Ollama for running LLMs locally
- Integration points for AI workflows
- Command-line tools for interacting with local models

## Advanced Keybinding Customization

### Adding Custom Bindings

To add custom keybindings, edit `~/.config/hypr/custom.lua`:

```lua
-- Example: Add a custom binding for launching a specific app
bind = $mod, Return, exec, kitty
```

### Modifying Launcher Modes

The launcher supports multiple modes through prefixes:
- No prefix: Applications
- `>`: Clipboard history  
- `:`: Emoji picker
- `/`: Window switching
- `~`: Wallpaper selection

You can extend or modify these behaviors by editing the Quickshell configuration.

## Backup and Recovery

### Advanced Backup Management

The system maintains multiple backup levels:
1. Timestamped backups in `~/.config-backup/`
2. Configuration tracking via `noctis.toml` 
3. State preservation between installations

### Emergency Recovery

In case of issues:
1. Use `./uninstall.sh` to restore the most recent backup
2. Check `install.log` for detailed error information  
3. Reinstall with `--no-backup` flag if backup restoration fails

## Integration Points

### Third-Party Tool Integration

Noctis-Hypr integrates with various tools:
- Firefox via Pywalfox extension
- VS Code theming support
- GTK theme support (in progress)
- Media players through playerctl

### API Access

The system provides programmatic access through:
- `noctis` CLI commands
- Quickshell IPC interface  
- Configuration file APIs

## Troubleshooting Advanced Issues

### Debugging Installation Problems

Use these debugging techniques:

```bash
# Check what would be installed without making changes
./install.sh --dry-run

# Run with verbose output for detailed information
./install.sh --verbose

# Check configuration files for syntax errors
cat noctis.toml
```

### Performance Profiling

Monitor performance using:
- Built-in system tools (`htop`, `btop`)
- Quickshell dashboard metrics  
- Custom logging in scripts

## Community Contributions

### Extending Functionality

You can extend Noctis-Hypr by:
1. Creating new layers for specific use cases
2. Developing custom themes  
3. Contributing to the core system improvements
4. Sharing your configurations with the community

### Best Practices

When extending the system:
- Maintain compatibility with existing profiles and layers
- Follow the existing code style and conventions
- Document your changes clearly
- Test thoroughly before sharing

## Future Roadmap Integration

The system is designed to accommodate planned features:
- Enhanced gaming profile with performance modes
- More advanced AI workflow integration  
- Improved theming architecture
- Better maintenance tooling

These features will integrate seamlessly with existing installations.