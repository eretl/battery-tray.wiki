# Accessibility

The flyout and menus are drawn by the app, so Windows can't see their controls. `a11y.rs`
makes them visible to screen readers (Narrator, NVDA, JAWS) and other assistive tools.

## Approach

Each custom-drawn window exposes an **MSAA `IAccessible`** object for its client area.
Windows bridges MSAA to **UI Automation** automatically, so UIA clients see it too. The
COM object is written by hand: a `#[repr(C)]` vtable of `extern "system"` functions
(`IUnknown`, `IDispatch` stubs, `IAccessible`), `VARIANT` and `BSTR` handling. That
avoids a COM framework and keeps the exe small.

```rust
pub struct Provider {
    pub model: fn(HWND) -> Option<Model>,   // snapshot of the window's elements
    pub invoke: fn(HWND, usize),            // run item i's default action (post it!)
    pub select: fn(HWND, usize),            // move keyboard focus to item i
}

pub struct Model { pub role: u32, pub items: Vec<Item>, pub focus: Option<usize> }

pub struct Item {
    pub name: String, pub role: u32, pub state: u32,
    pub value: Option<String>, pub description: Option<String>,
    pub action: Option<&'static str>,  // default action name; None = static content
    pub rect: [i32; 4],                // client px
}
```

A window answers `WM_GETOBJECT` with `a11y::get_object(hwnd, wparam, lparam, PROVIDER)`
(only for `OBJID_CLIENT`; everything else goes to `DefWindowProc`). It creates an `Acc`
object (vtable, reference count, window, provider) and hands it to Windows with
`LresultFromObject`.

Every `IAccessible` call asks the provider for a fresh `Model` and answers from it, so
the object never holds stale state. Children are simple elements, numbered from 1
(`childId` = item index + 1). Implemented: name, value, description, role, state,
default action (name and `accDoDefaultAction`), focus, `accSelect` (take focus),
location, navigate (next/previous/first/last), hit test, child count. If the window is
gone or the model can't be built, calls return `RPC_E_DISCONNECTED`.

`a11y::init_thread()` initialises COM (single-threaded apartment) on the UI thread at
startup. `a11y::notify(hwnd, event, child)` raises WinEvents (`NotifyWinEvent`).

## The flyout's model

`build_flyout_a11y_model` (`main.rs`) maps the current targets to items, in the same
order as keyboard focus, then adds static text:

| Target | Role | Name / value / state |
| --- | --- | --- |
| `Details(i)` (device card) | push button | "Logitech G305: 90%, About 4 h left", ", Pinned to the taskbar" when pinned; description: "Details". |
| `Pin(i)` (a card's pin, the details pin) | check button | "*Device*: Pin to tray"; *checked* when pinned; action Toggle. |
| `DeviceSettings(i)` | push button | "*Device*: Settings". |
| `Refresh`, `OpenSettings`, `Back` | push button | Their labels. |
| `Show(i)` | check button | "*Device*: Show"; *checked* when shown. |
| `Expand(i)` | push button | "*Device*: Settings"; *expanded* / *collapsed*; action Expand / Collapse; description "Low battery: 20%. When fully charged: Off. Pin to tray: On. Tray icon: Number. Keep tray icon when disconnected: On." The controls inside have their group (Notifications or Settings) as description. |
| `Alerts(i)` | combo box | "*Device*: Low battery"; value "20%" or "Off"; *has popup*. |
| `Remove(i)` | push button | "*Device*: Remove device"; *has popup*; description: what removing does. |
| `PinSwitch(i)` | check button | "*Device*: Pin to tray"; *checked* when pinned; description "Settings" (its group). |
| `TrayStyle(i)` | combo box | "*Device*: Tray icon"; value "Number" or "Ring"; *has popup*. |
| `FullCharge(i)`, `KeepOffline(i)`, `Startup` | check button | Their labels; *checked* when on. |
| `Update` | push button | What a press does ("Check for updates", "Update 1.2.0"…); description: version and status. |
| status line (main) | static text | "Updated 22:58" or "Refreshing…". |
| `Week(false)`, `Week(true)` | check button | "History: Day" / "History: 7 days"; *pressed* when chosen. |
| `Span(Day(n))` | push button | In the week chart the day's name ("Mon, December 14", "Today"); from a day "Previous day: …" / "Next day: …"; description "History". |
| summary, graph (details) | static text | The full reading; the graph for the shown day or week, "History, Today: 95% → 40% (12–100%)". |

Targets scrolled out of the list's visible band get `STATE_OFFSCREEN`. The window's
title (`flyout_title`) lists all devices, so Narrator reads the battery levels as soon as
the flyout opens.

**Borrowing.** Screen readers can call in while `App` is borrowed (for example while a
`Shell_NotifyIcon` call dispatches incoming sent messages). Then `with_app` returns
`None` and `flyout_a11y_model` answers with the **last snapshot** (`LAST`), rather than
failing.

**Actions from screen readers.** `invoke` doesn't run the action inside the COM call:
it posts `WM_APP_A11Y_DO`, and the flyout runs `perform` from its message loop. Running
it inline could re-enter the window procedure while the screen reader waits.

**Events.** After a repaint caused by a change, the flyout posts itself `WM_APP_A11Y`;
`flyout_a11y_events` then raises `EVENT_OBJECT_REORDER` (content changed) and, for the
focused control, `EVENT_OBJECT_FOCUS`, `STATECHANGE` and `NAMECHANGE`, so a screen
reader announces a switch that was toggled or a view that changed.

## Menus

`menu.rs` has its own provider (`MENU_A11Y`): role menu popup, items with role menu item,
*checked* on the selected entry, and focus on the highlighted row. It raises
`EVENT_SYSTEM_MENUPOPUPSTART` / `END` when the menu opens and closes, and a focus event
when the highlight moves.

## Testing

- **Narrator**: Ctrl+Win+Enter, open the flyout with Win+B → Enter on the tray icon, and
  move with Tab.
- **Inspect.exe / Accessibility Insights** (Windows SDK) show the tree, names, roles and
  states.
- **Scripted**: `AccessibleObjectFromWindow(hwnd, OBJID_CLIENT, IID_IAccessible)` from
  any language (for example C# through `oleacc.dll`) and read `accName`, `accRole`,
  `accState` per child, or call `accDoDefaultAction`. The flyout closes when it loses
  focus, so open it with a `dev` build's `--flyout` or `--settings` option.
