# Technical FAQ

This page answers technical questions about the implementation details and inner workings of Noctis-Hypr.

## Architecture and Implementation

### How does the profile/layer system work internally?

The profile/layer system works through a TOML-based merging process:

1. **Base Profile Loading**: The system loads `profiles/base/<profile>.toml` 
2. **Layer Merging**: Selected layers from `profiles/layers/<layer>.toml` are merged
3. **Custom Apps Integration**: `profiles/custom_apps.lst` is automatically included
4. **Deduplication**: Packages are deduplicated across all sources to prevent conflicts
5. **Resolution**: The final package list is resolved and used for installation

This approach allows for flexible combinations without code duplication.

### What scripting languages are used?

Noctis-Hypr uses:
- **Bash** for installation scripts (`install.sh`, `uninstall.sh`)
- **Lua** for Hyprland configuration (`Configs/hypr/*.lua`)  
- **Python** for some utility scripts (`lib/install/python.sh`, `lib/toml/merge.py`)
- **Shell** for Quickshell components (QML/JavaScript)

### How is the installation process structured?

The installation process follows these stages:
1. **Initialization**: Set up environment and load configuration
2. **Detection**: Identify system requirements and AUR helper  
3. **Backup**: Create timestamped backup of current configs
4. **Resolution**: Merge profiles and layers into package list
5. **Validation**: Verify package list and system compatibility
6. **Installation**: Install packages using AUR helper
7. **Configuration**: Copy configuration files to `~/.config/`
8. **Finalization**: Update `noctis.toml` with resolved configuration

### What's the backup system architecture?

The backup system:
- Creates timestamped backups in `~/.config-backup/`
- Uses `rsync` or similar tools for efficient copying
- Maintains multiple backup levels (default 5 retained)
- Automatically detects and reuses existing configurations
- Restores from most recent backup on uninstall

## Configuration Management

### How does the `noctis.toml` file work?

The `noctis.toml` file serves as the source of truth:
- Generated during first installation
- Stores resolved profile, layers, and theme choices
- Used by re-runs to avoid repeated prompts
- Maintains installation timestamp for tracking
- Can be manually edited for advanced customization

### What's the difference between `custom.lua` and regular configuration?

`custom.lua` is a special file that:
- Never overwritten by installer once created
- Located at `~/.config/hypr/custom.lua`
- Used for custom Hyprland bindings and configurations
- Preserved across updates and re-installations
- Allows safe customization without losing changes

### How are themes generated and applied?

Theme generation follows this process:
1. **Wallpaper Input**: Uses selected wallpaper as color source
2. **Color Generation**: Wallust engine generates palette from wallpaper  
3. **Application**: Applies colors to supported applications
4. **State Tracking**: Maintains current theme/wallpaper state
5. **Integration**: Updates Quickshell and other components

### What's the Quickshell integration architecture?

Quickshell integration:
- Hand-vendored QML components in `Configs/quickshell/noctis/`
- No native C++ plugins required
- Color integration via wallust engine
- Modular design with separate services/components
- IPC interface for system integration

## Technical Implementation Details

### How does package deduplication work?

Package deduplication uses:
- **Set-based comparison**: Convert package lists to sets for comparison  
- **Order preservation**: Maintain original order where possible
- **Conflict resolution**: Handle duplicate packages gracefully
- **Dependency tracking**: Preserve dependency relationships
- **Performance optimization**: Efficient algorithms for large package lists

### What's the TOML merging logic?

The TOML merging logic:
- **Recursive merging**: Merges nested structures properly
- **Array handling**: Combines arrays with deduplication  
- **Metadata preservation**: Maintains profile and layer metadata
- **Error handling**: Graceful handling of merge conflicts
- **Validation**: Validates merged output before use

### How are keybindings managed?

Keybindings are managed through:
- `Configs/hypr/keybinds.lua` file
- Modular organization by function group
- Integration with Quickshell components  
- Custom binding support via `custom.lua`
- No conflict resolution required (handled by Hyprland)

### What's the CLI architecture?

The `noctis` CLI follows:
- **Command-based design**: Subcommands for different operations
- **State management**: Tracks current theme/wallpaper state
- **Integration points**: Connects to Quickshell and system services  
- **Error handling**: Comprehensive error messages and codes
- **Extensibility**: Modular design for future feature additions

## Performance and Optimization

### How does the system handle large package lists?

The system optimizes:
- **Lazy loading**: Load only necessary components
- **Efficient merging**: Optimized algorithms for package resolution  
- **Parallel processing**: Where possible, run operations in parallel
- **Memory management**: Efficient use of system resources
- **Caching**: Cache resolved configurations for faster re-runs

