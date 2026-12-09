# Performance

Capture a repeatable path on target hardware. Record build, resolution, quality settings, renderer, workload, and measurement point. Compare multiple runs under matched settings. Use cold and warm runs when caching or first-use stalls may explain the result.

**Browse:** [Measurement and bottlenecks](#measurement-and-bottlenecks) · [Drawing and visibility](#drawing-and-visibility) · [Loading and pipelines](#loading-and-pipelines) · [Scheduling, memory and quality](#scheduling-memory-and-quality) · [Profiling and sustained performance](#profiling-and-sustained-performance)

## Measurement and bottlenecks

### Frame budget

The time available to deliver a frame is `1000 / target FPS` milliseconds, about 16.67 ms at 60 FPS. CPU and GPU work can overlap.

- **Say this to an AI:** “Allocate a frame budget for the target devices and report CPU, GPU and presentation timing instead of adding overlapping times.”
- **Check:** Measure the critical path on a timeline and capture presentation intervals.

### Frame pacing

Regularity of when frames reach the display.

- **Say this to an AI:** “Compare frame intervals on a repeatable traversal even when both builds report the same average FPS.”
- **Check:** Capture displayed intervals where available and name any proxy based on app or present timing. Check how caps, VSync, variable refresh, and frame generation affect the measure.
- **Distinguish:** Average throughput can improve while the frequency and severity of visibly uneven frames worsen.
- **Reference:** [PresentMon metric definitions](https://github.com/GameTechDev/PresentMon/blob/main/README-ConsoleApplication.md#csv-columns)

### Percentile frame times (p99 / 1 % lows)

The 99th percentile of frame duration marks roughly the slowest 1% threshold. A tool's “1% low FPS” may use a different aggregation over slow frames.

- **Say this to an AI:** “Show p99 frame time and the measurement window; report a 1% low only with its calculation defined.”
- **Check:** Record the statistic and calculation, workload, sample count, and duration. Compare p95, p99, and outlier counts against project budgets in milliseconds.

### Hitches / stutter

A hitch is a disruptive frame-time spike. Stutter can also come from repeated pacing or update irregularity. Mark the event and inspect a timeline for I/O, scene instantiation, compilation, CPU waits, or GPU work.

- **Say this to an AI:** “Find the hitch at the door by correlating a frame timeline with first-use loading, allocation and shader work.”
- **Check:** Compare first traversal, repeat traversal, and an identical stationary control.

### CPU-bound vs GPU-bound

Identifies the limiting stage of rendering or simulation throughput.

- **Say this to an AI:** “Change render resolution without changing simulation load to help isolate the bottleneck, then verify with timers.”
- **Tune / apply:** If a cap or wait dominates, check that first before attributing the limit.
- **Check:** Inspect CPU and GPU timelines and change one relevant variable, such as render scale.

### Bandwidth-bound / fill-rate-bound

A workload can be limited by memory transfers or by how many pixels and samples are processed.

- **Say this to an AI:** “Separate memory traffic from overdraw and shading work using a controlled resolution or material experiment.”
- **Check:** Check vendor counters and run controlled changes to render resolution, target formats, texture traffic, and overdraw.

## Drawing and visibility

### Draw calls

Commands to render batches of geometry.

- **Say this to an AI:** “Identify where draw submissions dominate CPU time before combining assets and losing culling granularity.”
- **Tune / apply:** Use the count to find submission overhead. Combining calls can worsen culling or increase overdraw.
- **Check:** Use the same camera path to measure draw count, CPU submission time, and GPU duration before and after batching.
- **Distinguish:** A draw call submits work; fewer calls need not imply fewer shaded samples, triangles, or state transitions.

### State changes

Switches of pipelines, materials, textures, or render targets. Group compatible work when the profiler identifies state or submission cost, while preserving the ordering needed by transparent surfaces.

- **Say this to an AI:** “Sort batches where it preserves visual order, and compare pipeline or material state changes before and after.”
- **Check:** Use the same camera path to compare pipeline and descriptor change counts, CPU submission time and visible output before and after grouping.

### Instancing / batching

Instancing renders multiple copies of shared geometry with per-instance data. Batching groups compatible rendering work.

- **Say this to an AI:** “Instance repeated props that share geometry and material; measure submission cost and verify per-instance culling behavior.”
- **Check:** Measure submission savings, locality, and culling behavior before merging large groups.

### GPU-driven rendering

Shifts work such as visibility, LOD selection, or draw generation from the CPU to the GPU.

- **Say this to an AI:** “Keep visibility and draw-count selection on the GPU only if the representative scene justifies the complexity.”
- **Check:** Compare the reduction in CPU submissions with GPU overhead and check supported device paths.

### Indirect draws

Read drawing arguments from a buffer, often filled by GPU work.

- **Say this to an AI:** “Use indirect draw arguments with a trustworthy source count and verify zero-visible, overflow and fallback cases.”
- **Check:** Validate synchronization, buffer bounds, worst-case command count, and fallback support.

### LOD (level of detail)

Chooses a representation based on projected size or another relevance measure.

- **Say this to an AI:** “Tune mesh transitions by projected size and check both silhouette and popping on the actual camera path.”
- **Check:** Check the silhouette, transition stability, distance thresholds, and performance gain across representative camera motion.
- **Distinguish:** LOD simplifies an individual object; [HLOD](#hlod) represents groups with farther-distance proxies.

### HLOD

Uses a coarser proxy for a group of objects, often combining meshes or materials for distant rendering.

- **Say this to an AI:** “Test merging distant clusters into an HLOD proxy; compare draw count, culling, detail and transition pops.”
- **Check:** Verify handoff to individual objects, occlusion, lighting, and memory cost.

### Impostors

Replace complex distant geometry with a sampled approximation, such as an atlas of billboard views.

- **Say this to an AI:** “Use impostors only where the silhouette and depth cues survive the expected range of view angles.”
- **Check:** Test silhouette, parallax, shadows, and transitions from multiple camera angles.

### Culling (frustum, occlusion, distance, small-object)

Skips work for objects outside the view, hidden, too distant, or too small for the selected policy.

- **Say this to an AI:** “Cull work that cannot affect the image, then test rapid turns, nearby occluders and edge visibility.”
- **Check:** Validate conservative visibility at camera cuts, edges, and moving occluders. Measure the culling work as well as the work it removes.

### Hierarchical Z-buffer (HZB)

An image pyramid of conservative depth bounds for queries such as occlusion.

- **Say this to an AI:** “Prototype depth-pyramid occlusion on one busy area and check conservative behavior with narrow gaps or moving occluders.”
- **Tune / apply:** Choose reduction for the depth convention. Prior-frame depth needs special handling for camera or object motion.
- **Check:** Move behind, then out from a moving occluder; confirm a newly revealed target survives conservative culling without a visible hole.

## Loading and pipelines

### Streaming

Loads and unloads resources as needed within an I/O, memory, and frame budget. Budget asynchronous load and final instantiation separately.

- **Say this to an AI:** “Stream a repeatable traversal from cold storage and report whether CPU decode, I/O or upload is on the critical path.”
- **Check:** Test fast traversal, backtracking, and low-memory conditions.

### Asset compression (texture, mesh)

Uses smaller representations to cut transfer or storage cost.

- **Say this to an AI:** “Compare compressed assets on the target devices for visual parity, download size, runtime memory and decode cost.”
- **Tune / apply:** Match texture encoding to target GPUs and data types.
- **Check:** Compare mesh quantization error at the closest intended view. Measure shipped size, memory, decode cost, and quality independently.

### Shader precompilation / pipeline cache

Reduces first-use pipeline creation stalls through precompilation, warmup, or caching where available.

- **Say this to an AI:** “Find pipelines created on the first visible use and verify cache warmup on a genuinely cold install.”
- **Check:** Test the same material and effect sequence with cold and warm caches on target driver versions.
- **Distinguish:** Warming a previously built pipeline is not the same as compiling every possible shader combination on every target.

### Shader permutations

Distinct compiled variants across feature combinations. Count variants used in representative content and check how option combinations affect compile time, cache size, and runtime cost before trading variants for branches.

- **Say this to an AI:** “Count combinations actually shipped and remove redundant shader variants only after verifying affected materials and targets.”
- **Check:** Compare variant counts and clean-build startup on the targeted tier; verify that affected material and quality combinations still render.

## Scheduling, memory and quality

### Register pressure / occupancy

High register use can limit how many GPU wavefronts or warps reside concurrently.

- **Say this to an AI:** “Check whether fewer registers improve GPU time without introducing costly spills or hurting image quality.”
- **Tune / apply:** Use hardware counters to see whether low occupancy contributes to a real bottleneck before changing shader code.
- **Check:** Record compiler registers and spills alongside measured GPU time on the same workload; occupancy by itself is not the success metric.

### Async compute

Potentially overlaps independent GPU compute and graphics work.

- **Say this to an AI:** “Overlap eligible work only when measurements show spare capacity; compare barriers and wall-clock GPU cost.”
- **Check:** Verify device and queue support, barriers, and actual overlap. Compare with a serial schedule on target hardware.

### Time slicing / amortization

Spreads work across multiple updates. Cap the time or item count per frame and specify maximum result staleness.

- **Say this to an AI:** “Spread expensive noncritical work across frames with a time budget and verify it still completes under sustained load.”
- **Check:** Reach the budget cap on a repeatable workload; record maximum slice time, backlog high-water mark and eventual completion.
- **Distinguish:** Time slicing distributes work across frames; async compute or CPU jobs overlap eligible work.

### Job system / multithreading

Breaks CPU work into concurrent jobs.

- **Say this to an AI:** “Split independent work, measure scheduling and synchronization overhead, and preserve deterministic ownership of mutable state.”
- **Check:** Measure scheduling overhead and synchronization, respect API thread ownership, and apply results safely. Test ordering and responsiveness under heavy load.

### Data-oriented design / cache locality

Organizes data around hot access patterns and processing order.

- **Say this to an AI:** “Group hot data by the access pattern measured in the profiler and check cache behavior on target hardware.”
- **Check:** Profile actual cache or iteration cost and compare layout changes on a representative large workload.

### Memory pools / allocation-free frames

Reuse objects or buffers to reduce hot-path allocation costs.

- **Say this to an AI:** “Reuse objects on a measured allocation hot path; verify reset, growth behavior and retained memory after leaving the scene.”
- **Check:** Confirm allocation is a bottleneck and test clean reset, peak capacity, and behavior when the pool is exhausted.

### Dynamic resolution / upscaling

Varies internal rendering resolution or reconstructs a larger output from a smaller image.

- **Say this to an AI:** “Hold the target frame budget using resolution scaling; record resolution over time and check stability and UI clarity.”
- **Tune / apply:** Choose bounds and hysteresis from the GPU budget.
- **Check:** Check HUD resolution, temporal artifacts, and behavior during fast transitions.

### Variable rate shading (VRS)

Reduces shading frequency in selected screen regions or samples on supported hardware. Quantify the GPU gain and compare image quality for peripheral detail, thin geometry, and motion.

- **Say this to an AI:** “Vary shading rate only where supported and compare clarity at depth edges, text and motion.”
- **Check:** Use matched captures with the effect on and off; inspect text, thin edges and motion and compare GPU time.

## Profiling and sustained performance

### Profiling / GPU timers

Measures where time goes through traces and timestamp queries.

- **Say this to an AI:** “Capture CPU and GPU timing at named boundaries on the same route; explain what each number actually measures.”
- **Tune / apply:** When the cause is unknown, isolate one stage or effect at a time.
- **Check:** Capture representative CPU and GPU work along with frame pacing.

### Overdraw

Processes the same pixel multiple times, often due to stacked transparency or foliage.

- **Say this to an AI:** “Measure repeated pixel shading with representative transparent effects before changing layers or render order.”
- **Tune / apply:** Use an overdraw view or GPU counters to identify the costly layers.
- **Check:** Compare cutouts, coverage, and visual quality before changing materials.

### Thermal throttling

A device reduces clocks as thermal or power limits are reached.

- **Say this to an AI:** “Run a sustained target-device session and correlate clock, temperature and frame timings before blaming shaders.”
- **Check:** Measure long enough to see steady-state behavior on target devices. Record temperature or clock evidence alongside frame time and quality settings.

### Frame time vs FPS

Frame duration in ms is additive for sequential work. FPS is the reciprocal rate.

- **Say this to an AI:** “Report frame timing in milliseconds, not just FPS, and show how far from the target budget the slow frames are.”
- **Check:** Compare costs in milliseconds and calculate aggregate throughput from frames over elapsed time.

### Physics step budget / spiral of death

When fixed steps cost more than the simulation can sustain, accumulating backlog can require ever more work.

- **Say this to an AI:** “Bound catch-up simulation under a stall and verify how the game recovers instead of accumulating endless backlog.”
- **Tune / apply:** Set a catch-up budget and decide how to handle excess time or workload.
- **Check:** Test prolonged overload and recovery without silently changing game rules.
