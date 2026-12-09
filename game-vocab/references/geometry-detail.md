# Geometry and detail

Use representative camera distances, lighting, and animation. Check visual quality together with the rendering cost and the renderer's feature set.

**Browse:** [Geometry pipelines](#geometry-pipelines) · [Coverage and transparency](#coverage-and-transparency) · [Deformation and authored detail](#deformation-and-authored-detail)

## Geometry pipelines

### Virtualized geometry / meshlets

Meshlets are small clusters of primitives. Virtualized geometry is a larger system for selecting and streaming detailed representations, which may use clustered geometry.

- **Say this to an AI:** “Compare the supported virtualized-geometry path with conventional LOD on animated and static assets before assuming either wins.”
- **Check:** Verify actual engine support and behavior on deformation, materials, and target hardware.
- **Reference:** [Epic's Nanite documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine)

### Mesh shaders

A hardware/API feature that can process and emit groups of geometry using programmable workgroups.

- **Say this to an AI:** “Use mesh shaders only if target hardware supports them and a measured geometry workload benefits; preserve a fallback.”
- **Check:** Verify device support, workload fit, and the alternate rendering path.

## Coverage and transparency

### Alpha to coverage

Converts material alpha to a multisample coverage mask. It needs a suitable multisampled target to provide useful intermediate coverage.

- **Say this to an AI:** “Compare alpha-to-coverage with the current foliage cutout at actual MSAA settings, including fine leaves in motion.”
- **Check:** Test edge quality and sample count with foliage at distance.
- **Distinguish:** Alpha-to-coverage converts opacity into a sample mask when supported; alpha blending composites colors and cares about layer order.

### Alpha testing vs alpha blending

Alpha testing discards samples below a threshold. Alpha blending combines a surface with what is already rendered.

- **Say this to an AI:** “Use alpha testing when a surface can be cut out, and reserve blending for genuinely partial coverage.”
- **Tune / apply:** Choose by expected coverage and transparency.
- **Check:** Test depth writes, overlapping layers, and motion.

### Order-independent transparency

Methods reduce dependence on draw order for transparent objects. Weighted blended OIT is approximate, while techniques that store fragments can trade memory for accuracy.

- **Say this to an AI:** “Reproduce intersecting transparent surfaces and compare available order-independent techniques for visual errors and cost.”
- **Check:** Compare intersecting transparent layers and evaluate bandwidth.

## Deformation and authored detail

### Hair and fur strands

Represented by strands, cards, or shells depending on target fidelity and budget.

- **Say this to an AI:** “Keep the hair silhouette and motion readable while profiling strand count, transparency and the low-end fallback.”
- **Check:** Test silhouette, anisotropic highlights, transparency, and motion under the intended lighting.

### Cloth simulation

Simulates fabric deformation and collisions. Budget simulation detail, collision proxies, and updates by distance.

- **Say this to an AI:** “Test cloth in a repeatable animation with fast turns, obstacle contacts and a clear recovery when it stretches too far.”
- **Check:** Test clipping in the most extreme poses and fallback behavior.

### Skinning / blend shapes

Skinning deforms vertices by skeletal transforms and weights.

- **Say this to an AI:** “Use skeletal deformation for broad motion and corrective shapes for the named pose; verify weighting at extreme bends.”
- **Tune / apply:** Blend shapes mix authored vertex offsets.
- **Check:** Test extremes and combinations, and verify export conventions and GPU cost for the expected character count.
- **Distinguish:** Skinning uses joint transforms; blend shapes move vertices toward authored targets and can correct poses driven by skinning.

### Silhouette detail

The contour that makes a subject recognizable. Assign geometry detail to important outlines and compare each LOD at the size it will actually appear.

- **Say this to an AI:** “Spend geometry on the silhouette from normal viewing distance, then check whether interior detail can be baked to textures.”
- **Check:** View the result at real camera distances and compare the outline with the bake-only version; keep geometry only for visible gains.

### Bevelled edges / edge wear

A bevel changes the edge profile and catches light. Edge wear changes surface appearance near edges.

- **Say this to an AI:** “Add bevel width where an edge should catch light; keep material wear separate and confirm highlights at scale.”
- **Check:** Evaluate both at the nearest intended view and decide whether geometry or textures should carry each detail.

### Triangle budget

A geometry limit for a scene or asset class. Derive it from total visible complexity, LODs, overdraw, and target-hardware profiles.

- **Say this to an AI:** “Set a geometry budget for the busiest view and measure submitted and visible cost rather than counting only source assets.”
- **Check:** Measure submitted and visible geometry, resident memory, and GPU time on the busiest intended path.

### Tangents and smoothing groups

Smoothing controls which normals are continuous. Tangents define the frame for tangent-space normal maps.

- **Say this to an AI:** “Fix shading seams by checking normals, tangents, UV splits and export settings on the shipped asset.”
- **Check:** Verify that the modeling tool, baker, exporter, and engine use compatible tangent conventions and matching seams.
