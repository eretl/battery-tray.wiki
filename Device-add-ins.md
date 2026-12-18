# Device add-ins

Everything that reads a battery lives in `src/devices/`. The rest of the app only sees
`Reading`s.

## Types

```rust
pub struct State { pub level: u8, pub charging: bool }   // level 0..=100

pub enum Kind { Mouse, Headset, Gamepad, Keyboard, Bluetooth }  // picks the icon

pub struct Reading {
    pub kind: Kind,
    pub name: String,          // shown, and the key for all per-device settings
    pub state: Option<State>,  // None = known but not connected / switched off
}

pub trait Provider: Send {
    /// `live`: may wake wireless devices for a fresh value
    /// (at most about once a minute, or after a device change / manual refresh).
    fn poll(&mut self, live: bool) -> Vec<Reading>;
}
```

`Kind::from_name` guesses the kind from a name ("controller", "xbox" → gamepad;
"headset", "buds", "arctis" → headset; "mouse" → mouse; "keyboard" → keyboard), for
devices that only report a name (Bluetooth).

`providers()` returns the add-ins in display order: the HID devices, then Valve,
then Bluetooth. `poll_all` polls them all at once, each on its own thread (scoped, joined
before it returns), so a device that is slow to answer doesn't hold up the others; it
concatenates their readings in add-in order and cleans every
name (`clean_name`): names come from the devices (a Bluetooth device can call itself
anything) and are keys in tab- and line-separated files and registry lists, so control
characters become spaces, space runs collapse, and the length is capped at 100. Every
place that writes a name into such a file cleans it again (history lines,
`save_alert_levels`, `save_offline_icons`, `ReceiverNames`), and `save_list` turns line
breaks inside any entry into spaces, so the guarantee doesn't depend on where a name
came from. The poll worker
owns the providers, so they can keep state (open handles, cached values) between polls;
they never run on the UI thread.

Because the add-ins run at the same time, every hidapi call that touches its
process-wide state goes through `hidcall.rs`, one at a time: creating the context
(`api`), enumerating (`list`) and opening by path (`open`). hidapi's Windows code keeps
one error message for the whole process. `hid_init`, `hid_enumerate` and
`hid_open_path` free and replace it, and a failed call reads it back, so two add-ins
opening devices at once could free it twice and corrupt the heap. Versions 1.1.4 and
1.2.0 crashed this way (exception c0000374 in `hid_open_path`). Reading and writing an
open device keeps its error on the device and needs no lock.

## HID add-in (`hid.rs`)

Most USB dongles are HID devices. A device is described by a `HidSpec`:

```rust
pub struct HidSpec {
    pub name: &'static str,     // display name and settings key: keep it stable
    pub kind: Kind,
    pub vid: u16,               // USB vendor ID
    pub pid: u16,               // USB product ID (of the receiver/dongle)
    pub interface: i32,         // which HID collection to open:
    pub usage_page: u16,        //   interface number, top-level usage page
    pub usage: u16,             //   and usage
    pub read: fn(&HidDevice) -> Option<State>,  // None = off / not connected
}
```

`Hid` reads every spec in `HID_DEVICES` on every poll: it opens them one after another
(cheap), then asks every opened device at once, each on its own thread, so the poll
takes as long as the slowest device, not the sum:

