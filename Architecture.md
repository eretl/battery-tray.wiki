# Architecture

## Threads

| Thread | Owns | Does |
| --- | --- | --- |
| **UI thread** (`main`) | All app state (`App`), every window, the tray icons | Runs the Win32 message loop. Paints, handles input, alerts, history, settings. |
| **Poll worker** | The device add-ins (`devices::providers()`) | Polls all devices, posts the readings to the UI thread, waits 15 s or for a refresh request. |
| Short-lived | — | The updater runs `check` / `install` on its own thread (network is blocking). |

The two long-lived threads only talk through messages:

- **Worker → UI**: the worker puts the readings in the `READINGS` mailbox and posts
  `WM_APP_READINGS` (`post()`, to the hidden app window); the UI thread takes them out.

**Mailboxes, not pointers.** Data for the UI thread (readings, update results, toast
clicks) goes through a `Mailbox<T>` (a mutex-guarded queue in `main.rs`); the message
itself carries nothing. Any program on the same desktop can post a message to our
window; when the message carried a `Box` pointer in `lParam`, a forged one made the app
read an address of the sender's choosing. A forged message now finds an empty mailbox
and is ignored.
- **UI → worker**: an `mpsc::Sender<()>` (`App::refresh_tx`). Any message wakes the worker
  early and makes that poll *live* (see below).

### Live polls

Waking a Bluetooth LE device to read its battery over the air is slow and costs the
device battery, so the worker separates two kinds of poll:

- **Regular** (every `POLL` = 15 s): HID devices are asked directly; Bluetooth uses the
  value Windows already has.
- **Live** (`live = true`): also reads the Bluetooth GATT battery characteristic from the
  device. Happens at most every `LIVE_BT_EVERY` (60 s), and right after a refresh request
  (the Refresh button, opening the flyout, a device being plugged in or removed).

### Power use

- **Efficiency mode.** `set_efficiency_mode` turns on EcoQoS for the process
  (`SetProcessInformation`, `ProcessPowerThrottling`): Windows may run it slower, on
  efficient cores, and Task Manager shows the efficiency leaf. It is turned off while
  the flyout is open (`open_flyout`) so its animation stays smooth, and back on when it
  closes (`WM_DESTROY`).
- **Pause.** `register_power_notifications` asks for session lock/unlock
  (`WTSRegisterSessionNotification` → `WM_WTSSESSION_CHANGE`) and the display state
  (`GUID_CONSOLE_DISPLAY_STATE` → `WM_POWERBROADCAST`). While the session is locked or the
  display is off (`paused()`), the worker blocks on its channel instead of polling and the
  charging pulse stops. On return, `power_state_changed` sends a refresh, which wakes the
  worker for a live poll, so alerts that came due are shown then.
- **Energy saver.** `GUID_ENERGY_SAVER_STATUS` (Windows 11; the GUID is defined in
  `main.rs` as windows-sys lacks it) and the older `GUID_POWER_SAVING_STATUS` set `SAVER`.
  With it on there is no pulse, regular polls are `SAVER_SLOWDOWN` (4×, 60 s) apart and
  live Bluetooth reads `SAVER_LIVE_SLOWDOWN` (5×, 5 min) apart.

The states are atomics (`LOCKED`, `DISPLAY_OFF`, `SAVER`) read by both threads. Windows
sends each power setting's current value right after registration, so the state is
correct from the start.

## Windows

