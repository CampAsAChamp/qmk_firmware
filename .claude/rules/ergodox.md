---
paths:
  - "keyboards/ergodox_ez/glow/keymaps/campasachamp/**"
---

# ErgoDox EZ Glow — campasachamp

The ErgoDox is used on a Mac and a Windows PC through a USB switcher. Full background is in `CROSS_PLATFORM.md` in this directory.

## Mac / Windows layer pairs

`BASE_MAC`/`BASE_WIN` and `SHORTCUTS_MAC`/`SHORTCUTS_WIN` share the same physical layout. **A change to one layer of a pair almost always needs the mirrored change in the other**, translated to that OS's modifiers:

| Purpose | Mac | Windows |
|---------|-----|---------|
| Primary shortcut modifier (copy, close tab, …) | `LGUI(...)` / `LCMD(...)` | `LCTL(...)` |
| Home row A / ; (hold) | `LCTL_T` | `LGUI_T` |
| Home row S (hold) | `LALT_T` | `LCTL_T` (word-nav with arrows) |
| Home row D / K (hold) | `LCMD_T` | `LCTL_T` |
| Word delete | `LALT(KC_BSPC)` | `LCTL(KC_BSPC)` |
| Search chord (B) | `LCMD(KC_SPACE)` | `LCTL(KC_SPACE)` |

Rules:
- Shared layers (`SYMBOLS`, `MEDIA`, `NUMBERS`, `MOUSE`) must stay OS-neutral. To return to base from them, use `TO_HOME` (`MY_TO_BASE`), never `TO(BASE_MAC)` / `TO(BASE_WIN)`.
- `GAMING` is Windows-only and is reached only from `BASE_WIN`.
- Runtime code that sends OS-specific keys should branch on `is_mac_os()` / `os_is_mac`, as `SUPER_ALT_TAB` does.
- If the user asks for a change "on the Mac side" only, confirm whether Windows should match before leaving the pair inconsistent.

## Tap-hold behavior

- `config.h`: `TAPPING_TERM 200`, `PERMISSIVE_HOLD`, `CHORDAL_HOLD` (same-hand rolls resolve as taps; opposite-hand chords hold).
- Same-hand shortcut exceptions go in `get_chordal_hold()` and return `true` to allow the hold. A `case` label matches that keycode on *every* layer, so list both the Mac and Windows variants (e.g. `LCMD_T(KC_D)` **and** `LCTL_T(KC_D)`) and comment which layer each belongs to.
- Known open issue: rolling "like" makes K (`LCMD_T(KC_K)`) settle as Cmd, which sends Cmd+E. The planned fix is in the comment above `get_chordal_hold()`. Check that comment before you change tap-hold logic.
- Tap-hold tweaks are verified by typing on the flashed board. Tell the user which words, rolls, or chords to test.

## RGB indicators

- Per-layer colors live in `rgb_matrix_indicators_user()` and the `rgb_indicators_*()` helpers. Always use `IDX_*` constants from `key_indexes.h`. **LED indices are not layout positions**: the 0–75 diagram is the layout order, while `IDX_Q` is LED 33, and so on.
- Not every key has an LED constant (the thumb/bottom-row keys are `IDX_L1..L4` / `IDX_R1..R4`). Add a new constant to `key_indexes.h` instead of hardcoding a number.
- Base color encodes the OS: purple = Mac, blue = Windows. The full-keyboard flash on OS change is white = Mac, blue = Windows. Don't repurpose those colors.
- Most RGB animations are `#undef`'d in `config.h` to save flash. Don't re-enable them without checking the size.

## OS toggle and EEPROM

- There is no OS auto-detect. `MY_OS_TOGGLE` (MOUSE layer, Tab position) flips Mac/Win on press, and `keyboard_post_init_user()` restores the last choice from EEPROM (first boot defaults to Windows).
- `user_config_t` is persisted with `eeconfig_update_user_datablock`. It must fit `EECONFIG_USER_DATA_SIZE` (currently 4 bytes) in `config.h`, so bump that if you add fields.

## Flash budget

96% used, ~1.1 KB free (2026-11-30, `qce`). Earlier space reclaims: leader disabled, dead tap-dance code and RGB effects removed. Prefer reusing existing mechanisms over enabling new QMK features (Unicode, leader, extra combos/tap dances all cost space).

## Docs sync

`README.md` (layers, mods, tap dances, combos, RGB, custom keycodes) and `CROSS_PLATFORM.md` (OS logic, logical-actions table, test checklist) describe this keymap in detail. Update the relevant section in the same change whenever a key moves or behavior changes. For example, moving `MY_OS_TOGGLE` to Tab updated all three files.
