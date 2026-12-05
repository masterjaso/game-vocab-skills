# Responsiveness

Separate local acknowledgement from the eventual result. Measure the time between input, local feedback, and completion so a slow path can be assigned to UI, loading, or the network.

### Perceived latency

How long an operation feels to the player. Capture input-to-feedback time separately from completion time. A timestamp inside the game establishes software timing. A display measurement also captures presentation and scanout.

### Optimistic UI

Shows a reversible prediction while authority processes the action. Represent pending, confirmed, rejected, and unknown outcomes. Correlate updates by operation ID and reconcile with authoritative state on conflicts or reconnect. Use pending acknowledgement when premature success would be misleading, such as granting a durable reward.

### Graceful degradation

Preserves a useful experience when a resource, service, or feature is unavailable. Specify the fallback, timeouts, and recovery signal. Test the missing dependency and the transition back to full behavior.

### Progressive enhancement

Starts with a playable baseline and adds features on supported configurations. Determine eligibility from feature support and validated settings. Test both tiers and an unsupported device.

### Skeleton screens / placeholders

Reserve the shape of loading content with a temporary representation. Keep layout stable when content arrives and provide accessible loading status. Check failure and reduced-motion behavior for animated placeholders.

### Instant feedback

Acknowledges an action immediately, for example through a pressed state. Give it meaning distinct from a completed operation. Test acknowledgement and completion separately under artificial delay.

### Debounce / throttle

Debounce waits for a pause in input. Throttle limits execution frequency during continuous input. Define whether the first and last events are delivered and test a dense burst as well as an isolated event.

### Prefetching

Loads data likely to be needed soon. Estimate memory, bandwidth, and hit rate. Compare measured load time and memory with prefetch on and off, including when the prediction is wrong.

### Loading masking (corridors, elevators, fades)

Places a transition or activity over real loading time. Tie completion to the load state and define slow, failed, and cancelled outcomes. Check a cold load on the slowest supported storage.

### Response-time limits (0.1 s / 1 s / 10 s)

Classic UI heuristics describe immediate response, preserving the user's train of thought, and sustaining attention. Apply them to ordinary interface waits with context. Gameplay input and network correction need separately measured targets. [Nielsen's response-time guidance](https://www.nngroup.com/articles/response-times-3-important-limits/)

### Progress indication (determinate vs indeterminate)

Determinate progress represents measurable work. Indeterminate status acknowledges work whose remainder is unknown. Use real progress or stage names, include an error state, and test when one stage takes far longer than expected.
