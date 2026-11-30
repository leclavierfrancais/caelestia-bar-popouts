# Dependency and call inventory

Snapshot inspected: `caelestia-dots/shell` at `d88fc0a1e40e4387c951caabc9b3c21c17fe116a`.

## Files/modules in scope

- `modules/bar/Bar.qml`, `BarWrapper.qml`
- `modules/bar/components/` including `status/` and `workspaces/`
- `modules/bar/popouts/` including `kblayout/`

## Direct project dependencies discovered in the QML

- `Caelestia.Config`: `Config`, `GlobalConfig`, `Tokens`, token sizing, fonts, colors, bar options and animation curves. This is supplied by the upstream C++ QML plugin/configuration layer, not by these QML files alone.
- `Caelestia.I18n`, `Caelestia.Components`, `Caelestia.Services`, `Caelestia`, `M3Shapes`: upstream QML/C++ plugin types and helpers.
- `qs.components`: `Anim`, `CAnim`, `AnchorAnim`, `StyledRect`, `StyledText`, `MaterialIcon`, `StateLayer`, `ClipRect`, and related controls.
- `qs.components.controls`: buttons, sliders, radio buttons, switches, circular indicators, and custom mouse area.
- `qs.components.containers` and `qs.components.effects`: flickable/scrolling, icon recoloring, masks, and elevation.
- `qs.services`: Audio/PipeWire, Brightness, Colours, Hyprland state, Nmcli/networking, Time, Bluetooth/power/system-tray, etc.
- `qs.utils`: Icons, NetworkConnection, SysInfo and related helpers.
- Quickshell APIs: ShellScreen, Hyprland, Wayland layer-shell/focus, SystemTray, Notifications, Bluetooth, UPower, PipeWire, and menu APIs.

## Important calls and integrations

- `Bar.qml` calls `closeTray()`, `checkPopout(y)`, and `handleWheel(y, angleDelta)` from `BarWrapper.qml`/host pointer handling. It also triggers workspace, volume, and brightness actions.
- `Bar.qml` delegates to logo, workspaces, active-window, tray, clock, status-icon and power components. The workspace files use additional QML files in `components/workspaces/` and Hyprland state.
- `StatusIcons.qml` drives the network/audio/microphone/Bluetooth/battery/keyboard indicators and names the corresponding popouts.
- `popouts/Content.qml` creates the active-window, network/password, Bluetooth, battery, audio, keyboard-layout, lock-status, and tray-menu popouts.
- `popouts/Wrapper.qml` manages animated sizing, focus, Escape handling, and detachment. Its upstream detached actions call `modules/nexus/` and `modules/windowinfo/`; for a minimal extraction those can be omitted by adapting/removing detachment.
- `ClipWrapper.qml` positions and animates the popouts relative to the bar and screen. The upstream host is in `modules/drawers/ContentWindow.qml`, `Panels.qml`, and `Interactions.qml`; a standalone shell needs equivalent screen, hover, click, and pointer/wheel routing.
- `Network.qml` and `WirelessPassword.qml` call `Nmcli` and `NetworkConnection` for Wi-Fi/Ethernet actions. `KbLayoutModel.qml` invokes `hyprctl` and `xmllint`.
- `Tray.qml` and `TrayMenu.qml` use Quickshell system-tray item/menu APIs.
- `Anim.qml`, `CAnim.qml`, and `AnchorAnim.qml` use token-provided durations and easing. Keep these helpers and their token/config providers together to preserve the original animation behavior.

## Suggested standalone extraction boundary

To keep original interactions, copy the direct bar and popout directories plus only the shared UI helpers, plugin/config layer, services, and utilities they actually reference. Add a small Quickshell host to replace the larger drawer/panel shell. If some actions are out of scope, adapt them explicitly (launcher/session actions, workspace switching, brightness, detachment) rather than silently leaving broken imports.

This file records the dependency analysis; it is not a claim that the current extraction builds or runs standalone.
