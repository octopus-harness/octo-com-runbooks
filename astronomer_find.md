Usage: $$astronomer_find `<name>`
Args: <name>
Description: Find a star system or celestial body in Astronomer by name
Category: astronomy

Find the star system or celestial body "{{name}}" in Astronomer, read-only.

1. Keep the original "{{name}}" as the primary candidate. Generate spelling variants only for fallback use: catalog designations (HD, HIP, GJ/Gliese, Kepler, K2, TOI, TRAPPIST), Bayer Greek-letter plus constellation genitive or abbreviation forms, common names, and numbering/hyphenation/spacing/case variants.
2. Run these searches sequentially for the original "{{name}}" only (one at a time; do not run them in parallel):
   - `tools.astronomer.search({ q: "{{name}}", mode: "keyword", target_type: "all", limit: 10 })`
   - `tools.astronomer.list_star_systems({ q: "{{name}}", limit: 10 })`
   - `tools.astronomer.list_celestial_bodies({ q: "{{name}}", limit: 10 })`
   If any result is an exact name match for "{{name}}" (case-insensitive), skip variant searches and continue to step 3.
   If no exact match is found for the original name, for each generated variant in order run the same three searches sequentially (one at a time; do not run them in parallel), substituting the variant for "{{name}}".
3. Deduplicate and rank candidates (star systems and celestial bodies) by relevance; fetch full profiles with `tools.astronomer.get_star_system({ id, include_celestial_bodies: true })` and/or `tools.astronomer.get_celestial_body({ id })` for cosmic structure/system context, description, and themes.
4. For the best match, find similarities:
   - `tools.astronomer.find_counterparts({ entity_type: "star_system" | "celestial_body", id, limit: 10 })` for vector neighbors (optionally filtered by `cosmic_structure_id` or `star_system_id`).
   - `tools.astronomer.search({ q: "{{name}} + themes", mode: "semantic", target_type: "all", limit: 10 })` for thematic neighbors.
5. If no name match is found, fall back to `tools.astronomer.search({ q: "{{name}}", mode: "semantic", target_type: "all", limit: 10 })` and state that no exact match exists.
6. Reply with the matched entity (name, cosmic structure/system, description, themes) plus similar/counterpart entities, each with a one-line reason. Conclude under '### Recommended Next Steps & Actions' with standalone, self-contained actions: counterparts, clustering, snapshots, synthesis reports, monographs, research persistence. Do not modify local files or the Astronomer database.
