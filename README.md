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

```sh
git clone https://github.com/tbriot/claude-config.git
ln -sf "$PWD/claude-config/user/CLAUDE.md" ~/.claude/CLAUDE.md
```

## Machine-specific context

`user/CLAUDE.md` also imports `~/.claude/client-context.md`, a local file that is never committed. It holds context specific to the machine and is absent where not needed.

This repository is public: never commit client-specific information.
