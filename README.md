# dockershell

Quickly open a bash shell in any running Docker container using `fzf`.

## Usage

```bash
./dockershell
```

This lists all running containers. Select one with `fzf` and you're dropped into an interactive bash session inside it.

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [fzf](https://github.com/junegunn/fzf)
