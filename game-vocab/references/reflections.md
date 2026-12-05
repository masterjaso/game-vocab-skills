# Reflections

Reproduce with a fixed material, light, and camera path. Move a known reflected object off-screen and behind an occluder. Inspect the active reflection source before tuning intensity or switching features.

### Screen-space reflections (SSR)

Trace approximate reflection rays through visible depth and sample available scene colour. Missing off-screen or occluded content requires a fallback. Test edges, camera cuts, rough surfaces, and transparent geometry as supported by the renderer.

### Ray-traced reflections

Trace reflection rays against scene geometry. Verify which geometry and materials enter the traced scene, then measure cost and the behavior of sampling and denoising. Hardware acceleration depends on the platform API.

### Planar reflections

Render a mirrored view about a plane, such as a flat mirror or calm water. Set clip plane, visibility, and resolution. Verify off-screen content and measure the extra scene render on the target device.

### Reflection probes / box projection

Capture an environment around a point. Box projection corrects approximate parallax inside a chosen volume. Check captures, blend boundaries, and room transitions, especially near walls.

### Glossy reflections

Spread reflected light across directions according to roughness and shading. Compare filtered probes and other reflection methods as roughness changes. Check brightness and temporal stability as well as blur.

### Hybrid reflections (screen-space + ray traced + probe fallback)

Combine reflection methods by visibility, confidence, or material. Test screen-edge and occlusion transitions with one method disabled at a time. Match brightness and roughness response so fallbacks blend smoothly.

### Sky / environment reflections

Use the sky or a radiance image as a reflection source, often as a distant fallback. Verify its orientation, intensity, roughness filtering, and behavior across indoor-outdoor transitions.

### Reflection leaking / probe parallax errors

Leaking shows reflection content from the wrong space. Parallax error misplaces reflected objects as the viewer moves. Check influence bounds, overlap, box projection, and whether the probe capture contains unintended exterior content.
