Usage: $$chemist_find `<name>`
Args: <name>
Description: Find a molecule or functional group in Chemist by name
Category: chemistry

Find the molecule or functional group "{{name}}" in Chemist, read-only.

1. Keep the original "{{name}}" as the primary candidate. Generate spelling variants only for fallback use: IUPAC vs trivial/common names, molecular formulas, isomer and stereochemistry prefixes (cis/trans, E/Z, R/S, o-/m-/p-), salt/ion forms, functional-group synonyms, and hyphen, spacing, and case variants.
2. Run these Chemist searches sequentially for the original "{{name}}" only (one at a time; do not run them in parallel):
   - `tools.chemist.search({ q: "{{name}}", mode: "keyword", target_type: "all", limit: 10 })`
   - `tools.chemist.list_molecules({ q: "{{name}}", limit: 10 })`
   - `tools.chemist.list_functional_groups({ q: "{{name}}", limit: 10 })`
   If any result is an exact name match for "{{name}}" (case-insensitive), skip variant searches and continue to step 3.
   If no exact match is found for the original name, for each generated variant in order run the same three searches sequentially (one at a time; do not run them in parallel), substituting the variant for "{{name}}".
3. Deduplicate and rank candidates (both molecules and functional groups) by name similarity/relevance; fetch full profiles with `tools.chemist.get_molecule({ id, include_functional_groups: true })` and/or `tools.chemist.get_functional_group({ id })` to capture chemical class/molecule context, description, and themes.
4. For the best match, find similarities:
   - `tools.chemist.find_counterparts({ entity_type: "molecule" | "functional_group", id, limit: 10 })` for bioisosteric analogs (optionally filter with `chemical_class_id` or `molecule_id`).
   - `tools.chemist.search({ q: "{{name}} + themes", mode: "semantic", target_type: "all", limit: 10 })` for thematic neighbors.
5. If no name match is found, fall back to `tools.chemist.search({ q: "{{name}}", mode: "semantic", target_type: "all", limit: 10 })` and state that no exact match exists.
6. Reply with the matched molecule/functional group (name, chemical class/molecule, description, themes) plus a list of similar/counterpart entities, each with a one-line reason. Conclude with a choice of standalone, self-contained actions under '### Recommended Next Steps & Actions' covering counterparts, clustering, snapshots, synthesis reports, monographs, and research persistence. Do not modify local files or the Chemist database.
