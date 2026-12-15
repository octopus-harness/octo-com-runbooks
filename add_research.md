Usage: $$add_research `<text>`
Args: <text>
Description: Save the provided text as a new note in Research Project
Category: research

Tool use is allowed for this command.

1. Derive a short title from "{{text}}" (first line, truncated to ~60 characters; fall back to `Research note` if empty).
2. Create the note via `tools.noteking.noteking_create_note({ title, body: {{text}}, project_id: {{research_project_id}} })`.
3. Reply with a one-line confirmation including the new note's id and title. Do not modify any local files.