### What's the installation time optimization?

Installation optimizations include:
- **Pre-resolution**: Resolve packages before installation begins
- **Batch operations**: Group package installations where possible  
- **Parallel downloads**: Download multiple packages simultaneously
- **Efficient backups**: Use efficient backup methods
- **Progress indication**: Show clear progress during long operations

### How does the theming system maintain performance?

The theming system:
- **Local processing**: All color generation happens locally
- **Efficient algorithms**: Optimized color generation and application  
- **Caching**: Cache generated themes where appropriate
- **Minimal overhead**: Theme changes don't impact system performance significantly
- **Asynchronous updates**: Apply theme changes without blocking UI

## System Integration

### How does Noctis-Hypr integrate with Hyprland?

Integration points include:
- **Configuration loading**: Uses `hyprland.conf` to load Lua files
- **Keybinding management**: All keybindings defined in `keybinds.lua`
- **Window management**: Full integration with Hyprland's window controls  
- **Workspace handling**: Proper workspace switching and management
- **System events**: Integration with Hyprland's event system

### What are the Quickshell integration points?

Quickshell integration:
- **Bar components**: Left-side vertical bar with all necessary elements
- **Launcher modes**: Multiple search modes through single interface
- **Notification system**: Mako-style notifications
- **OSD support**: Volume/mic/brightness popups  
- **Lock screen**: PAM authentication via swaylock
- **Session management**: Power menu and dashboard integration

### How does the backup system work at a technical level?

Technical backup implementation:
- **Timestamped directories**: Each backup has unique timestamp
- **Hard links**: Use hard links where possible for efficiency  
- **File integrity**: Verify backup integrity before completion
- **Pruning logic**: Automatically remove old backups beyond limit
- **Restoration process**: Restore from most recent valid backup

## Advanced Features

### How does the terminal games system work?

Terminal games:
- **Modular design**: Each game as separate module
- **CLI integration**: Accessible through `noctis play` command  
- **State management**: Track game progress and scores
- **Cross-platform compatibility**: Work in any terminal environment
- **Performance optimization**: Lightweight implementations

### What's the AI layer architecture?

AI layer:
- **Ollama integration**: Connects to local AI backend
- **CLI access**: Command-line tools for interacting with models  
- **Workflow support**: Integration points for AI workflows
- **Resource management**: Efficient use of system resources
- **Extensible design**: Easy to add new AI tools and integrations

### How does the system handle multiple monitors?

Multi-monitor support:
- **Workspace distribution**: Automatic workspace distribution across displays
- **Bar positioning**: Configurable bar placement per monitor  
- **Window management**: Proper handling of window movement between displays
- **Theme application**: Consistent theming across all displays
- **Resolution detection**: Automatically detect and adapt to display configurations

## Troubleshooting Technical Issues

### How to debug installation problems?

Debugging approach:
1. **Check logs**: Review `install.log` for error details
2. **Dry-run mode**: Use `--dry-run` to see planned actions
3. **System verification**: Verify system requirements and dependencies  
4. **Manual execution**: Run individual steps manually to isolate issues
5. **Version checking**: Ensure all components are compatible versions

### What tools are available for system diagnostics?

Diagnostic tools:
- `noctis doctor` (planned) - System health check
- `install.log` analysis - Detailed installation logs  
- `noctis theme list` - Theme status and configuration
- Manual backup inspection - Check backup integrity
- Configuration file validation - Verify TOML syntax

### How to recover from corrupted installations?

Recovery methods:
1. **Uninstall**: Run `./uninstall.sh` to restore backup
2. **Manual restoration**: Restore from specific backup in `~/.config-backup/`
3. **Fresh install**: Clean reinstall with new configuration
4. **Custom recovery**: Manual configuration file restoration

## Future Technical Considerations

### Planned architectural improvements?

Future enhancements:
- **Enhanced module system**: More flexible component architecture  
- **Improved performance**: Optimized algorithms and better resource usage
- **Better error handling**: More robust error detection and reporting
- **Extended CLI**: Additional commands for advanced operations
- **Plugin architecture**: Support for third-party extensions

### How is the system designed for extensibility?

Extensibility features:
- **Modular design**: Components can be extended without breaking changes
- **Configuration-based**: Most behavior controlled through configuration files  
- **API access**: Clear interfaces for integration points
- **Open architecture**: Easy to add new components and features
- **Backward compatibility**: New versions maintain compatibility with existing setups

This technical FAQ provides detailed insights into how Noctis-Hypr works under the hood, helping advanced users understand and troubleshoot the system more effectively.