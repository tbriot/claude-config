# Git

My git workflow is handled by the skills of my `git` plugin: `/git:start-work`, `/git:ship` and `/git:clean-branches`. They contain the detailed conventions (branch naming, commits, merge requests). Invoking one of them counts as my approval for the commits and pushes it performs.

Rules that apply at all times, even outside these skills:

- Never mention Claude or any AI assistant: no `Co-Authored-By` trailer, no "Generated with Claude Code" line, in commits, MR/PR titles or descriptions.
- Commit messages follow Conventional Commits (`type(scope): summary`, imperative, ≤ 72 characters).
- Never create, switch or rename branches on your own initiative: work in the current branch.
- Never push directly to the default branch, never force push, never rewrite remote history.
- Never bypass hooks (`--no-verify`).
- Never commit secrets, Terraform state (`*.tfstate`), the `.terraform/` directory or sensitive `*.tfvars` files.
