Usage: $$statesman_find `<name>`
Args: <name>
Description: Find a country or city in Statesman by name
Category: geopolitics

Find the country or city "{{name}}" in Statesman, read-only.

1. Keep the original "{{name}}" as the primary candidate. Generate spelling variants only for fallback use: transliteration/diacritic changes, endonyms and historical/colonial exonyms, country suffix swaps (-ia/-land/-stan), and abbreviated or punctuation-stripped forms (e.g. "U.S." / "US", "St." / "Saint").
2. Run these Statesman searches sequentially for the original "{{name}}" only (one at a time; do not run them in parallel):
   - `tools.statesman.search({ q: "{{name}}", mode: "keyword", target_type: "all", limit: 10 })`
   - `tools.statesman.list_countries({ q: "{{name}}", limit: 10 })`
   - `tools.statesman.list_cities({ q: "{{name}}", limit: 10 })`
   If any result is an exact name match for "{{name}}" (case-insensitive), skip variant searches and continue to step 3.
   If no exact match is found for the original name, for each generated variant in order run the same three searches sequentially (one at a time; do not run them in parallel), substituting the variant for "{{name}}".
3. Deduplicate and rank candidates (both countries and cities) by name similarity/relevance; fetch full profiles with `tools.statesman.get_country({ id, include_cities: true })` and/or `tools.statesman.get_city({ id })` to capture continent/country context, description, and themes.
4. For the best match, find similarities:
   - `tools.statesman.find_counterparts({ entity_type: "country" | "city", id, limit: 10 })` for vector neighbors across continents (optionally filter with `continent_id` or `country_id`).
   - `tools.statesman.search({ q: "{{name}} + themes", mode: "semantic", target_type: "all", limit: 10 })` for thematic neighbors.
5. If no name match is found, fall back to `tools.statesman.search({ q: "{{name}}", mode: "semantic", target_type: "all", limit: 10 })` and state that no exact match exists.
6. Reply with the matched country/city (name, continent/country, description, themes) plus a list of similar/counterpart entities, each with a one-line reason. Conclude with a choice of standalone, self-contained actions under '### Recommended Next Steps & Actions' covering counterparts, clustering, snapshots, synthesis reports, monographs, and research persistence. Do not modify local files or the Statesman database.
