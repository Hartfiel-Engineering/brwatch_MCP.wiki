# brwatch_MCP wiki

This is a fork of [hilch/brwatch](https://github.com/hilch/brwatch) that turns
the original B&R PLC watch/logger tool into a Claude-Code-ready diagnostic
instrument. The GUI still works exactly as upstream; the fork adds three
things:

1. **A CLI mode** on the same `brwatch.exe` binary — launched by passing a
   subcommand like `scan`, `start-logging`, or `query`.
2. **A SQLite backend** for sample data — WAL mode, queryable while a
   logging run is active. Lives at `.brwatch/brwatch.db`.
3. **A Python MCP server** (`tools/brwatch-mcp/brwatch_mcp.py`) that exposes
   the CLI as tools so Claude Code can drive the whole workflow.

The CSV logger from upstream still works and is selectable from the GUI
dialog. SQLite logging is additive — the two can run in parallel.

## Pages

| Page | What's in it |
| --- | --- |
| [Setup](Setup) | Fresh-clone-to-working-MCP walkthrough. Start here. |
| [Architecture](Architecture) | Three-layer design, data flow, where state lives. |
| [CLI Reference](CLI-Reference) | Every subcommand with examples. |
| [MCP Reference](MCP-Reference) | Every tool + an example Claude session. |
| [Troubleshooting](Troubleshooting) | Hangs, path mangling, CPU descriptor confusion. |
| [Development](Development) | Build system, phase history, where to look to extend. |

## When to use which interface

| You want to... | Use the... |
| --- | --- |
| Point-and-click browse PVs, test a single value, flash a CPU | **GUI** |
| Run a scripted logging session from a batch file | **CLI** |
| Describe a symptom in English and let Claude figure out what to log | **MCP** |

All three paths read the same `brwatch.ini` for PVI config (device + CPU
lines) and can share the same SQLite file.

## Quick links

- Upstream project: [hilch/brwatch](https://github.com/hilch/brwatch)
- Upstream manual (GUI): [manual.md](https://github.com/hilch/brwatch/blob/master/manual.md) in the main repo
- B&R PVI docs: see the "PVI Development Setup" installer
