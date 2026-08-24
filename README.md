# run-supervised

A deterministic watchdog for agent-launched work, distributed as a Claude
Code plugin. One bash script, no dependencies beyond sqlite3 for the
optional ledger.

Agents cannot sense time. Prose rules about budgets and updates decay in
long sessions. This wrapper is the discipline as mechanism:

- **Wall-clock budget** — stated at launch, hard kill at 2x.
- **Output-idle kill** — a process that produces no output for the idle
  window is treated as stalled and killed, regardless of what the
  process table says.
- **Sleep detection** — wall-clock jumps are logged `SLEPT`; on macOS the
  child runs under `caffeinate -i` so the machine cannot idle-sleep
  mid-run. Monotonic timers freeze during sleep; wall time is the
  authority here.
- **Retry gate** — re-running a failed command requires `--retry-of` with
  a statement of what changed; the answer "nothing" is refused.
- **Proof-of-work ledger** (optional, `--db`) — one sqlite row per run:
  agent id, verbatim command, budget, outcome (running | done | stalled |
  overrun), exit code, elapsed, sleep count. Observable while the run is
  in flight, so claims of work can be validated against the ledger at any
  time. duckdb reads the file directly for analysis.

## Usage

```
bin/run-supervised --budget 600 --label build \
  --db ~/.claude/status/pow.db -- cmake --build build -j 2
```

Events stream on stdout (`START / PROGRESS / SLEPT / STALLED / OVERRUN /
DONE`). Exit codes: the child's on DONE, 124 on idle-kill, 125 on
overrun-kill, 2 on usage error.

## Install as a Claude Code plugin

Add the marketplace and install:

```
claude plugin marketplace add tnn1t1s/run-supervised
claude plugin install run-supervised@run-supervised
```

The bundled skill instructs agents to route every long-running launch
through the wrapper and how to size budgets from the workload.

## What is intentionally not here

- No daemon, no config file, no state beyond the optional sqlite file.
- No language runtime requirements — bash, coreutils, sqlite3.
- No retry logic — the wrapper gates retries, the caller decides them.
