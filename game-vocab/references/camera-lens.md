# Camera and lens

Use matched captures with fixed camera motion, exposure, and rendering settings. Evaluate exposure and display transforms on representative outputs. For temporal artifacts, inspect sequences around motion, camera cuts, and newly revealed areas.

### Tone mapping (ACES / AgX)

Maps scene intensities to a display-referred range. ACES is a broader colour system, and an engine's ACES-style operator may approximate only part of it. Evaluate the selected transform with saturation, highlights, SDR, and HDR outputs. [ACES system overview](https://docs.acescentral.com/background/overview/)

### Exposure / eye adaptation

Exposure changes the mapping from scene luminance to captured or displayed brightness. Eye adaptation varies exposure over time based on a metered view. Test dark-to-bright and bright-to-dark transitions and keep gameplay cues readable during adaptation.

### Colour grading / LUT

Adjusts the look through curves, transforms, or lookup tables. Know the LUT's expected input and output colour spaces and placement in the pipeline. Check neutrals and saturated colours on intended displays.

### White balance

Adjusts rendering so a chosen illuminant renders neutral surfaces as intended. Measure a neutral reference and verify tint under mixed lighting before grading for style.

### Physical camera (aperture, shutter, ISO)

Uses camera parameters to control exposure and, where modeled, blur and depth of field. Check which properties affect rendered brightness or effects in the selected engine.

### Depth of field / bokeh

Depth of field determines the range that appears acceptably in focus. Bokeh describes the character of out-of-focus blur. Choose focus distances and aperture settings that preserve target readability, and test fast focus changes.

### Motion blur

Approximates light integration over motion during exposure. Distinguish camera blur and moving-object blur. Check frame-rate behavior, motion vectors, readability, and the reduced-motion setting.

### Bloom / glare

Bright features produce a visible spread around highlights. Tune threshold and strength in the correct exposure space and verify that critical information remains visible.

### Lens flare

Simulates ghosts, streaks, or scatter from strong light hitting a lens. Test occlusion, off-screen light sources, and visibility at the most distracting angle.

### Chromatic aberration

Produces colour fringing associated with wavelength-dependent optical behavior. Test whether the effect obscures edges or text, especially on high-contrast motion.

### Vignetting

Darkens image edges. Separate the effect's intensity and region from UI or damage indication. Check visibility in dark scenes and at different aspect ratios.

### Film grain / sensor noise

Adds stochastic texture to simulate film or sensor behavior. Test dark and bright regions, motion, and compression with the effect enabled and disabled.

### Lens distortion

Warps projection, for example as barrel or pincushion distortion. Check aspect ratio, cropping, target positions, and whether interface geometry belongs inside or outside the effect.

### Halation

A film effect that can produce warm halos around bright features. Check radius and channel tint against a reference frame and avoid collapsing it into every bloom highlight.

### Image stability

Consistent appearance during camera and object motion. Isolate unstable geometry, shading, shadows, texture sampling, and temporal reconstruction. Reproduce with a slow pan and compare still and moving captures.

### TAA (temporal anti-aliasing)

Reuses jittered history to smooth aliasing over time, commonly using reprojection and motion vectors. Test motion, camera cuts, thin details, and newly visible surfaces for ghosting or loss of detail.

### TAAU / temporal upscaling

Reconstructs a larger image over time from lower-resolution render samples. Assess render scale, motion vectors, history rejection, and any masks the particular algorithm expects. Compare quality during real camera and character motion.

### MSAA / FXAA / SMAA

MSAA samples geometry coverage multiple times per pixel. FXAA and SMAA are image-space edge techniques in their common modes. Compare geometry edges, specular shimmer, text, and cost on the supported renderer.

### Ghosting

Stale image history persists as trails or smears. Compare motion vectors, rejection of changed pixels, and other temporal effects. Reproduce against a high-contrast background with the candidate history effect toggled.

### Disocclusion

A surface becomes visible after another surface moves out of the way. Its previous screen-space history may be invalid. Test rapid movement past thin foreground objects and check history validation and fallback.

### Motion vectors

Encode projected motion between frames to support reprojection and other effects. Verify camera motion, object motion, deforming meshes, and resets after teleports or camera cuts.

### Denoising (SVGF / a-trous)

Filters noisy low-sample estimates. SVGF combines temporal information with variance-guided spatial filtering. An à-trous filter is a multiscale spatial tool often used within denoisers. Check edge retention, motion, and temporal lag.

### Specular aliasing

High-frequency specular features produce sparkling or flickering under motion. Check normal-map variance, roughness filtering, and sampling. Compare a slow pan at several viewing distances.

### Mip mapping

Uses prefiltered texture levels to match sampling footprint and reduce aliasing. Check cutouts, normal maps, and render-scale changes for disappearing details or shimmer.

### Anisotropic filtering

Uses a better approximation of an elongated texture footprint, often improving grazing-angle detail. Test on floors or roads in motion and check bandwidth on target hardware.

### Temporal stability / flicker

Measures how reliably detail persists from frame to frame. Reproduce camera movement with matched settings and isolate shadow, alpha, texture, and temporal history effects.

### Blue noise / dithering

Dithering adds or redistributes error to make quantization artifacts less visible. Blue-noise patterns concentrate error at higher spatial frequencies. Check banding and temporal shimmer after the actual output transform.
