# Responsiveness

Separate local acknowledgement from the eventual result. Measure the time between input, local feedback, and completion so a slow path can be assigned to UI, loading, or the network.

**Browse:** [Acknowledgement and fallback](#acknowledgement-and-fallback) · [Scheduling and loading](#scheduling-and-loading) · [Waiting and progress](#waiting-and-progress)

## Acknowledgement and fallback

### Perceived latency

How long an operation feels to the player.

- **Say this to an AI:** “Measure click-to-local feedback separately from server completion; improve the part players notice before any networking change.”
- **Tune / apply:** A timestamp inside the game establishes software timing. A display measurement also captures presentation and scanout.
- **Check:** Capture input-to-feedback time separately from completion time.

### Optimistic UI

Shows a reversible prediction while authority processes the action. Represent pending, confirmed, rejected, and unknown outcomes. Correlate updates by operation ID and reconcile with authoritative state on conflicts or reconnect.

- **Say this to an AI:** “Show the selected gear as pending immediately, then resolve it against the server reply and recover visibly from rejection.”
- **Tune / apply:** Use pending acknowledgement when premature success would be misleading, such as granting a durable reward.
- **Check:** Simulate a delay, a rejection and a reconnect; confirm the pending display distinguishes each and a late update does not overwrite a newer choice.
- **Distinguish:** [Instant feedback](#instant-feedback) can acknowledge the click without previewing a successful result.

### Graceful degradation

Preserves a useful experience when a resource, service, or feature is unavailable.

- **Say this to an AI:** “Keep core play usable when a secondary service or quality feature is unavailable; label the limitations and recovery.”
- **Tune / apply:** Specify the fallback, timeouts, and recovery signal.
- **Check:** Test the missing dependency and the transition back to full behavior.

### Progressive enhancement

Starts with a playable baseline and adds features on supported configurations. Determine eligibility from feature support and validated settings.

- **Say this to an AI:** “Ship a usable baseline first, then add richer behavior only where supported; compare both paths for core task completion.”
- **Check:** Complete the same core task with the richer path, the baseline, and a device where enhancement is unsupported.

### Skeleton screens / placeholders

Reserve the shape of loading content with a temporary representation.

- **Say this to an AI:** “Keep the quest panel stable while it loads, and turn the skeleton into a recoverable error if loading fails.”
- **Tune / apply:** Keep layout stable when content arrives and provide accessible loading status.
- **Check:** Check failure and reduced-motion behavior for animated placeholders.

### Instant feedback

Acknowledges an action immediately, for example through a pressed state.

- **Say this to an AI:** “Show a button press registered right away without suggesting that the purchase or reward has committed.”
- **Tune / apply:** Give it meaning distinct from a completed operation.
- **Check:** Test acknowledgement and completion separately under artificial delay.

## Scheduling and loading

### Debounce / throttle

Debounce waits for a pause in input. Throttle limits execution frequency during continuous input.

- **Say this to an AI:** “For fast selection changes, decide between coalescing at a bounded rate and waiting for a pause; preserve the final choice.”
- **Tune / apply:** Define whether the first and last events are delivered.
- **Check:** Test a dense burst as well as an isolated event.

### Prefetching

Loads data likely to be needed soon. Estimate memory, bandwidth, and hit rate.

- **Say this to an AI:** “Prefetch the next room's likely assets on approach only within a memory and I/O budget; compare cold entry and wrong turns.”
- **Check:** Compare measured load time and memory with prefetch on and off, including when the prediction is wrong.
- **Distinguish:** Prefetch changes when work starts; [loading masking](#loading-masking-corridors-elevators-fades) changes what the player experiences while it runs.

### Loading masking (corridors, elevators, fades)

Places a transition or activity over real loading time. Tie completion to the load state and define slow, failed, and cancelled outcomes.

- **Say this to an AI:** “Keep the elevator playable and make waiting explicit when loading takes longer than the transition can hide.”
- **Check:** Check a cold load on the slowest supported storage.

## Waiting and progress

### Response-time limits (0.1 s / 1 s / 10 s)

Classic UI heuristics describe immediate response, preserving the user's train of thought, and sustaining attention.

- **Say this to an AI:** “Add the lightest feedback appropriate for the expected wait and show a way out if the request outlasts it.”
- **Tune / apply:** Apply them to ordinary interface waits with context. Gameplay input and network correction need separately measured targets.
- **Check:** Measure the first feedback and completion separately on target hardware, and check that slow or failed work still offers safe recovery.
- **Reference:** [Nielsen's response-time guidance](https://www.nngroup.com/articles/response-times-3-important-limits/)

### Progress indication (determinate vs indeterminate)

Determinate progress represents measurable work. Indeterminate status acknowledges work whose remainder is unknown.

- **Say this to an AI:** “Use a real progress bar only when there is a trustworthy total; report stalls and completion without fake percentages.”
- **Tune / apply:** Use real progress or stage names, include an error state.
- **Check:** Test when one stage takes far longer than expected.
- **Distinguish:** A determinate bar reports progress against a known total; a skeleton represents layout or pending content, not completion percentage.
