# Keybindings

All keybindings in Noctis-Hypr are defined in `Configs/hypr/keybinds.lua` and organized by function group.

## Launcher

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>A</kbd> or <kbd>Super</kbd> + <kbd>Space</kbd> | Open the launcher (apps, clipboard, emoji, windows, wallpaper) |

## Apps & Tools

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>T</kbd> | Launch Kitty terminal |
| <kbd>Super</kbd> + <kbd>E</kbd> | Launch Thunar file manager |
| <kbd>Super</kbd> + <kbd>C</kbd> | Launch VS Code |
| <kbd>Super</kbd> + <kbd>F</kbd> | Launch Firefox |
| <kbd>Super</kbd> + <kbd>S</kbd> | Screenshot — region select via `grim`/`slurp`/`swappy`. The Quickshell picker (drag-select with client snapping + freeze preview) is available via `qs -c noctis ipc call picker open` |
| <kbd>Super</kbd> + <kbd>W</kbd> | Change wallpaper (random pick) — open the launcher and type `~` to pick a specific one instead |

## Shell (Quickshell)

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>L</kbd> | Lock screen |
| <kbd>Super</kbd> + <kbd>Backspace</kbd> | Session / power menu — lock, suspend, log out, hibernate, reboot, shut down |
| <kbd>Super</kbd> + <kbd>M</kbd> | `wlogout` (fallback power menu) |
| <kbd>Super</kbd> + <kbd>B</kbd> | Restart Quickshell |

## Windows & Layout

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>Q</kbd> | Quit the focused window |
| <kbd>Super</kbd> + <kbd>V</kbd> | Toggle floating |
| <kbd>Super</kbd> + <kbd>P</kbd> | Toggle pseudo-tiling |
| <kbd>Super</kbd> + <kbd>J</kbd> | Toggle split direction |
| <kbd>Super</kbd> + <kbd>G</kbd> | Toggle group |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | Toggle fullscreen |
| <kbd>Super</kbd> + <kbd>&larr;</kbd>/<kbd>&rarr;</kbd>/<kbd>&uarr;</kbd>/<kbd>&darr;</kbd> | Move focus between windows |
| <kbd>Super</kbd> + <kbd>LMB</kbd> drag | Move window |
| <kbd>Super</kbd> + <kbd>RMB</kbd> drag | Resize window |

## Workspaces

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>0</kbd>–<kbd>9</kbd> | Switch to workspace |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>0</kbd>–<kbd>9</kbd> | Move window to workspace |
| <kbd>Super</kbd> + Scroll | Cycle workspaces |

## Media & Brightness

| Keys | Action |
| :-- | :-- |
| <kbd>XF86AudioRaiseVolume</kbd> / <kbd>XF86AudioLowerVolume</kbd> | Volume up/down |
| <kbd>XF86AudioMute</kbd> | Toggle mute |
| <kbd>XF86AudioMicMute</kbd> | Toggle mic mute |
| <kbd>XF86MonBrightnessUp</kbd> / <kbd>XF86MonBrightnessDown</kbd> | Brightness up/down |

## Launcher Modes

The launcher (`SUPER+A` or `SUPER+SPACE`) supports multiple modes through prefix characters:

| Type | Mode | Backed by |
|:--:|---|---|
| *(nothing)* | Search & launch installed apps | Desktop entries |
| `>` | Clipboard history | `cliphist` |
| `:` | Emoji picker | `Configs/rofi/emoji.txt` |
| `/` | Switch to an open window | Hyprland's own window list |
| `~` | Change wallpaper | Files in `~/.config/awww` |

## Customization

Custom keybindings can be added by editing `~/.config/hypr/custom.lua`. This file is never overwritten by the installer, so you can safely add your own bindings without them being lost during updates.

## Quickshell Integration

The launcher and other Quickshell components integrate with the keybinding system:
- Launcher modes provide quick access to different functions
- All Quickshell modules (bar, notifications, OSD, lock, session menu) are accessible via keyboard shortcuts
- The system supports both traditional and modern UI interactions

## Tips for Keybinding Usage

1. **Learn the basic navigation** - Master workspace switching and window movement before adding complex bindings
2. **Use the launcher effectively** - The prefix modes make it easy to access clipboard history, emoji, windows, and wallpapers quickly
3. **Customize sparingly** - Only add custom keybindings for frequently used actions
4. **Test after updates** - New versions might change some default bindings

## Common Workflow Shortcuts

- `SUPER+A` - Access all applications, tools, and system functions  
- `SUPER+T` - Quick terminal access
- `SUPER+W` - Wallpaper cycling
- `SUPER+L` - Lock screen (secure your session)
- `SUPER+BACKSPACE` - System menu for power options