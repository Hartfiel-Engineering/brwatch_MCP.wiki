# Troubleshooting

Common failure modes and what to do about them.

## Build

### `[FAIL] GCC not found` / `[FAIL] make not found`

MSYS2 isn't installed, or `build.ps1` can't find it. The script checks
`C:\msys64\mingw32\bin` by default. If you installed MSYS2 elsewhere:

```powershell
.\build.ps1 -Msys2Path "D:\tools\msys64"
```

If you really don't have MSYS2 yet, see [Setup#2-install-the-msys2-toolchain](Setup).

### Build error on `PviCom.lib: file not recognized`

The 32-bit PVI library wasn't picked up. Likely you tried a 64-bit toolchain.
The Makefile hard-codes `-m32` and expects `mingw-w64-i686-toolchain`. If
you accidentally installed `mingw-w64-x86_64-toolchain`, reinstall the i686
package in MSYS2.

### `cannot open output file build/brwatch.exe: Permission denied`

brwatch.exe is still running from a previous test. Close the GUI window
(or Task Manager → End task `brwatch.exe`), then rerun the build.

## Runtime (CLI)

### `[ERROR] AddPvar: CPU with descriptor 'C:/Program Files/Git/RT=1000 /IP=127.0.0.1' not found`

MSYS/Git-bash is doing POSIX path translation on your `--pv` arg because it
starts with `/`. The whole string gets mangled. Fix:

- Use `cmd.exe` or PowerShell instead of Git bash
- Or set `MSYS_NO_PATHCONV=1` in the environment
- Or escape with a leading `//`: `--pv "//RT=1000 /IP=.."` (works in Git
  bash, breaks everywhere else)

### `[ERROR] AddPvar: CPU with descriptor '/RT=1000 /IP=...' not found`

The CPU descriptor in your `--pv` arg doesn't match any `[CPUn]` section in
`brwatch.ini`. Open `brwatch.ini` and look at the `descriptor = ` line in
each `[CPUn]` section — the `--pv` argument has to match it **exactly**,
including spaces.

