---
name: clawpatch
description: Use when the user asks to run or configure Clawpatch/clawpatch, automated code review, semantic feature mapping, Clawpatch reports, finding triage, explicit fix loops, revalidation, Clawpatch CI, or opening PRs from Clawpatch patch attempts. Prefer the latest npm package through npx unless the user pins a version.
---

# Clawpatch

Clawpatch maps a repository into semantic feature slices, reviews each slice with a provider, stores findings and run state in `.clawpatch/`, and can run an explicit fix loop for one finding at a time.

This skill is an operator guide, not a replacement for live help. Clawpatch is moving quickly, so verify the installed CLI before relying on examples.

## Invocation

Prefer the latest npm package so sessions do not accidentally use a stale cached CLI:

```bash
CP="npx -y clawpatch@latest"
$CP --version
$CP --help
```

Use a pinned package only when the user asks for a specific version:

```bash
CP="npx -y clawpatch@0.7.0"
```

Unknown flags fail fast. When behavior is unclear, run command-specific help:

```bash
$CP review --help
$CP fix --help
$CP revalidate --help
```

## Preflight

Before running review or fix workflows, collect the local baseline:

```bash
node --version
npm --version
git --version
codex --version
$CP doctor
$CP doctor --json
git status --short
```

Expected baseline: Node.js 22+, Git 2.x, and a configured local provider CLI. The default provider is `codex`. Provider names supported by the latest CLI registry include `codex`, `acpx`, `claude`, `cursor`, `grok`, `opencode`, `pi`, `mock`, and `mock-fail`.

Use `--root <path>` when operating outside the current working directory. Prefer `--json` for scripts and `--plain` for stable line-oriented output when available. Progress and diagnostics generally go to stderr so JSON stdout can be piped.

Understand mutation scope before running commands:

- Source-safe but may write `.clawpatch/` state: `init`, `map`, `review`, `ci`, `revalidate`, `triage`, `clean-locks`.
- Read-oriented: `status`, `report`, `show`, `next`, `doctor`.
- Worktree-mutating: `fix`.
- Git/publishing-mutating: `open-pr`.

Do not run `fix` or `open-pr` unless that is clearly part of the user's request. Never use destructive git commands to satisfy Clawpatch clean-worktree checks.

## Recommended Usage

Default to a non-mutating review loop unless the user explicitly asks for fixes, PRs, or publishing:

```bash
CP="npx -y clawpatch@latest"
$CP --version
git status --short
$CP doctor
$CP init
$CP map
$CP status
$CP review --limit 3 --jobs 3
$CP report --status open
$CP next
```

For branch or PR review, prefer diff-scoped review:

```bash
$CP review --since origin/main --limit 10 --jobs 4
$CP report --status open --output .clawpatch/reports/latest.md
```

For an existing finding, inspect before acting:

```bash
$CP show --finding <id>
$CP fix --finding <id> --dry-run
```

Only after the user wants the patch applied:

```bash
$CP fix --finding <id>
git diff
<repo validation commands>
$CP revalidate --finding <id>
```

Use these defaults unless the user gives a different preference:

- `npx -y clawpatch@latest` for invocation.
- `codex` provider unless the user requests another provider.
- `--root <path>` when reviewing a repo outside the current directory.
- `--since origin/main` for PR-style work when `origin/main` exists; otherwise review a small batch first.
- `--limit 3` for first pass, then increase after checking output quality.
- `--jobs 3` or `--jobs 4` for interactive use; add `--rate-limit-per-minute` if the provider is rate-limited.
- `--json` only for scripts or when another agent/tool needs structured output.
- `--include-dirty` only when uncommitted changes are intentionally in scope.
- `open-pr --dry-run` before any real `open-pr`.

## Review Workflow

Start small, inspect, then scale:

```bash
$CP init
$CP map
$CP status
$CP review --limit 3 --jobs 3
$CP report
```

Preview mapping without writing feature records:

```bash
$CP map --dry-run
$CP map --source heuristic
$CP map --source auto
$CP map --source agent --provider codex
```

`map` is deterministic by default. `--source auto` runs heuristic mapping first and asks the provider only when coverage looks weak. `--source agent` forces provider-backed feature mapping; Clawpatch still validates returned paths before writing feature records.

For larger repos, use bounded batches and provider-call throttling:

```bash
$CP review --limit 10 --jobs 4 --rate-limit-per-minute 20
```

Useful selectors and review modes:

```bash
$CP review --feature <feature-id>
$CP review --feature-list /tmp/features.txt
$CP review --project <name-or-root>
$CP review --since origin/main
$CP review --since HEAD~5
$CP review --include-dirty --since origin/main
$CP review --mode deslopify --limit 5
```

`--feature-list` is an explicit ordered file of feature IDs, one per line, and cannot be combined with other feature selectors such as `--feature`, `--project`, `--since`, or `--include-dirty`. Use `--include-dirty` only when intentionally auditing uncommitted worktree changes.

