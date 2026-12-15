Usage: $$biologist_find `<name>`
Args: <name>
Description: Find a species or organism in Biologist by name
Category: biology

Find the species or organism "{{name}}" in Biologist, read-only.

1. Keep the original "{{name}}" as the primary candidate. Generate spelling variants only for fallback use: scientific binomial capitalization/spacing, taxonomic synonyms, common names, subspecies and variety markers (ssp., subsp., var.), family/subfamily endings (-idae/-inae), and epithet spelling variants.
2. Run these Biologist searches sequentially for the original "{{name}}" only (one at a time; do not run them in parallel):
   - `tools.biologist.search({ q: "{{name}}", mode: "keyword", target_type: "all", limit: 10 })`
   - `tools.biologist.list_species({ q: "{{name}}", limit: 10 })`
   - `tools.biologist.list_organisms({ q: "{{name}}", limit: 10 })`
   If any result is an exact name match for "{{name}}" (case-insensitive), skip variant searches and continue to step 3.
   If no exact match is found for the original name, for each generated variant in order run the same three searches sequentially (one at a time; do not run them in parallel), substituting the variant for "{{name}}".
3. Deduplicate and rank candidates (both species and organisms) by name similarity/relevance; fetch full profiles with `tools.biologist.get_species({ id, include_organisms: true })` and/or `tools.biologist.get_organism({ id })` to capture biome/species context, description, and themes.
4. For the best match, find similarities:
   - `tools.biologist.find_counterparts({ entity_type: "species" | "organism", id, limit: 10 })` for ecological counterparts and convergent analogs (optionally narrow with `threshold`).
   - `tools.biologist.search({ q: "{{name}} + themes", mode: "semantic", target_type: "all", limit: 10 })` for thematic neighbors.
5. If no name match is found, fall back to `tools.biologist.search({ q: "{{name}}", mode: "semantic", target_type: "all", limit: 10 })` and state that no exact match exists.
6. Reply with the matched species/organism (name, biome/species, description, themes) plus a list of similar/counterpart entities, each with a one-line reason. Conclude with a choice of standalone, self-contained actions under '### Recommended Next Steps & Actions' covering counterparts, clustering, snapshots, synthesis reports, monographs, and research persistence. Do not modify local files or the Biologist database.
