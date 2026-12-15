Usage: $$readable_summary `<text>`
Args: <text>
Description: Rewrite the provided text into a concise, readable summary in the user's voice
Category: text

Tool use is allowed for this command.

1. Retrieve and apply the writing ruleset: follow Memorable MCP via `tools.memorable.memorable_get_memory( id: {{ writing_rules_memory_id }})`.
2. Rewrite "{{text}}" into a concise, readable summary following the writing ruleset, matching the user's voice.
3. Return the summary. Do not modify files unless explicitly asked.
