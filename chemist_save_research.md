Usage: $$chemist_save_research
Args: -
Description: Summarize the current chat about a molecule or functional group and save to research project.
Category: chemistry

Tool use is allowed for this command.

1. Derive the name of the molecule/functional group most prominently discussed in the current conversation from the chat context; do not ask the user.
2. Retrieve the writing ruleset via `tools.memorable.memorable_get_memory(id: {{writing_rules_memory_id}})`.
3. Summarize the chat about that entity into a concise Markdown research note — key findings, related molecules/groups, themes, and open questions — following that ruleset and the user's voice. Do not show the summary for approval; proceed to save.
4. Create the note with `tools.noteking.noteking_create_note(title: "Chemist Research — <derived name>", body: <summary>, project_id: {{research_project_id}})`.
5. Reply with a one-line confirmation including the derived name, the new note's id, and its title. Do not modify any local files.
