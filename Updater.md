# Updater

`updater.rs`: a **manual** update check against the GitHub repository's latest release,
and installing it. Nothing runs by itself: the update card on the Settings page starts
everything.

## Status

```rust
pub enum Status {
    Idle,               // not checked yet
    Checking,
    UpToDate,
    Available(Release), // Release { version, setup, exe }: Option<Asset { url, sha256 }>
    Downloading,
    Failed,             // the check failed (offline, rate limit, bad answer)
    InstallFailed,
}
```

`App::update` holds it; the update card shows it (title, subtitle with the version, an
icon) and so does its accessible name. Pressing the card (`Action::Update` →
`start_update`):

- in `Idle`, `UpToDate`, `Failed`, `InstallFailed`: sets `Checking` and runs `check()`
  on a new thread;
- in `Available`: sets `Downloading` and runs `install()` on a new thread;
- in `Checking` / `Downloading`: does nothing.

The thread puts the new status in the `UPDATES` mailbox (or `None` when an install
started) and posts `WM_APP_UPDATE`; on `None` the app quits (`PostQuitMessage`) so the new version can replace
it.

## Checking

`check()` requests `https://api.github.com/repos/<owner>/<name>/releases/latest`:

- **Repository**: from `repository` in `Cargo.toml` (`env!("CARGO_PKG_REPOSITORY")`), so
  a fork checks its own releases once it changes that line. In `dev` builds
  `BATTERY_TRAY_UPDATE_REPO=owner/name` overrides it.
- **HTTP**: WinHTTP (`fetch`): user agent `BatteryTray-Updater`, `Accept:
  application/vnd.github+json`, the system's proxy settings, timeouts of 10–30 s,
  redirects followed (release downloads redirect to a CDN), a size limit per request.
  It returns the body or the HTTP status.
- **Answer**: `parse_release` takes `tag_name` and, per asset (`parse_assets`), its
  `browser_download_url` and `digest` (`sha256:<hex>`, which GitHub computes when a file
  is uploaded) from the JSON with a minimal string scanner (`json_strings`, `string_value`; each URL's
value is read in place, so parsing is linear in the size of the answer); GitHub's
  values for these fields contain no escapes. The setup is the asset ending
  `-setup.exe`, the portable exe the one named `BatteryTray.exe`. An asset is used only
  if its URL is in this repository's releases
  (`https://github.com/<owner>/<name>/releases/download/`) and it has a digest; without
  one it is never installed.
- **Result**: `Available` if the tag is a newer version than `CARGO_PKG_VERSION`
  (`is_newer`: `v1.2.3` → (1, 2, 3), missing parts are 0, compared as tuples), else
  `UpToDate`. A 404 (the repository has no release yet) also counts as `UpToDate`; any
  other failure is `Failed`.

GitHub allows 60 unauthenticated API requests per hour per IP address, which a manual
check never comes near.

## Installing

Every download is checked against its published SHA-256 (`download`: `sha256()` is
Windows CNG's `BCryptHash`) before it is written, and checked again just before it is
started, through a handle that lets others read the file but not change, replace or
delete it (`open_verified`, share mode `FILE_SHARE_READ`), held until the file is
running. So what runs is exactly the file published in the release, even if something
else could write to the folder.

`install(&release)` decides by how the app was installed:

**Installed copies** (Inno Setup's `unins000.exe` is next to the exe, `is_installed`):

1. Download and check the release's setup, and write it to a new file,
   `%TEMP%\BatteryTray-<version>-setup-<pid>-<time>.exe` (`create_new`: a file someone
   prepared under that name makes it fail). Check it again, locked.
2. Run it with `/SILENT /SP- /SUPPRESSMSGBOXES /NOCANCEL /UPDATE=1`, and quit.
3. The setup closes any running copy (`CloseApplications`), upgrades in place (same
   `AppId`, same folder, settings kept), and because of `/UPDATE=1` starts the new
   version at the end, even though it runs silently (see
   [Build and release](Build-and-release#installer)).

**Portable copies**:

1. Download and check the release's `BatteryTray.exe`, and write it to a new
   `BatteryTray.exe.new` next to the running exe. It must be at least 64 KB and start
   with `MZ`, or the install fails.
2. Rename the running exe to `BatteryTray.exe.old` (Windows allows renaming a running
   exe, not overwriting it), and the new one to `BatteryTray.exe`. If that fails, the
   old exe is put back.
3. Check the new `BatteryTray.exe` again, locked (if it changed, the old exe is put
   back), start it with `--updated`, and quit.
4. The new copy, seeing `--updated`, waits up to 10 s for the old one to release the
   single-instance mutex, then deletes the `.old` file (`cleanup`, at every start).

`cleanup` also deletes downloaded setups (`BatteryTray-*-setup-*.exe`) from `%TEMP%`. A
setup still running can't be deleted and goes at the next start.

If a portable release has no `BatteryTray.exe` but has a setup, the setup is used.

## Testing

- `--check-update` in a `dev` build prints the result of `check()`.
- `BATTERY_TRAY_UPDATE_REPO` in a `dev` build points the check at another repository
  with releases, to see `Available`.
- An end-to-end update needs two releases: install or unpack the older one, publish the
  newer one, press the card.

The version parser, JSON scanner and repository name have unit tests.
