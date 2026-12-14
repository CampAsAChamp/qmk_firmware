---
paths:
  - "keyboards/ergodox_ez/glow/keymaps/campasachamp/**"
  - "keyboards/dztech/dz60rgb_ansi/keymaps/campasachamp/**"
---

# campasachamp keymaps (both boards)

## Which file to edit

| Change | File |
|--------|------|
| Layer layout, tap dances, combos, RGB colors, custom keycodes, tap-hold overrides | `keymap.c` |
| Tapping term, permissive/chordal hold, RGB timeouts, animation disables, mouse tuning | `config.h` |
| Enable/disable QMK features (tap dance, combo, leader, …) | `rules.mk` |
| RGB LED index constants (ErgoDox only) | `key_indexes.h` |
| User-facing docs (ErgoDox only) | `README.md`, `CROSS_PLATFORM.md` |

## Editing layer grids

- The `keymaps[]` grids are hand-aligned inside `// clang-format off`. Keep the column alignment when you change a key, and never run clang-format or another formatter on these files (format-on-save is intentionally off in `.vscode/settings.json`).
- `_______` = transparent (falls through), `XXXXXXX` = blocked. Don't swap them casually: a `_______` on a toggled layer exposes the base key.
- New layer: copy the **BLANK LAYER TEMPLATE** at the bottom of `keymap.c`, add the name to `enum layers`, and add a matching case in `rgb_matrix_indicators_user` (ErgoDox).
- Before moving a key, find every place its keycode appears: `grep` the keycode in `keymap.c`. Mod-taps and custom keycodes are often referenced again in `process_record_user`, `get_chordal_hold`, or combo arrays.

## Tap dance placement

Prefer tap dances on non-letter, rarely double-tapped keys (punctuation, modifiers, function keys). Avoid letters that double in common words (e.g. `p` in "pepper"). Good candidates: `z`, `q`, `x`, brackets, comma, period. The same logic applies to Meh/Hyper mod-taps, which is why they sit on Z / X / period.

## Comments

Explain the *why* next to non-obvious behavior: tap-hold exceptions, OS-specific modifiers, known misfires. Recent commits keep these comments current, so update the comment whenever you change the code it describes.

## Boards differ — don't copy blindly

| | ErgoDox | DZ60 |
|---|---|---|
| Layers | `BASE_MAC/WIN`, `SHORTCUTS_MAC/WIN`, `SYMBOLS`, `MEDIA`, `NUMBERS`, `MOUSE`, `GAMING` | `BASE_LAYER`, `SHORTCUT_LAYER`, `SYMBOL_LAYER`, `MEDIA_LAYER`, `RGB_LAYER`, `MOUSE_LAYER` |
| OS handling | Manual toggle + paired layers | Single OS (Mac keybinds) |
| `TAPPING_TERM` | 200 + `PERMISSIVE_HOLD` + `CHORDAL_HOLD` | 185 + `PERMISSIVE_HOLD` |
| Leader | Off (reclaimed flash) | On (`LEADER_NO_TIMEOUT`) |
| Combos | `G`+`H` | none |
| `MY_MEH` | `S(C(KC_LALT))`, true Meh (fixed in `fix: meh keys`) | `S(G(KC_LALT))`, still the old Shift+Cmd+Alt |

Porting a feature between boards means re-checking flash, layer names, and macro definitions.

## Verify

1. Compile the board you edited: `qce` (ErgoDox) or `qcd` (DZ60).
2. Report the `firmware size` line. Budget is ~1.1 KB (ErgoDox) / ~2 KB (DZ60) free as of 2026-11. If a change pushes the build over, look for something to disable (unused RGB effects, features) and ask before removing anything the user relies on.
3. Behavior can't be tested without flashing. Say what the user should try after `qfe` / `qfd` (e.g. the roll or chord that the change affects).
