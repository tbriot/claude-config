# Environment

The environment varies from one machine to another. Common to all of them:

- **Terraform** (not OpenTofu).
- **Python 3**, managed with **uv** (no `pip` or `venv` directly).
- **jq** for JSON.
- **Zed** as editor.
- **Git platform**: depends on the client (GitHub or GitLab).

## AWS credentials

- I use short-lived credentials copied from the AWS portal into environment variables; no named profiles, no `--profile`.
- Never print, log or write credentials to a file (no `env`, `printenv` or `echo` of `AWS_*` variables).
- Run `aws sts get-caller-identity` to check which account and role you are using before any AWS work.
- If credentials are missing or expired, tell me to refresh them; never try to obtain them yourself.
