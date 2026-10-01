# Keybindings

Nearly every keybind lives in one place — [`Configs/hypr/keybinds.lua`](https://github.com/T-Crypt/Aphotic-Hypr/blob/main/Configs/hypr/keybinds.lua) — grouped as below. Some shell IPC calls have no keybind on purpose and are for scripts only (for example `bar setSkin`, `inference enter`/`exit`). One exception: `SUPER+SHIFT+W` (see Quickshell Surfaces below) is bound at runtime by the shell itself, not `keybinds.lua`, because it only exists while a plugin needs it.

The keybinds cheatsheet (`SUPER+K`) and the launcher's `!` mode both read Hyprland's own live bind table, not this page or `keybinds.lua` directly — so after editing `keybinds.lua` or pulling an update that changes it, run `aphotic reload --full` (or fully restart Hyprland) to see the change reflected there. A plain `aphotic reload` only reloads Quickshell's own modules and never touches Hyprland's bind table.

## Launcher

See [Supported Features](Supported-Features) for what each prefix mode does inside the launcher.

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>A</kbd> or <kbd>Super</kbd> + <kbd>Space</kbd> | Open the launcher (apps, clipboard, emoji, windows, themes and wallpapers, projects, settings, keybinds, calculator) |

## Apps & Tools

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>T</kbd> | Launch Kitty |
| <kbd>Super</kbd> + <kbd>E</kbd> | Launch Thunar |
| <kbd>Super</kbd> + <kbd>C</kbd> | Launch VS Code |
| <kbd>Super</kbd> + <kbd>F</kbd> | Launch Firefox |
| <kbd>Super</kbd> + <kbd>S</kbd> | Screenshot — simple region select via `grim`/`slurp`/`swappy`, no extra frills |
| <kbd>Super</kbd> + <kbd>W</kbd> | Open the wallpaper picker over the desktop (wallpapers in the active theme) |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>W</kbd> | Browse every theme's wallpapers in the launcher |
| <kbd>Super</kbd> + <kbd>,</kbd> / <kbd>Super</kbd> + <kbd>.</kbd> | Cycle to the previous/next theme (`aphotic theme prev`/`next`) |
| <kbd>Super</kbd> + <kbd>B</kbd> | Restart the Quickshell daemon (`aphotic-shell.service`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Aphotic recovery surface — the one bind that still works when the shell itself won't start |

## Quickshell Surfaces

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>D</kbd> | Command Center (tabbed dashboard overlay) |
| <kbd>Super</kbd> + <kbd>I</kbd> | Settings Control Center |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> | Intelligence quick-chat popout |
| <kbd>Super</kbd> + <kbd>N</kbd> | Toggle notification center |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>N</kbd> | Clear all notifications |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>D</kbd> | Toggle Do Not Disturb |
| <kbd>Super</kbd> + <kbd>Y</kbd> | AUR/official package search + install (Arch-only; no-ops if neither `yay` nor `paru` is on PATH) |
| <kbd>Super</kbd> + <kbd>L</kbd> | Lock screen |
| <kbd>Super</kbd> + <kbd>Backspace</kbd> | Session / power menu — lock, suspend, log out, hibernate, reboot, shut down |
| <kbd>Super</kbd> + <kbd>M</kbd> | Session menu (same as <kbd>Super</kbd> + <kbd>Backspace</kbd>) |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Cycle bar style (Full → Dock → Taskbar → Minimal → Capsule) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd> | Open the plugin workspace host — only bound while an installed plugin registers one (e.g. Agent Audit, Dev Ports); see [Supported Features](Supported-Features#workspace-host). Unlike every other bind on this page, this one is set at runtime, not in `keybinds.lua` |
| <kbd>Super</kbd> + <kbd>K</kbd> | Toggle the keybinds cheatsheet |

> `SUPER+SHIFT+W` needs two things at once: a plugin installed that registers a workspace surface, and that plugin's required capability layer active in your installed profile. If a workspace plugin is installed but the combo still does nothing, run `aphotic doctor` — a `no layers recorded in aphotic.toml` line there means the layer check has nothing to match against, which is also what leaves the Settings → System profile reading blank.

## Screen Capture

The real Quickshell picker (drag-select with live client-window snapping and a freeze-mode preview), distinct from the plain <kbd>Super</kbd>+<kbd>S</kbd> script above.

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Open the picker |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>S</kbd> | Open the picker in freeze-mode (screen freezes first, then select) |
| <kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | Open the picker, copy to clipboard only (no file saved) |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | Freeze-mode + clipboard-only combined |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd> | Eyedropper — click a pixel to copy its hex color to the clipboard |

## Media, Audio & Brightness

| Keys | Action |
| :-- | :-- |
| <kbd>XF86AudioPlay</kbd> / <kbd>XF86AudioPause</kbd> | Play/pause the active MPRIS player |
| <kbd>XF86AudioNext</kbd> / <kbd>XF86AudioPrev</kbd> | Next/previous track |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>O</kbd> | Cycle audio output device |
| <kbd>XF86AudioRaiseVolume</kbd> / <kbd>XF86AudioLowerVolume</kbd> | Volume up/down |
| <kbd>XF86AudioMute</kbd> | Toggle mute |
| <kbd>XF86AudioMicMute</kbd> | Toggle mic mute |
| <kbd>XF86MonBrightnessUp</kbd> / <kbd>XF86MonBrightnessDown</kbd> | Brightness up/down |

## Windows & Layout

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>Q</kbd> | Close the focused window |
| <kbd>Super</kbd> + <kbd>Alt</kbd> + <kbd>Q</kbd> | Force-kill the focused window |
| <kbd>Super</kbd> + <kbd>V</kbd> | Toggle floating |
| <kbd>Super</kbd> + <kbd>P</kbd> | Toggle pseudo-tiling |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>F</kbd> | Toggle pin (keep window on every workspace) |
| <kbd>Super</kbd> + <kbd>J</kbd> | Toggle split direction |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | Toggle fullscreen |
| <kbd>Super</kbd> + <kbd>&larr;</kbd>/<kbd>&rarr;</kbd>/<kbd>&uarr;</kbd>/<kbd>&darr;</kbd> | Move focus between windows |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>&larr;</kbd>/<kbd>&rarr;</kbd>/<kbd>&uarr;</kbd>/<kbd>&darr;</kbd> | Move (swap) the focused window in a direction |
| <kbd>Alt</kbd> + <kbd>Tab</kbd> | Open the window switcher on the next window (see [Window switcher](#window-switcher)) |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Open the window switcher on the previous window |
| <kbd>Super</kbd> + <kbd>G</kbd> | Toggle group |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>H</kbd> / <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>L</kbd> | Cycle group tabs backward/forward |
| <kbd>Super</kbd> + <kbd>LMB</kbd> drag | Move window |
| <kbd>Super</kbd> + <kbd>RMB</kbd> drag | Resize window |

## Window switcher

<kbd>Alt</kbd>+<kbd>Tab</kbd> opens an overlay that snapshots every window once. While it's open (holding <kbd>Alt</kbd> is optional for every key below):

| Keys | Action |
| :-- | :-- |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | Next / previous window |
| <kbd>&larr;</kbd> / <kbd>&rarr;</kbd> | Previous / next workspace |
| <kbd>&uarr;</kbd> / <kbd>&darr;</kbd> | Previous / next window in that workspace |
| <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> <kbd>F</kbd> <kbd>G</kbd> <kbd>H</kbd> <kbd>J</kbd> <kbd>K</kbd> <kbd>L</kbd> <kbd>;</kbd> | Jump to workspace 1–10 (<kbd>A</kbd> is 1, <kbd>;</kbd> is 10) |
| <kbd>1</kbd>–<kbd>9</kbd> | Pick the window with that badge |
| Release <kbd>Alt</kbd>, or <kbd>Enter</kbd> / <kbd>Space</kbd> | Switch to the selection |
| <kbd>Esc</kbd> | Cancel |

## Workspaces

| Keys | Action |
| :-- | :-- |
| <kbd>Super</kbd> + <kbd>0</kbd>–<kbd>9</kbd> | Switch to workspace |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>0</kbd>–<kbd>9</kbd> | Move window to workspace |
| <kbd>Super</kbd> + Scroll | Cycle workspaces |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>&darr;</kbd> | Jump to the nearest empty workspace |
| <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>Tab</kbd> / <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Cycle forward/backward through open special (scratchpad) workspaces |

> Special workspaces aren't created by a default keybind yet — cycling only does something once one exists (e.g. via `hyprctl dispatch movetoworkspace special:name`).

## Launcher Modes

The launcher (<kbd>Super</kbd>+<kbd>A</kbd> or <kbd>Super</kbd>+<kbd>Space</kbd>) supports multiple modes through prefix characters, all inside the same search box:

| Type | Mode | Backed by |
|:--:|---|---|
| *(nothing)* | Search & launch installed apps, sorted by how often you actually use them | Desktop entries + a per-app launch count |
| `>` | Clipboard history (pin frequent snippets/commands so they survive `cliphist`'s rolling history) | `cliphist` |
| `:` | Emoji picker | `Configs/quickshell/aphotic/data/emoji.txt` |
| `/` | Switch to an open window | Hyprland's own window list |
| `~` | Browse themes; `~<theme>/` lists that theme's wallpapers | Theme folders in `~/.config/awww` |
| `@` | Jump to a project — opens a terminal running `claude`, plus VS Code if it's installed | Git repos under `~/Projects`/`~/repos` (or your configured project roots) |
| `?` | Jump to a Settings category or plugin pane | Settings' own search index |
| `!` | Search keybinds | Hyprland's live bind table |
| `=` | Calculator | A built-in expression parser (never `eval`) |

## Customization

`~/.config/hypr/custom.lua` is never overwritten by the installer or `aphotic update` — put your own binds and other Hyprland tweaks there and they survive every re-run.

## Related

- [Supported Features](Supported-Features) — what each bound action actually does
- [Getting Started](Getting-Started) — a first walkthrough
- [Advanced Usage](Advanced-Usage) — deeper workflows built on these binds

## Opt-in Sonar and shelves

The feature under review adds **Super + grave** for Sonar and **Super + [ / ]** for the focused output's left/right shelf. These bindings exist only while their feature is enabled and the live combination is free. See [Sonar and Shelves](Sonar-and-Shelves) for configuration, dismissal and IPC.
