# Lighting

Identify which contribution is wrong before tuning. Compare direct lighting, indirect lighting, reflection, emission, exposure, and the display transform under a fixed camera. Verify engine and platform support before choosing a technique.

### PBR (physically based rendering)

Uses material and light models grounded in physical behavior, with parameters such as base colour, roughness, and index of refraction. Check material channels and lighting under several environments before compensating in grading.

### Linear colour space

Lighting and blending operate on values proportional to light intensity. Decode colour textures to linear where required and import numeric maps such as normals or roughness as data. Check the output transform and avoid decoding or encoding twice.

### HDR rendering

Preserves a wider range of scene intensities than the display-ready range. Distinguish internal HDR rendering, tone mapping, and HDR display output. Validate the display path on the target platform and compare a controlled SDR capture.

### Global illumination (GI)

Accounts for illumination arriving indirectly after interacting with other surfaces. Select a baked, dynamic, or hybrid solution based on which lights and geometry change. Check color bleed, off-screen contributors, and GPU cost.

### Multi-bounce GI

Includes additional indirect light interactions. Compare appearance and convergence as the bounce budget changes. Test bright enclosed areas where light can bounce repeatedly.

### Path tracing

Estimates light transport by sampling paths through a scene. It can run offline or in real time with appropriate sampling and reconstruction. Judge noise, bias, and cost from the implementation and settings. [Physically Based Rendering on path tracing](https://pbr-book.org/4ed/Light_Transport_I_Surface_Reflection/Path_Tracing)

### Ray tracing (hardware ray queries)

Finds intersections and visibility along rays. GPU ray queries can be issued inline in supported shaders, while dedicated ray-tracing pipelines use their own shader stages. Check acceleration-structure cost and feature availability independently of ray count. [Khronos Vulkan ray-tracing guide](https://docs.vulkan.org/guide/latest/extensions/ray_tracing.html)

### BVH / BLAS / TLAS

A bounding volume hierarchy organizes primitives for efficient traversal. In common APIs, bottom-level acceleration structures contain geometry and a top-level structure references instances. Test build or update cost as geometry and instance transforms change.

### Radiance cache / irradiance cache

A radiance cache can retain direction-dependent light. Irradiance is incident light integrated over directions for a receiving orientation. Identify what the implementation stores and test invalidation, interpolation, and leaks when lights move.

### DDGI (dynamic diffuse GI probes)

Estimates diffuse indirect lighting using spatial probes updated from traced rays. Probe layout, visibility handling, and temporal blending affect stability. Check response to changing lights and leaking between nearby rooms.

### Surfels

Small oriented surface elements can represent geometry or cache shading information. Assess coverage, update cost, and behavior on thin surfaces and at disocclusion.

### Voxel GI

Represents the scene or light in a 3D grid to approximate indirect illumination. Grid extent and resolution trade memory and leaking against detail. Check the chosen implementation's bake and update requirements for dynamic content.

### Screen-space GI (SSGI)

Estimates indirect lighting using visible buffers. Test around screen edges, occluders, camera cuts, and off-screen contributors. Choose a fallback for lighting outside the available data.

### ReSTIR (DI / GI)

Uses reservoir resampling and candidate reuse to improve sampling efficiency. The DI variants target direct lighting, while GI variants reuse samples for indirect lighting. Evaluate stability across motion, changes in visibility, and low sample counts.

### Importance sampling

Samples using a distribution that favors likely contributors and weights samples consistently with their probabilities. Compare variance for the same sample budget and check that relevant paths retain coverage.

### Next-event estimation

Explicitly samples a light from a path vertex and evaluates visibility and contribution. It can be combined with BSDF sampling using multiple importance sampling. Check sample weights and behavior with small bright emitters.

### Russian roulette

Randomly terminates some light paths and compensates surviving weights to preserve the estimator's expectation. Choose survival probabilities from the rendering method and measure variance and work. A hard bounce limit is a separate source of truncation.

### Light probes / reflection probes

Light probes commonly approximate indirect diffuse illumination at points. Reflection probes sample the environment for specular response. Check placement, interpolation, and visibility boundaries separately for each purpose.

### Image-based lighting (IBL)

Uses an environment image to drive diffuse and specular lighting. Verify scene-linear inputs, orientation, intensity, and roughness filtering under reference materials.

### Area lights

Represent emitters with extent, such as a rectangle or disc. Size influences highlight shape and shadow softness when the implementation supports them. Check their effect separately from intensity and camera exposure.

### Photometric lights / IES profiles

Photometric units describe quantities such as luminous flux, intensity, and illuminance. IES distribution data describes a fixture's directional emission. Verify the assigned units, scene scale, and orientation.

### Light clustering / tiled lighting

Assigns lights to image tiles or view-volume clusters so shading considers fewer relevant lights. Test scenes with many overlapping lights and inspect limits, assignment cost, and visible popping.

### Emissive surfaces

A material emits light in shading. Bloom represents a display-space glow, while illumination of nearby objects depends on the GI or baking method. Check bright values under target exposure and verify intended indirect contribution separately.

### Caustics

Concentrated light patterns caused by reflection or refraction. Choose between physically modeled transport and an artistic projection based on the desired response to changing geometry and light.

### Physically based sun and sky intensity

Uses plausible solar illumination and sky radiance paired with scene scale and exposure. Record the weather and solar angle for the reference and verify what each engine’s units represent.

### Lightmap baking (static GI)

Precomputes lighting into textures for static surfaces. Check the UV channel, texel padding, density, and baking workflow. Verify separately how dynamic objects receive lighting and how changed geometry affects the bake.

### Light leaking

Light appears across a barrier due to gaps, resolution, bias, or probe visibility. Isolate direct shadows from GI and inspect geometry thickness and probe placement. Retest under motion and contrasting room illumination.
