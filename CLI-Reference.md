# CLI Reference

Every subcommand `brwatch.exe` supports. Launched with no args → GUI. Launched
with a known subcommand → CLI mode, console attaches to the parent terminal,
`ReportError` routes to stderr with `[ERROR]`/`[WARN]`/`[INFO]` tags.

Exit codes: `0` ok, `1` user error (bad args), `2` runtime error (PVI
unavailable, DB unwritable, PV not found, etc.).

## Global behavior

- All CLI commands call `SettingsInitialize` on entry, so `brwatch.ini` is
  read exactly like the GUI does (from the CWD at process start).
- Everything that touches PVI uses the same `StartPvi` / `StopPvi` /
  `PviCyclicRequests` pumping as the GUI — just dispatched to a hidden
  `HWND_MESSAGE` window instead of the main GUI window.
- Output format follows a convention: TSV by default (one tab-separated row
  per record, header row first), `--json` for structured output. Timestamps
  are ISO-8601 UTC.

## `--help` / `-h` / `help`

Prints the subcommand list.

```
brwatch.exe --help
```

## `scan`

Discovers B&R CPUs on the network. Runs SNMP enumeration (needs SNMP enabled
on the controller) plus UDP broadcasts as fallback (works even on AR 2.x /
pre-SNMP PLCs).

```
brwatch.exe scan [--json]
```

TSV output:

```
mac	ip	subnet	target	ar_version	ar_state	snmp_mode
00:60:65:0A:12:34	192.168.1.50	255.255.255.0	4PPC80.0702-10B	V6.00	RUN	2
```

JSON output:

```json
[
  {"mac":"...","ip":"...","subnet":"...","gateway":"...",
   "target":"...","ar_version":"...","ar_state":"...",
   "snmp_mode":2,"ina":1}
]
```

**Takes several seconds** — SNMP enumeration is per-CPU and UDP has a 254-node
poll loop. If no CPUs appear on the LAN you'll get just the header.

## `list-pvs`

Enumerates PVs from a `.wtc` watch file created by the GUI. Headless path for
inspecting what's in a saved watch set without opening the GUI.

```
brwatch.exe list-pvs --watch FILE [--json]
```

TSV output:

```
full_path	br_type	scope
4PPC80.0702-10B[V6.00]/RT=1000 /IP=127.0.0.1->Demo:Demo_EvtIntervalMs	6	l
```

