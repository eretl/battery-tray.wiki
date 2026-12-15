# Battery history

`history.rs` keeps a week of battery samples per device. They feed the **history graph** (one day, or the week)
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

`render_details` (`ui.rs`) draws the device's samples for a time window, 0–100 % with
gridlines at 0, 50 and 100 %. The window is `FlyoutModel::span` (`ui::Span`):

| Span | Window | Time axis |
| --- | --- | --- |
| `Day(n)` (`Day(0)`, today, when details open) | local day `n` (0 = today, 1 = yesterday, … 6), 0:00 to 24:00 | 0:00, 6:00, 12:00, 18:00, 24:00 with gridlines |
| `Week` | the last 7 local calendar days, today included | the weekday under each day's column ("Mon"); each column is a button to that day (`Action::Span(Day(n))`) |

The day chart's header shows the day's name ("Today", "Mon, December 14") between ‹ and ›
buttons that step to the day before and after, within the week (today has no ›). The
**Day | 7 days** switch at the right (`Action::Week(bool)`) goes to the week, and from it
back to today; so do Esc and Backspace from the week.

`chart_runs` turns the samples into the lines to draw: runs split at gaps (`GAP`; the line
breaks where the device was off), a connected device's last run carried on to now, and
each run cut exactly at the window's edges with the level there interpolated, so a day
starts and ends at the right height. Lone points draw nothing. Each run is drawn as an
area filled under a line, split by `chart_stretches` where charging starts and stops:
discharging in the accent colour, **charging in green** (`Theme::success`, WinUI's
SystemFillColorSuccess: #6CCB5F dark, #0F7B0F light; the segment after a point is
charging if that point says so). Lines are thinned to one point per pixel column (a
week can hold a few thousand samples) without losing a change, with a ⚡ where charging
starts (at most one per 12 px). The hover dot is green over a charging stretch.

**Disconnected stretches** are filled in, greyed out, under the coloured lines:
`chart_gaps` finds them between samples more than `GAP` apart, and from the last sample
to now while the device is disconnected (to its current level if it came back after a
gap), cut at the window's edges like `chart_runs`. Each is a straight grey line from the
level before to the level after, with a faint grey area under it. Before a device's
first sample nothing is drawn: that time is unknown, not a disconnection.

**The mouse over the chart** (`FlyoutModel::pointer`, physical px) shows a reading: a line
at that moment, a dot on the graph's line, and a label with the time ("14:30"; in the
week "Tue 14:30"), a ⚡ if it was charging, and the level ("64%"). The time is rounded
to a step no finer than a physical pixel (5 minutes on a day at 200 %, 30 on the week),
and the clock time counts from the day's start like the axis. `chart_value` reads the
level off the drawn runs, interpolated. Over a disconnected stretch the dot is grey, on
the grey line (`gap_value`), and the label says "Not connected"; where there is no
history at all the label shows only the time. Nothing is shown past now. The label sits above the dot, or below it
near the top. The area that shows a reading (the plot and its axis labels) comes back
as `FlyoutOut::chart`. `WM_MOUSEMOVE` redraws the flyout only when the mouse is or was
over it and has moved (`chart_moved`), and `WM_MOUSELEAVE` clears the pointer.

**Days** come from `calendar.rs`. `day_start` finds the local midnight of a moment from
how it reads on the clock, correcting for a daylight saving change earlier that day, so
a day is 23, 24 or 25 hours long as on the clock (and a midnight the clock skips starts
the day at 1:00). `calendar::week(now)` builds `ui::Day`s, today first: start and end,
the short weekday and the long name, from Windows (`GetDateFormatEx` with "ddd" and the
language's month-day picture, `LOCALE_SMONTHDAY`) in the app's language
(`i18n::locale()`), put together by the `day_label` string ("{weekday}, {date}").
