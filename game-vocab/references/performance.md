# Performance

Capture a repeatable path on target hardware. Record build, resolution, quality settings, renderer, workload, and measurement point. Compare multiple runs under matched settings. Use cold and warm runs when caching or first-use stalls may explain the result.

### Frame budget

The time available to deliver a frame is `1000 / target FPS` milliseconds, about 16.67 ms at 60 FPS. CPU and GPU work can overlap. Measure the critical path on a timeline and capture presentation intervals.

### Frame pacing

Regularity of when frames reach the display. Capture displayed intervals where available and name any proxy based on app or present timing. Check how caps, VSync, variable refresh, and frame generation affect the measure. [PresentMon metric definitions](https://github.com/GameTechDev/PresentMon/blob/main/README-ConsoleApplication.md#csv-columns)

### Percentile frame times (p99 / 1 % lows)

The 99th percentile of frame duration marks roughly the slowest 1% threshold. A tool's “1% low FPS” may use a different aggregation over slow frames. Record the statistic and calculation, workload, sample count, and duration. Compare p95, p99, and outlier counts against project budgets in milliseconds.

### Hitches / stutter

A hitch is a disruptive frame-time spike. Stutter can also come from repeated pacing or update irregularity. Mark the event and inspect a timeline for I/O, scene instantiation, compilation, CPU waits, or GPU work. Compare first traversal, repeat traversal, and an identical stationary control.

### CPU-bound vs GPU-bound

Identifies the limiting stage of rendering or simulation throughput. Inspect CPU and GPU timelines and change one relevant variable, such as render scale. If a cap or wait dominates, check that first before attributing the limit.

### Bandwidth-bound / fill-rate-bound

A workload can be limited by memory transfers or by how many pixels and samples are processed. Check vendor counters and run controlled changes to render resolution, target formats, texture traffic, and overdraw.

### Draw calls

Commands to render batches of geometry. Use the count to find submission overhead, then verify CPU and GPU timing. Combining calls can worsen culling or increase overdraw.

### State changes

Switches of pipelines, materials, textures, or render targets. Group compatible work when the profiler identifies state or submission cost, while preserving the ordering needed by transparent surfaces.

### Instancing / batching

Instancing renders multiple copies of shared geometry with per-instance data. Batching groups compatible rendering work. Measure submission savings, locality, and culling behavior before merging large groups.

### GPU-driven rendering

Shifts work such as visibility, LOD selection, or draw generation from the CPU to the GPU. Compare the reduction in CPU submissions with GPU overhead and check supported device paths.

### Indirect draws

Read drawing arguments from a buffer, often filled by GPU work. Validate synchronization, buffer bounds, worst-case command count, and fallback support.

### LOD (level of detail)

Chooses a representation based on projected size or another relevance measure. Check the silhouette, transition stability, distance thresholds, and performance gain across representative camera motion.

### HLOD

Uses a coarser proxy for a group of objects, often combining meshes or materials for distant rendering. Verify handoff to individual objects, occlusion, lighting, and memory cost.

### Impostors

Replace complex distant geometry with a sampled approximation, such as an atlas of billboard views. Test silhouette, parallax, shadows, and transitions from multiple camera angles.

### Culling (frustum, occlusion, distance, small-object)

Skips work for objects outside the view, hidden, too distant, or too small for the selected policy. Validate conservative visibility at camera cuts, edges, and moving occluders. Measure the culling work as well as the work it removes.

### Hierarchical Z-buffer (HZB)

An image pyramid of conservative depth bounds for queries such as occlusion. Choose reduction for the depth convention and test newly revealed objects. Prior-frame depth needs special handling for camera or object motion.

### Streaming

Loads and unloads resources as needed within an I/O, memory, and frame budget. Budget asynchronous load and final instantiation separately. Test fast traversal, backtracking, and low-memory conditions.

### Asset compression (texture, mesh)

Uses smaller representations to cut transfer or storage cost. Match texture encoding to target GPUs and data types and compare mesh quantization error at the closest intended view. Measure shipped size, memory, decode cost, and quality independently.

### Shader precompilation / pipeline cache

Reduces first-use pipeline creation stalls through precompilation, warmup, or caching where available. Test the same material and effect sequence with cold and warm caches on target driver versions.

### Shader permutations

Distinct compiled variants across feature combinations. Count variants used in representative content and check how option combinations affect compile time, cache size, and runtime cost before trading variants for branches.

### Register pressure / occupancy

High register use can limit how many GPU wavefronts or warps reside concurrently. Use hardware counters to see whether low occupancy contributes to a real bottleneck before changing shader code.

### Async compute

Potentially overlaps independent GPU compute and graphics work. Verify device and queue support, barriers, and actual overlap. Compare with a serial schedule on target hardware.

### Time slicing / amortization

Spreads work across multiple updates. Cap the time or item count per frame and specify maximum result staleness. Test a backlog large enough to reach the cap.

### Job system / multithreading

Breaks CPU work into concurrent jobs. Measure scheduling overhead and synchronization, respect API thread ownership, and apply results safely. Test ordering and responsiveness under heavy load.

### Data-oriented design / cache locality

Organizes data around hot access patterns and processing order. Profile actual cache or iteration cost and compare layout changes on a representative large workload.

### Memory pools / allocation-free frames

Reuse objects or buffers to reduce hot-path allocation costs. Confirm allocation is a bottleneck and test clean reset, peak capacity, and behavior when the pool is exhausted.

### Dynamic resolution / upscaling

Varies internal rendering resolution or reconstructs a larger output from a smaller image. Choose bounds and hysteresis from the GPU budget. Check HUD resolution, temporal artifacts, and behavior during fast transitions.

### Variable rate shading (VRS)

Reduces shading frequency in selected screen regions or samples on supported hardware. Quantify the GPU gain and compare image quality for peripheral detail, thin geometry, and motion.

### Profiling / GPU timers

Measures where time goes through traces and timestamp queries. Capture representative CPU and GPU work along with frame pacing. When the cause is unknown, isolate one stage or effect at a time.

### Overdraw

Processes the same pixel multiple times, often due to stacked transparency or foliage. Use an overdraw view or GPU counters to identify the costly layers. Compare cutouts, coverage, and visual quality before changing materials.

### Thermal throttling

A device reduces clocks as thermal or power limits are reached. Measure long enough to see steady-state behavior on target devices. Record temperature or clock evidence alongside frame time and quality settings.

### Frame time vs FPS

Frame duration in ms is additive for sequential work. FPS is the reciprocal rate. Compare costs in milliseconds and calculate aggregate throughput from frames over elapsed time.

### Physics step budget / spiral of death

When fixed steps cost more than the simulation can sustain, accumulating backlog can require ever more work. Set a catch-up budget and decide how to handle excess time or workload. Test prolonged overload and recovery without silently changing game rules.
