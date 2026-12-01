# Contributing to Composure

Thanks for helping improve Composure. Please read this first — **how you contribute depends on what you're changing.**

## This repository is the public home, not the product source

This repository (`hrconsultnj/composure`) is the public home for Composure — the README showcase, the [use-cases/](use-cases/), and where the community files **issues and pull requests**. Composure's runtime components (hooks, knowledge graph, persistent memory, skill suites, MCP servers, and Control Panel) are distributed as signed release artifacts via the [Composure installers](https://composure-pro.com) and `/composure:sync`; product source is maintained separately. Because runtime code does not ship from this repository, where a change lands depends on its type.

## Two contribution paths

### ✅ Pull requests — for shell content only

Open a PR directly against `hrconsultnj/composure` for:

- **README** fixes and improvements
- **Use-cases** — new write-ups in [use-cases/](use-cases/), or improvements to existing ones (and their images in `assets/`)
- **Docs** — typos, clarity, broken links
- **`.github/`** templates

These are the files this repository contains, so a PR here is reviewed and merged here. Use the PR template.

### 💡 Issues — for runtime, skill, hook, or harness behavior changes

For anything that changes how Composure *behaves* — a skill suite, a hook, an enforcement rule, a harness integration (Claude Code, Codex, Antigravity, OpenCode, Poolside, Kimi, Grok, DeepSeek, Muse, or ZCode), the knowledge graph, persistent memory, Control Panel, or a bug in the installed tooling — **open an issue instead of a code PR.** A code PR against this repository cannot be merged into the runtime product.

In your issue, include:

- **What** you'd change and **why** (the problem it solves)
- A concrete example — the pattern, the rule, or the reproduction steps for a bug
- For bug reports: your OS/platform, AI harness and version, Composure version (`/composure:health`), steps to reproduce, and expected vs. actual behavior

A maintainer takes it from there: the change is implemented in the product source, shipped in the next release, and your issue is closed with a reference to the release that carries it.

> **Why issues for product changes?** Separating the public showcase from the commercial pattern catalog keeps the public repository lean and the installer distribution signed — with issues serving as the direct bridge to the release pipeline.

## Reporting bugs

Open an issue (see above) — bugs in the installed Composure tooling follow the **issue** path, not a PR.

## Code of Conduct

Be respectful. Focus on technical merit. Help others learn.

## License

By contributing, you agree your contributions are licensed under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/).
