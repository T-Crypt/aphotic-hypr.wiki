# Bar Styles

The bar isn't one fixed layout with a cosmetic skin toggle — it's five structurally different layouts, switchable live from Settings, a CLI command, or a keybind, with no shell restart. This page covers all five in depth. For the one-line summary, see [Supported Features](Supported-Features).

## The five styles

| Style | What it is | Position support |
|---|---|---|
| **Full** | The original bar — workspaces, active window, tray, status icons, clock. `pill` (filled, rounded) or `square` (filled, sharp corners) background. | Full left/right/top/bottom + vertical, as before |
| **Dock** | A floating macOS-style app dock — pinned + running apps, hover-proximity magnification, its own auto-hide | Horizontal-first; side placement allowed but flagged, see below |
| **Taskbar** | A Windows-style grouped task list with a start button that opens the existing launcher | Horizontal-first; same flag |
| **Minimal** | A thin, single-accent-color strip — icon-only except the clock (Omarchy-inspired) | Horizontal-first; same flag |
| **Capsule** | A single self-sizing floating pill of modular pieces — workspaces, clock, agent status, status icons, an optional media chip — instead of a strip spanning the edge | Its own floating window, works in any position; see below |

All five are switchable live: picking a different one swaps the running bar's content immediately, no reload.

## Switching styles

- **Settings → Bar** — five live, real (not screenshot) previews scaled down, click to switch.
- **CLI**: `aphotic bar style <full|dock|taskbar|minimal|capsule>`, `aphotic bar cycle`. See [CLI Reference](CLI-Reference).
- **Keybind**: <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> cycles `full → dock → taskbar → minimal → capsule → full → ...`. See [Keybindings](Keybindings).

All three paths go through the same single entry point (`setBarStyle`/`cycleBarStyle`), so first-selection position defaults and your last-used Full skin are tracked in exactly one place regardless of which trigger you used.

### First-selection position defaults

Selecting `full` restores whichever of `pill`/`square` was last active — it never resets to a hardcoded default. Selecting `dock`, `taskbar`, or `minimal` for the *first time ever* also applies a one-time position default: `dock` and `taskbar` go vertical + bottom-anchored, `minimal` goes vertical + top-anchored. Re-selecting the same style later never re-applies this — only a style's first-ever selection counts, so a later manual position change you make sticks for good.

## Full

The unchanged original bar: workspaces, active window pill, tray, status icons, clock, dockable to any screen edge. `pill` and `square` are a sub-choice within Full (its background treatment), not two separate styles — switching *to* Full always restores whichever of the two you had last.

Full (and Taskbar) keep real hover popouts on every status icon, the tray, and the active window pill — volume, Wi-Fi, Bluetooth, VPN, battery/power profile, agent sessions, host info, Pomodoro, window title, keyboard layout, lock state, live resource meter. Dock and Minimal don't have this yet — see [Known limitations](#known-limitations) below.

## Dock

Unlike the other three styles, Dock isn't rendered inside the bar's normal layout slot at all — it's its own always-present floating overlay window, shown only when Dock is the active style, sized to the dock pill itself rather than spanning a screen edge. This is the same overlay-window pattern the rest of the shell already uses for Notifications/OSD/Command Center, just not the "reserve a strip along one edge" model Full/Taskbar/Minimal use — Dock's compact, floating geometry doesn't fit that model.

- **Auto-hide** (`Dock auto-hide` in Settings) — a content-transform effect only: opacity plus a slide-off in the direction the dock is anchored, never a re-anchor. It shows again on hover, or whenever nothing is focused (a rough but cheap proxy for "nothing to get out of the way of," since Hyprland's IPC doesn't cheaply expose real per-window occlusion).
- **Magnification** (`Dock magnification`, on by default) — a smooth, quadratic-falloff hover-scale from the pointer's position (not linear — it reads as a proper macOS-style "wave" rather than a hard-edged jump), up to 1.6x. Horizontal placement only; there's no meaningful "distance along the dock" to magnify against in a side placement.
- **Pinned apps** — desktop-entry ids you choose in Settings, merged with whatever's actually running: pinned apps show up whether or not they're open, and running apps show up whether or not they're pinned. Nothing needs to be pinned first just to appear.

## Taskbar

A Windows-style horizontal strip: a start button, then either one entry per running app (grouped, the default) or one entry per window (ungrouped — toggle in Settings), then the existing tray/status icons/clock. The start button opens the same launcher every other trigger does — it isn't a second app menu.

