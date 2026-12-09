# Reflections

Reproduce with a fixed material, light, and camera path. Move a known reflected object off-screen and behind an occluder. Inspect the active reflection source before tuning intensity or switching features.

**Browse:** [Reflection sources](#reflection-sources) · [Roughness, fallbacks and common artifacts](#roughness-fallbacks-and-common-artifacts)

## Reflection sources

### Screen-space reflections (SSR)

Trace approximate reflection rays through visible depth and sample available scene colour. Missing off-screen or occluded content requires a fallback.

- **Say this to an AI:** “Reproduce the mirror gap as the reflected object leaves the screen and choose a fallback if the missing data matters.”
- **Check:** Test edges, camera cuts, rough surfaces, and transparent geometry as supported by the renderer.
- **Distinguish:** SSR cannot rely on geometry missing from the current view. Probes or rays can supply a separate fallback, with different accuracy.

### Ray-traced reflections

Trace reflection rays against scene geometry.

- **Say this to an AI:** “Compare ray-traced reflection clarity and GPU cost with the best available raster fallback, including moving objects.”
- **Tune / apply:** Hardware acceleration depends on the platform API.
- **Check:** Verify which geometry and materials enter the traced scene, then measure cost and the behavior of sampling and denoising.

### Planar reflections

Render a mirrored view about a plane, such as a flat mirror or calm water.

- **Say this to an AI:** “Use a planar reflection on this flat surface only and measure the extra view cost and clipping at its edges.”
- **Tune / apply:** Set clip plane, visibility, and resolution.
- **Check:** Verify off-screen content and measure the extra scene render on the target device.
- **Distinguish:** A mirrored camera suits a plane; a probe approximates reflection across a volume and does not require a planar surface.

### Reflection probes / box projection

Capture an environment around a point. Box projection corrects approximate parallax inside a chosen volume.

- **Say this to an AI:** “Set reflection-probe bounds to the room and test parallax from near each wall and doorway.”
- **Check:** Check captures, blend boundaries, and room transitions, especially near walls.

## Roughness, fallbacks and common artifacts

### Glossy reflections

Spread reflected light across directions according to roughness and shading.

- **Say this to an AI:** “Keep rough reflected detail plausible as surface roughness changes; compare reflection source and mip selection.”
- **Check:** Compare filtered probes and other reflection methods as roughness changes. Check brightness and temporal stability as well as blur.

### Hybrid reflections (screen-space + ray traced + probe fallback)

Combine reflection methods by visibility, confidence, or material.

- **Say this to an AI:** “Show which reflection source handles visible, off-screen and unsupported cases, and test transitions between them.”
- **Tune / apply:** Match brightness and roughness response so fallbacks blend smoothly.
- **Check:** Test screen-edge and occlusion transitions with one method disabled at a time.

### Sky / environment reflections

Use the sky or a radiance image as a reflection source, often as a distant fallback.

- **Say this to an AI:** “Match environmental reflection brightness and orientation to the sky; verify indoor surfaces do not inherit implausible outdoor highlights.”
- **Check:** Verify its orientation, intensity, roughness filtering, and behavior across indoor-outdoor transitions.

### Reflection leaking / probe parallax errors

Leaking shows reflection content from the wrong space. Parallax error misplaces reflected objects as the viewer moves.

- **Say this to an AI:** “Find which reflection probe a glossy wall is sampling, then fix the bounds or blending rather than darkening every material.”
- **Check:** Check influence bounds, overlap, box projection, and whether the probe capture contains unintended exterior content.
