@AGENTS.md

## Claude Code notes

- Path-scoped rules in `.claude/rules/` load automatically when you touch matching files:
  - `keymap.md` — both campasachamp keymaps (file map, layer-grid formatting, tap-dance placement, verification)
  - `ergodox.md` — ErgoDox only (Mac/Win layer pairing, chordal hold, RGB indices, OS toggle, docs sync)
- After keymap edits, run `qce` / `qcd` (the aliases work in Claude's shell) and report the firmware size line before finishing.
- Flashing (`qfe`, `qfd`, `qmk flash`) needs the keyboard in bootloader mode and blocks until it is. Never flash on your own; `.claude/settings.json` asks for confirmation.
- If a build fails on toolchain or submodules, read `.cursor/rules/qmk-setup.mdc` or `.cursor/rules/qmk-git-submodules.mdc` before changing anything.
- Shell aliases and the Brewfile live in the separate ConfigFiles repo, not here.