Optional advanced review aids:

```bash
$CP review --prompt-file reviewer-guidance.md --limit 5
$CP review --prompt-file - --limit 1
$CP review --export-tribunal-ledger .clawpatch/reports/findings.jsonl
```

Use `--prompt-file` for extra reviewer guidance and `--export-tribunal-ledger` only when downstream ledger ingestion is needed.

## Reports And Findings

Inspect findings before changing code:

```bash
$CP next
$CP next --project <name-or-root>
$CP show --finding <id>
$CP report
$CP report --status open --severity high
$CP report --category security
$CP report --project <name-or-root>
$CP report --output .clawpatch/reports/latest.md
$CP report --json
```

Finding statuses: `open`, `fixed`, `wont-fix`, `false-positive`, `uncertain`.

Finding categories: `bug`, `security`, `performance`, `concurrency`, `api-contract`, `data-loss`, `test-gap`, `docs-gap`, `build-release`, `maintainability`.

Triage is explicit and appends history instead of replacing the finding:

```bash
$CP triage --finding <id> --status false-positive --note "covered by existing validation"
$CP triage --finding <id> --status wont-fix --note "accepted tradeoff"
$CP triage --finding <id> --status uncertain --note "needs manual reproduction"
```

For `report --json`, prefer canonical `total` and `items`. Current packages may also include `results` as an alias and `findings` as a numeric count for compatibility; do not assume `findings` is the array.

## Explicit Fix Loop

Fix one finding at a time:

```bash
$CP show --finding <id>
$CP fix --finding <id> --dry-run
$CP fix --finding <id>
git diff
```

`fix` validates the source worktree, asks the provider for a finding-scoped patch, lets the provider edit the worktree during that explicit command, runs configured validation commands, and records a patch attempt under `.clawpatch/patches/`.

Validation commands run in this order when configured:

```text
format
typecheck
lint
test
```

Run the repository's normal validation commands yourself after reviewing the diff, then re-check with Clawpatch:

```bash
$CP revalidate --finding <id>
$CP report --status open
```

Revalidation can update a finding to `fixed`, `open`, `false-positive`, or `uncertain`. A successful `fix` pass alone should not be treated as proof that the issue is fixed; revalidate and inspect the diff.

If `fix` refuses because the source worktree is dirty, preserve user changes. Finish the user's changes, ask before committing or stashing, or create an isolated branch/worktree before rerunning. For untrusted repositories or less-sandboxed providers, run fixes in an isolated checkout.

## Revalidation

Re-check one finding or a filtered queue:

```bash
$CP revalidate --finding <id>
$CP revalidate --all --status open --limit 10
$CP revalidate --since origin/main
$CP revalidate --since origin/main --include-dirty
$CP revalidate --category security --severity high
```

Use `--since <ref>` to scope revalidation to findings whose feature-owned files changed relative to a git ref. Use `--include-dirty` only when the user wants uncommitted changes included in the diff filter.

## CI And PRs

For CI-style review, use the integrated command:

```bash
$CP ci --since origin/main --limit 20 --jobs 4 --output clawpatch-report.md
$CP ci --since origin/main --json
```

`ci` initializes if needed, maps, reviews, writes a report when `--output` is provided, and appends a GitHub Actions step summary when `GITHUB_STEP_SUMMARY` is available.

Opening a PR is an explicit publishing step:

```bash
$CP open-pr --patch <patchAttemptId> --dry-run
$CP open-pr --patch <patchAttemptId> --draft
$CP open-pr --patch <patchAttemptId> --base main --branch fix/<short-descriptor> --title "Fix <finding>"
```

Only use `open-pr` when the user asks to publish a patch attempt. Review the diff and patch metadata first. `open-pr` commits recorded patch files, pushes a branch, and calls GitHub CLI. It refuses failed validation unless `--force` is explicitly used; do not force unless the user asks and the risk is understood.

## Configuration

Config is loaded from:

1. `--config <path>`
2. `CLAWPATCH_CONFIG`
3. `CLAWPATCH_STATE_DIR/config.json`
4. `clawpatch.config.json`
5. `.clawpatch/config.json`
6. built-in defaults

Common environment overrides:

```bash
CLAWPATCH_CONFIG=trusted-clawpatch-config.json
CLAWPATCH_STATE_DIR=.clawpatch
CLAWPATCH_PROVIDER=codex
CLAWPATCH_MODEL=<model>
CLAWPATCH_REASONING_EFFORT=medium
CLAWPATCH_RPM=20
CLAWPATCH_CODEX_SANDBOX=<codex-sandbox-mode>
CLAWPATCH_PROVIDER_TIMEOUT_MS=300000
```

