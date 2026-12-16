# hid-probe

`tools/hid-probe` is a separate command-line tool for finding out how a device reports
its battery, the first step of [adding a device](Device-add-ins#adding-a-device). Its
[README](https://github.com/eretl/battery-tray/blob/main/tools/hid-probe/README.md)
is the user guide; this page covers the code.

## Why separate

The probe used to be an option of the app (`--probe-hid`, `--probe-valve`). As its own
tool it can do more (send commands, read feature reports, list every device) without
adding code to the app, and people asking for a device can run a small exe from the
release without installing Battery Tray.

## Crate

- `tools/hid-probe/Cargo.toml`: its own package with an empty `[workspace]` table, so
  Cargo doesn't treat it as part of the app's package. Its only dependency is `hidapi`;
  Windows' device list is read through SetupAPI declared by hand (`windevices.rs`).
  Its own `Cargo.lock` and `target/`.
- Built from the repository root so `.cargo/config.toml` applies (static C runtime):

  ```powershell
  cargo build --release --manifest-path tools/hid-probe/Cargo.toml
  ```

- CI builds and tests it, and attaches `hid-probe.exe` to releases (see
  [Build and release](Build-and-release#ci)).

## Code (`src/main.rs`)

| Function | Does |
| --- | --- |
| `parse_args` | Parses `[VID[:PID]] [--send N bytes…] [--feature N id] [--seconds S] [--out file]`. IDs and bytes are hex; bytes can be separate (`10 FF`) or joined (`10FF`). `--send` and `--feature` need a PID. |
| `list_all` | No VID: every HID collection, deduplicated, grouped by VID:PID with manufacturer and product, vendor-specific usage pages (≥ `FF00`) marked. Then `windevices::list`. |
| `run` | With a VID: lists the matching collections, numbered `[N]`, and opens each (keyboards and mice can't be opened: Windows owns them). Then the optional feature read and command, then `record`. |
| `send` | Writes an output report. Windows rejects a report that isn't the collection's exact length, so a short command is retried padded with zeros to common lengths (7, 8, 9, 17, 20, 21, 32, 33, 64, 65). |
| `record` | Reads all open collections for the given seconds (5 ms timeouts, round-robin, at most 32 reports from a collection per round: a controller reports all the time, and before 1.1.1 one kept the recording from ever ending); prints the first 6 reports of each kind (collection, report ID, byte 2) and a count per kind. |
| `main` | Prints the output, saves it (default `hid-probe.txt`), and when started without arguments (double-click) waits for Enter before closing. |

### `src/windevices.rs`

Without arguments the probe also lists what hidapi can't see, from Windows' device list
(SetupAPI, the same calls as the app's Bluetooth add-in):

| Function | Does |
| --- | --- |
| `list` | Every present USB device, one line per VID:PID: the product name the device reports (`DEVPKEY_Device_BusReportedDeviceDesc`) with Windows' name, the device class, and whether it has HID collections. Then every paired Bluetooth device (class Bluetooth, `BTHENUM\DEV_…` / `BTHLE\DEV_…`), also when not present (Bluetooth off or the adapter unplugged), with connected state and Windows' battery level. |
| `is_device` | A USB device itself (`USB\VID_046D&PID_C53F\…`), not an interface (`&MI_02`), an entry Windows adds under it (`&LAMPARRAY`) or a root hub. |
| `ids` | VID and PID from an instance ID, USB (`VID_046D&PID_C53F`) or Bluetooth (`VID&0002045E_PID&0B13`, source prefix dropped). |

Tests (`cargo test --manifest-path tools/hid-probe/Cargo.toml`): instance ID parsing
and which USB entries are devices.

The output is plain text meant to be pasted into an issue.

## Reading a probe

What to look for in a recording, and the formats of the supported devices, are in the
tool's README and in [Device add-ins](Device-add-ins).
