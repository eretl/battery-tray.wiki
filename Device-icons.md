# Device icons

The shapes of the tray icons are not in the code: each kind of device has an SVG file in
[`icons/`](https://github.com/eretl/battery-tray/tree/main/icons), and `src/icons.rs`
loads and draws them. The file format, for people drawing icons, is described in
[`icons/README.md`](https://github.com/eretl/battery-tray/blob/main/icons/README.md).
This page is about the code.

## Where icons come from

`icons::get(kind, name) -> Arc<Icon>` returns the first of these that exists and parses:

1. `icons/<device name>.svg` next to the exe (`file_name` replaces characters Windows
   doesn't allow in file names with `_`).
2. `icons/<kind>.svg` next to the exe.
3. The built-in file for the kind (`BUILTIN`: the repository's `icons/*.svg`, embedded
   with `include_str!`).
4. The built-in `battery.svg`.

`kind_file` maps a `Kind` to its file name: `mouse`, `headset`, `gamepad`, `keyboard`,
and `battery` for Bluetooth devices and for the automatic tray icon with nothing
connected (`kind = None`). Results, including files that don't exist, are cached for the
life of the process, so changed files are picked up after a restart. A lookup that was
resolved before is found again by kind and device name without allocating (it runs for
every device row of every frame); `resolve` does the file search the first time.

## Users of an icon

| Caller | Uses |
|---|---|
| `ui::tray_icon` | `render_pulse` for the shapes (with the ⚡ faded for the charging pulse), `number_box` for where the percentage goes (number style); `render_pulse(…, ring = true)` at a smaller size inside the ring (ring style). Used for tray icons and the notification image. |
| `ui::device_glyph` | `glyph`: the Segoe Fluent Icons character (`data-glyph`) drawn next to the device in the flyout, settings and details. |

`TrayEntry::drawn` includes the device name (and the tray style), so a pinned device with its own icon file is
redrawn when the icon's device changes.

## Parsing

`parse_xml` is a minimal XML reader: elements and quoted attributes, with comments,
`<?…?>` and `<!…>` skipped and the five standard entities unescaped. It returns `None`
for mismatched tags, which makes `get` fall back to the next source.

Files from next to the exe are untrusted input, so the parser and renderer have limits:
elements may nest at most 32 deep (`MAX_DEPTH`; deeper files are refused), and one
render draws at most 4,096 elements (`MAX_DRAWN`). A mask is never drawn inside itself
(`Ctx.masks` holds the masks being drawn; a use of one of them inside it is skipped), and
masks are not followed past depth 32.

`Icon::parse` reads the `viewBox` (or `width`/`height`), the `number` and
`number-charging` rectangles (looked up by id anywhere, normally in `defs`) and
`data-glyph`. `Node::attr` looks in the `style` attribute first (`fill:none;…`), as CSS
wins over presentation attributes in SVG.

`path(d)` turns path data into polylines: all commands, absolute and relative,
implicit repeats, numbers packed without separators (`1.5.5`, `1e-2`), arc flags without
separators (`a1 1 0 011 1`). Béziers are split into 16 segments; arcs use the SVG
endpoint-to-centre conversion (`arc`), with radii scaled up when too small. Malformed
data stops the path where it breaks.

## Drawing

`Icon::render(n, charging) -> Vec<f32>` returns coverage (0–1) per pixel of an `n × n`
icon. The `viewBox` is scaled to fit, keeping its aspect.

- Rendering walks the tree (`Ctx::node`) with inherited `fill`, `stroke`,
  `stroke-width` and `fill-rule`. Each element becomes a `Layer` (premultiplied
  luminance and alpha) that is composited source-over onto its parent.
- Fills: non-zero or even-odd winding, 4 × 4 samples per pixel (`cover`, by scanline
  with `ui::scan_coverage`). Strokes: the
  distance to each segment, 4 × 4 samples (`cover_stroke`); butt-ish caps, no joins.
- `class="idle"` / `class="charging"`: elements skipped in the other state.
- `class="number"` / `class="ring"`: elements skipped in the other style, if the icon
  has any `ring` elements (`has_ring`); without them the ring style uses the outline.
- `render_pulse(n, charging, amount, ring)`: draws once with and once without the
  `charging` elements (`skip_charging`) and mixes them by `amount`, so the ⚡ (and the
  cuts made for it) fade in and out.
- `mask="url(#id)"`: the mask's children are drawn with their colours' luminance
  (`paint`: `white`, `black`, `#rgb`, `#rrggbb`, `currentColor` as white), and the
  element's layer is multiplied by it. A `<mask>` is not drawn where it is defined.
- `opacity` multiplies the element's layer.
- **Pixel snapping** (`snapped`): a black `rect` with `class="inset"` is the inner
  edge of an outline, in the file one line width (`data-line`, default 1 unit) inside
  the shape. The renderer moves it so the line is a whole number of pixels,
  `round(line × scale)`, at least 1, as the old hand-drawn icons did. Without this, a
  1-unit line is 1.5 px at 24 px and blurs. `class="outset"` does the same for a shape
  one line width larger (the ring cut around the charging badge).

`ui::tray_icon` blends the coverage in the ink colour (`text`, or `text2` with nothing
connected) and writes the number with `fit_text` into `number_box` (in pixels), in the
level colour when low.

## Tests

`icons::tests`:

- every built-in icon parses, has a glyph and number boxes, draws something at 16–32 px,
  looks different while charging, has a ring drawing, and pulses;
- path commands (relative, implicit lines, packed numbers, arcs);
- masks, the charging class, the glyph and number box on a small hand-written SVG;
- device names as file names.

To compare drawings after a change, render the icons before and after with a `dev`
build's `--render-test <dir>` (see [Build and release](Build-and-release)) and diff the
RGBA files.
