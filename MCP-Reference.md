# MCP Reference

The MCP server (`tools/brwatch-mcp/brwatch_mcp.py`) exposes 7 tools over the
standard MCP stdio transport. Once registered (see [Setup](Setup)), Claude
Code sees them as `mcp__brwatch__<tool_name>`.

All tools accept and return structured JSON. Timestamps are ISO-8601 UTC.
Error conditions raise `RuntimeError` which Claude Code surfaces as a tool
error.

## `project_context()`

Returns everything Claude needs to orient itself in the current project:
notes, which PVs are watched, recent runs, whether a logger is active.

**Call this first in any new session.** It's cheap (one SQL + two file
reads) and prevents Claude from re-asking questions already answered by
earlier work.

### Returns

```json
{
  "project_dir": "C:/.../.brwatch",
  "brwatch_exe": "C:/.../brwatch.exe",
  "notes": "...contents of notes.md...",
  "watched_pvs": [
    "/RT=1000 /IP=.../Demo:Demo_EvtIntervalMs",
    "/RT=1000 /IP=.../Vis:gCycle_LastMs"
  ],
  "watched_pv_count": 2,
  "recent_runs": [
    {
      "run_id": 3,
      "started_iso": "2026-10-14T15:30:00+00:00",
      "stopped_iso": "2026-10-14T15:35:00+00:00",
      "cycle_ms": 500,
      "notes": "stamper investigation",
      "status": "complete"
    }
  ],
  "logging_active_pid": null
}
```

`logging_active_pid` is the PID from `.brwatch/.pid` if a start-logging is
in flight, null otherwise. The MCP server does not verify the PID is still
alive — a stale file after a crash will appear here. `stop_logging` cleans
it up on its next call.

## `add_watch(pv)`

Appends a PV to `.brwatch/pvs.json`. The file is a plain JSON array of
strings. Idempotent: adding the same PV twice is a no-op.

### Argument

- `pv` — the watch spec in short form:
  - `cpu_desc->var_name` for global PVs
  - `cpu_desc->task_name:var_name` for task-local PVs
  - `cpu_desc->struct.member.leaf` or `cpu_desc->task:struct.member.leaf`
    for struct-member access (any depth)

  `cpu_desc` is the exact `descriptor` from `brwatch.ini` `[CPUn]` section
  (e.g. `/RT=1000 /IP=127.0.0.1`). Not the IP alone.

  The leaf (final segment) must be a scalar — structs and arrays can't be
  watched directly. If you point at a struct, the error message will tell
  you so and list the struct's immediate children.

### Returns

```json
{
  "pv": "...",
  "already_present": false,
  "total": 2,
  "all_pvs": ["...", "..."]
}
```

### Example

Claude calls this once per PV before a `start_logging`:

```python
add_watch("/RT=1000 /IP=192.168.1.5->Stamper:gCycleMs")
add_watch("/RT=1000 /IP=192.168.1.5->Stamper:gMotorSpeed")
add_watch("/RT=1000 /IP=192.168.1.5->gMainsOk")               # global, no task
add_watch("/RT=1000 /IP=192.168.1.5->gSim.Time.Time")         # struct member
add_watch("/RT=1000 /IP=192.168.1.5->gBuildVersion.Project.ProjectName")
```

## `remove_watch(pv)`

Reverse of `add_watch`. Returns `{"removed": bool, "total": int, "all_pvs": [...]}`.

## `scan_network()`

Spawns `brwatch.exe scan --json` and returns the parsed result. Blocks for
several seconds due to SNMP + UDP enumeration — be patient.

### Returns

```json
[
  {
    "mac": "00:60:65:0A:12:34",
    "ip": "192.168.1.50",
    "subnet": "255.255.255.0",
    "gateway": "192.168.1.1",
    "target": "4PPC80.0702-10B",
    "ar_version": "V6.00",
    "ar_state": "RUN",
    "snmp_mode": 2,
    "ina": 1
  }
]
```

Empty list if no CPUs are reachable — not an error.

## `start_logging(cycle_ms, notes=None)`

Reads `.brwatch/pvs.json`, spawns `brwatch.exe start-logging` in the
background, writes the PID to `.brwatch/.pid`, returns immediately.

### Arguments

- `cycle_ms` (int, default 500) — sampling cycle in milliseconds.
- `notes` (str, optional) — stored in the `runs.notes` column.

### Returns

```json
{
  "pid": 49512,
  "pv_count": 2,
  "cycle_ms": 500,
  "db": "C:/.../.brwatch/brwatch.db",
  "notes": "..."
}
```

### Errors

- `No watched PVs. Call add_watch() first.` — `.brwatch/pvs.json` is empty
  or missing.
- `Logging already running (PID N in ...).` — `.brwatch/.pid` exists.
  Call `stop_logging` first.

### What it doesn't do

- Does NOT verify the PVs resolve on the PLC until brwatch.exe actually
  tries to read them. A typo in a PV name shows up as `[ERROR] AddPvar:
  Local PVAR '...' not found under ...` in brwatch.exe stderr (which the
  MCP server throws away via `stderr=subprocess.DEVNULL`). If start_logging
  returns a PID but then nothing shows up in later queries, inspect
  `brwatch.ini` and the PV names.

## `stop_logging()`

Spawns `brwatch.exe stop-logging` which writes `.brwatch/.stop`. The running
start-logging detects it on its next tick and exits cleanly. Then cleans up
`.brwatch/.pid`.

### Returns

