# octo-com-runbooks

**Example [octo-com](https://github.com/octopus-harness/octo-com) runbooks** — reusable `$$<command>` Markdown prompts for AI agents and human engineers.

These are sample commands built for the Octopus ecosystem:

- **[octo-com](https://github.com/octopus-harness/octo-com)** (`com`) — the zero-bloat runbook engine: a sub-millisecond Rust CLI for agents (`com get <name>`) plus a keyboard-driven Ratatui TUI studio for humans. Runbooks are just Markdown files in Git — no databases, no SDKs.
- **[Octopus](https://github.com/octopus-harness/octopus)** — the lightweight agent harness that popularized the `$$` protocol: one rule in `AGENTS.md` — when a message starts with `$$name`, run `com get name`. Context is fetched on demand and never bloats the session.
- **[Agent Octopus](https://github.com/octopus-harness/agent-octopus)** — a multi-agent research CLI (Pydantic AI + MCP) that consumes runbooks like these. Its 6 domain specialists match the categories in this repo 1:1, and its `Ctrl+S` / `Ctrl+Y` shortcuts resolve to `$$<domain>_save_research` / `$$<domain>_save_to_notebook`.

## The Runbooks

Each research domain ships three runbooks — a lookup command and two persistence commands — following the [Octopus `$$` runbook spec](https://github.com/octopus-harness/octo-com#-the-octopus--runbook-specification):

| Domain | Category | Find | Save to NoteKing (`Ctrl+S`) | Save to Notebook (`Ctrl+Y`) | MCP |
| --- | --- | --- | --- | --- | --- |
| Mythology | `mythology` | `$$god_find` | `$$god_save_research` | `$$god_save_to_notebook` | Syncretica |
| Astronomy | `astronomy` | `$$astronomer_find` | `$$astronomer_save_research` | `$$astronomer_save_to_notebook` | Astronomer |
| Biology | `biology` | `$$biologist_find` | `$$biologist_save_research` | `$$biologist_save_to_notebook` | Biologist |
| Chemistry | `chemistry` | `$$chemist_find` | `$$chemist_save_research` | `$$chemist_save_to_notebook` | Chemist |
| Physics | `physics` | `$$physicist_find` | `$$physicist_save_research` | `$$physicist_save_to_notebook` | Physicist |
| Geopolitics | `geopolitics` | `$$statesman_find` | `$$statesman_save_research` | `$$statesman_save_to_notebook` | Statesman |

Plus shared helpers: `$$add_research` (ad-hoc notes), `$$readable_summary` / `$$readable_text` (voice-consistent rewrites), `$$content_prompt`, `$$commands`, and `$$help`.

## MCP Integrations & Project Cinderblock

The runbooks reference **9 MCP servers**, and **6 of them are [Project Cinderblock](https://github.com/project-cinderblock) MCPs** — one per domain specialist, matching Agent Octopus's architecture exactly:

- **Project Cinderblock (6):** [`syncretica-mcp`](https://github.com/project-cinderblock/syncretica-mcp), [`astronomer-mcp`](https://github.com/project-cinderblock/astronomer-mcp), [`biologist-mcp`](https://github.com/project-cinderblock/biologist-mcp), [`chemist-mcp`](https://github.com/project-cinderblock/chemist-mcp), [`physicist-mcp`](https://github.com/project-cinderblock/physicist-mcp), [`statesman-mcp`](https://github.com/project-cinderblock/statesman-mcp). Each `$$<domain>_find` runbook drives its server's keyword/semantic search, entity profiles, counterparts, and thematic neighbors.
- **Ecosystem (3):** **Memorable** (persistent writing rulesets used by every save command), **NoteKing** (structured research notes), and **Jupyter** ([`mcp-notebook`](https://github.com/project-cinderblock/mcp-notebook) server for notebook export).

## Template Variables

The runbooks never hardcode IDs. They read global variables from `~/.config/octo-com/vars.yml`:

```bash
com vars        # view active variables
com vars edit   # open in $EDITOR
```

```yaml
research_project_id: 3        # NoteKing project for saved notes
writing_rules_memory_id: 5    # Memorable ruleset id for voice-consistent prose
```

## Quickstart

```bash
# Install com (see https://github.com/octopus-harness/octo-com)
# then point it at a commands directory and browse:
com config set-dir "$PWD"
com list
com            # launch the TUI studio

# Retrieve a runbook for an agent session (or just type $$<name> in an Octopus-style harness)
com get chemist_find --name caffeine
com get astronomer_find TRAPPIST-1
```

## Make Them Your Own

These runbooks are **examples — customize them**:

- **Edit in the TUI** — `com` gives you in-app editing (`e`), quick step-append (`a`), header scaffolding for new commands (`n`), live fuzzy search (`/`), and `$EDITOR` handoff (`E`).
- **Author new commands** — `com add my_command --category <cat> --args "[arg]" --desc "..."` scaffolds a valid 4-line header; keep the numbered-steps style.
- **Add a new domain** — copy the `*_find` / `*_save_research` / `*_save_to_notebook` trio for a new MCP server, and register a matching specialist in [Agent Octopus](https://github.com/octopus-harness/agent-octopus#-extending-with-new-specialists--mcps) (MCP config + specialist definition + category mapping).
- **Swap the persistence layer** — replace NoteKing/Jupyter calls with whatever system your team uses; only the step text changes.
- **Share across machines** — the whole library is plain Git: commit, diff, and PR your prompts like any other code.

## Ecosystem Links

| Repo | Role |
| --- | --- |
| [octo-com](https://github.com/octopus-harness/octo-com) | `com` CLI + TUI runbook engine (this repo's format) |
| [Octopus](https://github.com/octopus-harness/octopus) | Agent harness and `$$` command protocol |
| [Agent Octopus](https://github.com/octopus-harness/agent-octopus) | Multi-agent research CLI that runs these runbooks |
| [Project Cinderblock](https://github.com/project-cinderblock) | Domain research platforms & MCP servers behind the `*_find` commands |
