# Development

How the code is organized, how the build works, and where to look to extend it.

## Repo layout

```
brwatch/
├─ src/                       C source
│  ├─ main.c                  WinMain + GUI window proc + CLI branch point
│  ├─ cli.c                   CLI dispatcher + all subcommand handlers
│  ├─ logger.c                CSV logger (upstream) + hook into SQLite logger
│  ├─ logger_db.c             SQLite backend (fork addition)
│  ├─ report.c                Unified error reporter (MessageBox or stderr)
│  ├─ pvi_interface.c         PVI object list + object lifecycle
│  ├─ cpusearch.c             SNMP + UDP CPU discovery
│  ├─ mytreeview.c            GUI tree view (PV browser)
│  ├─ mylistview.c            GUI list view (watch list)
│  ├─ dlg_*.c                 GUI dialog procs (settings, logger config, etc.)
│  ├─ settings.c              brwatch.ini read/write
│  ├─ stringtools.c           token parsing helpers
│  ├─ compressfile.c          CSV gzip support
│  ├─ sqlite/                 Vendored SQLite 3.54.0 amalgamation
│  └─ zlib/                   Vendored zlib
├─ include/                   C headers
│  ├─ cli.h, logger_db.h, report.h   fork additions
│  └─ ...                     upstream headers
├─ tools/
│  └─ brwatch-mcp/            Python MCP server
│     ├─ brwatch_mcp.py       All 7 tool implementations
│     ├─ pyproject.toml       deps = ["mcp>=1.0.0"]
│     └─ README.md
├─ libraries/
│  └─ PviCom.lib              B&R PVI static library (32-bit)
├─ resources/                 .ico, .png, main.rc for GUI
├─ doc/                       upstream documentation (screenshots, GIFs)
├─ build/                     build output (gitignored)
├─ Makefile                   mingw32 build rules
├─ build.ps1                  PowerShell wrapper for Makefile
├─ brwatch.ini                sample PVI config (gets copied to build/)
└─ Wiki/                      the folder you're reading
```

## Build system

The entire build is driven by the `Makefile`, invoked via `mingw32-make` (or
the `build.ps1` wrapper that preps PATH).

Key knobs:

- `CFLAGS = -m32 -Wall -Wextra -I$(INC_DIR)` — 32-bit, warnings on, project
  includes.
- `LDFLAGS = -m32 -mwindows -static-libgcc` — GUI subsystem, static libgcc
  so no runtime DLL dependency.
- `SQLITE_CFLAGS` — build-time defines to shrink SQLite:
  `SQLITE_THREADSAFE=0 SQLITE_OMIT_LOAD_EXTENSION SQLITE_DEFAULT_MEMSTATUS=0
  SQLITE_OMIT_DEPRECATED`.
- SQLite is built with `-w` (all warnings suppressed) because the
  amalgamation has intentional warnings that would fail `-Wall -Wextra`.

Sources are grouped into three object sets:
- `C_OBJS` — the main brwatch C files + report.c + cli.c + logger_db.c
- `SQLITE_OBJS` — just sqlite3.c, with the special `SQLITE_CFLAGS`
- `ZLIB_OBJS` — the zlib amalgamation

Everything links into one `build/brwatch.exe` of ~1.8 MB.

Adding a new C source file:
1. Add to `C_SOURCES` in the Makefile (alphabetical order by convention).
2. If it needs an INI setting, read it in that source via
   `GetPrivateProfileString`.
3. If it needs to be callable from the CLI, declare a prototype in
   `cli.h` and add a Subcommand entry in `src/cli.c`.

## The GUI/CLI branch

In `src/main.c`, between `GetCurrentDirectory` and `SettingsInitialize`:

```c
int cli_exit = 0;
if (CliTryDispatch(lpCmdLine, hInstance, &cli_exit)) {
    return cli_exit;
}
```

