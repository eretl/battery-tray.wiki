# Rendering

All pixels (tray icons, the flyout, menus, notification icons, the app icon) are drawn
by `ui.rs` on the CPU. There is no GDI drawing, Direct2D or UI framework. This keeps the
exe small and the look identical on every machine, at any DPI.

## Canvas

`ui::Canvas` is a `w × h` buffer of premultiplied RGBA pixels, 8 bits a channel (as
Windows' bitmaps; a 200 % settings frame is about 4 MB). Colours passed in are
straight-alpha `Rgba` (`[f32; 4]`), and blending maths is done in `f32` (spans of equal
coverage in 8.8 fixed point):

| Method | Draws |
| --- | --- |
| `rect(x, y, w, h, r, c)` | Antialiased rounded rectangle (radius `r`; 0 = square). |
| `ring(x, y, w, h, r, t, c)` | Rounded-rectangle outline of thickness `t`. |
| `poly(pts, c, erase)` | Antialiased polygon (`scan_coverage`); `erase` cuts it out instead. |
| `bolt(…)` | The ⚡ charging bolt, with a cut-out border. |
| `text(font, size, x, baseline, s, c)` → width | A line of text. `text_right` aligns to a right edge. |
| `glyph(ch, size, cx, cy, c)` | One Segoe Fluent Icons glyph, centred. |
| `fill(c)` | Whole canvas. |
| `composite(src, sy, dy, h)` | Copies rows of another canvas (used for scrolling lists). |
| `to_bgra_premul()` / `to_rgba()` | Output: premultiplied BGRA for the flyout and menus (`blit_bgra`: a 32-bit DIB section, `BitBlt`), RGBA for icons and PNGs. |

Everything takes physical-pixel floats; callers multiply logical sizes by the DPI scale
`s`. Antialiasing is by coverage, so shapes stay crisp at 100 % and smooth at 150 %.

In test builds the canvas also records every text it draws (`runs`) and can skip drawing
text (`hide_text`); the UX tests use both. See [Testing](Testing#how-the-ux-checks-work).

### Speed

Hover and scrolling redraw the whole flyout, and a charging tray icon is drawn 13 times
a cycle (then cached), so the primitives avoid per-pixel work where they can. The
release build is optimised for size (`opt-level = "z"`), so this matters more than
usual:

- `scan_coverage(contours, evenodd, box)` fills polygons and SVG paths by scanline: for
  each of the 4 sample rows per pixel it sorts the edge crossings and counts the samples
  between them (non-zero or even-odd), instead of testing every sample against every
  edge. Same 4 × 4 coverage as before, 20–25× faster for icons.
- `rect` computes the signed distance only near the edges; each row's middle span has
  one coverage and is filled with `blend_span` (a plain fill when opaque, else an
  integer blend over bytes that the compiler vectorises).
- `ring` visits only its band, skipping the inside of the shape.
- Cards are a `ring` for the stroke plus one `rect` in the card colour already laid over
  the stroke colour (`over`), instead of two overlapping full rectangles.

Budgets for these are in the performance tests ([Testing](Testing#performance-budgets)).

## Fonts

`ui::fonts()` loads, once, by memory-mapping the files in `C:\Windows\Fonts`:

| Font | Files tried | Used for |
| --- | --- | --- |
| `regular` | `SegUIVar.ttf` (Segoe UI Variable) → `segoeui.ttf` → `arial.ttf` | Body text. On the variable font: weight 400, optical size 10.5. |
| `semibold` | the same variable font at weight 600, or `seguisb.ttf` | Titles, percentages. |
| `icons` | `SegoeIcons.ttf` (Segoe Fluent Icons, Windows 11) → `segmdl2.ttf` (MDL2, Windows 10) | All icons, by code point (`E713` settings, `E72C` refresh, `EA8F` bell…). |
| CJK fallback | `msyh.ttc` (Microsoft YaHei), on first use | Characters the UI font lacks (Chinese). |

Text is shaped simply: one glyph per character with kerning, no complex scripts.
`measure` gives a string's width and `ellipsize` shortens it with "…" to fit.

## Theme

`ui::Theme` is the palette for one surface: text (three levels: `text`, `text2`,
`text3`), card fill and stroke, divider, footer, hover and press fills, accent and
on-accent, focus ring, caution and critical colours, and the acrylic tint and fallback
background. `ui::theme(dark, accent)` builds it from WinUI's colour tokens.

`main.rs` reads the system settings into `SysTheme` (`read_theme`: registry values for
apps and taskbar light/dark mode, "accent colour on Start and taskbar", and the accent
palette from `HKCU\…\Explorer\Accent`), and derives:

- **`tray_theme`** for tray icons: follows the *taskbar's* mode, tinted with the accent
  (AccentLight2 on a dark taskbar, AccentLight3 on an accent-coloured one, AccentDark2 on
  a light one). `readable()` moves a colour towards white or black only as far as
  needed for 4.5:1 contrast against the taskbar.
- **`flyout_theme`** for the flyout and menus: follows the *apps* mode, with an
  accent-tinted backdrop when the taskbar shows the accent colour, like Windows' own
  taskbar flyouts.

The theme is re-read on `WM_SETTINGCHANGE` and similar messages (see
[Architecture](Architecture#messages)) and after every poll.

`level_color` picks the bar and number colour: accent when charging or above 20 %,
caution at 11–20 %, critical at 10 % or below.

## Tray icons

`tray_icon(n, kind, name, state, style, pulse, theme)` draws an `n × n` icon (16, 20, 24 or
32 px, from the DPI) in one of two styles (`TrayStyle`, chosen per device in Settings → device → Settings → Tray icon; `tray_style_of`).
`TrayStyle::Number`, the default:

- A device outline (mouse, headset, gamepad, keyboard, or a battery for other
  Bluetooth devices) with the **percentage written inside it**, sized to fit
  (`fit_text`). The outline and the number's box come from the device's SVG icon; see
  [Device icons](Device-icons).
- While charging, a ⚡ replaces part of the outline (the top of the mouse, the right ear
  cup, the right grip) or sits in the corner with a cut-out ring, as the SVG file draws
  it. It pulses: `pulse` (0–1, from the charging pulse; 1 = steady) fades it between
  20 % and 100 % (`Icon::render_pulse`).
- At 20 % or below (not charging), the number turns caution or critical.
- No state: a dash, in `text2`.

`TrayStyle::Ring` draws the level as a ring around a smaller outline:

- The ring is whole pixels thick (`round(0.11 n)`, at least 2: 2 px at 16–20 px, 3 at
  24, 4 at 32), on the icon's edge. Its track is the ink at 30 % opacity; the filled part
  (`Canvas::arc`) runs clockwise from 12 o'clock over `level` % of the circle, with round
  ends, in the ink or, at 20 % or below, the caution or critical colour.
- Inside, after a 1–2 px gap, the icon's ring drawing (`class="ring"`: a filled
  silhouette with cut-out details, readable at 10 px) is drawn at the remaining size;
  icons without one use their outline. While charging, a large ⚡ takes its place.
- While charging, the filled part pulses between 40 % and 100 % opacity.
- No state: only the track and the silhouette, in `text2`.

The notification image (`check_alerts`) uses the same style as the tray, without pulse.
`Canvas::bolt` and the icons' ⚡ share one bolt shape.

**Disconnected pinned devices** (`tray_icon_offline(n, kind, name, style, theme)`): the
device drawn at 40 % of the ink (`OFFLINE_DIM`), with a ✕ at full ink (`Canvas::cross`:
one 12-point polygon, bars `round(0.1 n)` px, at least 2). Number style: the ✕ takes the
number's place. Ring style: the faded track and silhouette, and the ✕ as a badge in the
bottom-right corner, cut free of the ring under it. A device that is no longer listed at
all gets the generic outline with the ✕.

`tray::hicon_from_rgba` turns the pixels into an `HICON` (32-bit with alpha).

## App icon

`app_icon(n)` draws the application icon (green battery with a bolt), used for the
exe's icon resource and as the notifications' app icon (`toast::register` writes it as a
96 px PNG). `assets/make-icon.py` builds `assets/app.ico` from a `dev` build's
`--render-app-icon` output; `build.rs` embeds it.

## Flyout rendering

`render_flyout(canvas, s, theme, acrylic, model) -> FlyoutOut` draws the whole flyout
for a `FlyoutModel` and returns the clickable `targets` and the list's scroll limits. It
is a pure function of the model: the window code builds the model from `App`, renders,
blits, and keeps the targets for hit-testing and keyboard focus. See
[Flyout and settings](Flyout-and-settings).
