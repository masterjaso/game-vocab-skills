# Materials

Confirm the asset pipeline's channel packing, colour-space rules, and units before editing textures. Test under neutral and production lighting, including grazing views and intended mip levels.

### BRDF

The bidirectional reflectance distribution function describes reflected light for incoming and outgoing directions. Identify the diffuse and specular lobes and compare material response under several incident angles.

### GGX / microfacet model

GGX is a distribution of microfacet normals commonly used in specular BRDFs. The distribution, masking-shadowing, and Fresnel terms have distinct roles. Check how the engine maps artist roughness to the distribution parameter.

### Multi-scatter / energy compensation

Accounts for energy exchanged by repeated microfacet interactions. Compare rough metals under broad illumination and check for excess energy when combining material lobes.

### Clear coat

A thin specular dielectric layer above a base surface. Tune layer strength and roughness under a broad highlight and check how the layer attenuates the base response.

### Sheen

A grazing-angle lobe used for surfaces such as cloth. Check color and roughness at multiple angles and compare it with any existing specular highlight.

### Anisotropy

A direction-dependent highlight whose shape follows a frame such as the tangent basis or a flow map. Test rotated UV islands, mirrored portions, and real lighting motion.

### Subsurface scattering (SSS)

Light enters a material and exits after scattering, changing its local color and apparent softness. Use units appropriate to the scene for scattering distance or thickness. Compare thin and thick sections under front and backlight.

### Translucency / transmission

Transmission describes light passing through a surface or volume. Its appearance may be clear, refracted, or diffusely scattered. Choose the model based on opacity, thickness, refraction, and available renderer features.

### Thin-film interference

Produces angle-dependent colour when light waves reflect within a thin layer. Use thickness and refractive index from the material model, and check hue changes as the view rotates.

### Fresnel

Reflectance and transmittance vary with incidence angle and optical properties. In many dielectrics, reflectance rises toward grazing angles. Verify the index-of-refraction or normal-incidence reflectance parameter before using an artistic rim effect.

### Roughness / metalness workflow

Uses base colour, roughness, and metalness to describe material response. Verify data-texture colour space and channel mapping. Use intermediate metalness where coverage is mixed or boundary filtering requires it.

### Normal mapping

Perturbs the shading normal using a texture, without changing silhouette geometry. Verify tangent basis, normal orientation convention, import treatment, and mip behavior. Compare against a known lit reference.

### Parallax occlusion mapping (POM)

Traverses a height field in a shader to offset texture lookup and approximate depth. Test at grazing angles and distance and profile extra samples. True silhouette and collision still come from geometry.

### Displacement / tessellation

Displacement moves geometric samples using a height field or function. Tessellation creates additional samples that can be displaced. Check renderer support and the expected behavior of shadows, silhouette, LOD, and collision.

### Detail maps

Add high-frequency surface detail at a secondary scale. Tune tiling and blend so the surface reads up close and stays stable at distance.

### Triplanar mapping

Projects textures from three axes and blends by surface orientation. Choose object or world space intentionally. Check seams, moving objects, and sample count.

### Texture bombing / anti-tiling

Reduces visible repetition through randomized placement, transforms, or blending. Check long vistas, seams, temporal stability, and added texture reads.

### Decals

Project or attach material details such as marks and signage to existing surfaces. Verify layer masks, overlap ordering, fade, and the renderer's supported material channels.

### Weathering / wear masks

Drive variation such as grime or abrasion using maps, curvature, location, or exposure. Match the pattern to the surface's use and physical conditions. Check roughness as well as colour.

### Wetness / puddles

Wetness changes surface reflectance and roughness. Puddles add a distinct water-covered region that may need reflections and ripples. Compare dry, damp, and standing-water states under the same lighting.

### Snow / dust accumulation

Uses orientation, exposure, and material masks to show buildup. Test sheltered and vertical surfaces, dynamic objects, and transition between accumulation states.

### Texel density

Measures texture samples per world unit for a surface at a given asset mapping and resolution. Pick budgets by asset class, closest camera, and memory constraints. Verify actual density across modular seams.

### Virtual texturing

Pages independently addressable texture regions or tiles on demand. Mip-level streaming controls the resident resolution of a texture and can use a different mechanism. Measure cache behavior and worst cases during fast movement.

### Scanned / photogrammetry materials

Build texture sets from capture data. Check units, repeatability, missing angles, and residual lighting. Validate against known lighting before applying production grading.

### Material layering / blending

Combines materials using masks, vertex weights, or height blending. Verify the blend preserves normal and roughness behavior and profile the cost of multiple layers.

### Albedo range / de-lit base colour

Base colour represents material properties independent of the scene's lighting. Remove baked highlights and shadows where the asset should relight, and compare measurements in the project's specified colour space. Metal base colour has a different role from dielectric diffuse albedo.

### Packed ORM textures

An ORM texture packs occlusion, roughness, and metalness in channels. The common glTF arrangement is red for occlusion, green for roughness, and blue for metalness when the texture is shared. Verify the project's import convention and read the channels as data. [Khronos glTF 2.0 materials specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#materials)
