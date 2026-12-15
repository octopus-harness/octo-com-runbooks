Usage: $$god_find `<name>`
Args: <name>
Description: Find a god/goddess in Syncretica by name
Category: mythology

Find the god/goddess "{{name}}" in Syncretica, read-only.

1. Keep the original "{{name}}" as the primary candidate. Generate spelling variants only for fallback use: common transliteration swaps (k/c/q, ph/f, i/y/j, ou/u, ae/e, doubled consonants), Greek/Latin endings (-us/-os/-a/-e), and plausible masculine/feminine forms.
2. Run these Syncretica searches sequentially for the original "{{name}}" only (one at a time; do not run them in parallel):
   - `tools.syncretica.search({ q: "{{name}}", mode: "keyword", target_type: "all", limit: 10 })`
   - `tools.syncretica.list_gods({ q: "{{name}}", limit: 10 })`
   - `tools.syncretica.list_myths({ q: "{{name}}", limit: 10 })`
   If any result is an exact name match for "{{name}}" (case-insensitive), skip variant searches and continue to step 3.
   If no exact match is found for the original name, for each generated variant in order run the same three searches sequentially (one at a time; do not run them in parallel), substituting the variant for "{{name}}".
3. Deduplicate and rank candidates (both gods and myths) by name similarity/relevance; fetch full profiles with `tools.syncretica.get_god({ id })` and/or `tools.syncretica.get_myth({ id })`.
4. For the best match, find similarities:
   - `tools.syncretica.find_counterparts({ entity_type: "god" | "myth", id, limit: 10 })` for cross-pantheon vector neighbors.
   - `tools.syncretica.search({ q: "{{name}} + themes", mode: "semantic", target_type: "all", limit: 10 })` for thematic neighbors.
5. If no name match is found, fall back to a broad semantic search and state that no exact match exists.
6. Reply with the matched deity/myth (name, pantheon, description, themes) plus a list of similar/counterpart entities, each with a one-line reason. Conclude with a choice of standalone, self-contained actions under '### Recommended Next Steps & Actions' covering counterparts, clustering, snapshots, synthesis reports, monographs, and research persistence. Do not modify local files or the Syncretica database.
