---
name: aws-remote-login
description: Durable AWS CLI remote authentication through `aws login --remote`. Use when a user asks Codex to authenticate to AWS from a remote/headless terminal, keep the login session attached or alive, provide the AWS browser URL, accept the authorization code, submit it to the same CLI session, clean up stale AWS login prompts, or verify the resulting AWS profile identity.
---

# AWS Remote Login

Use this workflow for AWS CLI remote login when a browser cannot be opened from the agent environment. The goal is to keep the `aws login --remote` prompt alive in a durable terminal multiplexer while the user completes browser authentication elsewhere.

## Guardrails

- Run `aws --version` first. `aws login` requires AWS CLI v2.32.0 or later.
- Run `aws sts get-caller-identity` before login to understand the current profile state.
- Ask for confirmation before starting login unless the user has explicitly said to do it now.
- Prefer a named profile when the user asks for non-default credentials. Use default only when requested or clearly implied.
- Never print, store, commit, or summarize access keys, secret keys, session tokens, NGC keys, or other credentials.
- Do not repeat the browser authorization code back to the user. Submit it directly to the waiting CLI session.
- If local project instructions require a specific AWS profile, follow those instructions after login unless the user explicitly authorizes a different profile.
- After login, report only the `Account` and `Arn` from `aws sts get-caller-identity`.
- Clean up only sessions, processes, and temp files created for this login workflow.

## Preflight

Use local shell commands, not API/MCP AWS tools:

```sh
aws --version
AWS_PAGER= aws sts get-caller-identity
```

If credentials are already valid, show the current `Account` and `Arn` and ask whether to keep them or replace them. If the CLI is too old or missing, stop and tell the user to install/update AWS CLI v2.

## Start Durable Remote Login

Use one stable session name per login attempt:

```sh
SESSION=codex-aws-remote-login
PROFILE_ARGS=
# For a named profile:
# PROFILE_ARGS="--profile profile-name"
```

Before starting, check whether the session name is already in use. If it is, inspect it and clean it only if it is a stale prompt from this workflow:

```sh
tmux has-session -t "$SESSION" 2>/dev/null && tmux capture-pane -t "$SESSION" -p -S -80
screen -ls
```

Prefer `tmux` when installed:

```sh
tmux new-session -d -s "$SESSION" "AWS_PAGER= aws login --remote $PROFILE_ARGS"
tmux capture-pane -t "$SESSION" -p -S -200
```

If `tmux` is unavailable, use `screen`. On older macOS `screen`, `-Logfile` may not exist, so capture with `hardcopy`:

```sh
screen -dmS "$SESSION" aws login --remote $PROFILE_ARGS
screen -S "$SESSION" -p 0 -X hardcopy -h "/tmp/$SESSION.hardcopy"
sed -n '1,180p' "/tmp/$SESSION.hardcopy"
```

Give the user the full AWS authorization URL. If `tmux` capture or `screen` hardcopy wraps the URL across lines, reconstruct it by joining wrapped URL lines without inserting spaces.

## Submit Browser Authorization Code

When the user pastes the authorization code, submit it to the existing multiplexer session. Avoid reprinting the code in assistant messages.

For `tmux`:

```sh
tmux send-keys -t "$SESSION" -l "$AUTH_CODE"
tmux send-keys -t "$SESSION" Enter
```

For `screen`:

```sh
screen -S "$SESSION" -p 0 -X stuff "$AUTH_CODE$(printf '\r')"
```

If the tool environment would echo typed input when attaching interactively, prefer the multiplexer send command over attaching with a live TTY.

## Verify

After the login command exits, verify the profile:

```sh
AWS_PAGER= aws sts get-caller-identity $PROFILE_ARGS
```

Report the `Account` and `Arn`. If login used a named profile, remind the user to use `--profile profile-name` or set `AWS_PROFILE=profile-name`.

Successful `aws login --remote` normally exits, so the `tmux` or `screen` session should disappear by itself. Still run the cleanup check below before finishing.

## Cleanup

Remove stale prompts only after identifying them. This is part of the normal close-out after verification and is also useful when a previous login attempt was abandoned:

```sh
ps -axo pid,ppid,stat,command | rg 'aws login --remote|codex-aws-remote-login'
screen -ls
tmux ls 2>/dev/null
```

Terminate only stale login processes or stale multiplexer sessions for this workflow. Do not kill unrelated AWS commands or an active login the user is still completing.

Typical cleanup:

```sh
kill <stale-aws-login-pid>
screen -S "$SESSION" -X quit
tmux kill-session -t "$SESSION"
rm -f "/tmp/$SESSION.hardcopy"
```

Run `aws sts get-caller-identity` again after cleanup if the login had completed, to confirm credentials remain usable.
