# Advanced Usage

Real workflows and customization points for people who already have Aphotic installed and want to push past the defaults. For basic setup, see [Installation](Installation); for the full command list, see [CLI Reference](CLI-Reference).

## Custom Hyprland Config

`~/.config/hypr/custom.lua` is the one file `install.sh` never touches once it exists — a re-run or `aphotic update` won't clobber it. Put your own binds, window rules, or workspace config there:

```lua
-- ~/.config/hypr/custom.lua
bind = $mod, F12, exec, kitty
bind = , XF86AudioRaiseVolume, exec, pactl set-sink-volume @DEFAULT_SINK@ +5%
bind = , XF86AudioLowerVolume, exec, pactl set-sink-volume @DEFAULT_SINK@ -5%
```

This is the same protected-file idea as ML4W's `custom.conf` — see the README's [Architecture](https://github.com/T-Crypt/Aphotic-Hypr/blob/main/README.md#architecture) section.

## Profile + Layer Combinations

A profile picks the base package set, layers add on top, and any combination is valid:

```bash
# Lean coding box
./install.sh --profile minimal --with dev

# Daily driver: full desktop, game-mode-ready, dev tools on top
./install.sh --profile full --with gaming,dev

# AI workbench: local model backend plus the agent tooling it unlocks
./install.sh --profile full --with ai

# Everything, including the default exploit bundle (recon+web+network)
./install.sh --profile full --with gaming,dev,ai,exploit --accept-exploit-disclaimer
```

Layers dedupe against the base and each other, so stacking several is always safe to try. See [Profiles & Layers](Profiles-and-Layers) for what each one actually installs, and [Security](Security) for the `exploit` layer's disclaimer requirement.

## Scripting the CLI

`aphotic` is a real dispatcher meant to be scripted against, not just typed interactively:

```bash
# Theme + wallpaper together
aphotic theme set gruvbox
aphotic wallpaper --random

# Fire a notification from a script
aphotic shell "notify-send 'Build finished' 'All tests passed'"
```

Full flag reference for every subcommand: [CLI Reference](CLI-Reference).

## Theming

Custom themes, the wallust pipeline, and per-app integration details (Firefox, VS Code, GTK) all live on [Theming](Theming) — this page won't duplicate that.

## Backup and Recovery

Aphotic has two separate backup mechanisms — automatic installer snapshots (`~/.config-backup/`, restored by `./uninstall.sh`) and the manual `aphotic backup` CLI (`~/.local/state/aphotic/backups/`). The full distinction and command reference is in [Installation § Backup System](Installation#backup-system); the short version for day-to-day use:

```bash
aphotic backup create --label before-experiment
aphotic backup list
aphotic backup revert <id>
```

`aphotic backup revert` snapshots your current state first, so a revert is itself always reversible.

## Terminal Games

Three small games ship with the CLI, each persisting stats to `~/.local/state/aphotic/game-scores.json`:

```bash
aphotic play snake
aphotic play hangman
aphotic play guess
```

## Troubleshooting

For anything not covered above — install failures, theme not applying, keybindings not firing — see [Troubleshooting](Troubleshooting) and the [FAQ](FAQ) first; both are kept current with real known issues rather than duplicated here.

## See also

- [CLI Reference](CLI-Reference)
- [Installation](Installation)
- [Theming](Theming)
- [Profiles & Layers](Profiles-and-Layers)
- [Troubleshooting](Troubleshooting)
