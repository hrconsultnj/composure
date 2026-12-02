<p align="center">
  <img src="assets/hero-ecosystem.png" alt="Composure — multi-harness AI engineering tooling: code quality hooks, knowledge graph, persistent memory, skill suites, and Control Panel" width="800">
</p>

<p align="center">
  <a href="https://composure-pro.com/install.sh"><img src="https://img.shields.io/badge/Install-macOS_%2F_Linux-111827?style=for-the-badge&logo=apple" alt="Install on macOS / Linux"></a>
  <a href="https://composure-pro.com/install.ps1"><img src="https://img.shields.io/badge/Install-Windows_(PowerShell)-0078D6?style=for-the-badge&logo=windows" alt="Install on Windows"></a>
  <a href="https://composure-pro.com"><img src="https://img.shields.io/badge/Composure-composure--pro.com-2563EB?style=for-the-badge" alt="Composure Website"></a>
</p>

# Composure

**Multi-harness AI engineering tooling — code quality hooks, knowledge graph, persistent memory, skill suites, and Control Panel across Claude Code, Codex, Antigravity, OpenCode, Poolside, Kimi, Grok, DeepSeek, Muse, and ZCode.**

AI coding harnesses write code fast. Composure makes sure it is built right — deterministic enforcement hooks that run outside the model at zero token cost, a local SQLite knowledge graph that maps your codebase structurally, persistent Cortex memory across sessions and models, curated skill suites, and a local Control Panel to manage everything in one place.

**Docs, account, and full reference → [composure-pro.com](https://composure-pro.com)**

> This repository (`hrconsultnj/composure`) is the public home for Composure — the showcase, [use-cases](use-cases/), and where you file issues and pull requests. The Composure runtime and skill suites are distributed as signed release artifacts via the installers below; product source is maintained separately.

## Supported Harnesses

Composure integrates natively with your AI coding harnesses from a single install:

- **Claude Code**
- **Codex**
- **Antigravity**
- **OpenCode**
- **Poolside**
- **Kimi**
- **Grok**
- **DeepSeek**
- **Muse**
- **ZCode**

## Install

One command — fresh install or update. Sets up the Composure CLI, Control Panel, local MCP servers, hooks, and skills under `~/.composure/`, authenticates your account, and wires up your installed harnesses.

#### macOS / Linux

```bash
curl -fsSL https://composure-pro.com/install.sh | sh
```

#### Windows (PowerShell)

```powershell
irm https://composure-pro.com/install.ps1 | iex
```

#### Windows (CMD)

```cmd
curl -fsSL https://composure-pro.com/install.cmd -o %TEMP%\composure-install.cmd && %TEMP%\composure-install.cmd
```

Already running inside a supported harness? Run `/composure:sync` to bring your installation current, then initialize in any project:

```
/composure:initialize
```

This detects your stack, builds the local code knowledge graph, and enables the companion suites your project needs.

Need to start over? See [Reinstalling from scratch](docs/reinstall-from-scratch.md).

## What's in the suite

| Suite / Component | What it does |
|-------------------|--------------|
| **Composure** | Code-quality enforcement hooks, architecture skills, local SQLite knowledge graph, Cortex persistent memory, and task tracking. |
| **Control Panel** | Local workspace and harness control surface for managing connected harnesses, account status, skill suites, and project telemetry. |
| **Sentinel** | Security — secret detection on every write, insecure-pattern blocking, dependency CVE auditing, and HTTP header analysis. |
| **Testbench** | Convention-aware test generation that reads your existing tests to match style, plus coverage checks. |
| **Shipyard** | CI/CD generation and validation — GitHub Actions / GitLab / Bitbucket, Dockerfiles, and production-readiness checks. |
| **Design Forge** | Web design systems and UI architecture — components, motion, 3D gating, SEO, and accessibility-first workflows. |

Full skill, hook, and Control Panel reference lives on [composure-pro.com](https://composure-pro.com) — this repository stays focused on showcasing what Composure does and tracking community issues.

## How it works

<p align="center">
  <img src="assets/hook-pipeline.png" alt="Composure's hook enforcement pipeline" width="800">
</p>

- **Hooks — the enforcer.** Deterministic checks that fire on file reads, edits, and writes outside the LLM at zero token cost. The agent cannot bypass them.
- **Knowledge graph — the map.** A multi-language local SQLite + Tree-sitter AST graph of your entire project (code, migrations, config, docs) queried via MCP for instant structural answers and blast-radius analysis.
- **Persistent memory (Cortex) — the continuity.** Cross-session and cross-model reasoning chains and memory nodes so switching models or starting a new session never drops architectural context.
- **Skill suites — the playbook.** Slash commands and workflows across architecture, security, testing, CI/CD, and UI engineering.
- **Control Panel — the command surface.** Unified local management across all supported AI harnesses.

<p align="center">
  <img src="assets/multi-language.png" alt="Consistent enforcement across multiple languages" width="800">
</p>

## See it in action

Real scenarios where Composure gives AI engineering harnesses structural awareness, persistent memory, and deterministic quality gates — full write-ups in **[use-cases/](use-cases/)**:

| Use case | What it shows |
|----------|---------------|
| [Code Graph vs Explore Agents](use-cases/graph-vs-explore/) | 30× fewer tokens, 9× faster, zero missed code |
| [Multi-Project Graph at Scale](use-cases/multi-project-graph/) | 15 projects, 100K nodes, 90× faster discovery |
| [12-Minute Vulnerability Resolution](use-cases/vulnerability-resolution/) | 4 CVEs patched in one session |
| [Blueprint vs Plan Mode](use-cases/blueprint-vs-plan-mode/) | 2.75× fewer tokens, higher-quality plans |
| [From Idea to Production](use-cases/full-organism-from-idea-to-production/) | One sentence → shipped feature |

→ **[Browse all use-cases](use-cases/)**

## Contributing & issues

Issues and pull requests are welcome here at [hrconsultnj/composure](https://github.com/hrconsultnj/composure). See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODEOWNERS](CODEOWNERS).

## Licensing

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/) — see [LICENSE](LICENSE), [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md), and [PRIVACY.md](PRIVACY.md). Plans and commercial licensing are on [composure-pro.com](https://composure-pro.com).
