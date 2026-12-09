# Materials

Confirm the asset pipeline's channel packing, colour-space rules, and units before editing textures. Test under neutral and production lighting, including grazing views and intended mip levels.

**Browse:** [Light and surface response](#light-and-surface-response) · [Material inputs and surface detail](#material-inputs-and-surface-detail) · [Variation, layering and texture budgets](#variation-layering-and-texture-budgets)

## Light and surface response

### BRDF

The bidirectional reflectance distribution function describes reflected light for incoming and outgoing directions. Identify the diffuse and specular lobes and compare material response under several incident angles.

- **Say this to an AI:** “Identify which surface reflection behavior is missing before changing the reflection model or tuning parameters.”
- **Check:** Use a neutral light and a rotation series to isolate the lobe; do not compare BRDFs while changing tone mapping or light size.

### GGX / microfacet model

GGX is a distribution of microfacet normals commonly used in specular BRDFs. The distribution, masking-shadowing, and Fresnel terms have distinct roles.

- **Say this to an AI:** “Compare the GGX highlight shape at grazing and face-on angles with roughness and light held fixed.”
- **Check:** Check how the engine maps artist roughness to the distribution parameter.

### Multi-scatter / energy compensation

Accounts for energy exchanged by repeated microfacet interactions.

- **Say this to an AI:** “Check whether rough materials lose too much reflected energy before enabling multiple-scattering compensation.”
- **Check:** Compare rough metals under broad illumination and check for excess energy when combining material lobes.

### Clear coat

A thin specular dielectric layer above a base surface.

- **Say this to an AI:** “Make varnish read as a thin second reflection over the base layer; keep its roughness distinct from the paint.”
- **Tune / apply:** Tune layer strength and roughness under a broad highlight.
- **Check:** Check how the layer attenuates the base response.

### Sheen

A grazing-angle lobe used for surfaces such as cloth.

- **Say this to an AI:** “Use sheen to bring out fabric at grazing angles without giving it a plastic clear-coat highlight.”
- **Check:** Check color and roughness at multiple angles and compare it with any existing specular highlight.

### Anisotropy

A direction-dependent highlight whose shape follows a frame such as the tangent basis or a flow map.

- **Say this to an AI:** “Stretch the highlight along the brushing direction and verify the tangent orientation on rotated meshes.”
- **Check:** Test rotated UV islands, mirrored portions, and real lighting motion.

### Subsurface scattering (SSS)

Light enters a material and exits after scattering, changing its local color and apparent softness.

- **Say this to an AI:** “Make skin or wax soften light near thin features without blurring opaque forms or destroying the silhouette.”
- **Tune / apply:** Use units appropriate to the scene for scattering distance or thickness.
- **Check:** Compare thin and thick sections under front and backlight.

### Translucency / transmission

Transmission describes light passing through a surface or volume. Its appearance may be clear, refracted, or diffusely scattered.

- **Say this to an AI:** “Decide whether the material scatters backlight or transmits a view through itself, then choose the appropriate path.”
- **Tune / apply:** Choose the model based on opacity, thickness, refraction, and available renderer features.
- **Check:** Backlight a thin sample and place a readable object behind it. Verify only the behavior that the material is supposed to preserve.

### Thin-film interference

Produces angle-dependent colour when light waves reflect within a thin layer.

- **Say this to an AI:** “Use optical thickness to create subtle iridescence and compare the same surface at multiple view angles.”
- **Tune / apply:** Use thickness and refractive index from the material model.
- **Check:** Check hue changes as the view rotates.

### Fresnel

Reflectance and transmittance vary with incidence angle and optical properties. In many dielectrics, reflectance rises toward grazing angles.

- **Say this to an AI:** “Keep the grazing-angle reflection believable without treating Fresnel as a fixed bright outline.”
- **Check:** Verify the index-of-refraction or normal-incidence reflectance parameter before using an artistic rim effect.

## Material inputs and surface detail

### Roughness / metalness workflow

Uses base colour, roughness, and metalness to describe material response.

- **Say this to an AI:** “Check whether each material's base color, metalness and roughness values match the intended physical category.”
- **Tune / apply:** Use intermediate metalness where coverage is mixed or boundary filtering requires it.
- **Check:** Verify data-texture colour space and channel mapping.
- **Distinguish:** Roughness controls highlight spread; metalness controls how the material allocates and tints reflection, not just brightness.

### Normal mapping

Perturbs the shading normal using a texture, without changing silhouette geometry.

- **Say this to an AI:** “Fix flipped or inconsistent normal-map shading on seams before increasing normal strength.”
- **Check:** Verify tangent basis, normal orientation convention, import treatment, and mip behavior. Compare against a known lit reference.
- **Distinguish:** Normal mapping alters the shading direction; displacement changes the surface position and may affect its silhouette.

### Parallax occlusion mapping (POM)

Traverses a height field in a shader to offset texture lookup and approximate depth.

- **Say this to an AI:** “Add shallow apparent recesses where the silhouette is unimportant; verify grazing views and fallback quality.”
- **Tune / apply:** True silhouette and collision still come from geometry.
- **Check:** Test at grazing angles and distance and profile extra samples.
- **Distinguish:** Parallax shifts texture lookup to simulate depth; it is not mesh displacement and does not by itself change gameplay collision.

### Displacement / tessellation

Displacement moves geometric samples using a height field or function. Tessellation creates additional samples that can be displaced.

- **Say this to an AI:** “Use true surface displacement where silhouettes matter and verify culling, tessellation cost and collision expectations.”
- **Check:** Check renderer support and the expected behavior of shadows, silhouette, LOD, and collision.

### Detail maps

Add high-frequency surface detail at a secondary scale.

- **Say this to an AI:** “Add close-range texture detail without baking a visible repeating pattern into the base material.”
- **Tune / apply:** Tune tiling and blend so the surface reads up close and stays stable at distance.
- **Check:** Capture both expected close range and a receding camera. Check repetition, shimmer and distant fallback at normal output resolution.

### Triplanar mapping

Projects textures from three axes and blends by surface orientation.

- **Say this to an AI:** “Project texture consistently across steep surfaces and measure the cost of multi-axis blends.”
- **Tune / apply:** Choose object or world space intentionally.
- **Check:** Check seams, moving objects, and sample count.

### Texture bombing / anti-tiling

Reduces visible repetition through randomized placement, transforms, or blending.

- **Say this to an AI:** “Break obvious repeating tiles with controlled variation and check seams, mip stability and recognizable features.”
- **Check:** Check long vistas, seams, temporal stability, and added texture reads.

## Variation, layering and texture budgets

### Decals

Project or attach material details such as marks and signage to existing surfaces.

- **Say this to an AI:** “Put mesh damage in decals that follow the underlying surface and verify blending and draw cost at busy spots.”
- **Check:** Verify layer masks, overlap ordering, fade, and the renderer's supported material channels.

### Weathering / wear masks

Drive variation such as grime or abrasion using maps, curvature, location, or exposure.

- **Say this to an AI:** “Drive accumulation and wear from plausible exposure and contact, not uniform noise across every surface.”
- **Tune / apply:** Match the pattern to the surface's use and physical conditions.
- **Check:** Inspect worn and unworn samples from a grazing angle under neutral light; confirm both roughness response and color remain credible.

### Wetness / puddles

Wetness changes surface reflectance and roughness. Puddles add a distinct water-covered region that may need reflections and ripples.

- **Say this to an AI:** “Make rain darken and smooth the right surfaces and let puddles collect where water could plausibly gather.”
- **Check:** Compare dry, damp, and standing-water states under the same lighting.

### Snow / dust accumulation

Uses orientation, exposure, and material masks to show buildup.

- **Say this to an AI:** “Place snow or dust by slope and exposure; check sheltered regions and transitions instead of applying a uniform coat.”
- **Check:** Test sheltered and vertical surfaces, dynamic objects, and transition between accumulation states.

### Texel density

Measures texture samples per world unit for a surface at a given asset mapping and resolution.

- **Say this to an AI:** “Match texture density across nearby assets and verify readability at the intended camera distance and mip.”
- **Tune / apply:** Pick budgets by asset class, closest camera, and memory constraints.
- **Check:** Verify actual density across modular seams.

### Virtual texturing

Pages independently addressable texture regions or tiles on demand. Mip-level streaming controls the resident resolution of a texture and can use a different mechanism.

- **Say this to an AI:** “Stream very large material textures by demonstrated need and inspect missing pages, tail cases and fallback.”
- **Check:** Measure cache behavior and worst cases during fast movement.

### Scanned / photogrammetry materials

Build texture sets from capture data.

- **Say this to an AI:** “Remove baked lighting from scanned base color, then verify the material responds correctly under a different light.”
- **Check:** Check units, repeatability, missing angles, and residual lighting. Validate against known lighting before applying production grading.

### Material layering / blending

Combines materials using masks, vertex weights, or height blending.

- **Say this to an AI:** “Blend terrain materials without losing normal consistency or going beyond the layer budget on target hardware.”
- **Check:** Verify the blend preserves normal and roughness behavior and profile the cost of multiple layers.

### Albedo range / de-lit base colour

Base colour represents material properties independent of the scene's lighting. Remove baked highlights and shadows where the asset should relight, and compare measurements in the project's specified colour space. Metal base colour has a different role from dielectric diffuse albedo.

- **Say this to an AI:** “Remove highlights and hard shadows baked into the base-color texture; compare neutral and production lighting.”
- **Check:** Rotate or replace the light; shadows and highlights should move with it rather than stay painted onto the sample.

### Packed ORM textures

An ORM texture packs occlusion, roughness, and metalness in channels. The common glTF arrangement is red for occlusion, green for roughness, and blue for metalness when the texture is shared.

- **Say this to an AI:** “Verify which channels carry occlusion, roughness and metalness and that the packed texture is read as linear data.”
- **Check:** Verify the project's import convention and read the channels as data.
- **Reference:** [Khronos glTF 2.0 materials specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#materials)