- **Opening** is the expensive part, so each spec's device path is cached. A poll first
  opens the cached path (`hidcall::open`); only if that fails does it enumerate, and then
  only that VID/PID (`hidcall::list`, with hidapi's global discovery disabled).
- A spec that wasn't found by its last search isn't searched for again until a live
  poll (a device change or manual refresh), so an absent device costs nothing on
  regular polls.
- Several specs with the same name (a device's dongle and cable, editions with their own
  IDs) become one reading (`merge_by_name`), connected if any of them is. A spec with
  `usage_page: 0` matches any vendor-defined collection (page FF00 and up) on its
  interface.
- A spec that isn't found still produces a reading, with `state: None`, so the device
  stays listed as "Not connected" (and keeps its settings and pin).
- The opened `HidDevice` is passed to `read` and closed after the poll.

### Logitech (`logitech.rs`)

`hidpp20_battery(dev, index)` speaks HID++ 2.0 to the device at `index` on a receiver
(LIGHTSPEED, Unifying or Bolt; 1 = first paired device), over the receiver's long-report
collection (interface 2, usage page FF00, usage 02; reports of 20 bytes, ID `0x11`):

1. `root.getFeature(0x1000)`: `11 <index> 00 0A 10 00`. The reply's byte 4 is the index
   of the *Battery Level Status* feature (0 = not supported). If the device has it, call
   its function 0 (`battery_1000`): byte 4 is the level in percent, byte 6 the status
   (0 = discharging, 1–3 = recharging / almost full / full).
2. Otherwise `getFeature(0x1004)`, *Unified Battery* (most mice since 2021):
   getCapabilities (function 0; byte 5 bit 1 = reports a percentage), then getStatus
   (function 1, `battery_1004`): byte 4 percent, byte 5 level bits (1 critical, 2 low,
   4 good, 8 full; used for level-only devices: 5 / 20 / 60 / 100 %), byte 6 charging
   (0 discharging, 1–2 charging, 3 full).
3. Otherwise `getFeature(0x1001)`, *Battery Voltage* (`battery_1001`): bytes 4–5 are
   millivolts (big-endian), turned into percent with the Li-ion curve Linux uses
   (`hidpp20_map_battery_capacity`, 4186 mV = 100 %); byte 6 bit 7 = on external power,
   bits 0–2 0 / 1 = charging / full.

The same order as the Linux driver (`hid-logitech-hidpp.c`). A device that doesn't
answer stops at the first lookup, so an asleep mouse costs one timeout, not three.

Replies are matched on device index, feature and software ID (`0x0A`, low nibble of byte
3). An error reply (feature `0xFF`), for example when the mouse is asleep or off, means
`None`. Each request waits up to 0.5 s (`HIDPP_WAIT`): an awake device answers within
milliseconds, an asleep one never does, so that is what an asleep mouse costs a poll.

Entries: `G305` (receiver `046D:C53F`, device index 1); `PRO_X_2` (below).

**Other LIGHTSPEED receivers: the `Lightspeed` add-in.** One receiver ID is used by
several models, so these can't be fixed `HidSpec`s. `Lightspeed` (a `Provider`) finds
receivers in `RECEIVERS` (`C539 C53A C541 C543 C545 C547 C54D`, the gaming receivers of
Linux `hid-logitech-dj`; C53F stays the `G305` entry so its name and settings don't
change) by one enumeration of all Logitech HID devices, at most once a minute or on a
manual refresh, and reads device index 1 with `hidpp20_battery`. The first time a device
answers, it is named from feature `0x0005` *Device Name and Type* (getCount, then
getDeviceName in 16-byte chunks; `display_name` adds "Logitech "), and its type gives
the kind (0/2 keyboard, 8 headset, else mouse). Names are kept in `ReceiverNames`
(`PID<TAB>m|k|h<TAB>name`), so a device that is off or whose receiver is unplugged
stays listed as not connected. Bolt and Unifying receivers (several devices each) are
not read yet.

**LIGHTSPEED headsets without HID++.** The PRO X 2 LIGHTSPEED receiver (`046D:0AF7`)
doesn't speak HID++. Its battery answers on vendor interface 3 (usage page FFA0, usage
01) in 64-byte frames with report ID `0x51`, and needs no handshake
(`pro_x_2_battery`):

- Request: `51 08 00 03 1A 00 03 00 04 0A`, zero-padded to 64 bytes (`PRO_X_2_REQUEST`).
- Byte 1 of every frame is its kind (`pro_x_2_frame`): `0B` battery (accepted when byte
  8 is `04`; byte 10 = percent, byte 12 = state, `02` = charging), `05` power (byte 6 =
  `00`: the headset is off, so `None`), `03` acknowledgement (skipped). Reads go on for
  up to 1 s until a battery or power-off frame.

Sources: HeadsetControl's `logitech_gpro_x2_lightspeed.hpp` (whose main path discovers
the same battery through a "Centurion" bridge feature and falls back to this frame) and
the Linux `hid-logitech-headset` patch of September 2026, whose author tested this
frame on the headset. Not yet tested by this project with hardware. The G522
LIGHTSPEED uses the same family of protocol with a different layout and is not
supported.

Entry: `PRO_X_2` (receiver `046D:0AF7`).

### SteelSeries (`steelseries.rs`)

The Arctis Nova dongle answers a status command on its vendor collection (interface 3,
usage page FFC0): write a 64-byte report `00 B0 00 …`, read the reply
`B0 ?? <level> <status> …`, where status 0 = headset off, 1 = charging, 3 = on battery.

Entry: `ARCTIS_NOVA_7X_GEN2` (`1038:229E`).

