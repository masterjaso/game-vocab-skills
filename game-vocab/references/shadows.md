# Shadows

Reproduce the artifact at a fixed camera and light, then check scene scale, caster geometry, distance, and the active technique. Test any bias or quality change on thin and moving geometry.

**Browse:** [Shadow techniques](#shadow-techniques) · [Common artifacts and contact](#common-artifacts-and-contact) · [Ambient occlusion and distance budgets](#ambient-occlusion-and-distance-budgets)

## Shadow techniques

### Shadow maps

Record depth from a light for visibility comparisons during shading.

- **Say this to an AI:** “Compare shadow-map resolution from the gameplay camera and tune it only after separating aliasing from bias artifacts.”
- **Check:** Check coverage, texel resolution, and update cost per light. Inspect motion and grazing angles for aliasing.

### Cascaded shadow maps

Split a camera view into distance ranges and allocate directional-light shadow maps per range.

- **Say this to an AI:** “Keep nearby sun shadows sharp while hiding cascade boundaries along the normal camera route.”
- **Tune / apply:** Tune split distances and blending.
- **Check:** Move the gameplay camera through each cascade boundary and compare apparent sharpness, popping, and GPU cost.

### Virtual shadow maps

Page high-resolution shadow-map tiles on demand.

- **Say this to an AI:** “Measure page use and update cost for virtual shadow maps in the densest moving scene.”
- **Check:** Profile page allocation, invalidation, and dynamic geometry on a supported renderer.
- **Reference:** [Epic's virtual shadow map documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine)

### Ray-traced shadows

Estimate visibility by tracing rays toward light samples. Area-source sampling can produce soft penumbrae.

- **Say this to an AI:** “Compare ray-traced contact and soft shadows with the raster fallback at the same camera and light settings.”
- **Check:** Check sample count, denoising, light geometry, and costs on the available hardware path.

## Common artifacts and contact

### PCF / PCSS soft shadows

Percentage-closer filtering averages shadow comparisons within a kernel. Percentage-closer soft shadows use blocker search to vary filter width with the receiver-blocker-light geometry.

- **Say this to an AI:** “Tune filtering for a softer penumbra and check the result close to and far from the caster.”
- **Check:** Test penumbra growth and cost on the chosen light type.
- **Distinguish:** PCF filters comparisons; PCSS uses estimated blocker distance to vary penumbra size.

### Contact shadows

Add detail near surfaces that nearly touch, for instance with a short screen-space depth trace.

- **Say this to an AI:** “Ground objects with restrained short-range contact shadows and watch for halos, missing screen-edge data and overlap with primary shadows.”
- **Check:** Verify contact edges, thin casters, screen-edge limitations, and how the effect blends with the wider shadow.

### Shadow bias / acne / peter-panning

Insufficient bias can cause false self-shadow patterns called acne. Excessive bias can make a shadow detach from its caster, often called peter-panning.

- **Say this to an AI:** “Restore contact on thin casters without reintroducing self-shadow acne; compare bias settings at matched scale.”
- **Check:** Compare depth and normal bias using the thinnest important geometry and representative angles.
- **Distinguish:** Acne appears on a surface that incorrectly shadows itself; peter-panning appears as a contact shadow detached by excessive bias.

## Ambient occlusion and distance budgets

### Ambient occlusion (SSAO / GTAO / RTAO)

Approximates accessibility to diffuse ambient light. SSAO and GTAO use screen data, with GTAO denoting a particular family of approximations. RTAO evaluates occlusion with rays.

- **Say this to an AI:** “Add restrained local occlusion to make creases read, then check halos and motion stability.”
- **Check:** Check distance, strength, and artifacts near screen edges.
- **Distinguish:** Ambient occlusion attenuates ambient contribution in occluded areas; it is not an authoritative direct-light shadow.

### Specular occlusion

Attenuates reflected specular light that should be blocked by local geometry.

- **Say this to an AI:** “Reduce reflective lighting leaking into sheltered creases separately from the diffuse occlusion layer.”
- **Check:** Test viewing angle and roughness independently from diffuse occlusion, especially around glossy crevices.

### Bent normals

Encode an average unoccluded direction for incoming ambient light on a surface.

- **Say this to an AI:** “Visualize the preferred unoccluded direction before using bent normals to steer ambient lighting.”
- **Tune / apply:** Use only where the lighting pipeline consumes the data.
- **Check:** Rotate the ambient environment in a test nook; check that the bent normal directs contribution toward the opening without edge halos.

### Capsule shadows (characters)

Approximate character shadows with simple capsule proxies.

- **Say this to an AI:** “Ground characters with an affordable capsule contact shadow and test stairs, multiple lights and animation extremes.”
- **Check:** Compare proxy fit, motion, and softness against character poses and the intended distance range.

### Shadow distance / fade

Defines where shadows stop contributing and how they transition out.

- **Say this to an AI:** “Make the distant shadow cutoff a gradual fade and check movement at the transition.”
- **Check:** Check moving through the fade, camera cuts, and consistency across quality tiers.

### Shadow caster budget (omni/spot)

Sets how many shadowed lights or casters the frame can afford.

- **Say this to an AI:** “Measure which local lights actually need dynamic casters before enforcing a scene-wide shadow budget.”
- **Check:** Measure shadow-pass cost and choose priorities by player visibility and importance. Check what happens when the budget is exceeded.
