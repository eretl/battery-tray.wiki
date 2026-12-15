# Battery history

`history.rs` keeps a week of battery samples per device. They feed the **24-hour graph**
in the details view and the **time-left estimate** ("About 4 h left", "Full in 40 min")
in the main view, the details view and the accessible names.

## Samples and the file

```rust
pub struct Sample { pub t: u64 /* Unix seconds */, pub level: u8, pub charging: bool }
```

- **File**: `%LOCALAPPDATA%\BatteryTray\history.tsv`, one sample per line:
  `time<TAB>device name<TAB>level<TAB>charging (0/1)`.
- **Recording** (`History::record`, after every poll): for each *connected* device, a
  sample is added when the level or charging state changed, or when the last sample is
  at least 10 minutes old (`RESAMPLE`). New samples are appended to the file. With a
  15-second poll, that is a handful of lines per device per hour.
- **Retention**: samples older than 7 days (`KEEP`) are dropped from memory as new ones
  arrive. `History::load` (at startup) reads the file, drops old lines and rewrites it
  compacted, and `History::compact` does the same once a day while the app runs
  (`COMPACT_EVERY`), for every device, connected or not. So the file stays at about a
  week (at most a day more) even when the PC isn't restarted for weeks.
- **Rewrites are atomic**: `write_replacing` writes `history.tsv.tmp`, flushes it to disk
  and renames it over `history.tsv`, so a crash or power cut mid-write leaves the old
  file, never a half-written one.
- Malformed lines are skipped. A device's samples are only ever appended, so they stay
  sorted by time.

`History::samples(name)` returns a device's samples; `History::forget(name)` deletes
them and rewrites the file (Settings → Remove device). The history is keyed by device
name, like all per-device data.

## Gaps

`GAP` (30 minutes): samples further apart than this belong to different *runs*. While a
device is connected, samples are at most 10 minutes apart, so a longer gap means it was
off, disconnected or the app wasn't running.

## Time-left estimate

`History::estimate(name) -> Option<(charging, seconds)>`:

1. The last sample must be recent (within `GAP`), or there is no estimate.
2. **Current run**: walk back from the last sample while the charging state is the same,
   there is no gap, and the level doesn't jump the wrong way by more than one point
   (a battery swap or a brief charge starts a new run).
3. **Enough data**: discharging needs 30 minutes and 3 points of change; charging needs
   10 minutes and 2 points. Otherwise no estimate: early guesses are noisy.
4. **Rate**: least-squares slope of level over time across the run (% per second).
   This smooths out the 1 % steps devices report.
5. **Remaining**: discharging, `level / rate`; charging, `(100 − level) / rate`. No
   estimate if the rate has the wrong sign or the result is over 60 days.

`format_duration` writes it in the language's units: "3 d" (48 h or more, rounded),
"12 h" (10 h or more, or whole hours), "2 h 15 min", "40 min" (at least 1 min).
`estimate_text` puts it into `time_left` / `time_full` ("About {} left" / "Full in {}").

Unit tests cover a steady discharge, a charging run and too little data.

## The graph

`render_details` (`ui.rs`) draws the last 24 hours of the device's samples: 0–100 % with
gridlines at 0, 50 and 100 %, time labels "24 h ago", "12 h ago", "Now". The samples are
split into runs at gaps (the line breaks where the device was off). The sample just
before the window is included so the line starts at the left edge, and a connected
device's line continues to "now". Each run is drawn as an area filled under a line in
the level colour.
