Usage: $$physicist_find `<name>`
Args: <name>
Description: Find a subatomic particle or quantum state in Physicist by name
Category: physics

Find the subatomic particle or quantum state "{{name}}" in Physicist, read-only.

1. Keep the original "{{name}}" as the primary candidate. Generate spelling variants only for fallback use: Greek-letter names vs symbols, particle/flavor synonyms, boson and lepton naming variants, antiparticle/conjugate notation, eigenstate/spin/mass notation, and hyphen, spacing, and case variants.
2. Run these Physicist searches sequentially for the original "{{name}}" only (one at a time; do not run them in parallel):
   - `tools.physicist.search({ q: "{{name}}", mode: "keyword", target_type: "all", limit: 10 })`
   - `tools.physicist.list_subatomic_particles({ q: "{{name}}", limit: 10 })`
   - `tools.physicist.list_quantum_states({ q: "{{name}}", limit: 10 })`
   If any result is an exact name match for "{{name}}" (case-insensitive), skip variant searches and continue to step 3.
   If no exact match is found for the original name, for each generated variant in order run the same three searches sequentially (one at a time; do not run them in parallel), substituting the variant for "{{name}}".
3. Deduplicate and rank candidates (both subatomic particles and quantum states) by name similarity/relevance; fetch full profiles with `tools.physicist.get_subatomic_particle({ id, include_quantum_states: true })` and/or `tools.physicist.get_quantum_state({ id })` to capture particle group/particle context, description, and themes.
4. For the best match, find similarities:
   - `tools.physicist.find_counterparts({ entity_type: "subatomic_particle" | "quantum_state", id, limit: 10 })` for symmetry analogs (optionally filter with `particle_group_id` or `subatomic_particle_id`).
   - `tools.physicist.search({ q: "{{name}} + themes", mode: "semantic", target_type: "all", limit: 10 })` for thematic neighbors.
5. If no name match is found, fall back to `tools.physicist.search({ q: "{{name}}", mode: "semantic", target_type: "all", limit: 10 })` and state that no exact match exists.
6. Reply with the matched particle/quantum state (name, particle group/particle, description, themes) plus a list of similar/counterpart entities, each with a one-line reason. Conclude with a choice of standalone, self-contained actions under '### Recommended Next Steps & Actions' covering counterparts, clustering, snapshots, synthesis reports, monographs, and research persistence. Do not modify local files or the Physicist database.
