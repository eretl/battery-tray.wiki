# Flyout and settings

The flyout is the panel that opens from the tray icon. It's a Win32 window whose content
`ui::render_flyout` draws (see [Rendering](Rendering)). It has three views (`ui::View`):

| View | Content |
| --- | --- |
| `Main` | Header "Battery"; one card per visible device, a button that opens its details (icon, name, pin button, percentage, status line with time left, level bar, chevron); a disconnected device shows its last recorded level (`History::last_level`) greyed, with "Not connected" and a grey bar, or "—" with no history; the pin button shows a filled pin when the device is pinned, and an outline pin while the card or the pin is hovered or focused; footer with the update time, a hint, the settings and refresh buttons. |
| `Details(i)` | Back button, device name, a pin button (filled when pinned: the fill glyph E841 under the outline E718, since Segoe Fluent's E842 is only the pin's head) and a ⚙ button (that device's settings); summary card (large percentage, status, time left; disconnected: the last level greyed and "Not connected"); history graph of today with ‹ › to the days before, and a Day / 7 days switch; in the week a button per day to show it on its own; charging shows in green, times the device was disconnected are greyed out, and the mouse over the graph shows the time and level there (see [Battery history](Battery-history#the-graph)). |
| `Settings` | Back button; *Devices*: per device a card with **Show** (switch) and an expandable **Settings** row with two groups under small headings, lines only between the groups: *Notifications* (**Low battery** level, **When fully charged** switch) and *Settings* (**Pin to tray** switch, **Tray icon** Number or Ring, **Keep tray icon when disconnected** switch, **Remove device**); a footer band with **Start with Windows** and the **update card** (see [Updater](Updater)). |

## Model, targets and actions

Rendering is separated from state:

1. `paint_flyout` builds a `ui::FlyoutModel` from `App`: view, readings, settings
   (`pinned`, `hidden`, `alert_levels`, `full_alerts`, `expanded`, `startup`), the
   interaction state (`hover`, `pressed`, `focus`, `scroll`), time-left estimates,
   history samples for the details view, and the update status.
2. `render_flyout` draws it and returns `FlyoutOut { targets, max_scroll, list_band }`.
3. `App::targets` keeps the targets until the next paint. Each `ui::Target` is a
   rectangle (physical px), a corner radius, an `Action`, and a `clip` band for targets
   inside a scrolled list.

While drawing, every control registers itself with `Targets::push(rect, radius, action)`,
which returns whether it is hovered or pressed (from the previous paint's indices), so
the control can draw its hover state. Targets are pushed in paint order, which is also
the keyboard (Tab) order. Hit-testing (`target_at`) takes the **last** target under the
cursor (`rposition`), so a control drawn on top of a card (a pin button, a switch) wins over
the card.

`ui::Action` is everything a click or Enter can do:

| Action | Where | Does (`perform` in `main.rs`) |
| --- | --- | --- |
| `Pin(i)` | main: a card's pin button; details: the pin beside ⚙ | Pin/unpin the device's own tray icon; saves `Pinned`. |
| `Details(i)` | main: device card | Open `View::Details(i)`; back from it, focus returns to the card. |
| `OpenSettings` / `Back` | gear / back arrow | Switch view; focus moves to a sensible control for keyboard users. |
| `Refresh` | main: refresh button | `request_refresh`: wakes the poll worker for a live poll. |
| `Show(i)` | settings | Hide/show the device in the flyout and tray; saves `Hidden`. |
| `PinSwitch(i)` | settings: a device's Pin to tray | Same as `Pin(i)`: toggles the device in `Pinned` and updates the tray. |
| `DeviceSettings(i)` | details: ⚙ | Open Settings with that device's card open and scrolled into view; Back returns to the details (`back_to`). |
| `Expand(i)` | settings: a device's Settings row | Open/close that device's options (one at a time); scrolls so the card is fully visible. |
| `Alerts(i)` | settings: Low battery | Opens the level drop-down (`choose_alert_level`); saves `AlertLevels`. |
| `FullCharge(i)` | settings: When fully charged | Toggles the device in `FullAlerts`. |
| `KeepOffline(i)` | settings: Keep tray icon when disconnected | Stores the opposite of the device's current setting in `OfflineIcons` (the default comes from its kind, see `keeps_offline_icon`) and updates the tray. |
| `Remove(i)` | settings: Remove device | Opens a one-item confirmation menu; choosing it forgets the device (`confirm_remove`, see [Architecture](Architecture#what-happens-when-readings-arrive)). |
| `TrayStyle(i)` | settings: a device's Tray icon | Opens the style drop-down (`choose_tray_style`); saves the device's style in `TrayStyles` and redraws the tray icons. |
| `Startup` | settings | Writes or removes the Run entry. |
| `Update` | settings: update card | Check, or install what the check found (`start_update`). |

After an action, `perform` repaints, re-lays out the window if its size changed, and
notifies screen readers (`WM_APP_A11Y`).

## Layout

Logical sizes (`ui.rs`), multiplied by the DPI scale:

| Constant | px | |
| --- | ---: | --- |
| `FLYOUT_W` | 360 | Window width. |
| `HEADER_H` | 52 | Title row. |
| `ROW_H`, `ROW_GAP` | 72, 4 | Main view device card, gap between cards. |
| `FOOTER_H` | 56 | Main view footer. |
| `SUBHEAD_H` | 36 | "Devices" heading. |
| `DEVICE_HEAD_H`, `SUBROW_H` | 52, 48 | Settings card header; each row below it. |
| `DEVICE_H` | 100 | Settings card, closed (header + Settings row). |
| `GROUP_H` | 36 | A group heading in the open card (Notifications, Settings). |
| `EXPAND_H` | 360 | Extra height of the open card: two headings and six rows (Low battery, When fully charged, Pin to tray, Tray icon, Keep tray icon when disconnected, Remove device). |
| `STARTUP_H`, `ABOUT_H` | 52, 64 | Tray icon and Start with Windows cards (one each), update card. |
| `SUMMARY_H`, `CHART_H` | 72, 188 | Details view cards. |

`main_height(rows)`, `settings_height(devices, expanded)` and `details_height()` give
each view's height; `flyout_size` picks one for the current view. Lists show at most
`max_rows()` (3) cards and scroll beyond that; the settings list also has room for the
one open card. When the content height changes (a device appears, a card opens),
`relayout_flyout` resizes the window, keeping its edge at the taskbar.

### Scrolling lists

`scroll_list(c, s, t, tg, y0, heights, view, scroll, item)` draws the items that are
at least partly in the visible band (`view` high, at `y0`) on a band-high canvas,
shifted up by the scroll offset, copies it onto the flyout, and draws a thin scroll
indicator. Items wholly outside the band are still visited, on a one-row scratch
canvas, so their targets exist (keyboard focus and screen readers see every item), but
they cost next to nothing: a frame's time and memory follow what is on screen, not the
number of devices (50 devices: 15 ms and 8.9 MB at 200 %, as for 8). Targets pushed while drawing items are offset
and clipped to the band (`Targets::scrolled`). The mouse wheel (`wheel`) moves
`App::scroll` 48 px per notch (clamped to `max_scroll`), and keyboard focus scrolls
the focused control into view (`scroll_focus_into_view`).

## The window

`open_flyout(anchor, keyboard)` creates it:

- **Style**: `WS_POPUP`, `WS_EX_TOOLWINDOW | WS_EX_TOPMOST`; rounded corners, a fixed
  border colour like the shell's flyouts, dark mode to match, DWM's own transitions off.
- **Backdrop**: `DWMWA_SYSTEMBACKDROP_TYPE = DWMSBT_TRANSIENTWINDOW` (acrylic) with the
  frame extended over the whole client area. If that fails (Windows 10), the content is
  drawn on an opaque fallback background (`App::acrylic` = false).
- **Position**: centred on the tray icon, 12 px from the edge of the work area, on the
  taskbar's side (bottom or top).
- **Opening**: created **cloaked**, the first frame is painted, then uncloaked, so DWM
  never shows an empty frame. It slides 40 px in from the taskbar over 220 ms (ease-out
  cubic, `ANIM_TIMER`), unless animations are off in Windows.
- **Closing**: it closes when it loses activation (`WM_ACTIVATE` with `WA_INACTIVE`):
  cloaked at once, destroyed on the next message. A click on the tray icon within 300 ms
  of closing doesn't reopen it (`closed_at`), so clicking the icon toggles it.
  `WM_NCACTIVATE` is always answered as active, so the border and acrylic don't switch to
  their inactive look while it closes.
- **DPI**: `WM_DPICHANGED` resizes it for the new monitor's scale.

Painting (`paint_flyout`) renders into a `Canvas` the size of the client area and blits
it with `blit_bgra`.

### Mouse

`WM_MOUSEMOVE` updates `hover` (repaints only when it changes; `TrackMouseEvent` for
`WM_MOUSELEAVE`). `WM_LBUTTONDOWN` sets `pressed`; `WM_LBUTTONUP` runs the action if the
button is released over the same target. Mouse use hides the focus ring
(`focus_visible` = false).

### Keyboard

`flyout_key`:

| Key | Does |
| --- | --- |
| Tab / Down / Right | Next control (wraps). |
| Shift+Tab / Up / Left | Previous control. |
| Home / End | First / last control. |
| Enter / Space | Run the focused control's action. |
| Esc | In settings or details: back; on the main view: close. From the week's history chart: back to today. |
| Backspace, Alt+Left | Back (Backspace from the week's chart: back to today). |

After choosing a span, focus stays on the same control if the new chart has it (‹ › stay
on ‹ ›), else moves to the switch's segment for what is shown (`App::refocus`, applied after the next paint).

Opening the flyout from the keyboard (Enter on the tray icon) shows the focus ring at
once. The focus ring is the WinUI focus visual: 2 px outer and 1 px inner stroke.

## Menus

`menu.rs` draws Windows 11 style popup menus (acrylic, rounded corners, Fluent icons,
check marks) for the tray menu and the drop-downs.

```rust
let id = menu::show(owner, place, items, checked, dark, theme, keyboard);  // 0 = dismissed
```

- `Place::Point { x, y, above }`: a context menu at a point (the tray menu opens above
  the taskbar).
- `Place::Over(rect)`: a drop-down for a button, at least as wide as the button, with the
  checked item placed over it, like WinUI's ComboBox.

It works like `TrackPopupMenu`: it runs its own modal message loop and returns the chosen
item's id. Opened from the flyout, the menu window has `WS_EX_NOACTIVATE`, so the flyout
stays active and open; opened from the hidden tray window it activates itself. A click
outside dismisses it and is swallowed. The keyboard works as in Windows menus: Up/Down/Tab, Home/End,
Enter or Space to choose; Esc, Alt, F10 or Left dismiss. Menus have their own accessibility model
(menu popup and menu items; see [Accessibility](Accessibility)).