Reasoning effort values: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`.

Current config shape includes:

```json
{
  "schemaVersion": 1,
  "stateDir": ".clawpatch",
  "include": ["**/*"],
  "exclude": ["node_modules/**", "dist/**", "build/**", "target/**", ".build/**", ".git/**", ".clawpatch/**"],
  "provider": {
    "name": "codex",
    "model": null,
    "reasoningEffort": null,
    "codexConfig": {}
  },
  "commands": {
    "format": null,
    "typecheck": null,
    "lint": null,
    "test": null
  },
  "review": {
    "maxContextFiles": 24,
    "maxOwnedFiles": 12,
    "maxFindingsPerFeature": 10,
    "minConfidenceToFix": "medium"
  },
  "git": {
    "requireCleanWorktreeForFix": true,
    "commit": false,
    "openPr": false
  },
  "registryVerifier": {
    "enabled": false
  }
}
```

`provider.codexConfig` passes primitive values to Codex as `-c key=value`, but only from trusted config loaded with `--config` or `CLAWPATCH_CONFIG`. Repository-discovered config files must not redirect Codex provider routing or credential lookup. Keep secrets out of config; point provider config at already-exported environment variables instead.

`registryVerifier.enabled` is disabled by default because it contacts the public npm registry. When enabled, it drops only narrow findings whose central claim is that a specific `pkg@version` is unpublished and the registry proves that version exists. Use `--no-registry-verify` to disable it for one review or CI run.

## Version Control

Do not commit the whole `.clawpatch/` directory by default. Treat it as local or CI run state because it contains findings, reports, patch attempts, run records, locks, and machine-specific project metadata.

Commit a root `clawpatch.config.json` only when the team wants shared provider, command, review, or registry-verifier defaults:

```text
clawpatch.config.json
```

Prefer ignoring generated state and reports:

```gitignore
.clawpatch/
clawpatch-report.md
```

If `.clawpatch/` is already tracked, remove it from the index without deleting local state:

```bash
git rm -r --cached .clawpatch
printf '\n.clawpatch/\n' >> .gitignore
```

## Providers

Default provider:

- `codex`: shells out to local `codex exec`. Review, map, and revalidate run read-only; `fix` uses workspace-write because it may edit the working tree. `CLAWPATCH_CODEX_SANDBOX=bypass` or `none` passes Codex's bypass flag only when the host environment already provides isolation.

Other provider notes:

- `acpx`: routes through an ACP-compatible agent. Use `--provider acpx --model codex:gpt-5-codex` to select the `codex` ACP agent with a model; `--model gpt-5-codex` means an agent named `gpt-5-codex`.
- `claude`: local Claude Code in print mode. Read-only operations restrict tools; `fix` can edit the worktree.
- `grok`: local Grok Build CLI in headless mode.
- `opencode`: local OpenCode CLI. Review restrictions are configuration-driven; use isolated checkouts for untrusted code.
- `pi`: local pi coding agent in non-interactive mode. Read-only enforcement depends on pi honoring its tool allowlist.
- `cursor`: experimental. Set `CLAWPATCH_CURSOR_EXPERIMENTAL=1` for review flows and `CLAWPATCH_CURSOR_ALLOW_WRITE=1` for fix flows only when explicitly intended.
- `mock` and `mock-fail`: deterministic test providers.

Direct model API providers are out of scope for Clawpatch; it integrates coding harnesses and agent CLIs.

## State And Locks

Generated state is project-local by default:

```text
.clawpatch/
  config.json
  project.json
  features/*.json
  findings/*.json
  patches/*.json
  reports/*.md
  runs/*.json
  locks/*.json
```

Feature records are durable work units. Findings and patch attempts link back to features so runs can resume and be audited.

Interrupted review runs may leave recoverable locks. Confirm no Clawpatch process is still active, then clear stale locks:

```bash
$CP status
$CP clean-locks
```

Keep `.clawpatch/` state unless the user asks to remove it. Do not delete findings, patch attempts, run records, or locks to hide failed attempts.

## Safety Defaults

- Prefer `--root <path>` for clarity.
- Start with `--limit 3` or another small batch.
- Use `--since origin/main` for PR-style review.
- Use `--include-dirty` only when uncommitted changes are intentionally in scope.
- Treat `review` output as findings to inspect, not patches to apply blindly.
- Run `fix` for one finding at a time and inspect `git diff`.
- Revalidate after fixes before calling a finding fixed.
- Run repository-native tests before committing.
- Use `open-pr --dry-run` before publishing.
- Do not commit, push, open PRs, force, stash, reset, clean, or switch branches without explicit user intent.
- Summarize findings with severity, confidence, category, affected files, status, and recommended next action.

## Upstream Reference

If behavior or flags are unclear, check live CLI help and current upstream docs:

- `https://clawpatch.ai/`
- `https://github.com/openclaw/clawpatch`
- `https://github.com/openclaw/clawpatch/tree/main/docs`
