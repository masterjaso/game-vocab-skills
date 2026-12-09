# Lighting

Identify which contribution is wrong before tuning. Compare direct lighting, indirect lighting, reflection, emission, exposure, and the display transform under a fixed camera. Verify engine and platform support before choosing a technique.

**Browse:** [Lighting and color foundations](#lighting-and-color-foundations) · [Tracing and indirect light](#tracing-and-indirect-light) · [Sampling and probes](#sampling-and-probes) · [Lights, environments and baking](#lights-environments-and-baking)

## Lighting and color foundations

### PBR (physically based rendering)

Uses material and light models grounded in physical behavior, with parameters such as base colour, roughness, and index of refraction.

- **Say this to an AI:** “Check whether the material or incoming light causes the mismatch by comparing it under a neutral calibrated environment.”
- **Check:** Check material channels and lighting under several environments before compensating in grading.

### Linear colour space

Lighting and blending operate on values proportional to light intensity. Decode colour textures to linear where required and import numeric maps such as normals or roughness as data.

- **Say this to an AI:** “Verify textures are decoded into linear light for shading and are converted once for the display.”
- **Check:** Check the output transform and avoid decoding or encoding twice.

### HDR rendering

Preserves a wider range of scene intensities than the display-ready range.

- **Say this to an AI:** “Keep bright highlights through the lighting pipeline and verify the intended tone mapping on SDR and HDR outputs.”
- **Tune / apply:** Distinguish internal HDR rendering, tone mapping, and HDR display output.
- **Check:** Validate the display path on the target platform and compare a controlled SDR capture.
- **Distinguish:** An HDR intermediate buffer is not proof of HDR presentation. Check the display path separately.

### Global illumination (GI)

Accounts for illumination arriving indirectly after interacting with other surfaces.

- **Say this to an AI:** “Compare indirect bounce with direct lighting held fixed; identify what contribution makes the interior look flat.”
- **Tune / apply:** Select a baked, dynamic, or hybrid solution based on which lights and geometry change.
- **Check:** Check color bleed, off-screen contributors, and GPU cost.
- **Distinguish:** Direct lighting comes straight from a source; in a game settings menu, GI usually refers to bounced light. Raising a flat ambient term does not reproduce that bounce.

### Multi-bounce GI

Includes additional indirect light interactions.

- **Say this to an AI:** “Show what a second diffuse bounce adds behind the doorway and compare it with the single-bounce cost.”
- **Check:** Compare appearance and convergence as the bounce budget changes. Test bright enclosed areas where light can bounce repeatedly.

## Tracing and indirect light

### Path tracing

Estimates light transport by sampling paths through a scene. It can run offline or in real time with appropriate sampling and reconstruction. Judge noise, bias, and cost from the implementation and settings.

- **Say this to an AI:** “Use a path-traced reference for the room, matching exposure and materials before comparing the real-time result.”
- **Check:** Converge a small reference scene far enough to distinguish bias from noise; keep exposure, geometry and materials fixed for a fair comparison.
- **Distinguish:** Ray tracing is a technique for querying intersections; path tracing uses such queries to estimate transport along sampled paths.
- **Reference:** [Physically Based Rendering on path tracing](https://pbr-book.org/4ed/Light_Transport_I_Surface_Reflection/Path_Tracing)

### Ray tracing (hardware ray queries)

Finds intersections and visibility along rays. GPU ray queries can be issued inline in supported shaders, while dedicated ray-tracing pipelines use their own shader stages.

- **Say this to an AI:** “Identify which ray-traced effect we actually need and compare its nearest supported fallback on target hardware.”
- **Check:** Check acceleration-structure cost and feature availability independently of ray count.
- **Reference:** [Khronos Vulkan ray-tracing guide](https://docs.vulkan.org/guide/latest/extensions/ray_tracing.html)

### BVH / BLAS / TLAS

A bounding volume hierarchy organizes primitives for efficient traversal. In common APIs, bottom-level acceleration structures contain geometry and a top-level structure references instances.

- **Say this to an AI:** “Measure geometry acceleration-structure build and update time separately for static versus skinned objects.”
- **Check:** Test build or update cost as geometry and instance transforms change.

### Radiance cache / irradiance cache

A radiance cache can retain direction-dependent light. Irradiance is incident light integrated over directions for a receiving orientation. Identify what the implementation stores and test invalidation, interpolation, and leaks when lights move.

- **Say this to an AI:** “Evaluate whether caching indirect lighting causes leaks or lag when a light or door moves.”
- **Check:** Move an occluder or light through a fixed scene; compare response lag and leaks against the same view without reuse.

### DDGI (dynamic diffuse GI probes)

Estimates diffuse indirect lighting using spatial probes updated from traced rays. Probe layout, visibility handling, and temporal blending affect stability.

- **Say this to an AI:** “Test dynamic diffuse probes near walls and doorways and compare update lag, leakage and coverage.”
- **Check:** Check response to changing lights and leaking between nearby rooms.

### Surfels

Small oriented surface elements can represent geometry or cache shading information.

- **Say this to an AI:** “Check if surface samples adequately cover thin and newly visible geometry before increasing the sample budget.”
- **Check:** Assess coverage, update cost, and behavior on thin surfaces and at disocclusion.

### Voxel GI

Represents the scene or light in a 3D grid to approximate indirect illumination. Grid extent and resolution trade memory and leaking against detail.

- **Say this to an AI:** “Compare voxel GI leakage and detail at door frames as the occupied volume and cell size change.”
- **Check:** Check the chosen implementation's bake and update requirements for dynamic content.

### Screen-space GI (SSGI)

Estimates indirect lighting using visible buffers.

- **Say this to an AI:** “Check how much indirect light disappears at screen edges and reveal transitions before choosing screen-space GI.”
- **Tune / apply:** Choose a fallback for lighting outside the available data.
- **Check:** Test around screen edges, occluders, camera cuts, and off-screen contributors.

## Sampling and probes

### ReSTIR (DI / GI)

Uses reservoir resampling and candidate reuse to improve sampling efficiency. The DI variants target direct lighting, while GI variants reuse samples for indirect lighting.

- **Say this to an AI:** “Compare reservoir reuse at equal frame cost, including moving lights and newly revealed pixels.”
- **Check:** Evaluate stability across motion, changes in visibility, and low sample counts.

### Importance sampling

Samples using a distribution that favors likely contributors and weights samples consistently with their probabilities.

- **Say this to an AI:** “Bias samples toward important lighting contributions and compare noise with a fixed sample budget.”
- **Check:** Compare variance for the same sample budget and check that relevant paths retain coverage.

### Next-event estimation

Explicitly samples a light from a path vertex and evaluates visibility and contribution. It can be combined with BSDF sampling using multiple importance sampling.

- **Say this to an AI:** “Explicitly sample important lights at a bounce and compare variance without double-counting combined techniques.”
- **Check:** Check sample weights and behavior with small bright emitters.

### Russian roulette

Randomly terminates some light paths and compensates surviving weights to preserve the estimator's expectation.

- **Say this to an AI:** “Terminate low-contribution paths probabilistically without biasing the reference; compare noise at matched work.”
- **Tune / apply:** Choose survival probabilities from the rendering method. A hard bounce limit is a separate source of truncation.
- **Check:** Compare image noise and time against a longer-path reference at matched exposure and output size; confirm the mean does not drift.

### Light probes / reflection probes

Light probes commonly approximate indirect diffuse illumination at points. Reflection probes sample the environment for specular response.

- **Say this to an AI:** “Decide whether we need diffuse lighting probes or glossy reflection probes and verify placement near room boundaries.”
- **Check:** Check placement, interpolation, and visibility boundaries separately for each purpose.
- **Distinguish:** Diffuse probes estimate incoming indirect lighting; reflection probes support direction-sensitive specular appearance.

## Lights, environments and baking

### Image-based lighting (IBL)

Uses an environment image to drive diffuse and specular lighting.

- **Say this to an AI:** “Use a consistent HDR environment for material previews and compare diffuse and specular response under rotation.”
- **Check:** Verify scene-linear inputs, orientation, intensity, and roughness filtering under reference materials.

### Area lights

Represent emitters with extent, such as a rectangle or disc. Size influences highlight shape and shadow softness when the implementation supports them.

- **Say this to an AI:** “Use a source with visible extent and compare its highlight and penumbra against the point-light approximation.”
- **Check:** Check their effect separately from intensity and camera exposure.

### Photometric lights / IES profiles

Photometric units describe quantities such as luminous flux, intensity, and illuminance. IES distribution data describes a fixture's directional emission.

- **Say this to an AI:** “Use the intended luminaire's IES distribution and compare the wall pattern and calibrated intensity without retuning exposure.”
- **Check:** Verify the assigned units, scene scale, and orientation.

### Light clustering / tiled lighting

Assigns lights to image tiles or view-volume clusters so shading considers fewer relevant lights.

- **Say this to an AI:** “Profile local-light clustering in a dense overlap area; check count limits and transparent materials.”
- **Check:** Test scenes with many overlapping lights and inspect limits, assignment cost, and visible popping.

### Emissive surfaces

A material emits light in shading. Bloom represents a display-space glow, while illumination of nearby objects depends on the GI or baking method.

- **Say this to an AI:** “Use the panel's emissive appearance separately from any light it casts, and verify which pipeline supports the latter.”
- **Check:** Check bright values under target exposure and verify intended indirect contribution separately.
- **Distinguish:** A visible emissive material can bloom even if the scene pipeline does not use it to light its neighbors.

### Caustics

Concentrated light patterns caused by reflection or refraction.

- **Say this to an AI:** “Decide whether concentrated light through water is needed and compare a plausible approximation with its baseline cost.”
- **Tune / apply:** Choose between physically modeled transport and an artistic projection based on the desired response to changing geometry and light.
- **Check:** Compare the pattern from a fixed light and lens to a reference or intentional art target. Record the cost separately from reflections.

### Physically based sun and sky intensity

Uses plausible solar illumination and sky radiance paired with scene scale and exposure.

- **Say this to an AI:** “Keep sun and sky values in the project's physical units and check indoor/outdoor exposure through a single transition.”
- **Check:** Record the weather and solar angle for the reference and verify what each engine’s units represent.

### Lightmap baking (static GI)

Precomputes lighting into textures for static surfaces.

- **Say this to an AI:** “Bake static indirect lighting with intentional UVs and check seams, dynamic-object contribution and rebuild time.”
- **Check:** Check the UV channel, texel padding, density, and baking workflow. Verify separately how dynamic objects receive lighting and how changed geometry affects the bake.

### Light leaking

Light appears across a barrier due to gaps, resolution, bias, or probe visibility. Isolate direct shadows from GI and inspect geometry thickness and probe placement. Retest under motion and contrasting room illumination.

- **Say this to an AI:** “Reproduce the light leak at a thin partition, then separate geometric gaps from probe, voxel or bake sampling.”
- **Check:** Close suspected geometry gaps one at a time and keep the same view; compare against a changed sampling resolution to isolate the source.
