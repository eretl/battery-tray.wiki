# Testing

```powershell
cargo test --release
```

The tests are unit tests inside the binary crate (`#[cfg(test)] mod tests` in `main.rs`
plus a few `#[cfg(test)]` blocks next to the code they test). They need no device,
window or registry: everything they check is a pure function or an offscreen render.
The few that touch files or the registry use their own scratch folder in `%TEMP%` or
scratch key `HKCU\Software\BatteryTrayTest-<pid>`, and delete it, so your settings and
history are never touched.
CI runs them on every push (`cargo test --release --locked`).

Run them in **release**: the performance budgets are checked only there (the app ships
as a release build, and debug builds are 10–50× slower). `cargo test` in debug runs
everything else.

**Keep them updated.** Every change to behaviour, layout or drawing comes with a test,
or a change to one, in the same commit.

## What is tested

| File | Checks | Finds |
| --- | --- | --- |
| `src/tests/behaviour.rs` | Alerts (`alerts::Alerts::check`): low then critical, each once; straight to critical; 5 % recovery margin before alerting again; charging clears an alert (and its toast); snooze waits 30 minutes and is cancelled by charging; "off" never alerts; levels at or under 10 % have no second step; disconnected devices are ignored; "fully charged" once per charge, also when a device stops reporting charging at 100 %, only with the option on and after a charge; alerts are per device. Which devices get their own tray icon (`tray_keys`, including disconnected pinned devices, the default by kind and *Keep tray icon when disconnected*), which one the shared icon shows (`lowest_of`), devices never seen on this PC are not listed and removed ones return only when they report again (`keep_known`), tray icon style per device with a default (`tray_style_of`, `parse_tray_styles`), a device with several USB IDs is listed once (`merge_by_name`), removing forgets alert state (`Alerts::forget`) and history (`History::forget`), the flyout is redrawn for the chart's reading only while the mouse is or was over the chart (`chart_moved`), tooltip text (`describe`) and its fitting into Windows' limit (`clamp_tip`). | Wrong behaviour |
| `src/tests/ux.rs` | Main view cards open details and only their small pin button pins, the pin showing when pinned or while the card or the pin is hovered; the footer hint fits uncut in every language; the details view's pin and ⚙ buttons don't cover the title, the pin filled (fill under outline, never the head-only E842) for a pinned device; charging stretches are drawn in green, in light and dark, and nothing green where the device didn't charge; an open device card shows both groups, its Pin to tray switch and its own Tray icon. Details open on today with a Day / 7 days switch; the week chart has a button per day, oldest first, and a day's ‹ › stop at the week's ends; a day chart shows its name ("Today") and 0:00–24:00, a week its weekdays; the mouse over a chart adds a label with the time ("12:00", "Thu 12:00" on the week) and the level, and nothing outside the chart or past now; over a disconnected device's stretch after its last sample the label says "Not connected"; without local days the chart is empty and has no controls. Renders the main (also with a card and a pin hovered), settings (closed, a device open, the last device open while scrolled) and details views (today, the week, yesterday and a week ago, connected and offline, and with the mouse over the chart at its edges and middle, high and low, and over a disconnected stretch) in **every language**, at 100 %, 150 % and 200 %, light and dark, with no devices, two everyday ones, and six awkward ones (very long and wide names, Chinese name, offline, 0 %, 100 %, charging), and every update state. Checks every text run stays inside the window, does not overlap another (layers of one icon, same place and colour, excepted), and has contrast ≥ 4.5:1 (icons and large text ≥ 3:1) against what is actually drawn behind it; every click target is at least 24 × 24 logical px (WCAG 2.5.8), inside the window, and either nested in or apart from other targets. Disconnected pinned devices: the icon is dimmed and has a solid ✕ in both styles, at every size and on every taskbar. Tray icons: text contrast ≥ 4.5:1 on dark, light and accent-coloured taskbars for six accent colours; each device kind and the charging state look different in both styles; the low-battery colour appears at 15 % and 5 % but not at 80 %. | UX problems: clipped or overlapping text after a translation or layout change, unreadable colours, targets too small or overlapping |
| Security | `behaviour.rs`: device names with tabs, line breaks or NUL can't break stored lists (`clean_name`, `list_text`); a saved list of 20,000 characters reads back whole, not as missing (`reg_string`); a forged window message finds an empty mailbox. `icons.rs`: a self-referencing mask is drawn once (fast, not to the depth limit) and 100,000-deep nesting doesn't crash. `updater.rs`: SHA-256 matches the standard; assets without a digest or from another host or repository are never installed; a verified file can't be changed or deleted while held. `devices/hidcall.rs`: 8 threads opening a missing HID device 2,000 times each at once don't crash (without the lock this test crashes at once), and no add-in calls hidapi's global functions directly. | Crashes and tampering |
| `src/tests/translations.rs` | Every key the app uses is in `en.lang`; every language has every key, none empty, no unknown or duplicate keys; `{}` placeholders match English. | Missing or broken translations |
| `src/tests/resources.rs` | Resource use, with a test-only counting allocator (`tests::heap`: allocations, peak and bytes kept, per thread): drawing tray icons and flyout frames keeps no memory (20 frames, nothing left), a frame needs little more than its pixels, 50 devices cost no more memory per frame than 8, icon lookups allocate nothing; `poll_all` gives back its threads' handles (300 polls); tray icon handles are freed (500 icons, GDI and USER object counts); alert state stays bounded. | Leaks, caches that grow, work done for what isn't shown |
| `src/tests/perf.rs` | Release only. Budgets for: a tray icon at 16 and 32 px in both styles, a full charging-pulse cycle, each flyout view at 200 % with six devices, the details view with a dense week of samples in every span, with the mouse over the chart, `icons::get` (cached lookup), alerts for 200 devices. | Performance regressions |
| `src/icons.rs` (`mod tests`) | Every built-in SVG icon parses and draws; path commands; masks and the idle/charging classes; device-name file names. | Broken icon files |
| `src/devices/logitech.rs`, `src/devices/steelseries.rs`, `src/devices/valve.rs` | Device report parsers: Aerox 3 Wireless battery replies (steps of 5 %, charging bit, off and out-of-range values); HID++ battery replies of features 0x1000, 0x1004 (percent and level-only) and 0x1001 (voltage curve, charging flags), device names and types, saved receiver names; the PRO X 2 LIGHTSPEED battery, power-off and other frames (including the frame read from a real headset in the Linux patch); Valve reports: the Steam Controller (2026)'s battery report recorded from a real controller (charge states, skipped in-between states, too short), its wireless and input reports, which Puck interfaces are slots, its name; the original's status reports. | Misread devices |
| `src/history.rs`, `src/updater.rs` | Time-left estimate, duration text, version comparison, JSON field extraction; unchanged readings don't grow the history, samples older than a week are dropped; `chart_runs` cuts lines at the window's edges with the level interpolated, splits them at gaps, carries a connected device on to now only in a window holding now; `chart_value` reads the level off the line, interpolated, with charging from the point before, and nothing in gaps or outside the lines; `chart_gaps` finds the disconnected stretches between samples and from the last sample to now (only while disconnected, or up to the level it came back with), cut at the window's edges, none on a past day after its end, and `gap_value` reads the grey line; `chart_stretches` splits a line where charging starts and stops, sharing the end points, and thins it without losing a change; `calendar.rs`: days start at local midnight, daylight saving days are 23 and 25 hours, a skipped midnight starts the day at 1:00, a week is contiguous, and on this machine seven named days, today first, each starting at 0:00; four weeks without a restart keep the file at about a week (daily compaction, also of disconnected devices); rewrites replace the file whole and leave no temporary file; only the updater's own setups in `%TEMP%` are cleaned up; speed (release): the estimate over a full week, recording 20 devices, a 200-asset release, hashing a 4 MB installer. | Wrong behaviour, growth, slow paths |

