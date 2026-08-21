# Release Notes

## v1.2.0 - August 15, 2026

### Highlights

This release brings significant improvements to the theming system, adds new terminal games, and enhances overall stability.

### New Features

- **Enhanced Theming System**: Improved color scheme management and better theme integration
- **Terminal Games Integration**: Added `noctis play` command with Hangman, Snake, and Number Guessing games  
- **Better Documentation**: Comprehensive updates to all wiki pages with detailed usage instructions
- **Improved Error Handling**: More robust error messages and user feedback during installation

### Improvements

- **Quickshell Integration**: Updated to latest stable version with better performance
- **Package Resolution**: Enhanced deduplication logic for cleaner installations
- **Backup System**: Improved backup retention and restoration process
- **Installation Safety**: Additional safeguards during package installation

### Fixes

- **Theme Switching**: Resolved issues with theme switching in certain environments
- **Wallpaper Path Handling**: Fixed handling of special characters in wallpaper paths
- **Keybinding Conflicts**: Corrected conflicts in some configurations
- **Custom App Installations**: Fixed issues with custom app installations

## v1.1.0 - July 20, 2026

### Highlights

This release introduces a complete theming system and enhances developer experience with new tools.

### New Features

- **Complete Theming System**: CLI commands for theme management (`noctis theme`, `noctis wallpaper`)
- **Developer Layer**: Added comprehensive development tools (Neovim, tmux, fzf, etc.)
- **Multiple Color Schemes**: Support for various color schemes via wallust engine
- **Enhanced Documentation**: Updated documentation covering all new features

### Improvements

- **Quickshell Integration**: Refactored with new modules and improved performance
- **Installation Process**: Enhanced safety and user feedback
- **Package Resolution**: Improved deduplication and conflict resolution
- **Backup System**: Better retention options and restoration process

### Fixes

- **Backup Restoration**: Resolved issues with backup restoration during updates
- **Keybinding Conflicts**: Fixed conflicts in certain configurations  
- **Theme Application**: Corrected theme application for newer Firefox versions
- **Custom App Handling**: Improved custom app installation process

## v1.0.0 - June 10, 2026

### Highlights

Initial stable release of Noctis-Hypr with full feature set and robust installation system.

### Core Features

- **Declarative Configuration**: Package sets defined as data (TOML files)
- **Composable System**: Combine base profiles with optional layers without conflicts
- **Safe Installation**: Automatic backup creation before changes
- **Reversible Uninstall**: Easy restoration of previous configurations
- **Quickshell Integration**: Bar, launcher, notifications, OSD, lock, power menu, dashboard

### Profiles and Layers

- **Minimal Profile**: Essential packages only (Hyprland, Quickshell, Kitty, awww, Rofi)
- **Full Profile**: Complete Noctis experience with theming, shell tooling, media, file management
- **Gaming Layer**: GameMode, MangoHud, Steam
- **AI Layer**: Ollama (local AI backend)

### Key Components

- **Window Management**: Full Hyprland functionality with workspace switching and window controls
- **Bar System**: Left-side vertical bar with workspaces, active window, tray, clock, status icons
- **Launcher**: Unified search interface with multiple modes for apps, clipboard, emoji, windows, wallpaper
- **Notifications**: Mako-style popups in top-right corner  
- **OSD**: Volume/mic/brightness popups on change
- **Lock Screen**: Real PAM authentication via `swaylock`
- **Power Menu**: Lock, suspend, log out, hibernate, reboot, shut down

### Installation System

- **Interactive Wizard**: Guided setup for profile, layers, and theme selection
- **Automated Installation**: Command-line flags for scripted installations
- **Dry-run Mode**: Preview installation without making changes
- **Backup Management**: Automatic snapshots before changes
- **Update Handling**: Detection and re-resolution of upstream changes

## v0.1.0 - May 1, 2026

### Initial Development Release

This was the first development release that established the core architecture and basic functionality.

### Features

- **Basic Repository Structure**: Core directory layout and file organization
- **Initial Documentation**: Basic README with installation instructions
- **Core Profiles**: Minimal and full profile definitions
- **Gaming Layer**: Initial implementation of GameMode and MangoHud support
- **Quickshell Integration**: Foundation for bar, launcher, and notification system

### Development Focus

- **Architecture Design**: Declarative configuration approach using TOML files
- **Installation Logic**: Basic installation and uninstallation scripts
- **Backup System**: Initial backup creation and restoration process
- **Testing Framework**: Basic test suite for core functionality

## v0.0.1 - April 15, 2026

### Project Initialization

The very first version that established the project structure and initial concept.

### Features

- **Repository Setup**: Basic Git repository with standard files
- **Initial Documentation**: README outlining project goals and vision
- **Core Directory Structure**: Foundation for configuration files and scripts
- **Basic Scripts**: Initial installation and uninstallation scripts
- **Concept Documentation**: Initial documentation outlining the project's philosophy

### Development Approach

- **Minimal Implementation**: Focused on core functionality first
- **Modular Design**: Planning for profiles, layers, and extensibility
- **Safety First**: Emphasis on safe installation and easy uninstallation
- **Community Focus**: Designed to be easily extensible by users

## Roadmap Status

### Completed Milestones

1. **Identity System** - Replaced Pywal with wallust engine for color generation  
2. **Quickshell Shell** - Complete replacement of Waybar, Mako, Swaylock, and Rofi
3. **Gaming Profile** - Performance mode toggle and MangoHud integration
4. **Dev Environment** - Terminal and editor tooling integration
5. **Theming Architecture** - Complete theming system with CLI commands

### Upcoming Features

1. **Settings CLI** - Real `noctis doctor` drift check and GTK4 welcome window  
2. **Maintenance Tooling** - Versioning, migrations, and CI integration
3. **Advanced Gaming** - Performance profiles and Proton/Steam polish
4. **AI Workflow Integration** - Deeper AI CLI workflow integration on top of the `ai` layer

These release notes provide a comprehensive overview of Noctis-Hypr's evolution from initial concept to a fully-featured, stable system with rich documentation.