# Setup

Walkthrough from a fresh clone to a working MCP integration. Takes about 20
minutes if you don't already have the toolchain installed.

## Prerequisites

| Thing | Why | Install |
| --- | --- | --- |
| **Windows 10/11** | PVI is Windows-only | — |
| **PVI Development Setup** | The PLC comms library (`PviCom.lib` + runtime DLLs) | Download from B&R (requires login) |
| **MSYS2 with mingw32 toolchain** | 32-bit C compiler (PVI is 32-bit-only) | https://www.msys2.org |
| **Python 3.10+** | MCP server runtime | https://python.org or `winget install python` |
| **Git** | Clone the repo | https://git-scm.com |
| **Claude Code CLI** (optional) | For the full MCP workflow | https://claude.com/claude-code |

## 1. Clone

```powershell
cd C:\Projects\B_R
git clone https://github.com/Hartfiel-Engineering/brwatch_MCP.git brwatch
cd brwatch
```

If you want to track upstream fixes:

```powershell
git remote add upstream https://github.com/hilch/brwatch.git
```

Later: `git fetch upstream && git merge upstream/master` to pull in anything
new from the original project.

## 2. Install the MSYS2 toolchain

Only needed the first time on a machine.

1. Download the MSYS2 installer from https://www.msys2.org and run it. Accept
   the default install location `C:\msys64`.
2. When the installer finishes, leave "Run MSYS2 now" checked. In the
   terminal that opens, update the base system:
   ```bash
   pacman -Syu
   ```
   Say `y`. Close the terminal when prompted, then reopen "MSYS2 MSYS" from
   the Start menu.
3. Install the 32-bit toolchain:
   ```bash
   pacman -S mingw-w64-i686-toolchain mingw-w64-i686-binutils mingw-w64-i686-winpthreads
   ```
   Say `y` to all prompts. ~800 MB download.

You don't need to add anything to `PATH` — `build.ps1` auto-detects
`C:\msys64\mingw32\bin`.

## 3. Build brwatch.exe

From the repo root:

```powershell
.\build.ps1 -Clean
```

Expected output ends with `Build successful: build/brwatch.exe`. The binary
is about 1.8 MB and includes SQLite statically linked.

## 4. Configure brwatch.ini

Copy a working example to `build\brwatch.ini`. For a quick ArSim test:

```ini
[DEVICE1]
descriptor = /IF=tcpip

[CPU1]
descriptor = /RT=1000 /IP=127.0.0.1
device = 1

[General]
WriteAllowed = 1
LoggerActive = 0
PLCDataChangeEvents = 0
Ansl = 1

[Logger]
Filename = C:\temp\logger.csv
SqliteFile = C:\temp\brwatch.db
maxfilesize = 50
cycletime = 1000
zip = 0
write_by_change = 0
```

The `Ansl = 1` line selects the newer ANSL protocol — leave it `0` for AR 3.x
PLCs that still use INA.

The `[Logger] SqliteFile=` line is the fork's addition. Set this if you want
the GUI logger to also write SQLite in parallel with CSV. If blank, SQLite
logging is off in the GUI (but the CLI path always writes SQLite).

See [upstream manual](https://github.com/hilch/brwatch/blob/master/manual.md)
for the full INI reference — device/CPU sections match upstream exactly.

## 5. Smoke-test the GUI

Double-click `build\brwatch.exe`. The main window should appear. If PVI is
installed correctly and ArSim is running at `127.0.0.1`, you should be able
to expand the device → CPU → task tree.

Close the GUI before continuing (CLI commands can't link to a locked exe).

## 6. Smoke-test the CLI

Open `cmd.exe` (not PowerShell — PowerShell doesn't block on GUI-subsystem
exes), then:

```
cd C:\Projects\B_R\brwatch
build\brwatch.exe --help | more
build\brwatch.exe scan
```

`scan` prints a TSV header plus one row per discovered CPU. If no CPUs are
reachable, you get just the header — not an error.

> **Interactive quirk**: because `brwatch.exe` is GUI-subsystem, output can
> appear *after* the next cmd prompt. Pipe to `more` or redirect to a file to
> force synchronization. From PowerShell: use `Start-Process -Wait -NoNewWindow
> -RedirectStandardOutput`. The MCP server reads via pipes so it handles this
> transparently.

## 7. Install the MCP Python server

```powershell
cd tools\brwatch-mcp
pip install mcp
```

Note: this installs mcp 2.x which uses `MCPServer` (renamed from `FastMCP`).
The server code already uses the new name.

## 8. Register the MCP server with Claude Code

User scope — available in every Claude Code session you start:

```powershell
claude mcp add brwatch `
  -s user `
  -e "BRWATCH_EXE=C:/Projects/B_R/brwatch/build/brwatch.exe" `
  -e "BRWATCH_CWD=C:/Projects/B_R/brwatch/build" `
  -- python "C:/Projects/B_R/brwatch/tools/brwatch-mcp/brwatch_mcp.py"
```

Verify:

```powershell
claude mcp list
```

Expected: `brwatch: python ... - ✓ Connected`.

Restart Claude Code. The 7 brwatch tools now appear as `mcp__brwatch__*`
and can be called from any session.

### What the env vars do

- **`BRWATCH_EXE`** — absolute path to the built brwatch binary.
- **`BRWATCH_CWD`** — directory the MCP server treats as the "project folder".
  The `.brwatch/` subfolder (with the SQLite DB, watched-PV list, notes,
  and sentinel files) is created here. Also where `brwatch.exe` looks for
  `brwatch.ini`.

For a real machine (not the ArSim test setup), point `BRWATCH_CWD` at that
machine's project folder:

```powershell
claude mcp remove brwatch -s user
claude mcp add brwatch `
  -s user `
  -e "BRWATCH_EXE=C:/Projects/B_R/brwatch/build/brwatch.exe" `
  -e "BRWATCH_CWD=C:/Projects/CustomerX/MachineY" `
  -- python "C:/Projects/B_R/brwatch/tools/brwatch-mcp/brwatch_mcp.py"
```

Make sure `brwatch.ini` exists in that folder with the right device/CPU
descriptors for the target machine.

## 9. End-to-end verification

With ArSim running:

1. In Claude Code: *"Use brwatch: call project_context, then scan_network,
   then add_watch for /RT=1000 /IP=127.0.0.1->Demo:Demo_EvtIntervalMs, start
   a 500ms logging run, wait 10 seconds, stop it, and show me the samples."*
2. Claude should chain the MCP tools and return a list of timestamped
   samples with value=5000 (the ArSim demo PV).
3. Afterwards `.brwatch/brwatch.db` exists in `BRWATCH_CWD` and `list_runs`
   returns the completed run.

If any step fails, see [Troubleshooting](Troubleshooting).

## Updating later

```powershell
cd C:\Projects\B_R\brwatch
git pull
.\build.ps1
```

Nothing to do for the Python side unless `pyproject.toml` changes.