## How the UX checks work

`ui::Canvas` records, in test builds only, every text it draws as a `TextRun` (text,
rectangle, colour, whether it is an icon glyph). `composite` carries the runs of a
scrolled list into the window canvas, keeping those in the visible band.

For contrast, each view is drawn twice: once normally, and once with
`Canvas::hide_text` set, which records the runs but draws no text. The background of a
run is sampled from the second picture (`pixel_over`, laid over the theme's
`fallback_bg`, as the window has no acrylic in tests), so it is what is really behind
the text, cards and hover fills included.

`i18n::set_test_language(code)` picks the language for the current test thread
(`tr()` reads a thread-local in test builds, English by default), so tests in different
languages can run in parallel.

Failures list every problem found with the case that produced it, for example:

```
[<lang> <view> x<scale> <light|dark> <n> devices[, device <i> open] scroll <px>] <problem>
```

## Performance budgets

Times are the best of several runs (other tests run at the same time on every core; the
best run is the one they slowed down least). Each budget is about 4× the time measured
on a desktop PC, so slower CI machines pass but a regression does not. A budget that
isn't met is measured again, up to 3 tries 100 ms apart: a runner that is busy for a
whole measurement passes on a later try, a real slowdown on none. (1.2.1's first tag
build failed a budget this way while the same commit passed on `main`.)

