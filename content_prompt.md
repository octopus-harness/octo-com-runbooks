Usage: $$content_prompt
Args: -
Description: Pull todos from `content-ideas`, pick one, and draft an article prompt.
Category: content

Tool use is allowed for this command.

1. Use `doer` MCP to locate the todo list with id {{content_ideas_list_id}} and fetch its current todo items.
2. Present the fetched items as a numbered list and ask the user which single item to work on. Use the `question` tool if available; otherwise ask directly in the reply and wait for their choice.
3. Once the user selects an item, produce a ready-to-use **article prompt** for that idea. The prompt should only include:
   - Article Title
   - Suggested outline (3 to 6 sections with brief bullet points)
4. Retrieve the prompt template from Devbook MCP (id {{article_generation_prompt_template_id}}), replace the `{article title}` and `{article bullet points}` with the article title and suggested outline. DO NOT MODIFY THE PROMPT IN DEVBOOK MCP. Instead return the merged content to the user.
