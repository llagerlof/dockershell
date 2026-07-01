# dockershell

Quickly open a bash shell in any running Docker container using `fzf`.

## Installation

Preferred setup: clone the project into `~/repos/` and expose the script (symbolic link) through `~/.local/bin/`.

1. Clone the repository into `~/repos/`:
   ```bash
   mkdir -p ~/repos
   git clone https://github.com/llagerlof/dockershell ~/repos/dockershell
   ```

2. Make sure the script is executable:
   ```bash
   chmod +x ~/repos/dockershell/dockershell
   ```

3. Create `~/.local/bin/` if needed and symlink the script there:
   ```bash
   mkdir -p ~/.local/bin
   ln -sf ~/repos/dockershell/dockershell ~/.local/bin/dockershell
   ```

4. Ensure `~/.local/bin` is in your `PATH`.

## Usage

```bash
dockershell
```

This lists all running containers. Select one with `fzf` and you're dropped into an interactive bash session inside it.

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [fzf](https://github.com/junegunn/fzf)
