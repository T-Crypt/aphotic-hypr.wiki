# Troubleshooting

This page covers common issues and solutions when using Noctis-Hypr.

## Installation Issues

### "Permission denied" errors during installation

**Cause**: Missing execute permissions on install script
**Solution**: 
```bash
chmod +x install.sh
```

### Package installation failures

**Cause**: AUR helper not detected or network issues
**Solution**: 
1. Ensure you have an AUR helper installed (yay, paru, etc.)
2. Check your internet connection
3. Run with `--no-backup` flag if backup creation is causing issues
4. Try running `./install.sh --dry-run` first to see what would be installed

### Backup creation failures

**Cause**: Insufficient disk space or permission issues
**Solution**: 
1. Check available disk space in your home directory
2. Ensure you have write permissions to `~/.config-backup/`
3. Run with `--no-backup` flag if backups aren't needed

## Theme Issues

### Firefox not picking up theme

**Cause**: Missing Pywalfox extension
**Solution**: Install the [Pywalfox extension](https://addons.mozilla.org/en-US/firefox/addon/pywalfox/) from the Firefox Add-ons website

### Quickshell components not themed properly

**Cause**: Wallust engine not running or color generation failed
**Solution**: 
1. Run `noctis theme list` to check available themes
2. Try manually setting a theme with `noctis theme set <theme-name>`
3. Check that wallust is installed and working

### Theme cycling not working

**Cause**: Missing state tracking or configuration issues
**Solution**: 
1. Verify that `noctis` CLI commands work properly
2. Check that the theme system is properly initialized
3. Restart Quickshell with `SUPER+B` if needed

## System Integration Issues

### Keybindings not working

**Cause**: Hyprland configuration errors or conflicts
**Solution**: 
1. Check `~/.config/hypr/keybinds.lua` for syntax errors
2. Verify that custom.lua is not conflicting with default bindings
3. Restart Hyprland (`SUPER+Shift+Q`) to reload configuration

### Quickshell not launching properly

**Cause**: Missing dependencies or incorrect installation
**Solution**: 
1. Ensure all required packages are installed (check `full` profile)
2. Verify that the Quickshell components are correctly placed in `Configs/quickshell/noctis/`
3. Restart Quickshell with `SUPER+B`

### Wallpaper changes not applying

**Cause**: awww or wallust not running properly
**Solution**: 
1. Check that awww is installed and running
2. Verify that the wallpaper directory contains valid images
3. Try manually setting wallpaper with `noctis wallpaper -f <path>`

## Performance Issues

### Slow startup times

**Cause**: Too many applications launching at startup
**Solution**: 
1. Review your profile and layers combination
2. Consider using minimal profile for faster startup
3. Check if any background processes are taking excessive time

### High CPU usage

**Cause**: Background services or unnecessary processes
**Solution**: 
1. Use `htop` to identify high-CPU processes
2. Review the packages installed in your configuration
3. Check Quickshell components for resource-heavy operations

## Common Commands for Diagnosis

### Check current theme
```bash
noctis theme list
```

### Check wallpaper status  
```bash
noctis wallpaper --status
```

### Verify installation
```bash
./install.sh --dry-run
```

### View logs
```bash
cat install.log
```

## Recovery Options

### Restore from backup
If something goes wrong, use the uninstall script:
```bash
./uninstall.sh
```
This will restore your most recent backup automatically.

### Reinstall cleanly
To start fresh:
1. Backup any custom configurations you want to keep
2. Remove the repository: `rm -rf Noctis-Hypr`
3. Clone again and reinstall

### Debug installation
Run with verbose output to see detailed progress:
```bash
./install.sh --verbose
```

## Environment-specific Issues

### Arch Linux specific issues

**Cause**: Repository or package availability problems
**Solution**: 
1. Ensure your system is up-to-date: `sudo pacman -Syu`
2. Verify that AUR helpers are working properly
3. Check that required repositories (extra, community) are enabled

### Hyprland version compatibility

**Cause**: Newer/older Hyprland versions causing incompatibilities
**Solution**: 
1. Ensure you're using a supported Hyprland version
2. Check for any breaking changes in recent releases
3. Consider updating to the latest stable version

## Reporting Issues

When reporting issues, include:
- Your profile and layers combination
- Error messages from installation or runtime  
- System information (Arch Linux version, Hyprland version)
- Steps to reproduce the issue
- Any customizations you've made

This information helps in diagnosing problems more quickly and providing better solutions.