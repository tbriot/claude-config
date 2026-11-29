# claude-config

My personal Claude Code configuration, shared across all my machines.

## Structure

```
user/                    Mirror of ~/.claude/ (user-level configuration)
├── CLAUDE.md            Entry point: imports every section below
└── sections/
    ├── about-me.md      Who I am, expertise, stack
    ├── communication.md Language, style, stance
    ├── workflow.md      Autonomy, risky actions, scope
    ├── code-style.md    Terraform and Python conventions
    ├── git.md           Git rules (details live in my git plugin)
    └── environment.md   Tools and AWS credentials handling
```

## Installation

### Linux, macOS, WSL

```sh
git clone https://github.com/tbriot/claude-config.git
ln -sf "$PWD/claude-config/user/CLAUDE.md" ~/.claude/CLAUDE.md
```

### Windows (Git Bash)

Do not use a symlink: in Git Bash, `ln -s` silently copies the file by default, and native symlinks require Developer Mode or admin rights. A copied `CLAUDE.md` would look for its sections in `~/.claude/sections/` and load none of them, without any error.

Instead, make `~/.claude/CLAUDE.md` a one-line relay file that imports the repository's entry point. Imports in `user/CLAUDE.md` then resolve relative to its real location.

```sh
cd ~ && git clone https://github.com/tbriot/claude-config.git
[ -f ~/.claude/CLAUDE.md ] && cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
mkdir -p ~/.claude
echo '@~/claude-config/user/CLAUDE.md' > ~/.claude/CLAUDE.md
```

If the sections do not load, replace `~` with the full path, e.g. `@C:/Users/<user>/claude-config/user/CLAUDE.md`.

### Verification

Start a new Claude Code session and run `/memory`: the six sections must appear under "User instructions".

To update, run `git pull` in the repository.

## Machine-specific context

`user/CLAUDE.md` also imports `~/.claude/client-context.md`, a local file that is never committed. It holds context specific to the machine and is absent where not needed.

This repository is public: never commit client-specific information.
