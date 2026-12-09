# Sky, air and water

Establish exposure, scale, weather, and camera path before tuning. Test water from both above and below the surface. Check supported alternatives for any effect that depends on a particular renderer.

**Browse:** [Atmosphere and weather](#atmosphere-and-weather) · [Water surfaces and underwater views](#water-surfaces-and-underwater-views)

## Atmosphere and weather

### Physically based sky / atmospheric scattering

Models how particles and molecules scatter sunlight across the sky.

- **Say this to an AI:** “Use a physically based sky and compare sunrise, midday and sunset with exposure controlled.”
- **Tune / apply:** Tune sun angle and atmospheric properties against a reference.
- **Check:** Check transitions across the horizon and different times of day.

### Aerial perspective

Atmosphere attenuates distant objects and adds scattered light, shifting contrast and colour with distance.

- **Say this to an AI:** “Give distant ridges lower contrast based on atmosphere and distance without washing out near geometry.”
- **Check:** Check near, mid, and far geometry and consistency with the sky.
- **Distinguish:** Distant haze affects the view along a long path; height fog varies with elevation and can be prominent nearby.

### Volumetric fog / froxels

Models fog in a volume. A froxel is a cell in a camera-frustum-aligned grid used by some volumetric renderers.

- **Say this to an AI:** “Add localized volumetric fog and check resolution, flicker and GPU cost along the actual traversal path.”
- **Check:** Check grid range, local lights, temporal trails, and GPU cost.

### God rays / light shafts

Visible shafts form when scattering media and occlusion reveal a light's path. Volumetric and screen-space approximations have different off-screen and depth behavior.

- **Say this to an AI:** “Make shafts follow the openings and light direction, and check the effect when the light or occluder leaves view.”
- **Check:** Test with the light just outside the view.

### Volumetric clouds

Represent cloud density in 3D and approximate light transport through it.

- **Say this to an AI:** “Compare cloud layer detail, temporal noise and cost from both ground level and above.”
- **Check:** Test layering, lighting, animation, and temporal reconstruction at the intended altitude and camera speed.

### Participating media

Media such as fog or water scatter, absorb, or emit light along a path.

- **Say this to an AI:** “Specify whether the medium absorbs, scatters or emits light and test the same volume against two backgrounds.”
- **Check:** Verify coefficients, distance units, and the role of anisotropy in the chosen model.

### Height fog

Fog density varies with world height, commonly increasing near ground or in low areas.

- **Say this to an AI:** “Set fog height against terrain elevation and compare smooth transitions through valleys and slopes.”
- **Check:** Check altitude changes, large scale transitions, and how it intersects with the sky and water.

### Rain / rain streaks / splashes

Rain can combine falling particles, impacts, surface wetness, and audio.

- **Say this to an AI:** “Use coordinated streaks and splashes that respond to wind and shelter; make the rain read at gameplay speed.”
- **Tune / apply:** Scale effects by visibility and budget, including when the camera moves quickly.
- **Check:** Check shelter boundaries and nearby impacts.

## Water surfaces and underwater views

### FFT ocean

Synthesizes waves by transforming a frequency-domain spectrum into surface displacement.

- **Say this to an AI:** “Match ocean wave scales to the scene and check repeating patterns, CPU/GPU cost and shoreline behavior separately.”
- **Tune / apply:** Match any gameplay or buoyancy approximation where disagreement would be visible.
- **Check:** Check cascade scales, repetition, normals, and render cost.

### Foam / whitecaps

Foam indicates wave breaking and interaction with shore or objects.

- **Say this to an AI:** “Drive foam from breaking waves or edges where water churns; check that it fades instead of tiling visibly.”
- **Check:** Test foam generation, advection, and decay across sea states and avoid persistent masks that move with the camera.

### Shoreline wetness

A changing moisture zone near the waterline affects surface colour and roughness.

- **Say this to an AI:** “Darken and smooth the shore only within a believable waterline range, then test rising and falling water.”
- **Tune / apply:** Set how it follows water level and how it dries.
- **Check:** Test tides, receding waves, and transitions into dry terrain.

### Underwater scattering / absorption

Water attenuates light by wavelength and adds scattered light.

- **Say this to an AI:** “Check water clarity and color at several depths and through the above-water to underwater transition.”
- **Tune / apply:** Use parameters appropriate to water type and viewing distance.
- **Check:** Compare surface entry, shallow water, and long views below the surface.

### Refraction

Light changes direction through media of different refractive indices. Screen-space distortions approximate it using available framebuffer data.

- **Say this to an AI:** “Make submerged geometry distort plausibly without pulling objects in front of the water into its refraction.”
- **Check:** Test foreground intersections, surface edges, and off-screen limitations.
- **Distinguish:** Refraction bends the view through a medium; reflection shows a contribution from light bounced back toward the observer.
