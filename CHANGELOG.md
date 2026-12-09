# Changelog

## 1.3.2 (2026-12-09)

- A JSON file that is not a snippets file, picked as the data location, is
  left alone: its permissions are not changed, it is not read as an empty
  list, and it is never saved over. Moving away from it no longer takes it
  along and removes it. The panel says the file is not a snippets file.

## 1.3.1 (2026-12-09)

- Works with Omarchy 4.5 / 4.6+ (Qt 6.12): theme colours are read through
  `Commons.Color`, so Qt's own `Color` type can't shadow them.
- Fits cleanly on left and right (vertical) bars.

## 1.3.0 (2026-11-06)

- Snippets are typed by Hyprland instead of wtype, so they appear almost
  instantly. Fixes repeated letters with fcitx5.
- Custom date/time formats, e.g. `{date:yyMMdd}` or `{time:HH:mm:ss}`.
  See the README for details and Espanso equivalents.
- Notifications no longer interrupt a trigger you're typing.
- Quiet retry if expansion fails to start after login or sleep.

Note: literal text like `{date:yy}` in a snippet is now replaced with the date.

## 1.2.0 (2026-10-19)

- Option to keep the bar icon uncolored (thanks @chrisonline, #3)

## 1.1.0 (2026-10-13)

- Choose where the snippets file is kept, e.g. a synced folder
  (thanks @chrisonline, #2)

## 1.0.0 (2026-10-10)

- First release
