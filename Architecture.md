# Architecture

How the fork is wired together, where state lives, and why each layer exists.

## Three layers

```
┌──────────────────┐   stdio/JSON-RPC   ┌───────────────────┐
│ Claude Code      │ ◄────────────────► │ brwatch-mcp       │
│ (MCP client)     │                    │ (Python, ~300 LOC)│
└──────────────────┘                    └─────────┬─────────┘
                                       spawns CLI │ reads DB (WAL)
                                   ┌──────────────┴──────────────┐
                                   ▼                             ▼
                        ┌────────────────────┐      ┌────────────────────┐
                        │ brwatch.exe        │ ───► │ .brwatch/          │
                        │ GUI + CLI (32-bit) │      │   brwatch.db       │
                        │ PVI-linked         │      │   pvs.json         │
                        └────────────────────┘      │   notes.md         │
                                                    │   .pid, .stop      │
                                                    └────────────────────┘
```

- **Layer 1 — `brwatch.exe`** (C, 32-bit). The only thing that talks to the
  PLC. GUI and CLI are a single binary, selected by presence of command-line
  args. Written in plain C against Win32 API + B&R's `PviCom.lib`.
- **Layer 2 — `.brwatch/`** (filesystem). All persistent state. The DB uses
  SQLite WAL mode so readers (the MCP server) can query while a writer
  (`brwatch.exe start-logging`) is active. No sockets, no daemons.
- **Layer 3 — `tools/brwatch-mcp/brwatch_mcp.py`** (Python). Thin wrapper.
  Spawns brwatch.exe for anything that needs PVI (`scan`, `start-logging`,
  `stop-logging`), reads SQLite directly for queries. Never links against
  PVI itself — platform-agnostic.

## Why three layers

- PVI is 32-bit Windows only, so the layer that talks to the PLC must stay
  C/32-bit. There's no API to replace.
- Writing MCP in C would mean implementing JSON-RPC framing + schema
  validation + tool registration — all of which already exists in the
  official Python MCP SDK.
- SQLite as the hand-off makes the layers independent. The MCP server can
  be swapped (e.g., for an HTTP API) without touching the C code. The CLI
  can be used standalone without any Python.

## How a request flows

Example: Claude asks *"what's `Demo_EvtIntervalMs` been doing for the last
minute?"*

1. Claude calls `mcp__brwatch__query_samples("...Demo:Demo_EvtIntervalMs",
   since="now-1m")`.
2. Python opens `.brwatch/brwatch.db` read-only (`SQLITE_OPEN_READONLY`),
   runs a `SELECT` using the `idx_samples_pv_ts` index.
3. Rows come back as `[{ts_utc_ms, ts_iso, value, run_id}, ...]`.

No subprocess, no PVI, no C involvement. Query latency is microseconds.

Example: Claude starts a logging run.

1. `mcp__brwatch__start_logging(cycle_ms=500, notes="...")`
2. Python reads `.brwatch/pvs.json`, builds a `brwatch.exe start-logging
   --cycle 500 --pv ... --pv ...` command.
3. `subprocess.Popen` launches brwatch.exe in the background with
   `CREATE_NO_WINDOW`.
4. brwatch.exe calls `StartPvi`, loads the PVs via
   `AddGlobalPvarByCpuDescriptor` / `AddLocalPvarByCpuTaskDescriptor`,
   calls `LoggerDbBeginRun`, enters its message loop.
5. Python writes the brwatch.exe PID to `.brwatch/.pid` and returns.
6. brwatch.exe writes samples to the DB each cycle via
   `LoggerDbUpsertPv` + `LoggerDbWriteSample` wrapped in a `BEGIN;...COMMIT;`
   batch per tick.
7. Claude can now call `query_samples` from Python and get live data because
   WAL mode allows concurrent readers.

To stop: Claude calls `stop_logging`. Python spawns `brwatch.exe stop-logging`
which writes an empty file at `.brwatch/.stop`. brwatch.exe polls each tick,
sees the file, calls `LoggerDbEndRun`, `LoggerDbClose`, `StopPvi`, exits 0.

## Where state lives

Everything persistent is under `.brwatch/` in whatever folder `BRWATCH_CWD`
points at. Nothing in registry, nothing in `%APPDATA%`.

```
<BRWATCH_CWD>/
  brwatch.ini          # DEVICE/CPU PVI config — read by brwatch.exe (both GUI and CLI)
  .brwatch/
    brwatch.db         # SQLite — runs, pvs, samples tables (WAL mode)
    brwatch.db-wal     # transient WAL file
    brwatch.db-shm     # transient shared memory file
    pvs.json           # Python-managed watched-PV list (array of "cpu->var" or "cpu->task:var")
    notes.md           # free-form markdown — surfaced by project_context()
    .pid               # PID of running start-logging (if any)
    .stop              # stop sentinel — transient; brwatch.exe deletes it on observation
```

To move a project to another machine, copy the `BRWATCH_CWD` folder. No other
state to migrate.

## SQLite schema

