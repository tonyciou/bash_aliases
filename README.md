# bash_aliases

A collection of useful Bash aliases for system navigation, Git, and Docker.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/tonyciou/bash_aliases.git
   ```

2. Append the aliases to your `~/.bashrc` (or `~/.zshrc`):
   ```bash
   cat bash_aliases/.bash_aliases >> ~/.bashrc
   ```

3. Reload your shell:
   ```bash
   source ~/.bashrc
   ```

## Included Aliases

### General
- `ls`: Colors enabled by default
- `ll`: List files in long format (`ls -l`)
- `cls`: Clear screen
- `ptt`: Connect to PTT BBS (`ssh bbsu@ptt.cc`)

### Git
- `gp`: Push to remote (`git push`)
- `gpt`: Push commits and tags (`git push && git push origin --tags`)
- `gst`: Show status (`git status`)
- `gl`: Pretty one-line graph log

### Docker
- `dr`: Run a container (`docker run`)
- `di`: List images (`docker images`)
- `dp`: List all containers (`docker ps -a`)
- `de`: Interactive execute (`docker exec -it`)
- `docup`: Start services (`docker-compose up`)
