# Translations

All text the user sees comes from language files in `lang/`, through `i18n::tr()`.

## Language files

`lang/<code>.lang`, UTF-8, one string per line:

```
# comment
battery = Battery
updated = Updated {}
time_left = About {} left
```

- `key = value`; spaces around `=` and the value are trimmed. Values can't span lines.
- `{}` is replaced with a value: a time, a version, a duration, a device name.
- Missing keys fall back to English; a key missing in English too shows the key name.
- Built-in languages: `en`, `cs`, `de`, `es`, `fr`, `zh`. `en.lang` has every key and is
  the reference.

## How strings are loaded

`i18n.rs`:

- `BUILTIN` embeds each file with `include_str!`, so the exe is self-contained.
- The `strings!` macro lists every key once and generates `pub struct Strings` with a
  `&'static str` field per key, plus the lookup with fallback. A typo in a key used in
  the code is a compile error.
- `tr()` builds `Strings` once (`OnceLock`) and returns `&'static Strings`, so the
  language is fixed for the process's lifetime.

## Which language

1. `BATTERY_TRAY_LANG`, if set (any build; useful for testing and for users who want
   another language than Windows').
2. Otherwise the Windows display language: the first of `GetUserPreferredUILanguages`,
   falling back to `GetUserDefaultLocaleName`. A BCP 47 tag such as `pt-BR`.
3. The tag is tried as a whole (`pt-BR.lang`), then its primary subtag (`pt.lang`), then
   English.

For each code, a file in a **`lang` folder next to the exe** wins over the built-in one
(`external`). That folder lets anyone add or fix a translation without building; the
portable zip includes it.

## Adding a language

1. Copy `lang/en.lang` to `lang/<code>.lang` and translate the values. Keep `{}` and
   keep strings short: the flyout is 360 px wide, and long labels are ellipsized.
2. Add `("<code>", include_str!("../lang/<code>.lang"))` to `BUILTIN` in `src/i18n.rs`.
3. Add the language to the installer's `[Languages]` if Inno Setup ships it.
4. Check the views with a `dev` build's `--render-flyout` (see
   [Build and release](Build-and-release#developer-options)).

## Adding a string

1. Add the key to the `strings!` list in `src/i18n.rs`.
2. Add it to **every** file in `lang/`.
3. Use it as `i18n::tr().<key>`.

## Fonts

The UI font (Segoe UI Variable) covers Latin, Greek and Cyrillic. For other scripts the
renderer falls back to Microsoft YaHei for any character the UI font lacks (see
[Rendering](Rendering#fonts)); scripts needing complex shaping (Arabic, Indic) aren't
supported by the renderer.
