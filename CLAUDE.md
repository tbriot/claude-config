@README.md

## Rules for this repository

- Write every file in English.
- Never add client-specific information: this repository is public.
- One section per file in `user/sections/`, imported from `user/CLAUDE.md`.
- Keep instructions short and to the point.

## Notes

- `~/.claude/CLAUDE.md` points to `user/CLAUDE.md` (symlink or relay file): any change under `user/` applies to every Claude Code session on the machine, starting with the next one.
- Relative imports in a symlinked `CLAUDE.md` resolve against the real file in this repository (verified with `/memory`, 2026-11-29).
- An import pointing to a missing file (e.g. `~/.claude/client-context.md`) is silently ignored.
- The Windows relay-file installation described in the README has not been tested yet.
