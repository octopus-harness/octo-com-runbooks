Usage: $$readable_text `<text>`
Args: <text>
Description: Rewrite the provided text into clear, readable prose in the user's voice
Category: text

Tool use is allowed for this command.

1. Retrieve and apply the writing ruleset: follow Memorable MCP via `tools.memorable.memorable_get_memory( id: {{ writing_rules_memory_id }})`.
2. Rewrite "{{text}}" following the writing ruleset, matching the user's voice. Keep the original meaning and detail — rewrite for readability, do not summarize or shorten.
3. Return ONLY the rewritten text. Do not include introductory filler, changelogs, notes on edits, or meta-commentary (such as 'Changes made:'). Do not modify files unless explicitly asked.
