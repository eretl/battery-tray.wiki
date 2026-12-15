# Settings and data

Everything Battery Tray stores, all per user. Nothing is sent anywhere; the only network
access is the manual update check (see [Updater](Updater)).

## Registry

| Key / value | Type | Contents | Written by |
| --- | --- | --- | --- |
| `HKCU\Software\BatteryTray` → `Pinned` | `REG_SZ` | Device names with their own tray icon, one per line, in icon order. | A device's pin (main view or details), or its Pin to tray switch |
| … → `Hidden` | `REG_SZ` | Hidden device names, one per line. | Settings → Show |
| … → `AlertLevels` | `REG_SZ` | `name<TAB>level` lines; 0 = off. Devices not listed use 20 %. | Settings → Low battery |
| … → `FullAlerts` | `REG_SZ` | Device names with the fully-charged notification on, one per line. | Settings → When fully charged |
| … → `ReceiverNames` | `REG_SZ` | Logitech LIGHTSPEED devices that have answered: `PID<TAB>m/k/h<TAB>name` per receiver (see [Device add-ins](Device-add-ins)). | Written by the `Lightspeed` add-in |
| … → `SeenDevices` | `REG_SZ` | Devices that have reported a battery level on this PC, one per line; only these are listed. | Grows by itself; Settings → Remove device takes one out |
| … → `OfflineIcons` | `REG_SZ` | Lines of `name<TAB>1` (keep the pinned tray icon, dimmed with a ✕, while disconnected) or `name<TAB>0` (remove it). Devices not listed: kept for mice, headsets and keyboards, removed for others. | Settings → Keep tray icon when disconnected |
| … → `NoAlerts` | `REG_SZ` | Old (before alert levels): names with alerts off. Read once as level 0, cleared on the next save. | — |
| … → `TrayStyles` | `REG_SZ` | Per device: `name<TAB>number` or `name<TAB>ring`, one per line. | Settings → device → Tray icon |
| … → `TrayStyle` | `REG_SZ` | `number` or `ring`: the style of devices without their own (set by versions before 1.1.3, where it was one setting for all). | No longer changed |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` → `BatteryTray` | `REG_SZ` | `"<path>\BatteryTray.exe"` | Settings → Start with Windows; the installer's task. Rewritten at each start if the exe moved. |
| `HKCU\Software\Classes\AppUserModelId\BatteryTray` | key | `DisplayName`, `IconUri`: the notification identity. | Every start (`toast::register`) |

Lists use `load_list` / `save_list` in `main.rs`: a single `REG_SZ` with `\n`-separated
names, of any length (`reg_string` sizes its buffer from the value, so a long list is
never read as missing and then overwritten). Names are the readings' `name`, so renaming a device in the code
loses its settings.

Windows also remembers, per tray icon, whether it's shown on the taskbar or in the
overflow. Icons are identified by a GUID derived from the exe path and device name
(`tray::stable_guid`), so this survives restarts.

## Files

| Path | Contents |
| --- | --- |
| `%LOCALAPPDATA%\BatteryTray\history.tsv` | Battery history, 7 days (see [Battery history](Battery-history)). |
| `%LOCALAPPDATA%\BatteryTray\app.png` | App icon for notifications. |
| `%LOCALAPPDATA%\BatteryTray\toast-<tag>.png` | Device icon of each device's last notification. |
| `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Battery Tray.lnk` (or `Battery Tray (portable).lnk`) and `.portable` | Portable copies only: Start menu shortcut carrying the app ID (see [Notifications](Notifications#app-identity)). |
| `<exe folder>\lang\*.lang` | Optional translations that override the built-in ones. |
| `<exe folder>\BatteryTray.exe.old` | Portable update leftovers, deleted at the next start. |
| `%TEMP%\BatteryTray-<version>-setup-<pid>-<time>.exe` | A downloaded update setup, deleted at the next start. |
| `%LOCALAPPDATA%\BatteryTray\history.tsv.tmp` | Only for a moment, while the history is rewritten. |

## Removing everything

The uninstaller removes the program, the Run value and the notification registration,
but keeps settings and history for a reinstall. To remove those too:

```powershell
Remove-Item -Recurse "HKCU:\Software\BatteryTray", "$env:LOCALAPPDATA\BatteryTray"
```

For a portable copy also delete the Start menu shortcut(s) above and
`HKCU\Software\Classes\AppUserModelId\BatteryTray`.