| Class | Window | Purpose |
| --- | --- | --- |
| `BatteryTrayMsg` | Hidden top-level `WS_POPUP` + `WS_EX_TOOLWINDOW` (`App::hwnd`) | Owns the tray icons and receives their callbacks (`WM_APP_TRAY`), the worker's readings, timers, toast clicks, update results. Top-level (not message-only) so it also receives broadcasts: `TaskbarCreated`, `WM_SETTINGCHANGE`, `WM_DEVICECHANGE`. Window procedure: `app_proc`. |
| `BatteryTrayFlyout` | The flyout (`App::flyout`) | Created when opened, destroyed when closed. Window procedure: `flyout_proc`. See [Flyout and settings](Flyout-and-settings). |
| `BatteryTrayMenu` | Popup menus | Created by `menu::show` for the tray menu and drop-downs. See [Flyout and settings](Flyout-and-settings#menus). |

## App state

`App` (in `main.rs`) holds everything, in a `thread_local!` `RefCell<Option<App>>` on the
UI thread. `with_app(|a| …)` borrows it and returns `None` if it is already borrowed.
That happens when a Windows call made while holding the borrow re-enters a window
procedure (for example `SetWindowPos` sending `WM_SIZE`). Code must not keep the borrow
across calls that can re-enter. The pattern throughout is: copy what you need out of
`App`, release it, then call Windows.

Main fields, by area:

| Area | Fields |
| --- | --- |
| Readings | `readings`, `have_readings`, `updated` (time text), `refreshing`, `refresh_tx` |
| Tray | `trays` (one `TrayEntry` per icon: key, `tray::NotifyIcon`, last drawn state), `next_uid` |
| Settings | `pinned`, `hidden`, `alert_levels`, `full_alerts`, `startup` |
| Alerts | `alerts` (`alerts::Alerts`: `alerted`, `remind`, `full_done`, `was_charging`; see [Notifications](Notifications)) |
| Flyout | `flyout`, `acrylic`, `view`, `targets`, `hover`, `pressed`, `focus`, `focus_visible`, `scroll`, `max_scroll`, `list_band`, `expanded`, `closed_at`, `anim` |
| Other | `theme` (`SysTheme`), `history`, `update` (`updater::Status`) |

## Messages

Custom messages, all `WM_APP + n`:

| Message | Sent to | Meaning |
| --- | --- | --- |
| `WM_APP_READINGS` (+1) | app window | New readings from the worker (in `READINGS`). |
| `WM_APP_TRAY` (+2) | app window | Tray icon callback (`NOTIFYICON_VERSION_4`: event in `LOWORD(lParam)`, icon id in `HIWORD(lParam)`). |
| `WM_APP_A11Y` (+3) | flyout | Raise accessibility events after a repaint (`wParam` 1 = content changed). |
| `WM_APP_A11Y_DO` (+4) | flyout | A screen reader invoked a control (`accDoDefaultAction`); run it on the UI thread. |
| `WM_APP_UPDATE` (+5) | app window | Updater result (in `UPDATES`: a new status, or `None` = quit for an install). |
| `WM_APP_TOAST` (+6) | app window | A notification was clicked (in `toast::ACTIVATED`: `OPEN` or `SNOOZE`, and the device name). |

Timers on the app window: `THEME_TIMER` (300 ms after `WM_SETTINGCHANGE`,
`WM_DPICHANGED`, `WM_DISPLAYCHANGE`, `WM_THEMECHANGED` or a colour change: re-read the
theme and redraw), `DEVCHANGE_TIMER` (1.5 s after `WM_DEVICECHANGE`: refresh, so a
device that was just plugged in has time to start), `PULSE_TIMER` (every 125 ms while
a tray icon shows a charging device: the charging pulse, see [Tray icons](#tray-icons)).
On the flyout: `ANIM_TIMER` (open animation).

## What happens when readings arrive

`app_proc`, `WM_APP_READINGS`, in one `with_app` borrow:

1. `keep_known(&mut readings, &mut seen)`: leave out devices that have never reported a
   battery level on this PC (built-in devices the user doesn't own, a receiver whose
   device was never switched on), and remember the ones reporting now in `seen`
   (`SeenDevices`, saved when it grows), so they stay listed as "Not connected" when
   they are off. At start `seen` also takes in devices with history or pinned
   (`load_seen`), for settings from before the list existed.
2. Store the readings and the time (`updated`), clear `refreshing`, re-read the theme
   (in case a theme message was missed).
3. `history.record(&readings)`: append samples (see [Battery history](Battery-history)).
4. `update_tray`: add, remove and redraw tray icons.
5. `check_alerts`: low-battery and fully-charged notifications (see [Notifications](Notifications)).

Then, outside the borrow, `relayout_flyout` if the flyout is open (resizes it when the
number of rows changed, repaints, raises accessibility events). After the very first
readings, `trim_memory()` returns start-up memory to Windows.

**Removing a device** (Settings → Remove device, `confirm_remove` after a one-item
confirmation menu): `forget_device` drops it from `seen`, every settings list
(`Pinned`, `Hidden`, `AlertLevels`, `FullAlerts`, `OfflineIcons`), the alert state
(`Alerts::forget`) and the history (`History::forget`, which rewrites the file), and
removes its notification. It is listed again, with default settings, when it next
reports a battery level.

## Tray icons

`update_tray` decides which icons exist:

- One icon per **pinned** device that is not hidden, in pin order. A pinned device that
  is disconnected keeps its icon, drawn dimmed with a ✕ (`tray_icon_offline`), if
  `keeps_offline_icon(kind, name, offline_icons)` says so: the device's **Keep tray icon
  when disconnected** switch if the user set it (`OfflineIcons`), else by kind: yes for
  mice, headsets and keyboards, no for controllers, other Bluetooth devices and devices
  no longer listed. Otherwise the icon goes until the device connects again. Before the first readings a pinned icon shows
  the generic outline, not the ✕.
- If there are none, one **automatic** icon (key `""`) that shows the device with the
  lowest battery (`lowest()`), or an empty battery outline if nothing is connected.

Each icon's identity is a GUID derived from the exe path and the device name
(`tray::stable_guid`), so Windows keeps each device's "show in taskbar" setting even when
icons are created in a different order. The pixels come from `ui::tray_icon` (see
[Rendering](Rendering#tray-icons)). The tooltip lists every visible device. Windows keeps 127 UTF-16 units of it:
`clamp_tip` drops whole lines from the end to fit (one over-long line is cut at a
character boundary). Which devices get an icon of their own is `tray_keys(pinned, hidden,
offline_icons, readings)`, and the device the shared icon shows is `lowest_of(readings, hidden)`; both
are pure and tested.

Each `NotifyIcon` caches the `HICON`s it has made, by frame (`frames`): a steady icon is
frame `PULSE_STEPS`, the charging pulse uses frames 0–`PULSE_STEPS`. `NotifyIcon::show`
draws a frame only the first time and otherwise just switches to the cached icon.
`update_tray` clears the cache (`clear_frames`) when what the icon shows changed:
device, state, style, theme or DPI (`TrayEntry::drawn`). So a pulse cycle is drawn once
and then costs only `NIM_MODIFY` calls (about 1 ms of CPU per second while charging,
against 37 ms when every frame was drawn); a charging icon holds up to 13 `HICON`s.

`NotifyIcon::show` sends `NIM_MODIFY` only when the icon or tooltip changed, and always
with `NIF_TIP | NIF_SHOWTIP`: with `NOTIFYICON_VERSION_4` an update without
`NIF_SHOWTIP` turns the standard tooltip off, which an icon-only change (a style switch,
a pulse frame) used to do.

**Charging pulse.** While any tray icon shows a charging device, Windows' *Animation
effects* are on, Energy saver is off and the PC is in use (see [Power use](#power-use)) (`animations_enabled`, `SPI_GETCLIENTAREAANIMATION`), `update_tray`
starts `PULSE_TIMER` (`PULSE_TICK_MS`, 125 ms); otherwise it stops it and icons are
drawn steady. Each tick, `pulse_tick` takes a cosine over `PULSE_MS` (2.4 s) from
`GetTickCount64`, quantised to `PULSE_STEPS` (12) levels, and calls `update_tray` only
when the level changed; only icons of charging devices show a pulse frame.
Turning animations off in Windows sends `WM_SETTINGCHANGE`, which runs `update_tray`
through `THEME_TIMER` and stops the pulse.

Left-click (`NIN_SELECT`) or Enter on a focused icon (`NIN_KEYSELECT`) toggles the
flyout (`toggle_flyout`), anchored at that icon. Right-click (`WM_CONTEXTMENU`) opens the
tray menu: Refresh, Settings, Quit. `TaskbarCreated` (Explorer restarted) re-adds all
icons.

## Startup

`main()`:

1. `a11y::init_thread()` (COM, single-threaded apartment) and `toast::register()`
   (notification identity, see [Notifications](Notifications#app-identity)).
2. In `dev` builds, developer options may run and exit (see
   [Build and release](Build-and-release#developer-options)).
3. If "Start with Windows" is on, rewrite the Run entry to this exe's path (the exe may
   have moved).
4. Single instance: the named mutex `BatteryTrayMutex`. With `--updated` (started by the
   updater), retry for up to 10 s while the old copy exits.
5. `updater::cleanup()` deletes a leftover `BatteryTray.exe.old` and downloaded setups in
   `%TEMP%`.
6. Per-monitor DPI awareness v2; register `TaskbarCreated`.
7. Register the window classes, create the hidden app window, register for device
   notifications (`register_device_notifications`: all interface classes).
8. Load the fonts, start the poll worker, build `App` from the stored settings, create
   the tray icon.
9. Message loop. On exit, dropping `App` removes the tray icons (`NotifyIcon::drop`).

## Shutdown

Quit (tray menu) and a started update install call `PostQuitMessage(0)`. The message
loop ends, `App` is dropped (removing the tray icons), and the process exits, which also
ends the poll worker.
