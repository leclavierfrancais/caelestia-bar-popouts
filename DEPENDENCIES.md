# Remaining upstream dependencies (partial transfer status)

Upstream: [`caelestia-dots/shell`](https://github.com/caelestia-dots/shell), snapshot `d88fc0a1e40e4387c951caabc9b3c21c17fe116a`.

This branch now contains the bar and several popout/core shared UI files, plus selected reusable helpers. It is still an **incomplete source extract**, not a standalone runnable shell. The original UI depends on the Caelestia C++/QML plugin (`Caelestia.Config`, `Caelestia.Components`, `Caelestia.Images`, `Caelestia.I18n`, `M3Shapes`), numerous QML helpers, services, and Quickshell APIs.

Direct dependencies still requiring transfer or deliberate adaptation include:

- Remaining bar files: `modules/bar/components/ActiveWindow.qml`, `Tray.qml`, `TrayItem.qml`, `StatusIcons.qml`; all `modules/bar/components/workspaces/*.qml`; and `modules/bar/components/status/*.qml`.
- Remaining popouts: `modules/bar/popouts/Content.qml`, `Wrapper.qml`, `ActiveWindow.qml`, `AudioPopout.qml`, `Battery.qml`, `Bluetooth.qml`, `Network.qml`, `TrayMenu.qml`, `WirelessPassword.qml`, and `kblayout/*.qml`.
- Controls used by these modules: `ButtonBase.qml`, `CircularIndicator.qml`, `CircularProgress.qml`, `CustomMouseArea.qml`, `IconTextButton.qml`, `StyledRadioButton.qml`, `StyledSlider.qml`, `StyledSwitch.qml`, `TextButton.qml`.
- Helpers/services: `services/Audio.qml`, `Brightness.qml`, `Colours.qml`, `Hypr.qml`, `Nmcli.qml`, `Time.qml`; `utils/Icons.qml`, `NetworkConnection.qml`, `SysInfo.qml`; plus Quickshell Bluetooth, PipeWire, UPower and system tray providers.
- Runtime setup/config: `shell.qml`, QML module setup, Caelestia config/token plugin sources, and the host pointer/hover routing. Workspace support further uses upstream `Caelestia.Components` (`LazyListView`, `AnimatedRepeater`, `MaterialShape`) and `M3Shapes`.

The upstream popout wrapper also references Nexus and WindowInfo for detach actions. Either include those modules and their own dependency closures or remove/adapt detachment; they are outside the requested compact bar/popouts scope. This inventory should be updated as files are actually copied and checked.
