# octo-com-runbooks

> **Zero-bloat, Git-native AI agent runbooks** — modular `$$<command>` Markdown prompts for multi-domain research, powered by **[octo-com](https://github.com/octopus-harness/octo-com)**, **[Octopus](https://github.com/octopus-harness/octopus)**, and **[Project Cinderblock](https://github.com/project-cinderblock)**.

[![octo-com](https://img.shields.io/badge/engine-octo--com-blue)](https://github.com/octopus-harness/octo-com)
[![Agent Octopus](https://img.shields.io/badge/harness-Agent%20Octopus-purple)](https://github.com/octopus-harness/agent-octopus)
[![Project Cinderblock](https://img.shields.io/badge/MCPs-Project%20Cinderblock-orange)](https://github.com/project-cinderblock)
[![Runbooks](https://img.shields.io/badge/runbooks-24%20commands-brightgreen)](#the-runbooks)

Instead of stuffing massive system prompts into every agent session, `octo-com-runbooks` stores **24 focused, version-controlled Markdown runbooks** fetched on demand in sub-millisecond time.

## How the Ecosystem Fits Together

```mermaid
flowchart LR
    U["User / Agent ($$chemist_find)"] --> C["octo-com (com get)"]
    C --> R["Markdown Runbook (Git)"]
    R --> A["Agent Octopus (6 Specialists)"]
    A --> M["Project Cinderblock MCPs"]
    A --> P["Memorable · NoteKing · Jupyter"]
```

- **[octo-com](https://github.com/octopus-harness/octo-com)** (`com`) — Sub-millisecond Rust CLI (`com get <name>`) and Ratatui TUI studio. Runbooks are plain Markdown files in Git — no databases, no SDKs.
- **[Octopus](https://github.com/octopus-harness/octopus)** — Lightweight agent harness behind the `$$` protocol: one rule in `AGENTS.md` fetches context on demand so sessions stay lean.
- **[Agent Octopus](https://github.com/octopus-harness/agent-octopus)** — Multi-agent research CLI (Pydantic AI + MCP) whose 6 domain specialists map 1:1 to this repo, with `Ctrl+S` / `Ctrl+Y` wired to `$$<domain>_save_research` / `$$<domain>_save_to_notebook`.

## The Runbooks

Each research domain ships a **lookup** command and **two persistence** commands following the [Octopus `$$` runbook spec](https://github.com/octopus-harness/octo-com#-the-octopus--runbook-specification):

| Domain | Category | Find | Save to NoteKing (`Ctrl+S`) | Save to Notebook (`Ctrl+Y`) | MCP |
| --- | --- | --- | --- | --- | --- |
| Mythology | `mythology` | `$$god_find` | `$$god_save_research` | `$$god_save_to_notebook` | [`syncretica-mcp`](https://github.com/project-cinderblock/syncretica-mcp) |
| Astronomy | `astronomy` | `$$astronomer_find` | `$$astronomer_save_research` | `$$astronomer_save_to_notebook` | [`astronomer-mcp`](https://github.com/project-cinderblock/astronomer-mcp) |
| Biology | `biology` | `$$biologist_find` | `$$biologist_save_research` | `$$biologist_save_to_notebook` | [`biologist-mcp`](https://github.com/project-cinderblock/biologist-mcp) |
| Chemistry | `chemistry` | `$$chemist_find` | `$$chemist_save_research` | `$$chemist_save_to_notebook` | [`chemist-mcp`](https://github.com/project-cinderblock/chemist-mcp) |
| Physics | `physics` | `$$physicist_find` | `$$physicist_save_research` | `$$physicist_save_to_notebook` | [`physicist-mcp`](https://github.com/project-cinderblock/physicist-mcp) |
| Geopolitics | `geopolitics` | `$$statesman_find` | `$$statesman_save_research` | `$$statesman_save_to_notebook` | [`statesman-mcp`](https://github.com/project-cinderblock/statesman-mcp) |

Plus **6 shared helpers**: `$$add_research` (ad-hoc notes), `$$readable_summary` / `$$readable_text` (voice-consistent rewrites), `$$content_prompt`, `$$commands`, and `$$help`.

## Anatomy of a Runbook

Every command is a plain Markdown file with a 4-line metadata header, template variables (`{{name}}`), and numbered MCP steps (excerpt from [`chemist_find.md`](chemist_find.md)):

```markdown
Usage: $$chemist_find `<name>`
Args: <name>
Description: Find a molecule or functional group in Chemist by name
Category: chemistry

Find the molecule or functional group "{{name}}" in Chemist, read-only.

1. Keep the original "{{name}}" as the primary candidate. Generate spelling variants only for fallback use...
2. Run these Chemist searches sequentially for the original "{{name}}" only:
   - `tools.chemist.search({ q: "{{name}}", mode: "keyword", target_type: "all", limit: 10 })`
   ...
```

## Quickstart

```bash
# 1. Install com (https://github.com/octopus-harness/octo-com) and point it here
com config set-dir "$PWD"
com list
com            # launch the interactive TUI studio

# 2. Fetch a runbook (or type $$<name> directly in an Octopus harness)
com get chemist_find --name caffeine
com get astronomer_find TRAPPIST-1
```

Global IDs (like NoteKing project IDs or Memorable ruleset IDs) live in `~/.config/octo-com/vars.yml` (`com vars edit`), never hardcoded in prompts.

## Make Them Your Own

- **Edit in the TUI** — `com` supports in-app editing (`e`), quick step-append (`a`), header scaffolding (`n`), fuzzy search (`/`), and `$EDITOR` handoff (`E`).
- **Add a domain** — copy any `*_find` / `*_save_research` / `*_save_to_notebook` trio and register a matching specialist in [Agent Octopus](https://github.com/octopus-harness/agent-octopus#-extending-with-new-specialists--mcps).
- **Swap persistence** — replace NoteKing ([Memorable](https://github.com/project-cinderblock) / [`mcp-notebook`](https://github.com/project-cinderblock/mcp-notebook)) steps with your own tools; only the Markdown text changes.

## Ecosystem

| Repo | Role |
| --- | --- |
| [octo-com](https://github.com/octopus-harness/octo-com) | `com` CLI + TUI runbook engine |
| [Octopus](https://github.com/octopus-harness/octopus) | Agent harness and `$$` command protocol |
| [Agent Octopus](https://github.com/octopus-harness/agent-octopus) | Multi-agent research CLI that runs these runbooks |
| [Project Cinderblock](https://github.com/project-cinderblock) | Domain research platforms & MCP servers behind `*_find` |
