# Privacy Policy — Composure

**Effective date:** March 21, 2026
**Product:** Composure (multi-harness AI engineering tooling)
**Author:** Helder Rodrigues / HR Business Consulting

## Summary

Composure's code analysis, enforcement hooks, knowledge graph, and persistent memory run locally on your machine. Your source code is never uploaded or transmitted to external servers by Composure's local tooling.

## What Composure does locally

- Parses your source code locally using tree-sitter (WebAssembly) to build a structural knowledge graph
- Stores the graph in a SQLite database on your machine at `.composure/graph/graph.db`
- Runs deterministic hook scripts locally across your configured AI harnesses (Claude Code, Codex, Antigravity, OpenCode, Poolside, Kimi, Grok, DeepSeek, Muse, and ZCode) with no network calls
- Provides local MCP servers that your AI harnesses query via stdio
- Runs the local Control Panel interface on your machine

## Data collection

Composure's local hooks, knowledge graph, and MCP servers do not:

- Send your source code to external servers
- Collect code telemetry or track coding patterns externally
- Access data outside your configured workspace and `~/.composure/` directory

Account authentication (via [composure-pro.com](https://composure-pro.com)) is used only when signing in or syncing licensed entitlements via the installer or `/composure:sync`.

## Local data storage

Data created by Composure is stored on your machine:

| Data | Location | Purpose |
|------|----------|---------|
| Code graph | `.composure/graph/graph.db` | AST-based function, import, and call relationships |
| Task queue | `tasks-plans/tasks.md` | Code quality tasks logged by hooks |
| Project config | `.composure/no-bandaids.json` | Per-project type-safety and quality rules |
| User state | `~/.composure/` | Local CLI, Control Panel state, and harness configuration |

Delete these local files or directories at any time to remove all local Composure data.

## Third-party services

Composure's local hooks and MCP servers communicate locally with your configured AI harnesses via the MCP stdio protocol and local hook scripts.

## Changes to this policy

Updates to this policy will be posted in this file in the [hrconsultnj/composure](https://github.com/hrconsultnj/composure) repository. The effective date at the top will be updated accordingly.

## Contact

For privacy questions: hrconsultnj@gmail.com