```json
{
  "stopped_pid": 49512,
  "stderr": "[INFO] stop-logging: sentinel written to .brwatch\\.stop"
}
```

`stopped_pid` is best-effort — read from `.pid` right before deleting it.

## `query_samples(pv, since=None, until=None, run_id=None, limit=1000)`

Reads samples for one PV from the DB. Opens read-only, so this works
concurrently with a live `start-logging`.

### Arguments

- `pv` (str) — the full-path form:
  `cputype[arver]cpu_desc->[task:]var`.
  E.g. `4PPC80.0702-10B[V6.00]/RT=1000 /IP=127.0.0.1->Demo:Demo_EvtIntervalMs`.
  **Not** the short form you'd use for `add_watch`. Why? See
  [Architecture#two-different-pv-name-formats](Architecture#two-different-pv-name-formats-unavoidable-complexity).
  Discover these by:
  - Looking at a prior `query_samples` result's `pv` value
  - Running a short `start_logging` + inspecting what landed in `pvs` table
  - A future helper tool (TBD)

- `since` / `until` (str, optional) — time filter. Accepts:
  - `"now"`, `"now-5m"`, `"now-1h"`, `"now-7d"`, `"now-30s"`
  - Unix epoch seconds or ms (as a string)
  - ISO-8601 UTC: `"2026-10-14T15:30:00Z"`

- `run_id` (int, optional) — restrict to one run.

- `limit` (int, default 1000) — max rows returned. Prevents accidentally
  loading GB of samples into Claude's context.

### Returns

```json
[
  {"ts_utc_ms": 1760456401234, "ts_iso": "2026-10-14T15:30:01.234+00:00", "value": 5000, "run_id": 3},
  {"ts_utc_ms": 1760456401734, "ts_iso": "2026-10-14T15:30:01.734+00:00", "value": 5000, "run_id": 3}
]
```

The `value` field has whichever of `v_int`, `v_real`, or `v_text` was
non-null in the DB row. Claude sees it as a typed value, not a tagged union.

Empty list if no rows match — not an error.

## `list_runs(limit=20)`

Returns metadata for the most recent N runs.

### Returns

```json
[
  {
    "run_id": 3,
    "started_iso": "2026-10-14T15:30:00+00:00",
    "stopped_iso": "2026-10-14T15:35:00+00:00",
    "status": "complete",
    "cycle_ms": 500,
    "pv_count": 4,
    "sample_count": 2400,
    "notes": "stamper investigation",
    "watch_file": "stamper.wtc",
    "pvi_version": "PVI Communication Library  (PviCom.dll)  4.2",
    "hostname": "WORKSTATION01"
  }
]
```

`status` is `"complete"` when `stopped_utc` is set, `"running_or_crashed"`
otherwise. The MCP server doesn't verify the PID; use `project_context` to
see if `logging_active_pid` is set.

## Example Claude session

A real conversation that works end-to-end against ArSim:

> **User**: The stamper has been throwing short-cycle events this morning.
> Use brwatch to figure out what's happening.

> **Claude**: *(calls `project_context`)*
> No prior runs or watched PVs. Let me scan the network.
> *(calls `scan_network`)*
> Found one CPU at 127.0.0.1. For a stamper short-cycle investigation I'd
> watch the cycle-time measurement, the pulse-active flag, and the drive
> state. Based on brwatch.ini this CPU uses descriptor `/RT=1000
> /IP=127.0.0.1`.
> *(calls `add_watch("/RT=1000 /IP=127.0.0.1->Demo:Demo_EvtIntervalMs")`)*
> *(calls `add_watch("/RT=1000 /IP=127.0.0.1->Demo:Demo_EvtPulseActive")`)*
> *(calls `start_logging(cycle_ms=250, notes="stamper short-cycle")`)*
> Logger running at PID 51234. I'll let it collect for 30 seconds.
> *(waits)*
> *(calls `stop_logging`)*
> *(calls `list_runs(limit=1)`)* — got 240 samples in run 7.
> *(calls `query_samples("4PPC80...->Demo:Demo_EvtIntervalMs", run_id=7)`)*
> `Demo_EvtIntervalMs` reports 5000 ms consistently across the 30 seconds —
> no short cycles observed in this window. Either the problem is intermittent
> or we're watching the wrong PV. Suggest a longer run or adding
> `gMotorSpeed` to catch upstream causes.

The reality might not go that smoothly on a first try. See
[Troubleshooting](Troubleshooting) for things that commonly surprise Claude.

## Reconfiguring per machine

The MCP server lives at user scope and uses `BRWATCH_CWD` to decide which
project folder to operate on. To switch to a different machine project:

```powershell
claude mcp remove brwatch -s user
claude mcp add brwatch `
  -s user `
  -e "BRWATCH_EXE=C:/Projects/B_R/brwatch/build/brwatch.exe" `
  -e "BRWATCH_CWD=C:/Projects/CustomerX/StamperLine2" `
  -- python "C:/Projects/B_R/brwatch/tools/brwatch-mcp/brwatch_mcp.py"
```

Make sure the new `BRWATCH_CWD` has a `brwatch.ini` configured for the
target PLC. A fresh `.brwatch/` will be created there on first tool call.

Alternatively edit `~/.claude.json` directly — the `brwatch` entry's `env`
block is a plain object.

## Writing notes

Claude can read `.brwatch/notes.md` via `project_context` but has no tool to
write it. That's intentional for now — notes should capture persistent
machine knowledge that outlives any one Claude session. Edit it yourself
with any editor.