Created lazily by `LoggerDbOpen` ([src/logger_db.c](https://github.com/Hartfiel-Engineering/brwatch_MCP/blob/master/src/logger_db.c)):

```sql
CREATE TABLE runs (
    run_id       INTEGER PRIMARY KEY AUTOINCREMENT,
    started_utc  INTEGER NOT NULL,     -- Unix epoch seconds
    stopped_utc  INTEGER,              -- NULL while running
    cycle_ms     INTEGER NOT NULL,
    watch_file   TEXT,
    pvi_version  TEXT,
    hostname     TEXT,
    notes        TEXT
);

CREATE TABLE pvs (
    pv_id        INTEGER PRIMARY KEY AUTOINCREMENT,
    full_path    TEXT NOT NULL UNIQUE, -- "cputype[arver]cpu_desc->[task:]var"
    cpu_name     TEXT NOT NULL,        -- cpu descriptor
    cpu_type     TEXT,                 -- e.g. 4PPC80.0702-10B
    ar_version   TEXT,                 -- Automation Runtime version
    task_name    TEXT,                 -- NULL for global PVs
    var_name     TEXT NOT NULL,
    br_type      INTEGER NOT NULL,     -- 1..16 (see pvi_interface.h)
    br_type_name TEXT,                 -- "BR_UDINT", "BR_BOOL", etc.
    scope        TEXT                  -- "g" | "l" | "d"
);

CREATE TABLE samples (
    run_id       INTEGER NOT NULL REFERENCES runs(run_id),
    pv_id        INTEGER NOT NULL REFERENCES pvs(pv_id),
    ts_utc_ms    INTEGER NOT NULL,     -- Unix epoch milliseconds, from host wall clock
    v_int        INTEGER,              -- all integer BR_* types + BOOL
    v_real       REAL,                 -- BR_REAL, BR_LREAL
    v_text       TEXT                  -- BR_STRING, BR_WSTRING
);

CREATE INDEX idx_samples_pv_ts  ON samples(pv_id, ts_utc_ms);
CREATE INDEX idx_samples_run_ts ON samples(run_id, ts_utc_ms);
```

### Why three value columns?

SQLite's type affinity: a single BLOB column would collapse int/real/text to
the same storage and lose the ability to do `WHERE value > 100` queries that
only make sense for numeric PVs. Three nullable columns keeps the right
column indexable and lets the MCP server reconstruct the typed value by
checking which one is non-null.

### `full_path` format

This is the primary human-identifier for a PV. It matches exactly what the
original CSV logger writes to its header row ([src/logger.c:347-349](https://github.com/Hartfiel-Engineering/brwatch_MCP/blob/master/src/logger.c#L347-L349)):

- Global: `cputype[arver]cpu_desc->var_desc`
- Local: `cputype[arver]cpu_desc->task_desc:var_desc`

Example: `4PPC80.0702-10B[V6.00]/RT=1000 /IP=127.0.0.1->Demo:Demo_EvtIntervalMs`

The DB and the CSV logger produce byte-identical PV names, so you can
cross-reference old CSV logs with new SQLite runs.

## Two different PV name formats (unavoidable complexity)

The project juggles two PV name formats and this trips people up.

| Context | Format | Example |
| --- | --- | --- |
| `add_watch(pv)`, `--pv` CLI arg | `cpu_desc->var` or `cpu_desc->task:var` | `/RT=1000 /IP=127.0.0.1->Demo:Demo_EvtIntervalMs` |
| `query_samples(pv)`, DB `full_path` | `cputype[arver]cpu_desc->[task:]var` | `4PPC80.0702-10B[V6.00]/RT=1000 /IP=127.0.0.1->Demo:Demo_EvtIntervalMs` |

The reason is practical: when you *add* a PV, you don't know what cputype
and ar_version the PLC will report until PVI connects. When you *query*,
the full_path has been populated and is unambiguous. The MCP server exposes
this split explicitly:

- `add_watch(pv)` takes the short form.
- `query_samples(pv, ...)` takes the long form (discoverable via
  `list_runs` → `project_context` → a prior query result).

A `get_full_path(cpu_desc, var)` helper tool might be worth adding later to
collapse these.

## What's single-threaded vs. multi-threaded

- **brwatch.exe** is single-threaded. All PVI calls, timer callbacks, and
  SQLite writes happen on the Win32 message pump thread. This is why some
  GUI operations hang during long PVI calls (see [Troubleshooting](Troubleshooting)).
- **CLI mode** uses a hidden `HWND_MESSAGE` window instead of the main GUI
  window, so Windows never marks the process "Not Responding" even during
  the exact same long calls.
- **The MCP server** is Python asyncio under the hood (via the `mcp` SDK),
  but each tool call runs its subprocess/SQL serially. Fine for a diagnostic
  tool talking to one PLC.
- **SQLite WAL** is what makes the write-while-read pattern safe without
  explicit locking.

## What's *not* in this fork

- No support for *writing* PV values from the CLI/MCP. The GUI dialog
  (`dlg_writepvar.c`) is untouched and only reachable from the main window.
  Add if needed — the PviWrite machinery is already in `pvi_interface.c`.
- No `start-logging` from the GUI with an inline CLI watch set. GUI and CLI
  share the SQLite path but not the watch list.
- No remote PVI (the `[REMOTE]` INI section is read but the project is
  oriented around local PVI).
