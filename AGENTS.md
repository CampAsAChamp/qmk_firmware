# QMK firmware (CampAsAChamp fork)

Personal fork of [QMK](https://github.com/qmk/qmk_firmware) tracking upstream. Primary work: maintain the `campasachamp` keymaps. All work happens directly on `master` (no feature branches or PRs).

- `origin` — CampAsAChamp/qmk_firmware
- `upstream` — qmk/qmk_firmware (synced via `Merge branch 'qmk:master' into master`)

## Editable scope

**Only modify files under these keymap directories unless explicitly asked:**

| Keyboard | Path | Build target |
|----------|------|--------------|
| ErgoDox EZ Glow (primary) | `keyboards/ergodox_ez/glow/keymaps/campasachamp/` | `ergodox_ez/glow` |
| DZ60RGB ANSI (secondary) | `keyboards/dztech/dz60rgb_ansi/keymaps/campasachamp/` | `dztech/dz60rgb_ansi/v2` |

Do **not** change `quantum/`, `tmk_core/`, other keyboards, or `lib/` submodule pins unless the user requests it.

Submodule drift after `git pull` / upstream merge: `git submodule sync --recursive && git submodule update --init --recursive` (see `.cursor/rules/qmk-git-submodules.mdc`).

## Build and verify

Repo shortcut: `qmkfm` (do **not** use `qmk` as a zsh named directory — it shadows the QMK CLI).

| Action | Alias | Full command |
|--------|-------|--------------|
| Compile ErgoDox | `qce` | `qmk compile -kb ergodox_ez/glow -km campasachamp` |
| Flash ErgoDox | `qfe` | only when the user asks |
| Compile DZ60 | `qcd` | `qmk compile -kb dztech/dz60rgb_ansi/v2 -km campasachamp` |
| Flash DZ60 | `qfd` | only when the user asks |

After keymap changes, compile the affected board and check the last line of output:

```text
 * The firmware size is fine - 31108/32256 (96%, 1148 bytes free)
```

**Flash space is tight** (as of 2026-11: ErgoDox ~1.1 KB free, DZ60 ~2 KB free). Report the new size, and call out any change that eats more than a few hundred bytes.

Build output (`.build/`, `*.hex` in the repo root) is gitignored.

**Toolchain troubleshooting:** `avr-gcc: command not found` means the keg-only Homebrew cross-compilers aren't on `PATH`. Run `qmk doctor`, then `brew link --force avr-gcc@8 arm-none-eabi-binutils arm-none-eabi-gcc@8` (and `brew install dos2unix` if needed). `bad interpreter: .../python` means `python@3.13` is missing. Details in `.cursor/rules/qmk-setup.mdc`.

## ErgoDox keymap (primary)

Self-contained in `keyboards/ergodox_ez/glow/keymaps/campasachamp/`.

| File | Purpose |
|------|---------|
| `keymap.c` | Layers, tap dances, combo, chordal-hold overrides, manual OS toggle, RGB indicators, custom keycodes |
| `config.h` | `TAPPING_TERM 200`, `PERMISSIVE_HOLD`, `CHORDAL_HOLD`, EEPROM size, RGB animation disables |
| `rules.mk` | Feature flags (tap dance, combo, caps word, RGB matrix, mouse keys, NKRO; leader **off**; OS detection **off**) |
| `key_indexes.h` | RGB LED index constants (`IDX_Q`, `IDX_L4`, …) |
| `README.md` | User-facing layout docs: layers, mods, tap dances, RGB |
| `CROSS_PLATFORM.md` | Mac/Windows manual toggle, test checklist |

**Layers:** `BASE_MAC` / `BASE_WIN`, `SHORTCUTS_MAC` / `SHORTCUTS_WIN` (OS-paired), shared `SYMBOLS`, `MEDIA`, `NUMBERS`, `MOUSE`, and Windows-only `GAMING`.

**Key pieces:**
- Home-row mods differ by OS: Mac `LCTL_T(A/;)`, `LALT_T(S/L)`, `LCMD_T(D/K)`; Win `LGUI_T(A/;)`, `LCTL_T(S/D/K)`, `LALT_T(L)`; `LSFT_T(F)` / `RSFT_T(J)` on both
- `MY_MEH_Z`, `MY_HYPER_X`, `MY_HYPER_DOT` — tap letter, hold Meh/Hyper
- Tap dances: `TD_PIPE` (`\` / `|`), `TD_CAPS_BASIC` (one-shot shift / caps word / caps lock)
- Combo: `G` + `H` → `HYPR(KC_ENTER)` (Homerow app activation)
- Custom keycodes: `SUPER_ALT_TAB`, `MY_OS_TOGGLE`, `MY_TO_BASE` (`TO_HOME`)
- `get_chordal_hold()` exceptions for same-hand shortcuts (e.g. D + Q/W/R)
- Manual Mac/Win toggle (`MY_OS_TOGGLE`), EEPROM-persisted; no OS auto-detect
- Archived Kanata alternative lives on branch `kanata-mode`; don't merge it

## DZ60 keymap (secondary)

`keyboards/dztech/dz60rgb_ansi/keymaps/campasachamp/` — single-OS (Mac-oriented) layout, rarely changed.

Layers: `BASE_LAYER`, `SHORTCUT_LAYER`, `SYMBOL_LAYER`, `MEDIA_LAYER`, `RGB_LAYER`, `MOUSE_LAYER`. Still uses leader key, bracket/copy/undo tap dances, `TAPPING_TERM 185`, no chordal hold.

Keep naming consistent within each board; boards do not need matching layer enums or macros.

## Conventions

- Minimize diff scope; match existing style in the file being edited
- Small commits — one logical keymap change each
- Commit messages: conventional prefix + lowercase imperative summary, e.g. `feat: add Q to single hand homerow cmd`, `fix: meh keys`, `chore: add comment for K like rolls`. Add a body only for multi-part changes
- When a change alters something `README.md` or `CROSS_PLATFORM.md` describes, update those docs in the same change
- Do not commit unless asked
- Do not flash unless asked
