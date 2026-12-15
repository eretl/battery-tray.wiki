# Notifications

Battery Tray notifies about two things, per device:

- **Low battery**: at the device's level (off or 10–50 %, default 20 %), and again at
  half that level.
- **Fully charged** (opt-in): when a charging device reaches 100 %.

They're Windows notifications (toasts), with a tray balloon as the fallback.

## When an alert fires: `check_alerts`

Runs on the UI thread after every poll (`main.rs`). The decisions are made by
`alerts::Alerts::check(readings, level_of, full_alerts, now) -> Outcome` in `alerts.rs`,
a pure function of its inputs and the clock passed in, so it is tested without Windows
(see [Testing](Testing)). `Outcome.fire` lists the notifications to show, `Outcome.clear`
the devices whose notification is removed; `check_alerts` does the showing and removing.
`Alerts::snooze(device, now)` is called by the toast's *Remind me later* button. State
(`App.alerts` and its settings):

| Field | Meaning |
| --- | --- |
| `alert_levels` | Per-device level from Settings (`AlertLevels`); others use `DEFAULT_ALERT` (20). 0 = off. |
| `alerted` | Per device, the lowest threshold already notified in this discharge. |
| `remind` | Per device, when a snoozed alert may fire again. |
| `full_alerts` | Devices with *When fully charged* on (`FullAlerts`). |
| `was_charging`, `full_done` | Fully-charged bookkeeping (below). |

**Low battery**, for each connected device:

1. Snoozes that are due are dropped, together with `alerted`, so the alert can fire again.
   A charging device's snooze is dropped too, so the next discharge alerts normally.
2. If the device is charging, alerts are off for it, or it's more than 5 points above
   its level: the alert is over. Its `alerted` and `remind` entries are cleared and its
   notification is **removed** from the screen and the notification centre
   (`toast::remove`).
3. If it's snoozed, nothing happens.
4. Threshold: half the level (if that is at least 5 %) when the battery is at or below
   it, else the level itself. It fires if it's lower than the last notified threshold, so
   each threshold fires once per discharge. The 5-point margin keeps a level that
   hovers around the threshold from firing again.

**Fully charged**: a device seen charging is remembered (`was_charging`). When such a
device reports 100 %, and *When fully charged* is on for it, it fires once
(`full_done`). Both sets are cleared when the level drops below 95 % (and
`was_charging` only when it is no longer charging). Some devices keep reporting
"charging" at 100 % until unplugged, others switch to "on battery": both work.

## Showing it: `toast.rs`

```rust
toast::show(hwnd, device, title, body, (icon_rgba, 64), snooze) -> bool
toast::remove(device)
```

The notification has:

- **Title** "*Device*: *level* %", and a body from the language file (`alert_low`,
  `alert_critical` or `alert_full`).
- **App logo**: the device's tray icon at 64 px, drawn for the notification's background
  (apps light/dark mode), written to `%LOCALAPPDATA%\BatteryTray\toast-<tag>.png` and
  referenced as `appLogoOverride`.
- **Buttons**: *Remind me in 30 min* (low-battery alerts only; `activationType =
  foreground`, argument `snooze`), and the system's *Dismiss* (`activationType = system`).
- **Click** on the notification itself: argument `open`.
- **Tag** per device (a 64-bit FNV-1a hash of the name, in hex: tags are limited to 64
  characters) in the group `battery`. A new notification for a device replaces the
  previous one, and `remove` can find it.

The XML is built as a string and loaded into an `XmlDocument`; the toast is shown with
`ToastNotificationManager::CreateToastNotifierWithId(AUMID)`.

**Clicks** arrive while the app runs through the toast's `Activated` event, on a WinRT
thread. The handler puts (`OPEN` or `SNOOZE`, device name) in the `toast::ACTIVATED`
mailbox and posts `WM_APP_TOAST` to the app window (see
[Architecture](Architecture#threads)). On the UI thread:
`SNOOZE` calls `Alerts::snooze`: `remind[device]` = now + 30 min; `OPEN` brings the app to the foreground
and opens the flyout (if it isn't open already). Shown toasts are kept in a thread-local map so their event
handlers stay registered.

Clicks while the app isn't running do nothing (that would need a COM activator, which
the app doesn't register).

**Fallback**: if `show` fails (WinRT unavailable, notifications blocked by policy), the
alert is shown as a balloon from the tray icon (`NotifyIcon::balloon`, with the device
icon as a large icon).

Do Not Disturb and per-app notification settings are applied by Windows: the app
doesn't check them.

## App identity

Windows only displays toasts of an **unpackaged** app whose AppUserModelID (`AUMID`,
here `BatteryTray`) is carried by a **Start menu shortcut**. Without one, `Show`
succeeds and the toast even appears in the notification history API, but nothing is
displayed. `toast::register()` (at every start) sets this up:

1. **Registry** `HKCU\Software\Classes\AppUserModelId\BatteryTray`: `DisplayName` =
   "Battery Tray", `IconUri` = `%LOCALAPPDATA%\BatteryTray\app.png` (written from
   `ui::app_icon(96)`). Windows uses these for the notification header and Settings →
   Notifications.
2. **Shortcut**:
   - **Installed** copies (`unins000.exe` next to the exe): the installer's Start menu
     shortcut has `AppUserModelID: "BatteryTray"` (`installer/BatteryTray.iss`), so
     nothing is done here.
   - **Portable** copies create `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Battery
     Tray.lnk` pointing at themselves, with `System.AppUserModel.ID` set through
     `IPropertyStore` (`write_shortcut`). If an installed copy's `Battery Tray.lnk`
     already exists, the portable one is named `Battery Tray (portable).lnk` instead. A
     `.portable` file next to the shortcut records the exe path: the shortcut is ours,
     and it is rewritten when the portable exe moves.

The uninstaller deletes the registry key (`uninsdeletekey`). A portable copy's shortcut
is left behind when the folder is deleted.

## Strings

`remind_later`, `alert_low`, `alert_critical`, `alert_full` in the language files; the
Settings rows use `notifications`, `low_battery`, `when_full`, `on`, `off`.

## Testing

In a `dev` build (see [Build and release](Build-and-release#developer-options)):

- `--test-toast` shows a sample notification, prints whether Windows accepted it and how
  many of the app's notifications are in the notification centre, then removes it;
  `--test-toast keep` leaves it for 10 s.
- `--test-alert` starts the app with the first device's first reading at 9 %, which runs
  the real alert path.
- `BATTERY_TRAY_DEBUG=1` logs toast failures, clicks and shortcut errors to stderr.

Clicking the buttons can't be automated through UI Automation (the toast window isn't
reachable that way); test them by hand.