`CliTryDispatch` ([src/cli.c](https://github.com/Hartfiel-Engineering/brwatch_MCP/blob/master/src/cli.c)):

1. Parses `lpCmdLine` into argv respecting double-quoted strings.
2. Looks up argv[0] in the subcommand table. If not found, returns FALSE
   and `WinMain` continues to GUI init. Non-subcommand args (like a `.wtc`
   path from Explorer file association) fall through to GUI as before.
3. Sets `g_cli_mode = TRUE`. This flag flips `ReportError` from MessageBox
   to stderr with `[ERROR]`/`[WARN]`/`[INFO]` tags.
4. Calls `SetupConsole` — `AttachConsole(ATTACH_PARENT_PROCESS)` grabs
   the cmd/powershell console, `BindStdHandle` wires up C stdio to any
   pipe redirects the parent set.
5. Creates a hidden `HWND_MESSAGE` window and sets it as
   `g_hwndMainWindow`. Everything downstream that passes
   `MainWindowGetHandle()` to Win32 APIs keeps working.
6. Installs a Ctrl+C handler.
7. Calls `SettingsInitialize` (which reads brwatch.ini).
8. Dispatches to the subcommand handler, returns its exit code.

## Phase history

The retrofit was done in 5 phases, each a single commit:

| Commit | Phase | What |
| --- | --- | --- |
| `2c115cf` | 1 | Safety-net refactor: `ReportError` + extracted `FormatPvValueCsv` helper. 24 `MessageBox` call sites migrated. Zero behavior change intended. |
| `78055aa` | 1.5 | Deleted a gratuitous `Sleep(1000)` in the Refresh menu action that was pushing the UI past "Not Responding". |
| `4c364d6` | 2 | Vendored SQLite 3.54.0 amalgamation. Added `logger_db.c`/`logger_db.h`. New `[Logger] SqliteFile=` INI key. GUI logger now optionally writes SQLite in parallel with CSV. |
| `1e6fe0d` | 3 | CLI entry path. `scan`, `list-pvs`, `--help` subcommands. Console attach/alloc. Hidden message-only window. |
| `4510733` | 4 | Logging subcommands: `start-logging`, `stop-logging`, `query`, `db-info`. Inline `--pv` support via two new PVI helpers (`AddGlobalPvarByCpuDescriptor`, `AddLocalPvarByCpuTaskDescriptor`). `ParseTimeArg`/`FormatIsoUtc`. |
| `4c0ffa4` | 5 | Python MCP server. 7 tools over stdio. |

See each commit message for the detailed rationale and what was tested.

## Adding a new CLI subcommand

1. Write the handler at the top of `src/cli.c`:
   ```c
   static int CmdYourThing(int argc, char **argv) {
       /* parse argc/argv, call PVI/DB helpers, return 0/1/2 */
   }
   ```
2. Add a prototype near the other forward declarations.
3. Add an entry to the `subcommands[]` table.
4. If the subcommand reads from SQLite, use the pattern from `CmdQuery` /
   `CmdDbInfo` (open with `SQLITE_OPEN_READONLY`).
5. If it writes to PVI, call `pvi_interface_notify.cbobjects_valid =
   CliObjectsValid; StartPvi();` and pump messages until
   `s_pvi_objects_valid`.

Build, test, add to the MCP server if it's user-facing.

## Adding a new MCP tool

In `tools/brwatch-mcp/brwatch_mcp.py`:

```python
@mcp.tool()
def your_tool(arg: str) -> dict:
    """Docstring - becomes the MCP tool description shown to Claude."""
    # do thing
    return {"result": "..."}
```

That's it. The `@mcp.tool()` decorator introspects the signature + type
hints + docstring to generate the JSON schema Claude sees. Keep arg types
to primitives + lists/dicts; keep docstrings specific and example-heavy.

To test without going through Claude: write a smoke-test script like the
one that was used during Phase 5 development — look in git history for
the pattern (`_smoke_test.py` was removed after Phase 5 commit but the
pattern is in the Phase 5 commit message).

## Where PVI docs live

`PviCom.lib` is a static library whose public API is in
`include/PviCom.h` (vendored from B&R). The function signatures matter
when extending anything that touches PVI. B&R's own documentation is in
their "PVI Development Setup" installer under `Help\`.

Notable PVI functions used:

- `PviInitialize(0, 0, params, NULL)` — bring up the PVI manager connection
- `PviCreate(linkid, name, type, descriptor, callback, ...)` — create a
  PVI object (device, CPU, task, PVAR, etc.)
- `PviRead(linkid, access, ..., buffer, buflen)` — read a value or metadata
- `PviWrite(linkid, access, buffer, buflen)` — write a value
- `PviUnlink(linkid)` — release an object

See `src/pvi_interface.c` for the usage patterns and
`src/cpusearch.c:189` (`SearchCpuViaSnmp`) for a dense example of PviCreate
+ PviRead + PviUnlink chains.

## Deferred work

Known improvements that didn't make the first 5 phases:

- **GUI dialog field for `[Logger] SqliteFile=`**. Right now users edit the
  INI directly. Would be a 10-line addition to `dlg_logger_config.rc` and
  the dialog proc in `src/logger.c`.
- **Scan/load-watch worker thread**. UI thread hangs during long PVI
  calls are a known issue (see [Troubleshooting](Troubleshooting)). CLI
  mode sidesteps this with a hidden window.
- **`list_pvs_from_db` MCP tool**. Would help Claude discover full-path PV
  names without shelling out to sqlite3.
- **PV writing from CLI/MCP**. The GUI has `dlg_writepvar.c` for this.
  Not exposed to CLI yet.
- **A `brwatch.exe` launcher that waits** (console-subsystem). Would make
  interactive cmd.exe UX nicer. Trivial — about 50 lines of C.

## Testing against ArSim

ArSim (B&R ARsim) is the simulated PLC that comes with Automation Studio.
Launch it, configure for `127.0.0.1:11160` (INA) or `11169` (ANSL),
load any sample project, and brwatch's example `brwatch.ini` should
connect out of the box.

For MCP testing without Claude in the loop, use the pattern from the
Phase 5 commit:

```python
import asyncio
import sys
sys.path.insert(0, "tools/brwatch-mcp")
import brwatch_mcp as m

async def test():
    r = await m.mcp.call_tool("project_context", {})
    print(r)

asyncio.run(test())
```
