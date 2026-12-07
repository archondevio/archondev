# ArchonDev

**Governance and skills for the AI coding tool you already use.**

ArchonDev is one free download that you unzip into your project. Your AI assistant reads your architecture rules before every change, loads the right skill when it is needed, and proves its work before calling it done. It works in Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Gemini CLI and Windsurf, and in any assistant that reads `AGENTS.md`.

[Download archondev.zip →](https://archondev.io/download) · [Documentation](https://archondev.io/docs) · [Releases](https://github.com/archondevio/archondev/releases)

## Install

```bash
unzip -n archondev.zip -d path/to/your-project
```

`-n` never overwrites a file you already have. On Windows: `tar -xkf archondev.zip -C path\to\your-project`.

Then tell your assistant: *"Read AGENTS.md and .archon/active/architecture.md, then tell me the rules you will follow."*

## What's in the Package

| Path | Purpose |
|------|---------|
| `AGENTS.md` | Always-on rules and the list of skills |
| `CLAUDE.md`, `GEMINI.md` | Entry points for Claude Code and Gemini that load `AGENTS.md` |
| `.agents/skills/` | Skills in the open Agent Skills format, for Codex, Cursor, Copilot, Gemini CLI and Windsurf |
| `.claude/skills/` | The same skills for Claude Code, each also a `/name` command |
| `.archon/active/architecture.md` | Your rules: posture, components, invariants, protected paths |
| `.archon/DEPENDENCIES.md` | File-level "what-breaks-what" rules |
| `.archon/README.md` | Install, upgrade and removal notes |

## The Rules Your Assistant Follows

- **Architecture is the input, code is the output.** Invariants and protected paths in `.archon/active/architecture.md` come before any change.
- **Prove it works.** Before building, state what evidence counts as done. Afterwards, run the checks, use the change the way a person would, sweep for regressions, get an independent review, and end with a done report.
- **One-way doors wait for you.** Your assistant is told to stop and ask before deploys, deletions, payments, publishing, migrations and force-pushes. In Claude Code, careful mode can block destructive commands mechanically.
- **Self-regulation.** Large changes pause for approval; three failed fixes stop and ask; scope changes are announced.

## Skills

Planning and workflow: `grill-and-plan`, `task-extraction`, `scope-review`, `project-strategy`, `constitution`, `progress-reflection`, `context-handoff`

Building and proving: `prove-it-works`, `test-driven-development`, `systematic-debugging`, `code-review`, `security-review`, `dependency-check`, `careful`, `git-rollback`, `ship-readiness`, `self-regulation`

Design and experience: `design-review`, `ux-ui-review`, `accessibility-audit`, `color-scheme-picker`

Positioning and search: `seo-optimization`, `geo-optimization`, `truth-layer`, `ai-washing-audit`, `human-memory-map`

Setup and tools: `session-start`, `new-project-interview`, `adapt-existing-project`, `continue-session`, `features-dashboard`, `expert-review`, `model-selection`, `markitdown-mcp`, `manual-eject`

The full list with descriptions is at [archondev.io/docs#skills](https://archondev.io/docs#skills) and in `.archon/skills-manifest.json` inside the package.

## Upgrading from 3.x

Version 4 replaces the seven per-tool downloads with one package (the old download links now serve it). Follow [the upgrade steps](https://archondev.io/docs#upgrading) so your rules, tasks and history are kept.

## License

MIT — © Jumping Ahead Corp.