Common cause: the brwatch.ini loaded wasn't the one you expected. Remember
brwatch.ini is read from the current working directory at process start.
If you cd into `build\` before launching the exe, it reads `build\brwatch.ini`,
not the one in the repo root.

### `[ERROR] AddPvar: Global PVAR 'X' not found under CPU '...'`

The error message now lists the globals that WERE enumerated. Three
subcases:

- `Available globals: (none - PLC refused browse, check ANSL user rights)`
  — PVI connected but got an empty variable list. For ANSL this almost
  always means the anonymous user doesn't have Read rights. Open the AS
  project, go to Configuration → User Management, confirm an "Anonymous"
  user exists with at least Read role for the vars you want to watch.

- `Available globals: gFoo, gBar, gBaz, ...` — PVI is browsing fine, your
  var name just isn't in that list. Pick one from the list, or check
  whether it's actually task-local (use `cpu->task:var` form instead).

- Available list contains a struct that is the ancestor of what you want
  (e.g. you asked for `gSim.Time.Time` and the list shows `gSim`) — the
  struct-member traversal should handle this, but if it fails with
  `Struct member 'gSim.Time' not found. Siblings under 'gSim': ...` then
  the member name is wrong — pick from the siblings list.

To discover what tasks and PVs exist, launch the GUI, connect to the
PLC, and expand the CPU → task tree. The task's `descriptor` is what you
use in the `--pv` arg.

### `[ERROR] AddPvar: Local PVAR 'X' not found under cpu:task`

Variable name doesn't exist on that task. Case-sensitive. Check the GUI
tree — the exact `descriptor` of the var is what goes after the colon.

### `[ERROR] start-logging: no PVARs in watch list`

Either:
- No `.wtc` watch file loaded and no `--pv` args — add at least one PV
- All `--pv` specs failed to resolve — look above for `AddPvar` errors
- The watch file loaded but all its PVs failed to resolve on the current PLC

### `[ERROR] start-logging: StartPvi failed (rc=4100)` (or any non-zero rc)

PVI couldn't initialize. Reasons:
- PVI Development Setup isn't installed on this machine
- PVI license expired (2-hour trial window on first start — restart
  the PVI Manager service to renew)
- Multiple PVI processes contending — kill all `PviMan.exe` instances
  and let brwatch respawn one

Check `pvilog.txt` in the brwatch exe's directory for PVI's own log.

### Logger says it's running but no samples appear in `query`

Most common cause: `--pv` arg succeeded (no error, logger started) but
PVI isn't delivering values. Possible causes:

- The PVAR was created but value updates aren't flowing — the GUI has an
  explicit `WatchPviObject` call (which the CLI helpers in
  `AddGlobalPvarByCpuDescriptor` / `AddLocalPvarByCpuTaskDescriptor` also
  make). If you see rows in `samples` with all NULL `v_int`/`v_real`/`v_text`
  columns, this is the bug — report it.
- The PLC is in a weird state (BOOT, DIAG). Check with `scan` which prints
  `ar_state` — should be `RUN`.
- Cycle time too short for ANSL/INA to keep up on a loaded PLC. Try `--cycle 1000`.

### `[INFO] start-logging: stop sentinel detected` but process doesn't exit

The main loop checks for `.brwatch/.stop` every tick. If your `--cycle` is
very long (say 10000 ms) the loop can be sitting in `PumpMessages(50)` for
up to the cycle duration before noticing. Give it a tick to notice.

### Query returns no rows but logger wrote samples

The `pv` argument format is **the long form** — `cputype[arver]cpu_desc->
[task:]var`. If you pass the short form (same as `add_watch` / `--pv`), it
won't match the `full_path` column in the `pvs` table. See
[Architecture#two-different-pv-name-formats](Architecture#two-different-pv-name-formats-unavoidable-complexity).

Discover the exact string with:

```powershell
& "C:\msys64\mingw32\bin\sqlite3.exe" C:\path\to\brwatch.db "SELECT full_path FROM pvs"
```

Then copy-paste that into the `query` command.

## Runtime (GUI)

### Window title says "(Not Responding)" during scan or load watch file

The scan path (`SearchEthernetCpus` in
[src/cpusearch.c](https://github.com/Hartfiel-Engineering/brwatch_MCP/blob/master/src/cpusearch.c))
runs SNMP + UDP enumeration synchronously on the UI thread — up to 10
seconds on a slow LAN. Windows marks the window "Not Responding" after ~5
seconds without a message pump.

**Not a bug in your setup** — this is a pre-existing issue in the upstream
code that the fork identified but hasn't fixed. The fix requires moving
the scan to a worker thread or restructuring as a WM_TIMER state machine.
Deferred until someone needs it badly enough. See `Phase 6` notes in the
plan file for pointers.

The CLI path uses a hidden `HWND_MESSAGE` window instead of a visible one,
so Windows never flags the CLI as "Not Responding" — same slow calls, no
UX symptom.

### Logger shows "no cpu for timestamp found !"

The CSV logger (not SQLite) picks the first CPU in the watch list as the
timestamp master. If your watch set has only PVs under one task with no
CPU in the list, this error appears. Add the CPU to the watch tree view
(drag it over) before starting the logger. Or use the CLI path which uses
host wall-clock and doesn't need a timemaster.

## MCP server

### `brwatch` doesn't appear in Claude Code's tool list

- Did you restart Claude Code after `claude mcp add`? Running sessions
  don't pick up new servers.
- Check with `claude mcp list` — if it says `! Needs authentication` or
  the connection fails, there's a startup error. Try spawning it manually:
  ```powershell
  python C:/Projects/B_R/brwatch/tools/brwatch-mcp/brwatch_mcp.py
  ```
  (It will sit waiting for stdio input — Ctrl+C to exit. If it exits
  immediately with a traceback, that's your problem.)

### `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`

You're on mcp 2.x which renamed `FastMCP` → `MCPServer`. The code already
uses the new name. If you still see this error, you have a stale
`brwatch_mcp.py`. Pull latest.

### `ModuleNotFoundError: No module named 'mcp'`

`pip install mcp` wasn't done, or Claude Code is launching a different
Python than the one you installed into. Check:

```powershell
python --version
python -c "import mcp; print(mcp.__file__)"
```

If `claude mcp add brwatch -- python ...` uses a different `python` than
your shell, specify the full path in the add command:

```powershell
claude mcp remove brwatch -s user
claude mcp add brwatch -s user `
  -e "BRWATCH_EXE=..." -e "BRWATCH_CWD=..." `
  -- "C:/Python314/python.exe" "C:/.../brwatch_mcp.py"
```

### `start_logging` returns a PID but samples are empty

The MCP server throws away brwatch.exe's stderr (via `subprocess.DEVNULL`)
to keep it from polluting Claude's context. If the real error is
`AddPvar: ...` or similar, you won't see it directly.

Diagnostic path:

1. In Claude: `project_context` to see `watched_pvs`.
2. Shell out directly:
   ```powershell
   cd $env:BRWATCH_CWD
   & $env:BRWATCH_EXE start-logging --cycle 500 --db test.db --pv "<one of the pvs>"
   ```
3. Watch for the `[ERROR]` or `[INFO]` lines on stderr.

Rerouting MCP server stderr to a log file could be a future enhancement.

### `Logging already running (PID N)` but no process exists

Stale `.brwatch/.pid` file from a prior crash. Delete it:

```powershell
Remove-Item $env:BRWATCH_CWD\.brwatch\.pid
```

Then retry `start_logging`.

### Claude can't figure out what PV name to use for `query_samples`

The two-format split (`add_watch` short form vs `query_samples` long form)
is confusing. Workarounds in order of pleasantness:

1. Have Claude call `list_runs`, note the `run_id`, then query against that
   run. It can discover the full-path from a prior query result or by
   inspecting the DB directly via a shell command.
2. Shell out: `sqlite3 .brwatch/brwatch.db "SELECT full_path FROM pvs"`.
3. Add a `list_pvs_from_db()` tool that just dumps the `pvs` table — easy
   enhancement.

## Platform

### "This app can't run on your PC" when double-clicking brwatch.exe

The exe is 32-bit (because PVI is 32-bit) but Windows reports it generically.
Really means something else — likely the file is 0 bytes (failed build) or
corrupted. Re-run `.\build.ps1 -Clean`.

### SmartScreen warns about running `brwatch.exe`

Expected for an unsigned exe. Click "More info" → "Run anyway". If you
sign the binary for production use, update `build.ps1` to add a signing
step after the link.
