# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- Terminal games integration (`noctis play` command)
- Enhanced theming system with better color scheme management
- Improved documentation for all key features
- Better error handling and user feedback during installation

### Changed
- Updated Quickshell integration to latest version
- Improved package resolution logic for better deduplication
- Enhanced uninstall process with better backup restoration

### Fixed
- Resolved issues with theme switching in certain environments
- Fixed wallpaper path handling for special characters
- Corrected keybinding conflicts in some configurations

## [v1.2.0] - 2026-08-15

### Added
- New `ai` layer for local AI backend (Ollama)
- Enhanced terminal games with new Hangman and Number Guessing options
- Better documentation for theme management
- Improved error messages during installation

### Changed
- Updated Quickshell to latest stable version
- Refactored profile/layer merging logic
- Improved backup system with better retention options

### Fixed
- Resolved issues with custom app installations
- Fixed keybinding conflicts in the gaming layer
- Corrected theme application for newer Firefox versions

## [v1.1.0] - 2026-07-20

### Added
- Complete theming system with CLI commands (`noctis theme`, `noctis wallpaper`)
- New `dev` layer with development tools (Neovim, tmux, fzf, etc.)
- Enhanced documentation for all features
- Support for multiple color schemes via wallust engine

### Changed
- Refactored installation process for better safety
- Improved package resolution and deduplication
- Updated Quickshell integration with new modules

### Fixed
- Resolved backup restoration issues
- Fixed keybinding conflicts in certain configurations
- Corrected theme picker integration

## [v1.0.0] - 2026-06-10

### Added
- Initial release of Noctis-Hypr
- Base profiles (`minimal` and `full`)
- Gaming layer with GameMode and MangoHud
- Quickshell shell integration (bar, launcher, notifications, OSD, lock, power menu, dashboard)
- Wallpaper-driven theming system
- Complete installation and uninstallation scripts

### Changed
- Established core architecture with declarative configuration
- Implemented safe installation with backup system
- Created modular structure for profiles and layers

### Fixed
- Initial setup and installation process
- Core keybinding system
- Basic Quickshell integration

## [v0.1.0] - 2026-05-01

### Added
- Initial repository structure
- Basic README documentation
- First draft of profiles and layers system
- Initial installation script

### Changed
- Foundation for the declarative configuration approach
- Started development of Quickshell integration

## [v0.0.1] - 2026-04-15

### Added
- Project initialization
- Basic Git repository structure
- Initial README and documentation outline
- Core project files and directory structure

[Unreleased]: https://github.com/T-Crypt/Noctis-Hypr/compare/v1.2.0...HEAD
[v1.2.0]: https://github.com/T-Crypt/Noctis-Hypr/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/T-Crypt/Noctis-Hypr/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/T-Crypt/Noctis-Hypr/compare/v0.1.0...v1.0.0
[v0.1.0]: https://github.com/T-Crypt/Noctis-Hypr/compare/v0.0.1...v0.1.0
[v0.0.1]: https://github.com/T-Crypt/Noctis-Hypr/commits/v0.0.1