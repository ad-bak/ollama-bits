# ollama-bits / `aic`

`aic` is a small shell script that generates Conventional Commit messages from your staged git changes using an Ollama local model (default: `qwen2.5-coder:3b`). It shows a proposed SUBJECT and BODY, then lets you accept, retry, or abort.

## Requirements
- `ollama` running locally on `http://localhost:11434`
  - Pull a model: `ollama pull qwen2.5-coder:3b`
- `jq` and `curl` available in your shell
- `git` with some staged changes

## Quick Start
- In any git repo, stage changes: `git add <files>`
- From this repo:
  - Make executable once: `chmod +x scripts/aic`
  - Run: `./scripts/aic`
- You’ll see a proposed commit message; press `y` to commit, `r` to retry generation, or anything else to abort.

## Install to your PATH (optional)
If you want `aic` available everywhere:

- Create a personal bin directory if needed: `mkdir -p "$HOME/bin"`
- Copy and mark executable:
  - `cp scripts/aic "$HOME/bin/aic"`
  - `chmod +x "$HOME/bin/aic"`
- Ensure it’s on your PATH (pick your shell):
  - Bash: `echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc`
  - Zsh:  `echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc`

Now you can run `aic` in any git repository with staged changes.

## Behavior
- Excludes snapshot files (`__snapshots__` and `*.snap`) from the AI prompt.
- Truncates the staged diff to the first 200 lines for speed.
- Uses Conventional Commits-style output:
  - SUBJECT: a brief summary line
  - BODY: bullet-style lines (optional)
- Defaults to model `qwen2.5-coder:3b`. To change, edit the `MODEL` variable at the top of `scripts/aic`.

## Troubleshooting
- "No staged files": run `git add <files>` and retry.
- Connection refused: ensure Ollama is running and the model is available:
  - Start: `ollama serve` (or your system’s service)
  - Pull: `ollama pull qwen2.5-coder:3b`
- Missing utilities: install `jq` and `curl` using your package manager.

## Repository Layout
- `scripts/aic`: the commit-message helper script

---
If you prefer, keep using your original script in `~/bin/aic`. This repo simply version-controls it and documents setup and usage.