Taskbar keeps the same hover-popout behavior Full has on its tray and status icons (Dock and Minimal don't).

## Capsule

The newest style, and structurally the most different of the five: Capsule isn't a strip at all, it's a single floating pill window that never resizes with its own content — the pill's length is a pure function of what's docked inside it plus a configured minimum, so nothing shifts sideways under the pointer when something expands. Left to right (or top to bottom, stacked, in a side placement): workspace dots, a divider, the clock, the agent status indicator, the status-icon cluster, and — when something is playing — a media chip.

- **Media chip** (`Show media in the capsule` in Settings) — appears only while a player is active. Click to pin the expanded view open, or hover to reveal it temporarily (`Expand on hover`); it springs out from the pill's trailing edge rather than opening a separate popout window.
- **Animated album artwork shape** — the media surface's artwork morphs shape as it expands, purely cosmetic, toggle it off if you'd rather it stay a plain square.
- **Animate transitions** — the spring-based open/close and auto-hide slide; turning it off makes every state change instant instead of animated.
- **Auto-hide** — same `autohide` bar-visibility setting the other styles use: the pill slides most of the way off-screen and peeks back on hover or on a workspace switch.

Like Dock, Capsule lives in its own floating overlay window rather than the edge-docked strip Full/Taskbar/Minimal share, so it works in any position without the side-placement caveats those three carry.

## Minimal

A solid-accent-color strip, icon-only except the clock text. Left to right: workspace dots, a small toggle-indicator cluster, the agent status icon, tray, clock.

Minimal's indicator cluster is deliberately scoped to **toggle-type** indicators only — things you flip on/off, currently just Do Not Disturb (`Minimal DND indicator` in Settings gates whether it shows). Continuous status readouts like Wi-Fi signal strength or battery percentage stay in Full/Taskbar's status-icon cluster and simply aren't shown here — that's the tradeoff of the icon-only strip, not a bug. An inactive indicator stays present but invisible (still hoverable at low opacity to reveal itself), so more toggle-style indicators can be added later without a layout change.

## Settings → Bar pane

Each of the five preview cards in Settings → Bar is a real, live, scaled-down instance of that style's actual bar component — not a screenshot or a mockup — so what you see in the picker is exactly what you'll get, live-themed like everything else. Clicking a card switches styles; the miniature bar underneath isn't itself interactive.

### The position-mismatch warning

None of Dock, Taskbar, or Minimal have a real vertical/side-placement layout — all three are horizontal-first designs (see [Known limitations](#known-limitations)). Settings shows a warning banner when a non-Full style is combined with a side (non-horizontal) placement. This is a flag, not a block: the combination is allowed and won't crash, it's just likely to look broken, particularly for Taskbar and Minimal, whose layouts assume a full-width horizontal strip. Dock is the most tolerant of the three in a side placement — it just loses magnification there.

## Migration note: the repurposed `minimal` value

If you have an existing install with the bar's background set to `minimal` from before this bar-style system landed: that value used to mean "Full-style bar, transparent fill, border-only outline" — a purely cosmetic background treatment on the one fixed layout, with the same workspaces/tray/status-icon/clock content as `pill`/`square`. It was intentionally repurposed to mean the new, structurally different Minimal style instead (icon-only strip, no workspace/status-icon cluster, solid accent background) — a one-time, deliberate change, not a bug. If your bar changed shape after updating, this is almost certainly why. There's no setting that reproduces the old transparent/outline look anymore; switch to `pill` or `square` from Settings → Bar (or `aphotic bar style full`, which restores whichever of the two you had last) if you want the old Full-bar look back.

## Known limitations

- **No real side placement for Dock/Taskbar/Minimal.** All three are horizontal-first designs; a side placement is allowed (with the warning above) but not a first-class layout for any of them. Capsule doesn't carry this limitation — its floating pill reflows to a stacked layout in a side placement instead of assuming a horizontal strip.
- **No hover-popout system on Dock, Minimal, or Capsule.** Full and Taskbar both have the detailed hover panels described above; picking any of the other three currently means losing that layer of detail entirely, not just a cosmetic gap. Capsule's media chip is its own separate mechanism, not a stand-in for the status-icon popouts.

## See also

- [Supported Features](Supported-Features) — where bar styles fit among everything else
- [Keybindings](Keybindings) — the full keybind reference, including the bar-cycle bind
- [CLI Reference](CLI-Reference) — `aphotic bar style`/`cycle`
