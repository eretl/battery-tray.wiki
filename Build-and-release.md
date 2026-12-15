# Build and release

## Building

Requirements: Windows 10 or 11 (x64), the Rust stable toolchain (MSVC), and the Windows
SDK that comes with the Visual Studio Build Tools.

```powershell
cargo build --release            # target\release\battery-tray.exe
cargo test --release             # tests and performance budgets (see Testing)
```

- **Edition 2024**; dependencies in `Cargo.toml`: `windows-sys` (Win32), `windows`
  (WinRT notifications and the shell-link COM interfaces), `hidapi`, `ab_glyph`.
- **Release profile**: `opt-level = "z"`, LTO, one codegen unit, `panic = "abort"`,
  stripped. The exe is about 700 KB.
- **Static C runtime** (`.cargo/config.toml`: `+crt-static`): no Visual C++
  redistributable needed.
- **`build.rs`** compiles a resource script with `assets/app.ico` and version
  information from `CARGO_PKG_VERSION` (Explorer → Properties → Details).
- Release builds use the Windows GUI subsystem (no console window); debug builds keep
  the console, so `println!` and panics are visible.

## Developer options

Options for development live in `src/dev.rs` and exist only in builds with the **`dev`
feature**; release builds don't contain them:

```powershell
cargo build --release --features dev
```

| Option | Does |
| --- | --- |
| `--print` | Print the battery readings, with how long each add-in took (two polls), then the time of a whole poll as the app does it; exit. |
| `--check-update` | Print the result of the update check and exit. |
| `--flyout`, `--keyboard`, `--settings` | Open the flyout at startup (with keyboard focus, or on the settings page). |
| `--tray-menu` | Open the tray menu at startup. |
| `--test-alert` | The first device's first reading is 9 %, to trigger a low-battery notification. |
| `--test-toast [keep]` | Show a sample notification, print whether Windows accepted it, remove it (unless `keep`). |
| `--render-test <dir>` | Write tray icons (sizes, kinds, states, both styles, light and dark) as raw RGBA files; ring style files end in `_ring`, the dimmest point of the charging pulse in `_dim`. |
| `--render-flyout <dir> [scale]` | Draw the main, settings (closed and open) and details views (today, the week, yesterday, and the day and week with the mouse over the chart) with the live readings, without a window, as `<view>_<w>x<h>.bgra` (premultiplied BGRA). Used for the README screenshots and layout checks in every language (`BATTERY_TRAY_LANG`). |
| `--render-app-icon <dir>` | Write the app icon sizes for `assets/make-icon.py`. |

| Variable (`dev` builds) | Does |
| --- | --- |
| `BATTERY_TRAY_DEBUG=1` | Log notification, shortcut and Bluetooth details to stderr. |
| `BATTERY_TRAY_MAX_ROWS=n` | Show `n` devices before the lists scroll (default 3). |
| `BATTERY_TRAY_UPDATE_REPO=owner/name` | Check another repository for updates. |

`BATTERY_TRAY_LANG` works in every build (see [Translations](Translations)).

A release build with `dev` still has no console: run the options from a shell that
captures output (Git Bash, or PowerShell with `| Out-String`), or use a debug build.

Hooks into the app are behind `#[cfg(feature = "dev")]`: `dev::run_tool` at the start
of `main`, `dev::after_start` before the message loop, `dev::fake_low_battery` when
readings arrive, the `debug_log!` macro, and the two overrides in `ui.rs` and
`updater.rs`.

### Rendered views to PNG

The `.bgra` files are raw pixels. For example in Python with Pillow:

```python
from PIL import Image
w, h = 720, 1072  # from the file name
im = Image.frombuffer("RGBA", (w, h), open("settings_720x1072.bgra", "rb").read(), "raw", "BGRA", 0, 1)
im.save("settings.png")
```

The README screenshots are rendered at scale 2 and given 8 px rounded corners.

## CI

`.github/workflows/release.yml` runs on every push to `main`, every pull request, `v*`
tags and by hand. On `windows-latest`:

1. Install stable Rust, restore the cargo cache.
2. `cargo build --release --locked`, `cargo test --release --locked`.
3. `cargo check --release --locked --features dev`: the developer options must keep
   compiling.
4. Build [hid-probe](hid-probe) (`--manifest-path tools/hid-probe/Cargo.toml`).
5. Read the version from `Cargo.toml`.
6. **Portable zip** `BatteryTray-<version>-portable.zip`: `BatteryTray.exe`, `README.md`,
   the `lang` folder. Also the bare `BatteryTray.exe` (what the portable updater
   downloads) and `hid-probe.exe`.
7. **Installer**: install Inno Setup 6 if missing (Chocolatey), then
   `iscc /DAppVersion=<version> /DSourceExe=… installer\BatteryTray.iss`.
8. Upload the artifacts: `BatteryTray-portable`, `BatteryTray-setup`, `hid-probe`.

For a `v*` tag, a second job (Ubuntu) downloads the artifacts and publishes a GitHub
release with the portable zip, the setup, `BatteryTray.exe` and `hid-probe.exe`, with
generated release notes.

## Installer

`installer/BatteryTray.iss`, Inno Setup 6:

- **Per user**, no administrator rights (`PrivilegesRequired=lowest`), into
  `%LOCALAPPDATA%\Programs\Battery Tray`; x64 only; Windows 10 1809 or later.
- Fixed `AppId`, so every version upgrades the previous one in place.
- **Tasks**: Start with Windows (writes the same Run value as the app's switch), desktop
  shortcut.
- **Start menu shortcut** with `AppUserModelID: "BatteryTray"`, which Windows requires
  to display the app's notifications (see [Notifications](Notifications#app-identity)).
- **Languages**: English, Czech, German, Spanish, French.
- `CloseApplications=yes`: closes a running copy before replacing files.
- **After installing**: the usual "Launch Battery Tray" checkbox; and when run with
  `/UPDATE=1` (by the app's updater, silently), it starts the app itself (`IsAppUpdate`).
- **Uninstall**: stops the app (`taskkill`), removes the Run value and the notification
  registration. Settings (`HKCU\Software\BatteryTray`) and the history are kept for a
  reinstall.

## Versions

The version is `version` in `Cargo.toml`. It's compiled into the exe
(`CARGO_PKG_VERSION`: Settings page, update check, file properties) and passed to the
installer by CI.

## Publishing a release

1. Raise `version` in `Cargo.toml` (`cargo build` updates `Cargo.lock`), commit.
2. Push, and wait for CI to pass.
3. Tag and push the tag:

   ```powershell
   git tag -a v1.0.2 -m "Battery Tray 1.0.2"
   git push origin v1.0.2
   ```

4. CI publishes the release. Every copy's update check now offers it.

Releases so far: **1.0.0** (first release), **1.0.1** (Windows notifications,
expandable per-device notification options, fully-charged notification).
