# Codex Skill Library

This repository contains Codex-compatible skills, helpers, and references for practical engineering workflows.

It includes a mix of:

- adapted skills inspired by existing ecosystems such as Trail of Bits
- Codex-native skills developed directly in this repo
- helper scripts and references that make the skills usable in real workflows

## Included skills

- `audit-context-building`
- `aws-remote-login`
- `gh-cli`
- `mlx`
- `modern-python`
- `polymarket-api`

These are maintained as Codex-compatible, `SKILL.md`-first skills with supporting scripts and references where useful.

## Provenance

- `gh-cli`: adapted from ideas in the Trail of Bits skills ecosystem
- `audit-context-building`: adapted for Codex skill conventions
- `aws-remote-login`: original Codex skill for durable AWS CLI remote login with `tmux`/`screen`
- `modern-python`: adapted for Codex skill conventions
- `mlx`: original Codex skill in this repo for MLX / MLX-LM validation and porting
- `polymarket-api`: original Codex skill in this repo for Polymarket API routing and usage guidance

## Usage

Install directly from this repo with the Codex skill installer:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo cavit99/codex-skill-library \
  --path audit-context-building aws-remote-login gh-cli mlx modern-python polymarket-api
```

(Use `--path` values as needed for a subset.)

## Sync helper

This repo stores the source of truth for these Codex skills. Use this helper to keep your local Codex skills directory in sync with the repo:

```bash
./scripts/sync-skills.sh [options]
```

Defaults:

- source: this repo root
- destination: `$CODEX_HOME/skills` (falls back to `~/.codex/skills`)
- delete behavior: mirrors each synced skill directory (deletes files that were removed from the repo)

Common examples:

```bash
# Full sync (all known skills)
./scripts/sync-skills.sh

# Sync a single skill by name
./scripts/sync-skills.sh --skill gh-cli

# Preview what would change
./scripts/sync-skills.sh --dry-run

# Sync all, then remove stale skill dirs from the destination
./scripts/sync-skills.sh --prune --force
```

Use `--help` for the full options list.

## Dependencies

Before running helper scripts, ensure required commands are available:

- `gh` (GitHub CLI)
- `rg` (ripgrep)
- `rsync` (used by the sync helper)
- `git` (used by the GH helpers that clone/review repository contents)

You can check/install all required dependencies at once with:

```bash
./scripts/check-dependencies.sh gh rg rsync git
```

Examples:

- macOS: `brew install gh ripgrep rsync git`
- Ubuntu/Debian: `sudo apt-get install -y gh ripgrep rsync git`
- Fedora/RHEL: `sudo dnf install -y gh ripgrep rsync git`
