# Mova Layout OSD

Shows a popup when the keyboard layout or Caps Lock state changes on Omarchy.
It appears on the focused monitor, follows the active theme, and leaves keyboard focus and clicks with your app.

[![Install](https://img.shields.io/badge/Install-Omarchy-7C5CE0?style=for-the-badge)](#install)
[![Report an issue](https://img.shields.io/badge/Report%20an%20issue-GitHub-30363D?style=for-the-badge)](https://github.com/VladCraft228/mova-layout-osd/issues)
[![MIT license](https://img.shields.io/badge/License-MIT-238636?style=for-the-badge)](LICENSE)

![Illustration of Mova’s Ukrainian keyboard layout popup and Caps Lock On popup](preview.png)

*Illustrated preview. Colors and typography follow your Omarchy theme.*

## Install

On Omarchy 4 with the Quickshell shell and Hyprland:

```bash
omarchy plugin add https://github.com/VladCraft228/mova-layout-osd --enable
```

Switch layouts or toggle Caps Lock to see the popup. If you already installed
the development copy from `linux-scripts`, remove it using the command below
before installing this GitHub copy. Both installations use the same plugin ID.

## Update

```bash
omarchy plugin update vladcraft228.layout-osd
```

If the old popup is still visible after updating, run `omarchy restart shell`.

## Requirements

Omarchy 4 with Quickshell shell plugins and Hyprland. The plugin uses the bundled `hyprctl`; no extra packages or elevated permissions are needed. It tracks Hyprland XKB layouts. Input methods that change their state independently of XKB do not trigger layout popups.

Layout changes arrive over Hyprland IPC, and device/config changes trigger an immediate refresh. Layout and Caps Lock changes are also
detected from the same per-keyboard snapshot, read directly from Hyprland's
local command socket every 60 ms (short-circuited when unchanged). If the socket
is temporarily unavailable, the plugin falls back to `hyprctl -j devices` every
150 ms and retries the socket automatically. New keyboards establish their
baseline silently. Replies are parsed incrementally before peer-close cleanup.
The OSD stays visible for 650 ms.

## Remove

```bash
omarchy plugin remove vladcraft228.layout-osd
```

If you installed the optional Caps Lock binding from 0.1.2, remove its
`vladcraft228.layout-osd.caps-lock` line and run `hyprctl reload`.

## License

MIT, by Vladyslav Havryliuk.

## Development

The source lives in [linux-scripts](https://github.com/VladCraft228/linux-scripts/tree/main/omarchy/layout-osd).
The Omarchy edition is based on [Layout OSD for XFCE](https://github.com/VladCraft228/linux-scripts/tree/main/xfce/layout-osd).
