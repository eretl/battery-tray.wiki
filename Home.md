# Battery Tray: code documentation

Battery Tray is a small Windows tray app, written in Rust, that shows the battery level
of mice, headsets, controllers and Bluetooth devices. This wiki documents how the code
works, for people who want to change it or add devices.

- **Using the app**: the repository's [README](https://github.com/eretl/battery-tray#readme).
- **Building, quick reference**: [DEVELOPMENT.md](https://github.com/eretl/battery-tray/blob/main/DEVELOPMENT.md).
- **How it works**: this wiki.

## Pages

| Page | What it covers |
| --- | --- |
| [Architecture](Architecture) | Threads, windows, messages, the app state, startup and shutdown. |
| [Source map](Source-map) | Every source file and what it contains. |
| [Device add-ins](Device-add-ins) | How batteries are read: the `Provider` trait, HID, Logitech HID++, SteelSeries, Bluetooth, Valve. Adding a device. |
| [Rendering](Rendering) | The software renderer: canvas, fonts, theme colours, tray icons, app icon. |
| [Device icons](Device-icons) | The SVG files the tray icons are drawn from, and the code that reads them. |
| [Flyout and settings](Flyout-and-settings) | The flyout window, its views and layout, input, keyboard, scrolling, menus. |
| [Notifications](Notifications) | Low-battery and fully-charged alerts, Windows toasts, app identity, snooze. |
| [Accessibility](Accessibility) | Screen-reader support through a hand-written MSAA `IAccessible`. |
| [Battery history](Battery-history) | The history file, the graph (24 hours, week, one day) and the time-left estimate. |
| [Translations](Translations) | Language files and how a language is chosen. |
| [Updater](Updater) | Manual update check and install from GitHub releases. |
| [Settings and data](Settings-and-data) | Everything the app stores, and where. |
| [Build and release](Build-and-release) | Cargo setup, the `dev` feature, CI, the installer, publishing a release. |
| [hid-probe](hid-probe) | The separate tool for finding out how a device reports its battery. |
| [Testing](Testing) | The test suite: behaviour, UX renders in every language, translations, performance budgets. |

## At a glance

- **One exe, no runtime.** Rust 2024, static CRT, about 700 KB. Win32 through
  [`windows-sys`](https://crates.io/crates/windows-sys), WinRT notifications through
  [`windows`](https://crates.io/crates/windows), HID through
  [`hidapi`](https://crates.io/crates/hidapi), font rasterising through
  [`ab_glyph`](https://crates.io/crates/ab_glyph). Nothing else.
- **No UI framework.** The tray icons, flyout and menus are drawn pixel by pixel by
  `ui.rs` and shown in plain Win32 windows with DWM acrylic.
- **Two threads.** The UI thread owns all state and windows; a worker thread polls the
  devices every 15 seconds and posts readings back.
- **Device support is pluggable.** Each reader is an add-in in `src/devices/`.

This wiki describes the code as of version **1.0.1** plus the unreleased changes on
`main` (see [Build and release](Build-and-release#versions)).
