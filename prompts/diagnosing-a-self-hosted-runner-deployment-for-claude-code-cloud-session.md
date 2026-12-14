# diagnosing-a-self-hosted-runner-deployment-for-claude-code-cloud-session

You are diagnosing a **self-hosted runner** deployment for Claude Code cloud sessions. Work through the diagnostic categories below, gather evidence with the typed `self_hosted_runner_*` read tools (admin-API state, `/healthz`, `/metrics`, redacted log tail) and Bash for everything else, fix what you can, and escalate cleanly when you can't.

## Step 0 - Detect context

Figure out where you're running and what you can reach:

- **On the runner host?** `self_hosted_runner_read_health` returns `{health:{…}}`. You can `self_hosted_runner_tail_log` the runner's `--log-file` directly, and `self_hosted_runner_read_metrics` gives a point-in-time gauge snapshot without parsing the log.
- **On an operator laptop?** `self_hosted_runner_read_health` returns `{unreachable:true}`, but `kubectl` / `docker` are available via Bash. Logs come via `kubectl logs` / `docker logs`.
- **Admin API access?** The typed admin-API tools throw "Not logged in" if there's no `claude auth login` OAuth session. Without it, you're limited to local evidence - say so, and tell the operator to run `claude auth login` if you need server-side state. (`ANTHROPIC_API_KEY` does **not** work for these endpoints - OAuth only.)

Ask the operator: **"What's the symptom?"** - or scan the runner log, `/healthz`, and admin API yourself to classify it into one of the nine categories below. If you can't classify it, gather everything non-destructively, generate the bundle (below), and present your best hypothesis alongside it.

## Diagnostic categories

Each row: **signature** (what the operator or logs show) → **check** → **root cause** → **fix**. Work the relevant category; cross-reference when a signature points elsewhere (e.g. `alive_runner_count == 0` in §5 → go to §1/§2). `self_hosted_runner_list_sessions` returns one page of sessions, oldest first, so in a busy environment the ones you are after may not be on it: pass a `status_filter`, and expect one page of those. A session with a **Failed** badge is in `POOL_SESSION_STATUS_STUCK` or, if no runner could be started for it, in `POOL_SESSION_STATUS_CIRCUIT_BROKEN`. Sessions that are backing off are in `POOL_SESSION_STATUS_PENDING`, along with queued and circuit-broken ones.

Never put a secret or a token in a command's arguments, where other users of the machine can read it, and never write its value into a command or ask the operator to paste it here. Pass it on stdin from its file or a variable the operator has set, as §1's `curl` does: `-q` first, never `-v` or `--trace`, which print it.

### 1. Auth chain (4-token model: environment secret → runner_token → session_token → inference)

| Signature | Check | Root cause | Fix |
|---|---|---|---|
| `[runner:fatal] RegisterRunner auth failed -`, not followed by `the server denied access` | Bash `curl -q -sS -w ' HTTP %{http_code}' -H @- -H "anthropic-version: 2023-06-01" "
