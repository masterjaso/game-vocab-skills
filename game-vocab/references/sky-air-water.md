# Sky, air and water

Establish exposure, scale, weather, and camera path before tuning. Test water from both above and below the surface. Check supported alternatives for any effect that depends on a particular renderer.

### Physically based sky / atmospheric scattering

Models how particles and molecules scatter sunlight across the sky. Tune sun angle and atmospheric properties against a reference and check transitions across the horizon and different times of day.

### Aerial perspective

Atmosphere attenuates distant objects and adds scattered light, shifting contrast and colour with distance. Check near, mid, and far geometry and consistency with the sky.

### Volumetric fog / froxels

Models fog in a volume. A froxel is a cell in a camera-frustum-aligned grid used by some volumetric renderers. Check grid range, local lights, temporal trails, and GPU cost.

### God rays / light shafts

Visible shafts form when scattering media and occlusion reveal a light's path. Volumetric and screen-space approximations have different off-screen and depth behavior. Test with the light just outside the view.

### Volumetric clouds

Represent cloud density in 3D and approximate light transport through it. Test layering, lighting, animation, and temporal reconstruction at the intended altitude and camera speed.

### Participating media

Media such as fog or water scatter, absorb, or emit light along a path. Verify coefficients, distance units, and the role of anisotropy in the chosen model.

### Height fog

Fog density varies with world height, commonly increasing near ground or in low areas. Check altitude changes, large scale transitions, and how it intersects with the sky and water.

### Rain / rain streaks / splashes

Rain can combine falling particles, impacts, surface wetness, and audio. Check shelter boundaries and nearby impacts. Scale effects by visibility and budget, including when the camera moves quickly.

### FFT ocean

Synthesizes waves by transforming a frequency-domain spectrum into surface displacement. Check cascade scales, repetition, normals, and render cost. Match any gameplay or buoyancy approximation where disagreement would be visible.

### Foam / whitecaps

Foam indicates wave breaking and interaction with shore or objects. Test foam generation, advection, and decay across sea states and avoid persistent masks that move with the camera.

### Shoreline wetness

A changing moisture zone near the waterline affects surface colour and roughness. Set how it follows water level and how it dries, then test tides, receding waves, and transitions into dry terrain.

### Underwater scattering / absorption

Water attenuates light by wavelength and adds scattered light. Use parameters appropriate to water type and viewing distance. Compare surface entry, shallow water, and long views below the surface.

### Refraction

Light changes direction through media of different refractive indices. Screen-space distortions approximate it using available framebuffer data. Test foreground intersections, surface edges, and off-screen limitations.
