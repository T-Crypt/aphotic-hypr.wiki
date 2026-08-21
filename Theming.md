# Theming

Noctis-Hypr features a comprehensive theming system that generates colors from wallpapers and applies them consistently across your entire desktop environment.

## Theme System Overview

The theming system uses wallpaper-driven color generation with:
- Wallust engine for color palette generation
- Automatic application to multiple components
- Theme switching capabilities
- State tracking for current theme and wallpaper

## Supported Applications

Theming is applied to:
- Rofi
- Kitty terminal
- Quickshell (bar, launcher, notifications, OSD, lock, session menu, dashboard)
- Cava audio visualizer  
- Firefox (requires Pywalfox extension)
- VS Code
- GTK (in progress)

## Theme Commands

### Listing Themes
```bash
noctis theme list
```

### Setting a Specific Theme
```bash
noctis theme set <theme-name>
```

### Cycling Through Themes
```bash
noctis theme next    # Switch to next theme
noctis theme prev    # Switch to previous theme
```

### Managing Color Schemes
```bash
noctis scheme set -n <scheme-name>  # Apply a named color scheme
```

### Wallpaper Management
```bash
noctis wallpaper -f <path>     # Set specific wallpaper
noctis wallpaper --random      # Pick random wallpaper
```

## Theme Integration

The system automatically tracks your current theme and wallpaper state, enabling:
- Seamless cycling through themes
- Real-time palette updates when schemes are changed
- Integration with Quickshell's color system via wallust engine

## Theme Picker Integration

Noctis features a complete theming system with:
- CLI commands for theme management
- Automatic palette regeneration when schemes change  
- State tracking for current theme and wallpaper
- Support for multiple color schemes (wallust backends and matugen variants)

## Creating Custom Themes

Themes are stored in the `themes/` directory. Each theme follows a consistent structure that allows the system to automatically generate color palettes from wallpapers.

## Manual Theme Switching

You can manually switch themes by:
1. Running `noctis theme list` to see available themes
2. Using `noctis theme set <theme-name>` to apply a specific theme
3. Using `noctis wallpaper -f <path>` to set a specific wallpaper

## Quickshell Integration

Quickshell's components are fully integrated with the theming system:
- Bar colors update automatically with wallpaper changes
- Launcher and notification colors follow the current theme
- All UI elements adapt to the current color scheme

## Firefox Theming

For Firefox integration, you must install the [Pywalfox extension](https://addons.mozilla.org/en-US/firefox/addon/pywalfox/). Without this extension, Firefox theming will not work.

## GTK Theming

GTK theming is currently in progress and will be fully integrated in future releases. For now, themes are primarily applied to terminal applications and desktop components.

## Theme State Management

The system maintains state about:
- Current theme name
- Current wallpaper path  
- Last used color scheme
- Theme switching history

This allows for seamless theme cycling and ensures that your desktop environment remains consistently themed even across reboots or system updates.