# Installation Guide

This page covers how to install and set up Noctis-Hypr on your system.

## Prerequisites

- Arch Linux or a derivative (Noctis-Hypr is designed specifically for Arch/AUR)
- Hyprland installed and working
- Internet connection for package installation

## Installation Steps

### Clone the Repository

```bash
git clone https://github.com/T-Crypt/Noctis-Hypr.git
cd Noctis-Hypr
chmod +x install.sh
```

### Run the Installer

#### Interactive Mode (Recommended for first-time users)
```bash
./install.sh
```
This launches a wizard that will guide you through:
1. Selecting a base profile (`minimal` or `full`)
2. Choosing optional layers (`gaming`, `dev`, `ai`)  
3. Selecting a theme

#### Automated Installation
```bash
# Install with specific profile and layers
./install.sh --profile full --with gaming,dev

# Dry run to see what would be installed
./install.sh --profile full --with gaming,dev --dry-run

# Skip backup (not recommended)
./install.sh --profile full --with gaming,dev --no-backup
```

## Configuration File

After installation, Noctis-Hypr creates a `noctis.toml` file that stores your configuration choices. This file becomes the source of truth for all future installations and updates.

## Updating

To update to the latest version:

```bash
cd Noctis-Hypr
git pull
./install.sh
```

The installer will detect your existing configuration and re-resolve it against upstream changes, creating a new backup before applying any modifications.

## Uninstalling

If you want to remove Noctis-Hypr and restore your previous configuration:

```bash
./uninstall.sh
```

This will restore your most recent backup. If you also want to remove installed packages:

```bash
./uninstall.sh --purge-packages
```

## Command-Line Flags

| Flag | Effect |
|---|---|
| `--profile <minimal\|full>` | Selects the base package set |
| `--with <layer,layer,...>` | Comma-separated layers to merge in: `gaming`, `dev`, `ai` |
| `--theme <name>` | Pre-selects a theme |
| `--dry-run` | Prints the full resolved install plan and exits |
| `--no-backup` | Skips the pre-install config snapshot |
| `--keep-backups <N>` | How many timestamped backups to retain before pruning |
| `-h`, `--help` | Full flag reference |

## Backup System

Noctis-Hypr implements a safe backup system:
- Every installation creates a timestamped backup of your current configuration
- Backups are stored in `~/.config-backup/`
- The installer detects and reuses existing configurations to avoid repeated prompts
- Uninstalling restores the most recent backup automatically