| What | Measured | Budget |
| --- | ---: | ---: |
| Tray icon, 32 px | 0.27 ms | 1.5 ms |
| Charging pulse, 13 frames at 32 px | 3.4 ms | 15 ms |
| Main view, 200 %, 6 devices | 6 ms | 25 ms |
| Settings, 200 %, 6 devices, one open | 12 ms | 50 ms |
| Details, 200 % | 2.4 ms | 10 ms |
| Details, 200 %, a week of samples (day or 7 days) | 5 ms | 20 ms |
| `icons::get` (cached) | 0.4 µs | 5 µs |
| Alerts, 200 devices | 14 µs | 100 µs |
| `poll_all`, three add-ins taking 400 ms each | 400 ms (all at once) | 800 ms |
| `poll_all` overhead, 4 add-ins answering at once | 0.09 ms | 2 ms |
| Settings, 200 %, 50 devices, one open, scrolled | 15 ms | 60 ms |
| All built-in icons parsed | < 1 ms | 5 ms |
| Estimate over a week of samples | < 0.1 ms | 0.5 ms |
| Recording 20 devices | < 25 µs | 100 µs |
| Release JSON with 200 assets | 0.14 ms | 1 ms |
| SHA-256 of 4 MB | ~ 10 ms | 200 ms |

Memory (`resources.rs`, `PERF_REPORT=1` prints it): a 32 px tray icon peaks at 60 KB
(Ring 19 KB); a settings frame at 200 % at 8.9 MB, a main frame 3.2 MB, details 1.9 MB;
nothing is kept after drawing.

To see the times:

```powershell
$env:PERF_REPORT = 1; cargo test --release -- --test-threads=1 --nocapture
```

## What the tests found

When the suite was written it found, and these were fixed:

- Tooltips were cut at 127 **bytes**, not 127 UTF-16 units, so non-Latin tooltips were
  cut far too short, and a device's line could be cut in the middle. `clamp_tip` now
  counts UTF-16 units and drops whole lines.
- Graph axis labels, "Not connected" and the second footer line used the tertiary text
  colour, under 4.5:1 in the light theme (3.3:1). They use the secondary colour now.
- The settings view at 200 % took 22 ms to draw (over one 60 Hz frame), the main view
  37 ms and a 32 px tray icon 6.8 ms. See [Rendering](Rendering#speed).
- The resource and speed tests (December 2026) found that the settings list drew every
  device on a full-height canvas and copied out the visible part: 58 ms and about
  29 MB per frame with 50 devices. Only visible cards are drawn now (15 ms, 8.9 MB).
  And `icons::get` allocated 4 times per lookup, for every row of every frame; a
  resolved lookup allocates nothing now. The release parser read the rest of the answer
  again for every asset (quadratic): 2.8–5.7 ms for 200 assets, now 0.14 ms; this also
  made the test flaky on GitHub's build machines.

## Adding tests

- Behaviour: keep the logic in a pure function (as `alerts.rs`, `tray_keys`,
  `lowest_of`), then test the function. Helpers in `tests/mod.rs`: `dev(kind, name,
  level, charging)`, `offline(kind, name)`, `sys_theme(dark, accent_taskbar, accent)`.
- A new view or control: add it to the cases in `ux.rs`; the layout, contrast and
  target checks then cover it in every language.
- A new string: add it to `strings!` in `i18n.rs` and to every `lang/*.lang`; the
  translation tests fail until all languages have it.
