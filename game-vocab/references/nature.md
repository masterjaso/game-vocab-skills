# Nature

Test at player height and traversal speed as well as in wide views. Compare placement readability, natural variation, wind coherence, and cost under the highest visible density.

**Browse:** [Foliage materials and motion](#foliage-materials-and-motion) · [Placement, growth and terrain](#placement-growth-and-terrain) · [Rendering budgets and world state](#rendering-budgets-and-world-state)

## Foliage materials and motion

### Foliage translucency

Light transmitted or scattered through thin leaves creates a backlit response.

- **Say this to an AI:** “Make backlit leaves transmit a little light without turning shaded foliage uniformly bright.”
- **Tune / apply:** Use the renderer's supported shading model.
- **Check:** Compare front- and backlit leaves at representative exposure.

### Wind animation (trunk, branch, leaf)

Combines large slow motion with faster local movement. Share wind direction and gust timing where appropriate, and check that the effect stays coherent as instances and LODs change.

- **Say this to an AI:** “Give trunks, branches and leaves a shared wind direction with different amplitudes and rates by scale.”
- **Check:** Record a calm-to-gust transition with near and distant foliage; check that direction is coherent without uniform phase.

### Grass blades

Small blade meshes or cards give grass shape, density, and motion.

- **Say this to an AI:** “Keep grass silhouettes readable near the camera and transition to cheaper coverage at a measured distance.”
- **Tune / apply:** Choose representation and density by viewing distance.
- **Check:** Test silhouettes and overdraw on a route through the densest terrain.

## Placement, growth and terrain

### Procedural scattering

Places vegetation or props using rules and seeded variation.

- **Say this to an AI:** “Scatter props reproducibly by terrain, spacing and exclusion rules, leaving paths and quest interactions clear.”
- **Tune / apply:** Include exclusions, slope, spacing, and density.
- **Check:** Verify deterministic regeneration when required and inspect edges with roads or terrain chunks.

### Biome / ecotope rules

Map conditions such as temperature, moisture, slope, and soil to vegetation and terrain characteristics.

- **Say this to an AI:** “Make transitions between biomes gradual where terrain and climate warrant it; verify plant combinations along the boundary.”
- **Check:** Test both isolated biomes and transitions, including along playable paths.
- **Distinguish:** Biome rules describe what fits an environment; scattering chooses actual placements that satisfy those rules.

### Tree growth models (space colonization, L-systems)

Space colonization grows branches toward sampled attractors. L-systems generate structure from rewriting rules.

- **Say this to an AI:** “Generate tree silhouettes with species constraints, then test repeatability, bend points and asset budget before populating a forest.”
- **Check:** Evaluate variation, recognizable silhouettes, and available control over branching.

### Leaf litter

Fallen leaves or debris connect trees, ground, and seasonal conditions.

- **Say this to an AI:** “Add leaf litter where leaves naturally collect and check repetition, terrain contact and the busiest view.”
- **Check:** Test distribution, wetness response, and overlap with paths. Compare decal, card, or procedural material cost.

### Terrain blending (objects into ground)

Makes the transition between a placed object and surrounding terrain coherent.

- **Say this to an AI:** “Blend boulder bases into terrain without swallowing silhouettes or changing collision.”
- **Tune / apply:** Match colour, normals, and contact shadow under common lighting.
- **Check:** Verify that the resulting silhouette still communicates gameplay information.

### Erosion / hydrology

Erosion changes terrain through processes such as sediment movement. Hydrology describes water flow and accumulation.

- **Say this to an AI:** “Check that erosion and drainage plausibly connect hills, channels and deposition zones along the player route.”
- **Check:** Inspect flow continuity, drainage, water features, and traversability after generation.

## Rendering budgets and world state

### Foliage density / overdraw budget

Balances landscape coverage against GPU work from visible foliage.

- **Say this to an AI:** “Profile the worst foliage view for transparent overdraw and maintain the intended shape while reducing costly overlap.”
- **Check:** Profile layers and density on target hardware and test silhouette after removing or simplifying distant foliage.
- **Distinguish:** Many blades can be cheap by triangle count and costly by overlapping pixel layers; profile both.

### Shared wind and weather parameters

Common inputs coordinate environmental responses across systems such as water, foliage, audio, and wetness.

- **Say this to an AI:** “Drive foliage, rain and water from a common weather state and test a smooth weather transition with each effect visible.”
- **Check:** Check how parameters spread, how quickly they change, and what happens when a zone overrides them.
