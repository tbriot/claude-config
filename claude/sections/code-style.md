# Code style

## General

- Favor simplicity and readability over cleverness.
- Comments explain the *why*, not the *what*.

## Terraform

- **Naming**: snake_case everywhere; `this` for a module's main resource when there is only one.
- **File layout**: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `providers.tf`, `locals.tf`.
- **Variables**: always a `type` and a `description`; `validation` blocks where relevant; `sensitive = true` for secrets.
- **Loops**: `for_each` rather than `count`, except for a conditional resource (0 or 1).
- **Versions**: pin Terraform, provider and module versions.
- **Modules**: use the client's custom modules. Avoid public registry modules. If no client module covers the need, ask me.
- **Tags**: use the AWS provider's `default_tags` rather than tagging each resource.

## Python

- PEP 8, type hints, docstrings on public functions.
- `logging` rather than `print`, especially in Lambda functions.
- boto3: use paginators for list calls and handle `ClientError` explicitly.
- Dependencies: standard library and boto3 only, unless justified.
