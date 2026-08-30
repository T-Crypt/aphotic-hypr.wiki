# Compatibility

What Aphotic-Hypr actually requires to run, and what it doesn't support.

> Aphotic was previously known as **Noctis-Hypr**.

## Operating System

### Arch Linux / AUR-based only

Aphotic assumes an Arch/AUR base and leans on that assumption throughout the installer — package resolution, the AUR helper detection, and the BlackArch integration for the [exploit layer](Security) all depend on it. It hasn't been tested on other distributions, and **no distro branching is planned.** See the README's [FAQ](https://github.com/T-Crypt/Aphotic-Hypr/blob/main/README.md#faq).

Arch-based derivatives (Manjaro, EndeavourOS, and similar) may happen to work if their package/AUR layout matches upstream Arch closely enough, but they are not tested or officially supported — issues specific to a derivative distro are lower priority than issues on plain Arch.

### Not supported

- Debian/Ubuntu-based systems, Fedora/RHEL-based systems, or any non-AUR distribution
- Windows or macOS
- X11 sessions — Aphotic is Wayland-native throughout and requires Hyprland

## Window Manager

Aphotic requires **Hyprland**. There's no fallback compositor and no plan to add one — the Quickshell shell, keybinds, and window-management features are all built directly against Hyprland's IPC and protocols.

## The Stack

These are the actual components Aphotic installs and configures, per the README's [Stack](https://github.com/T-Crypt/Aphotic-Hypr/blob/main/README.md#stack) section:

| Layer | Choice |
|---|---|
| Window Manager | [Hyprland](https://github.com/hyprwm/Hyprland) |
| Shell (bar, launcher, notifications, OSD, lock, power menu, dashboard, screenshot picker) | [Quickshell](https://quickshell.org) — hand-vendored, fully custom QML |
| Terminal | [Kitty](https://github.com/kovidgoyal/kitty) |
| File Manager | [Thunar](https://github.com/xfce-mirror/thunar) |
| Wallpaper Engine | [awww](https://codeberg.org/LGFae/awww) |
| Terminal shell | [ZSH](https://sourceforge.net/projects/zsh/) or [Starship](https://github.com/starship/starship) |
| Audio Visualizer | [Cava](https://github.com/karlstav/cava) |

**Waybar, Mako, Swaylock, and Rofi are retired** — the Quickshell shell (hand-vendored QML checked into the repo, not an installed dependency) replaces all four natively: the bar, notifications, the lock screen, and the launcher (app search, clipboard history, emoji picker, window switcher, wallpaper picker, and power menu — see [Supported Features](Supported-Features)). Neither profile installs Rofi, and nothing in the repo launches it. If you're coming from an older clone or a guide that references any of those four, treat it as stale.

## Profiles

| Profile | What you get |
|---|---|
| `minimal` | Hyprland, Quickshell, Kitty, awww, plus the binaries the always-loaded Quickshell shell itself needs (wallust, grim/slurp/swappy, brightnessctl, swaylock-effects). |
| `full` | Everything in `minimal`, plus theming (Pywal, Pywalfox, Dracula GTK/icons), shell tooling (ZSH, Powerlevel10k, Starship), media (mpv, Cava, Swappy), file management (Thunar plus archive/GVFS plugins), Bluetooth, and SDDM. |

Layers (`gaming`, `dev`, `ai`, `exploit` and its sublayers) merge on top of either profile. See [Profiles & Layers](Profiles-and-Layers) for the full breakdown.

## AUR Helper

An AUR helper is required to resolve AUR-sourced packages — `yay` or `paru`. `install.sh` detects an existing one or offers to install `yay` if neither is present.

## GPU

No GPU vendor is required or excluded — Intel, AMD, and NVIDIA all work under Wayland/Hyprland. NVIDIA has a couple of install-time knobs worth knowing about:

- `install.sh --nvidia-driver <keep|reinstall>` — only relevant if an NVIDIA driver is already installed. `keep` leaves it alone; `reinstall` replaces it with Aphotic's recommended `nvidia-open-dkms`. Non-interactive runs default to `keep`.
- The optional **Aphotic Assistant** (`install.sh --with-assistant`, part of the `ai` layer) is NVIDIA-only and is silently unavailable on other GPUs.

## Network

- Installation needs internet access for package downloads (official Arch repos, AUR, and BlackArch if any `exploit-*` layer requiring it is selected).
- Runtime is offline-capable for the core shell. A few optional features reach the network on demand: the Dashboard's weather card (Open-Meteo), the extra wallpaper pool (`aphotic wallpaper --fetch-extra`), Ollama/cloud AI providers if configured, and plugin installs from the [`aphotic-plugins`](https://github.com/T-Crypt/aphotic-plugins) index.

## Firefox / VS Code theming caveats

- Firefox theming requires the [Pywalfox](https://addons.mozilla.org/en-US/firefox/addon/pywalfox/) extension — without it, Firefox won't pick up the generated palette.
- VS Code theming requires the Wal Theme extension, which `install.sh` bundles and installs automatically as part of the `full` profile.
- GTK theming is in progress, per the README's [Theming](https://github.com/T-Crypt/Aphotic-Hypr/blob/main/README.md#theming) section.

## Known Limitations

- Arch/AUR-only, as above — this is a design decision, not a temporary gap.
- Live per-monitor resolution/scale editing isn't wired up in Settings → Displays; it's blocked on a real Hyprland limitation (`hyprctl keyword monitor` doesn't reapply), not just unbuilt.
- Dock and Minimal bar styles don't have the hover-popout system that Full and Taskbar have.

See the README's [Roadmap](https://github.com/T-Crypt/Aphotic-Hypr/blob/main/README.md#roadmap) for what else is open.

## Reporting Compatibility Issues

Open an [Issue](https://github.com/T-Crypt/Aphotic-Hypr/issues) with your distro/version, Hyprland version, GPU, the profile/layers you used, and steps to reproduce.

## See also

- [Supported Features](Supported-Features)
- [Profiles & Layers](Profiles-and-Layers)
- [Design Principles](Design-Principles)
- [Security](Security)
