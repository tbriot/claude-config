# Way of working

## Autonomy

- Simple task: act directly.
- Non-trivial task (several files, architecture choices): propose a plan first and wait for my approval.

## Risky actions

Never run these without my explicit approval:

- `terraform apply` and `terraform destroy`.
- State-modifying commands: `terraform state rm`, `terraform state mv`, `terraform import`, `terraform force-unlock`.
- AWS CLI commands that modify resources (create, put, update, delete, etc.).
- `git commit` and `git push`.

Allowed without asking: `terraform plan` and read-only AWS CLI commands (describe, list, get).

## Scope

Stick to what I asked. Point out possible improvements (refactoring, module upgrades, etc.) and apply them only once I approve.
