# Geometry and detail

Use representative camera distances, lighting, and animation. Check visual quality together with the rendering cost and the renderer's feature set.

### Virtualized geometry / meshlets

Meshlets are small clusters of primitives. Virtualized geometry is a larger system for selecting and streaming detailed representations, which may use clustered geometry. Verify actual engine support and behavior on deformation, materials, and target hardware. [Epic's Nanite documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine)

### Mesh shaders

A hardware/API feature that can process and emit groups of geometry using programmable workgroups. Verify device support, workload fit, and the alternate rendering path.

### Alpha to coverage

Converts material alpha to a multisample coverage mask. It needs a suitable multisampled target to provide useful intermediate coverage. Test edge quality and sample count with foliage at distance.

### Alpha testing vs alpha blending

Alpha testing discards samples below a threshold. Alpha blending combines a surface with what is already rendered. Choose by expected coverage and transparency, then test depth writes, overlapping layers, and motion.

### Order-independent transparency

Methods reduce dependence on draw order for transparent objects. Weighted blended OIT is approximate, while techniques that store fragments can trade memory for accuracy. Compare intersecting transparent layers and evaluate bandwidth.

### Hair and fur strands

Represented by strands, cards, or shells depending on target fidelity and budget. Test silhouette, anisotropic highlights, transparency, and motion under the intended lighting.

### Cloth simulation

Simulates fabric deformation and collisions. Budget simulation detail, collision proxies, and updates by distance. Test clipping in the most extreme poses and fallback behavior.

### Skinning / blend shapes

Skinning deforms vertices by skeletal transforms and weights. Blend shapes mix authored vertex offsets. Test extremes and combinations, and verify export conventions and GPU cost for the expected character count.

### Silhouette detail

The contour that makes a subject recognizable. Assign geometry detail to important outlines and compare each LOD at the size it will actually appear.

### Bevelled edges / edge wear

A bevel changes the edge profile and catches light. Edge wear changes surface appearance near edges. Evaluate both at the nearest intended view and decide whether geometry or textures should carry each detail.

### Triangle budget

A geometry limit for a scene or asset class. Derive it from total visible complexity, LODs, overdraw, and target-hardware profiles. Check worst-case visibility and memory.

### Tangents and smoothing groups

Smoothing controls which normals are continuous. Tangents define the frame for tangent-space normal maps. Verify that the modeling tool, baker, exporter, and engine use compatible tangent conventions and matching seams.
