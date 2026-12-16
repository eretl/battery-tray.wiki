# Source map

About 7,400 lines of Rust, 800 of them tests. Line counts are approximate.

## The app (`src/`)

| File | Lines | Contents |
| --- | ---: | --- |
| `main.rs` | 1,880 | Entry point, `App` state, the app window (`app_proc`), tray icons (`update_tray`, `tray_keys`, `lowest_of`, `clamp_tip`), the flyout window (`open_flyout`, `flyout_proc`, `paint_flyout`, `perform`, keyboard and mouse), settings storage, alerts (`check_alerts`), the poll worker, power use, the flyout's accessibility model. See [Architecture](Architecture). |
| `alerts.rs` | 110 | Low-battery and fully-charged decisions (`Alerts::check`, `Alerts::snooze`), without Windows calls. See [Notifications](Notifications). |
| `ui.rs` | 1,930 | Software renderer (`Canvas`), fonts, `Theme`, tray icon and app icon drawing, flyout layout and rendering (`render_flyout`: main, settings and details views; `chart_runs` for the history chart), `FlyoutModel`, `Action`, `Span`, `Day`, `Target`. See [Rendering](Rendering) and [Flyout and settings](Flyout-and-settings). |
| `a11y.rs` | 520 | MSAA `IAccessible` COM object written by hand (vtable, `VARIANT`, `BSTR`), `Model`/`Item`/`Provider`, `get_object`, `notify`. See [Accessibility](Accessibility). |
| `menu.rs` | 370 | Windows 11 style popup menu with its own modal loop: `menu::show`, `Item`, `Place`. See [Flyout and settings](Flyout-and-settings#menus). |
| `icons.rs` | 870 | Device icons from SVG files: lookup (`get`), a minimal XML and SVG path parser, a coverage rasterizer with masks and pixel snapping. See [Device icons](Device-icons). |
| `toast.rs` | 290 | Windows notifications: app identity registration, Start menu shortcut for portable copies, `show`, `remove`, a minimal PNG writer. See [Notifications](Notifications). |
| `updater.rs` | 270 | GitHub release check over WinHTTP, version comparison, minimal JSON field extraction, install (setup or exe swap). See [Updater](Updater). |
| `calendar.rs` | 230 | Local calendar days for the history chart: `day_start` (daylight saving aware), `day_bounds`, `week` with weekday and date names from Windows. See [Battery history](Battery-history#the-graph). |
| `history.rs` | 210 | `History`: sample file, recording, time-left estimate, duration text. See [Battery history](Battery-history). |
| `tray.rs` | 180 | `NotifyIcon`: `Shell_NotifyIcon` wrapper with stable GUIDs, icon from RGBA pixels, balloon fallback, icon rectangle. |
| `dev.rs` | 160 | Developer options, compiled only with `--features dev`. See [Build and release](Build-and-release#developer-options). |
| `i18n.rs` | 150 | `strings!` macro generating `Strings`, language file loading and selection, `tr()`; in tests a per-thread language (`set_test_language`). See [Translations](Translations). |
| `tests/` | 800 | The test suite: `behaviour.rs`, `ux.rs`, `translations.rs`, `perf.rs`, helpers in `mod.rs`. See [Testing](Testing). |

### `src/devices/`

| File | Lines | Contents |
| --- | ---: | --- |
| `mod.rs` | 80 | `State`, `Kind`, `Reading`, the `Provider` trait, `HID_DEVICES`, `providers()`, `poll_all()`. |
| `hid.rs` | 75 | `HidSpec` (a device description) and the `Hid` provider that opens and reads them. |
| `hidcall.rs` | 80 | hidapi's context, enumeration and opening by path behind one lock: hidapi's global error message isn't safe from several threads. |
| `logitech.rs` | 410 | HID++ 2.0 battery query (`hidpp20_battery`: 0x1000, 0x1004, 0x1001), device names (0x0005), the G305 entry and the `Lightspeed` add-in for other LIGHTSPEED receivers; the PRO X 2 LIGHTSPEED headset's vendor protocol (`pro_x_2_battery`, `pro_x_2_frame`). |
| `steelseries.rs` | 90 | Arctis Nova status query and the Arctis Nova 7X Gen 2 entry; Aerox 3 Wireless battery command (`aerox_battery`, `aerox_level`) and its four entries. |
| `bluetooth.rs` | 225 | All paired Bluetooth devices: Windows' cached battery property, plus live GATT reads. |
| `valve.rs` | 290 | Valve controllers: listens for the Steam Controller (2026)'s battery report (`43`) on the controller or each Puck slot, and the original's status report (experimental). |

See [Device add-ins](Device-add-ins).

## Other folders

| Path | Contents |
| --- | --- |
| `icons/` | Device icons as SVG files, built into the exe, plus the format README. See [Device icons](Device-icons). |
| `lang/` | One `.lang` file per language, built into the exe. See [Translations](Translations). |
| `assets/` | `app.ico` (embedded by `build.rs`), `app-256.png`, and `make-icon.py`, which builds the `.ico` from the app's own renderer. |
| `build.rs` | Compiles a resource file with the icon and version information (Explorer → Properties → Details) from `CARGO_PKG_VERSION`. |
| `installer/BatteryTray.iss` | Inno Setup 6 script. See [Build and release](Build-and-release#installer). |
| `.github/workflows/release.yml` | CI: build, test, package, release. |
| `.cargo/config.toml` | Static C runtime (`+crt-static`), so the exe needs no Visual C++ redistributable. |
| `docs/` | README screenshots. |
| `tools/hid-probe/` | Separate crate: the HID probing tool. See [hid-probe](hid-probe). |

## Conventions

- **Coordinates.** Layout constants in `ui.rs` are in logical pixels (96 DPI). Rendering
  multiplies by `s` (scale = DPI / 96). `Target` rectangles are in physical pixels.
- **Colours.** `ui::Rgba` is `[f32; 4]`, straight (not premultiplied) alpha. Canvases
  store premultiplied 8-bit RGBA, swapped to BGRA when blitting.
- **Tests.** Logic worth testing goes in pure functions; every change updates the tests
  ([Testing](Testing)).
- **Device names are keys.** Pinning, hiding, alert levels and history all use the
  reading's `name`. Changing a device's name loses its settings.
- **Strings** shown to users come from `i18n::tr()`, never from literals.
- **Unsafe** is confined to Win32/COM calls; each window procedure body is one `unsafe`
  block.
