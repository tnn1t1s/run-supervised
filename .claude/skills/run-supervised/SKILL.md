---
name: run-supervised
description: Launch any long-running or background command under a deterministic watchdog — wall-clock budget, output-idle kill, machine-sleep detection, retry gate, optional proof-of-work ledger. Use for EVERY background task, build, test run, or job expected to take more than ~30 seconds; never launch such work bare.
---

# run-supervised

A watchdog wrapper that makes operational discipline mechanical instead of
remembered. Agents cannot sense time; this script can. Every long-running
command an agent launches goes through it.

## Locating the bundled script

The plugin ships `bin/run-supervised` relative to this repo's root. Find it
once per session (install paths vary by method):

```
python3 -c "
import glob, os
hits = [p for p in
    glob.glob(os.path.expanduser('~/.claude/**/bin/run-supervised'), recursive=True) +
    glob.glob(os.path.expanduser('~/Developer/**/bin/run-supervised'), recursive=True)]
print(hits[0] if hits else 'NOT_FOUND')
"
```

## Usage

```
run-supervised --budget <secs> [options] -- <command> [args...]
```

- `--budget <secs>` — expected duration, derived from the WORKLOAD (jobs x
  per-job time + overhead), never from generic caution. Hard kill at 2x
  budget wall time.
- `--idle <secs>` — kill if the command emits no output this long
  (default budget/2, min 60). The CI output-idle rule: lack of output is
  the stall signal; process aliveness is not a useful one.
- `--label <text>` — name shown in every event line.
- `--status-file <path>` — mirror the latest event to a statusline file.
- `--retry-of <note>` — REQUIRED when re-running something that failed:
  one line stating what changed since the last attempt. The literal answer
  "nothing" is refused — if nothing changed, diagnose instead of retrying.
- `--db <path>` — proof-of-work ledger (sqlite; duckdb-readable). One row
  per run, inserted at START with outcome=running (observable in flight),
  finalized at exit: done | stalled | overrun, exit code, elapsed, slept
  count. Env fallback `RUN_SUPERVISED_DB`.
- `--agent-id <id>` — who ran it (fallbacks: `RUN_SUPERVISED_AGENT`, then
  `CLAUDE_SESSION_ID`). Lets anyone validate an agent's claims against
  the ledger.

Events on stdout: `START / PROGRESS / SLEPT / STALLED / OVERRUN / DONE`.
Exit codes: child's on DONE, 124 idle-kill, 125 overrun-kill, 2 usage.

On macOS the child runs under `caffeinate -i` so the machine cannot
idle-sleep mid-run, and wall-clock jumps are logged as `SLEPT` (monotonic
timers freeze during sleep and will lie to you).

## Rules this tool enforces so you don't have to remember them

1. No background work without a stated budget.
2. A process with no output for the idle window is treated as stalled and killed, not waited on.
3. No retry without a stated diff from the previous attempt.
4. Claims of work are checkable: use `--db` and query the `runs` table.

## Ledger queries

```
sqlite3 $RUN_SUPERVISED_DB "SELECT agent_id,label,outcome,elapsed_secs FROM runs ORDER BY id DESC LIMIT 10"
```

duckdb reads the same file directly for research-style analysis.
