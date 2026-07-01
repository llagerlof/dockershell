# AGENTS.md - dockershell

## Project

Single bash script (`dockershell`) that lists running Docker containers via `fzf` and opens a bash shell inside the selected container.

## Conventions

- **Shell:** bash with `set -euo pipefail`
- **Style:** keep it minimal — no comments unless the logic is non-obvious
- **Formatting:** 2-space indentation, 100-char lines
- **Dependencies:** Docker CLI + fzf (never introduce new dependencies without a clear reason)
- **Execution:** always `exec` the final `docker` command so the script's PID is replaced by the shell session

## Verification

```bash
shellcheck docker-shell.sh
bash -n docker-shell.sh
```
