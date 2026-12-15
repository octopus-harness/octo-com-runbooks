Usage: $$chemist_save_to_notebook
Args: -
Description: Summarize the current chat about a molecule or functional group and save to a new Jupyter notebook.
Category: chemistry

Tool use is allowed for this command.

1. Derive the name of the molecule/functional group most prominently discussed in the current conversation from the chat context; do not ask the user.
2. Retrieve the writing ruleset via `tools.memorable.memorable_get_memory(id: {{writing_rules_memory_id}})`.
3. Summarize the chat about that entity into a concise Markdown research note — key findings, related molecules/groups, themes, and open questions — following that ruleset and the user's voice. Do not show the summary for approval; proceed to save.
4. Pick a current local timestamp formatted as `YYYYMMDD-HHMMSS`. Create a new Jupyter notebook in the root via `tools.jupyter.use_notebook(notebook_path: "Chemist Research — <derived name> — <timestamp>.ipynb", mode: "create")`.
5. Format the note inline (no subagent) into multiple Markdown cells and insert them in order with `tools.jupyter.insert_cell(cell_index: -1, cell_type: "markdown", cell_source: ...)`. Use these cells (omit a section only if there is genuinely nothing to say): (1) `# Chemist Research — <derived name>` plus a one-line context/date line; (2) `## Key Findings`; (3) `## Related Molecules/Groups`; (4) `## Themes`; (5) `## Open Questions`.
6. Reply with a one-line confirmation including the derived name and the notebook path/name. Do not modify any local files.