`br_type` is the numeric type ID (see
[include/pvi_interface.h](https://github.com/Hartfiel-Engineering/brwatch_MCP/blob/master/include/pvi_interface.h)
for the enum).

**Requires PVI reachable** — StartPvi runs and tries to resolve link IDs.
Without a reachable PLC the enumeration will time out and return nothing.

## `start-logging` (blocking)

The main workhorse. Starts a logging run that writes samples to SQLite until
Ctrl+C or until the stop sentinel appears.

```
brwatch.exe start-logging
  [--cycle MS]      default 500
  [--db PATH]       default .brwatch/brwatch.db
  [--watch FILE]    default .brwatch/watch.ini (loaded only if the file exists)
  [--notes TEXT]
  [--pv "cpu_desc->var"]           inline global PV (repeatable up to 32)
  [--pv "cpu_desc->task:var"]      inline local PV (repeatable up to 32)
```

Behavior:

1. Creates `.brwatch/` in CWD if missing.
2. Deletes any stale `.brwatch/.stop` sentinel.
3. Calls `StartPvi`, waits up to 3 seconds for PVI to settle (via the
   `cbobjects_valid` callback).
4. If `--watch FILE` is explicit, loads it. If no `--watch` and
   `.brwatch/watch.ini` exists, loads that too. If no watch file and no
   `--pv` args, errors out.
5. For each `--pv`, calls `AddGlobalPvarByCpuDescriptor` or
   `AddLocalPvarByCpuTaskDescriptor` (both documented in
   [include/pvi_interface.h](https://github.com/Hartfiel-Engineering/brwatch_MCP/blob/master/include/pvi_interface.h)).
   These enumerate the PV hierarchy via `PviReadPvarList` and call
   `WatchPviObject(obj, TRUE)` to subscribe for value updates.
6. Pumps messages 1 second so PVI resolves link IDs.
7. Opens the DB, calls `LoggerDbBeginRun`, logs `[INFO] start-logging: run
   started, N PVs, M ms cycle, db=...` to stderr.
8. Enters the main loop. Each `--cycle` ms:
   - Calls `LoggerDbBeginBatch`
   - For each watched PV: `LoggerDbUpsertPv` + `LoggerDbWriteSample`
   - `LoggerDbCommitBatch`
   - Checks for `.brwatch/.stop` — if present, exits the loop.
9. On exit: `LoggerDbEndRun` sets `runs.stopped_utc`, `LoggerDbClose`,
   `StopPvi`, log `[INFO] start-logging: clean exit`, exit 0.

Ctrl+C is handled by `SetConsoleCtrlHandler` posting `WM_QUIT`.

### `--pv` format

- **Global scalar**: `cpu_desc->var_name`
- **Local scalar**: `cpu_desc->task_desc:var_name`
- **Struct member**: `cpu_desc->struct.member.leaf` (any depth) — walks
  each level via `PviReadStructElements`. Also works under a task:
  `cpu_desc->task:struct.member.leaf`.

`cpu_desc` is the exact `descriptor` from the `[CPUn]` section in
brwatch.ini — e.g., `/RT=1000 /IP=127.0.0.1`. **Not** the IP alone.

The leaf (final dotted segment) must be a scalar; structs and arrays are
rejected with a clear error. If a segment doesn't match, the error lists
the siblings available at that level so you can correct the name.

### Examples

```
rem Minimal: one global PV, default db and cycle
brwatch.exe start-logging --pv "/RT=1000 /IP=127.0.0.1->gSystemState"

rem Two local PVs, 250 ms cycle, custom DB
brwatch.exe start-logging --cycle 250 --db stamper.db ^
  --pv "/RT=1000 /IP=10.0.0.5->Stamper:gCycleMs" ^
  --pv "/RT=1000 /IP=10.0.0.5->Stamper:gMotorSpeed" ^
  --notes "stamper short-cycle investigation"

rem Load a GUI-saved watch file
brwatch.exe start-logging --watch stamper.wtc --cycle 100
```

## `stop-logging`

Writes `.brwatch/.stop`. The running `start-logging` detects it on its next
tick, deletes the sentinel, and exits cleanly.

```
brwatch.exe stop-logging [--dir DIR]
```

`--dir` lets you point at a non-standard `.brwatch` location (default is CWD).

Returns 0 on success (sentinel written). Does not fail if no logger is
actually running — a stale sentinel is harmless; brwatch.exe will delete it
on the next start.

## `query`

Reads samples from the SQLite DB. WAL mode — safe to run while another
process is actively writing.

```
brwatch.exe query <pv_full_path>
  [--since T] [--until T]
  [--run N]
  [--db PATH]
  [--json]
```

Time args accept:
- `now`
- `now-30s`, `now-5m`, `now-1h`, `now-7d`
- Unix epoch seconds (if ≤ 10^12) or milliseconds (if >)
- ISO-8601 UTC: `2026-10-14T15:30:00Z`

### Examples

```
rem All samples for a PV in a specific run
brwatch.exe query "4PPC80...->Demo:Demo_EvtIntervalMs" --run 3

rem Last 2 minutes, as JSON for scripting
brwatch.exe query "4PPC80...->Demo:Demo_EvtPulseActive" --since now-2m --json

rem Specific window
brwatch.exe query "4PPC80...->Vis:gCycle_LastMs" ^
  --since "2026-10-14T14:00:00Z" --until "2026-10-14T15:00:00Z"
```

TSV output:

```
ts_iso	ts_utc_ms	value	run_id
2026-10-14T15:30:01.234Z	1760456401234	5000	3
```

## `db-info`

Lists all runs with PV and sample counts.

```
brwatch.exe db-info [--db PATH] [--json]
```

TSV output:

```
run_id	started_iso	stopped_iso	cycle_ms	pv_count	sample_count	notes	watch_file
3	2026-10-14T15:30:00.000Z	2026-10-14T15:35:00.000Z	500	4	2400	stamper investigation	stamper.wtc
2	2026-10-14T15:00:00.000Z	(running)	250	2	18000	long-term watch
```

The `(running)` placeholder appears for any run row whose `stopped_utc` is
NULL — either currently active, or a run that was killed without clean
shutdown (power loss, Task Manager end-process, etc.).

## Interactive output in cmd.exe

Because `brwatch.exe` is linked with `-mwindows` (GUI subsystem — so
double-clicking it doesn't flash a console), cmd.exe does **not** wait for
the exe to exit before printing the next prompt. In practice:

```
C:\> brwatch.exe --help          <-- you type this
C:\>brwatch - B&R PLC...         <-- next prompt appears, then output trickles in
```

Three workarounds:

```
C:\> brwatch.exe --help | more               <-- pipe forces cmd to wait
C:\> brwatch.exe --help > out.txt && type out.txt
C:\> start /wait /b brwatch.exe --help
```

For PowerShell:

```powershell
Start-Process -FilePath .\brwatch.exe -ArgumentList '--help' -Wait -NoNewWindow -RedirectStandardOutput out.txt
```

The MCP server reads via pipes, so this issue doesn't affect it at all.

## Return value → script integration

All data-producing commands write TSV or JSON to stdout. Diagnostics (both
success and failure) go to stderr with `[INFO]`/`[WARN]`/`[ERROR]` prefixes.
Clean split, easy to pipe into other tools:

```powershell
# Count how many samples the last run has
$count = (& build\brwatch.exe db-info --json | ConvertFrom-Json)[0].sample_count

# Export a run to CSV
build\brwatch.exe query "..." --run 3 --json | ConvertFrom-Json |
    Export-Csv -Path run3.csv -NoTypeInformation
```
