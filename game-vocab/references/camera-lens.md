# Camera and lens

Use matched captures with fixed camera motion, exposure, and rendering settings. Evaluate exposure and display transforms on representative outputs. For temporal artifacts, inspect sequences around motion, camera cuts, and newly revealed areas.

**Browse:** [Exposure, grade and focus](#exposure-grade-and-focus) · [Lens and film effects](#lens-and-film-effects) · [Image reconstruction and stability](#image-reconstruction-and-stability) · [Texture, specular and temporal artifacts](#texture-specular-and-temporal-artifacts)

## Exposure, grade and focus

### Tone mapping (ACES / AgX)

Maps scene intensities to a display-referred range. ACES is a broader colour system, and an engine's ACES-style operator may approximate only part of it.

- **Say this to an AI:** “Compare tone mappers at the same exposure and confirm bright colors and skin tones retain their intended separation.”
- **Check:** Evaluate the selected transform with saturation, highlights, SDR, and HDR outputs.
- **Distinguish:** Exposure shifts the brightness entering the display transform; tone mapping shapes how scene brightness maps to output range.
- **Reference:** [ACES system overview](https://docs.acescentral.com/background/overview/)

### Exposure / eye adaptation

Exposure changes the mapping from scene luminance to captured or displayed brightness. Eye adaptation varies exposure over time based on a metered view.

- **Say this to an AI:** “Make indoor/outdoor exposure change deliberately; log adaptation on entry, exit and a bright transient.”
- **Check:** Test dark-to-bright and bright-to-dark transitions and keep gameplay cues readable during adaptation.

### Colour grading / LUT

Adjusts the look through curves, transforms, or lookup tables. Know the LUT's expected input and output colour spaces and placement in the pipeline.

- **Say this to an AI:** “Apply a grade after deciding the input and output color spaces; compare against a neutral baseline.”
- **Check:** Check neutrals and saturated colours on intended displays.

### White balance

Adjusts rendering so a chosen illuminant renders neutral surfaces as intended.

- **Say this to an AI:** “Remove an unwanted neutral-color cast without flattening the deliberately warm or cool lights.”
- **Check:** Measure a neutral reference and verify tint under mixed lighting before grading for style.

### Physical camera (aperture, shutter, ISO)

Uses camera parameters to control exposure and, where modeled, blur and depth of field.

- **Say this to an AI:** “Choose aperture, shutter, and ISO for the intended look only where our engine models them; verify linked effects explicitly.”
- **Check:** Check which properties affect rendered brightness or effects in the selected engine.

### Depth of field / bokeh

Depth of field determines the range that appears acceptably in focus. Bokeh describes the character of out-of-focus blur.

- **Say this to an AI:** “Focus on the speaking character and make edges and transparent objects behave through a rack focus.”
- **Tune / apply:** Choose focus distances and aperture settings that preserve target readability.
- **Check:** Rack focus past thin foreground and transparent objects; inspect edge bleed and whether the focal subject stays sharp.

## Lens and film effects

### Motion blur

Approximates light integration over motion during exposure.

- **Say this to an AI:** “Use motion blur to support speed while preserving cue readability and a usable comfort setting.”
- **Tune / apply:** Distinguish camera blur and moving-object blur.
- **Check:** Check frame-rate behavior, motion vectors, readability, and the reduced-motion setting.
- **Distinguish:** Intentional exposure-like smear is distinct from a [history trail](#ghosting), which can leave old imagery on newly visible pixels.

### Bloom / glare

Bright features produce a visible spread around highlights.

- **Say this to an AI:** “Keep bloom local to appropriately bright sources; compare readability and energy retention with it off.”
- **Tune / apply:** Tune threshold and strength in the correct exposure space.
- **Check:** Verify that critical information remains visible.
- **Distinguish:** Bloom spreads bright energy around the source; a lens flare can add separate visible artifacts farther across the image.

### Lens flare

Simulates ghosts, streaks, or scatter from strong light hitting a lens.

- **Say this to an AI:** “Make flare respond to a motivated light and disappear when occluded without overwhelming the focal area.”
- **Check:** Test occlusion, off-screen light sources, and visibility at the most distracting angle.

### Chromatic aberration

Produces colour fringing associated with wavelength-dependent optical behavior.

- **Say this to an AI:** “Keep slight color fringing at the frame edge and disable it for HUD, text or the reduced-effects preset.”
- **Check:** Test whether the effect obscures edges or text, especially on high-contrast motion.

### Vignetting

Darkens image edges.

- **Say this to an AI:** “De-emphasize the corners subtly without obscuring edge interactions or prompts in dark scenes.”
- **Tune / apply:** Separate the effect's intensity and region from UI or damage indication.
- **Check:** Check visibility in dark scenes and at different aspect ratios.

### Film grain / sensor noise

Adds stochastic texture to simulate film or sensor behavior.

- **Say this to an AI:** “Add fine grain at the chosen output scale and check whether it fights temporal stability or obscures text.”
- **Check:** Test dark and bright regions, motion, and compression with the effect enabled and disabled.

### Lens distortion

Warps projection, for example as barrel or pincushion distortion.

- **Say this to an AI:** “Compare distortion against a straight-line grid and verify HUD alignment and edge clipping.”
- **Check:** Check aspect ratio, cropping, target positions, and whether interface geometry belongs inside or outside the effect.

### Halation

A film effect that can produce warm halos around bright features.

- **Say this to an AI:** “Add warm spill around bright photographic highlights without turning all bright edges into generic bloom.”
- **Check:** Check radius and channel tint against a reference frame and avoid collapsing it into every bloom highlight.

## Image reconstruction and stability

### Image stability

Consistent appearance during camera and object motion. Isolate unstable geometry, shading, shadows, texture sampling, and temporal reconstruction.

- **Say this to an AI:** “Reproduce the image artifact with a fixed camera path and identify whether the instability is temporal or static.”
- **Check:** Reproduce with a slow pan and compare still and moving captures.

### TAA (temporal anti-aliasing)

Reuses jittered history to smooth aliasing over time, commonly using reprojection and motion vectors.

- **Say this to an AI:** “Compare TAA's edge stability with its trail on small moving objects after checking motion vectors and history reset.”
- **Check:** Test motion, camera cuts, thin details, and newly visible surfaces for ghosting or loss of detail.

### TAAU / temporal upscaling

Reconstructs a larger image over time from lower-resolution render samples.

- **Say this to an AI:** “Measure temporal upscaling output stability and GPU cost at fixed render/output sizes across the same motion sequence.”
- **Check:** Assess render scale, motion vectors, history rejection, and any masks the particular algorithm expects. Compare quality during real camera and character motion.
- **Distinguish:** TAA alone need not enlarge the output; temporal upscaling reconstructs a higher-resolution output with history.

### MSAA / FXAA / SMAA

MSAA samples geometry coverage multiple times per pixel. FXAA and SMAA are image-space edge techniques in their common modes.

- **Say this to an AI:** “Choose between available anti-aliasing methods using foliage, moving edges, UI text and GPU timing.”
- **Check:** Compare geometry edges, specular shimmer, text, and cost on the supported renderer.

### Ghosting

Stale image history persists as trails or smears.

- **Say this to an AI:** “Trace the moving object's trail through its velocity, depth and history rejection instead of tuning sharpness first.”
- **Check:** Compare motion vectors, rejection of changed pixels, and other temporal effects. Reproduce against a high-contrast background with the candidate history effect toggled.

### Disocclusion

A surface becomes visible after another surface moves out of the way. Its previous screen-space history may be invalid.

- **Say this to an AI:** “Capture newly revealed wall pixels after a moving occluder and verify that stale history is rejected promptly.”
- **Check:** Test rapid movement past thin foreground objects and check history validation and fallback.
- **Distinguish:** Disocclusion identifies newly revealed pixels; ghosting is a possible artifact when old history contaminates their appearance.

### Motion vectors

Encode projected motion between frames to support reprojection and other effects.

- **Say this to an AI:** “Visualize motion vectors for a skinned rig, moving camera and teleport; fix inconsistent spaces before tuning temporal effects.”
- **Check:** Verify camera motion, object motion, deforming meshes, and resets after teleports or camera cuts.

### Denoising (SVGF / a-trous)

Filters noisy low-sample estimates. SVGF combines temporal information with variance-guided spatial filtering. An à-trous filter is a multiscale spatial tool often used within denoisers.

- **Say this to an AI:** “Compare the denoiser on static and moving scenes at a fixed ray budget; inspect history lag and fine detail.”
- **Check:** Record a moving foreground edge against detail. Compare detail retention and the number of frames stale lighting persists.

## Texture, specular and temporal artifacts

### Specular aliasing

High-frequency specular features produce sparkling or flickering under motion.

- **Say this to an AI:** “Resolve the glittering glossy highlight without blurring the overall material; inspect normal-map frequency and roughness filtering.”
- **Check:** Check normal-map variance, roughness filtering, and sampling. Compare a slow pan at several viewing distances.

### Mip mapping

Uses prefiltered texture levels to match sampling footprint and reduce aliasing.

- **Say this to an AI:** “Check mip transitions and aliasing as a textured object moves away; avoid forced sharpness that shimmers in motion.”
- **Check:** Check cutouts, normal maps, and render-scale changes for disappearing details or shimmer.

### Anisotropic filtering

Uses a better approximation of an elongated texture footprint, often improving grazing-angle detail.

- **Say this to an AI:** “Improve road texture detail at grazing angles and compare GPU cost on the lowest target preset.”
- **Check:** Test on floors or roads in motion and check bandwidth on target hardware.

### Temporal stability / flicker

Measures how reliably detail persists from frame to frame.

- **Say this to an AI:** “Make small thin geometry stable during a slow camera pan; isolate the lighting, material or reconstruction source.”
- **Check:** Reproduce camera movement with matched settings and isolate shadow, alpha, texture, and temporal history effects.

### Blue noise / dithering

Dithering adds or redistributes error to make quantization artifacts less visible. Blue-noise patterns concentrate error at higher spatial frequencies.

- **Say this to an AI:** “Compare blue-noise or dither patterns at target output sizes; make sure accumulation reduces bands without crawling texture.”
- **Check:** Check banding and temporal shimmer after the actual output transform.