The **Aerox 3 Wireless** mouse answers a battery command on interface 3 (any vendor
collection: `usage_page: 0`): write `00 92` over the USB cable, `00 D2` through the
2.4 GHz dongle (the command with rivalcfg's wireless flag 0x40), read the reply. Byte 1:
bit 7 = charging, bits 0–6 = 1..=21 for 0..=100 % in steps of 5 (`aerox_level`); 0 (the
mouse off) or anything else means no reading. Entries, all named "SteelSeries Aerox 3
Wireless" and merged into one row by `merge_by_name`: `1038:1838` dongle, `1038:183A`
cable, and the CS2 Dragon Lore edition's `1878` / `187A`. The FaZe Clan edition isn't
listed by rivalcfg and is expected to use the plain IDs. Source: rivalcfg
(`aerox3_wireless_wired.py`, `aerox3_wireless_wireless.py`, `mouse.py`). Not yet tested
with hardware; if it isn't found, `hid-probe 1038` shows its IDs.

## Bluetooth add-in (`bluetooth.rs`)

Lists every **paired** Bluetooth device that Windows has a battery level for, with no
configuration:

- **Device list and cached level**: SetupAPI enumerates the Bluetooth device class
  (`GUID_DEVCLASS_BLUETOOTH`) and reads each device's properties: friendly name,
  `DEVPKEY_Device_IsConnected`, and Windows' battery property
  (`{104EA319-6EE2-4701-BD47-8DDBF425BBE5} 2`). Paired but disconnected devices appear
  with `state: None`.
- **Live level** (`live` polls only): Bluetooth LE devices with the standard Battery
  Service (`0x180F`) are read over the air through the GATT API
  (`BluetoothGATTGetCharacteristicValue` on Battery Level `0x2A19` with
  `FORCE_READ_FROM_DEVICE`). The Battery Service is its own device interface; its parent
  device node (`CM_Get_Parent`) is the Bluetooth device, which is how the value is
  matched to the device list. Windows' cached property can be
  hours old; the live value is preferred and kept until the next live poll.

Bluetooth doesn't say whether a device is charging, so `charging` is always false.

## Valve add-in (`valve.rs`)

For Valve controllers (VID `28DE`) on USB or their wireless receiver. They don't answer
queries; they send reports by themselves, and the add-in only listens. On `live` polls
it opens each vendor collection ("channel": the wired controller, or each receiver
slot) and listens on all of them at once, reading at most 32 reports from a channel
before moving to the next (a controller sends input hundreds of times a second and
can't hold the loop). Two layouts:

**Steam Controller (2026)** (PIDs `1302` wired, `1303` Bluetooth, `1304`/`1305`
receivers; checked with a controller on its Puck). The Puck has a controller slot on
each of interfaces 2–5; its other collections aren't opened. Numbered reports, layout as
in SDL's `SDL_hidapi_steam_triton.c`:

| Report | Bytes | Meaning |
| --- | --- | --- |
| `43` (every ~3.5 s) | 1: charge state, 2: level %, then battery voltage, system voltage… (u16, little-endian) | Charge state 1 on battery, 2 charging, 4 charged. 0 (reset) and 3 (checking the charger) carry no usable level and are skipped. |
| `79`, `46` | 1: wireless state | 1 = disconnected (shown as not connected), 2 = connected |
| `42`, `45`, `47` | | Input: a controller is there |

It is listed as "Steam Controller" (numbered when there are several), not under the
receiver's "Steam Controller Puck" name. Recorded at 64 % while charging:
`43 02 40 97 0F 8C 0F …` (battery 3.99 V).

**The original Steam Controller** (untested on hardware). Reports start `01 00 <type>`
(an optional report-ID byte in front is skipped), as the Linux `hid-steam` driver
documents: type `0x04` (status) has the level at byte 14; type `0x03` (wireless) byte 4,
1 = disconnected, 2 = connected; type `0x01` is input.

**Timing.** A live read listens up to 4 s, since the battery report comes every ~3.5 s,
but stops for a channel once it has reported. It also stops for a channel that sent
nothing at all in its first 300 ms: an empty receiver slot. A connected controller
makes a live read take 2–3.5 s. Polls between live ones return the last readings at
once. A channel that sends input but no battery report in time keeps its previous
value. A slot that sends nothing at all has no controller: if it had one at the last
live read it shows as disconnected (the receiver sends its "disconnected" report only
once, usually between reads), and it gets the full 4 s before that is decided; slots
that never reported are left out. The parsers, the slot choice and the naming have unit tests, including
reports recorded from a real controller.

## Adding a device

1. **Find out how it reports its battery** with [hid-probe](hid-probe): the VID/PID, the
   vendor-specific collection, and the report or command that carries the level. Other
   open-source projects for the device (Linux drivers, HeadsetControl, Solaar,
   OpenRGB…) often document the protocol.
2. **A HID device**: add a `HidSpec` and a `read` function, usually in a file named after
   the vendor:

   ```rust
   pub const G502_LIGHTSPEED: HidSpec = HidSpec {
       name: "Logitech G502 Lightspeed",
       kind: Kind::Mouse,
       vid: 0x046D,
       pid: 0xC539,
       interface: 2,
       usage_page: 0xFF00,
       usage: 0x02,
       read: |dev| hidpp20_battery(dev, 1),
   };
   ```

   and list it in `HID_DEVICES` in `devices/mod.rs`. `read` gets the opened collection.
   It should finish in well under a second and return `None` when the device is off.
3. **Anything else** (another API, a list of devices that changes, devices that only
   broadcast): implement `Provider` in a new file and add it to `providers()`.
4. Check it with a `dev` build: `cargo run --release --features dev -- --print` prints
   all readings (see [Build and release](Build-and-release#developer-options)).
5. Add the device to the README's *Supported devices* table.

### What can't be supported

A device whose dongle only exposes standard collections (keyboard, mouse, consumer
control) doesn't send its battery level to the PC at all. Logitech's basic C542 "Wireless
Receiver" (M185, M190…) is an example: `hid-probe` shows only usage page `0001`
collections, which Windows keeps to itself anyway.
