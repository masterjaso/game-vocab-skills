# Nature

Test at player height and traversal speed as well as in wide views. Compare placement readability, natural variation, wind coherence, and cost under the highest visible density.

### Foliage translucency

Light transmitted or scattered through thin leaves creates a backlit response. Use the renderer's supported shading model and compare front- and backlit leaves at representative exposure.

### Wind animation (trunk, branch, leaf)

Combines large slow motion with faster local movement. Share wind direction and gust timing where appropriate, and check that the effect stays coherent as instances and LODs change.

### Grass blades

Small blade meshes or cards give grass shape, density, and motion. Choose representation and density by viewing distance. Test silhouettes and overdraw on a route through the densest terrain.

### Procedural scattering

Places vegetation or props using rules and seeded variation. Include exclusions, slope, spacing, and density. Verify deterministic regeneration when required and inspect edges with roads or terrain chunks.

### Biome / ecotope rules

Map conditions such as temperature, moisture, slope, and soil to vegetation and terrain characteristics. Test both isolated biomes and transitions, including along playable paths.

### Tree growth models (space colonization, L-systems)

Space colonization grows branches toward sampled attractors. L-systems generate structure from rewriting rules. Evaluate variation, recognizable silhouettes, and available control over branching.

### Leaf litter

Fallen leaves or debris connect trees, ground, and seasonal conditions. Test distribution, wetness response, and overlap with paths. Compare decal, card, or procedural material cost.

### Terrain blending (objects into ground)

Makes the transition between a placed object and surrounding terrain coherent. Match colour, normals, and contact shadow under common lighting. Verify that the resulting silhouette still communicates gameplay information.

### Erosion / hydrology

Erosion changes terrain through processes such as sediment movement. Hydrology describes water flow and accumulation. Inspect flow continuity, drainage, water features, and traversability after generation.

### Foliage density / overdraw budget

Balances landscape coverage against GPU work from visible foliage. Profile layers and density on target hardware and test silhouette after removing or simplifying distant foliage.

### Shared wind and weather parameters

Common inputs coordinate environmental responses across systems such as water, foliage, audio, and wetness. Check how parameters spread, how quickly they change, and what happens when a zone overrides them.
