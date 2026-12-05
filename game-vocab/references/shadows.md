# Shadows

Reproduce the artifact at a fixed camera and light, then check scene scale, caster geometry, distance, and the active technique. Test any bias or quality change on thin and moving geometry.

### Shadow maps

Record depth from a light for visibility comparisons during shading. Check coverage, texel resolution, and update cost per light. Inspect motion and grazing angles for aliasing.

### Cascaded shadow maps

Split a camera view into distance ranges and allocate directional-light shadow maps per range. Tune split distances and blending, then test camera motion across boundaries.

### Virtual shadow maps

Page high-resolution shadow-map tiles on demand. Profile page allocation, invalidation, and dynamic geometry on a supported renderer. [Epic's virtual shadow map documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine)

### Ray-traced shadows

Estimate visibility by tracing rays toward light samples. Area-source sampling can produce soft penumbrae. Check sample count, denoising, light geometry, and costs on the available hardware path.

### PCF / PCSS soft shadows

Percentage-closer filtering averages shadow comparisons within a kernel. Percentage-closer soft shadows use blocker search to vary filter width with the receiver-blocker-light geometry. Test penumbra growth and cost on the chosen light type.

### Contact shadows

Add detail near surfaces that nearly touch, for instance with a short screen-space depth trace. Verify contact edges, thin casters, screen-edge limitations, and how the effect blends with the wider shadow.

### Shadow bias / acne / peter-panning

Insufficient bias can cause false self-shadow patterns called acne. Excessive bias can make a shadow detach from its caster, often called peter-panning. Compare depth and normal bias using the thinnest important geometry and representative angles.

### Ambient occlusion (SSAO / GTAO / RTAO)

Approximates accessibility to diffuse ambient light. SSAO and GTAO use screen data, with GTAO denoting a particular family of approximations. RTAO evaluates occlusion with rays. Check distance, strength, and artifacts near screen edges.

### Specular occlusion

Attenuates reflected specular light that should be blocked by local geometry. Test viewing angle and roughness independently from diffuse occlusion, especially around glossy crevices.

### Bent normals

Encode an average unoccluded direction for incoming ambient light on a surface. Use only where the lighting pipeline consumes the data and check shading around occluded edges.

### Capsule shadows (characters)

Approximate character shadows with simple capsule proxies. Compare proxy fit, motion, and softness against character poses and the intended distance range.

### Shadow distance / fade

Defines where shadows stop contributing and how they transition out. Check moving through the fade, camera cuts, and consistency across quality tiers.

### Shadow caster budget (omni/spot)

Sets how many shadowed lights or casters the frame can afford. Measure shadow-pass cost and choose priorities by player visibility and importance. Check what happens when the budget is exceeded.
