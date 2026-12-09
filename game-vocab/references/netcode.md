# Netcode

Track simulation ticks, snapshot send rates, render cadence, RTT, jitter, and loss independently. Reproduce a problem under the measured conditions before adjusting a time window or transport setting.

**Browse:** [Prediction, correction and presentation](#prediction-correction-and-presentation) · [Authority and replication](#authority-and-replication) · [Timing, transport and world boundaries](#timing-transport-and-world-boundaries)

## Prediction, correction and presentation

### Client-side prediction

Locally simulates the effect of the player's inputs before the server responds.

- **Say this to an AI:** “Show movement immediately from local input, retain unacknowledged inputs, and measure corrections under representative delay.”
- **Tune / apply:** Tag inputs with sequence numbers, retain unacknowledged inputs.
- **Check:** Compare predicted state at the acknowledged tick. Test with delay and dropped snapshots.
- **Distinguish:** Prediction shows a local input immediately; [entity interpolation](#entity-interpolation) presents remote state between known snapshots.

### Server reconciliation

Restores authoritative state on the client, discards acknowledged inputs, and replays outstanding inputs to recover the current prediction.

- **Say this to an AI:** “Reapply unacknowledged input after each authoritative correction and verify simulation correctness apart from visual smoothing.”
- **Check:** Evaluate the resulting simulation state independently from visual smoothing. Check reordered snapshots and a correction during a state transition.
- **Distinguish:** Reconciliation fixes simulated state. Visual smoothing changes only how that correction is presented.

### Rubber-banding (network)

Visible movement snapping or springing back due to corrections or interrupted replication.

- **Say this to an AI:** “Log snapshot arrival gaps and correction magnitudes during the snap; identify the cause before tuning the smoothing.”
- **Tune / apply:** Log correction size and frequency, snapshot arrivals, and client/server input histories.
- **Check:** Verify why corrections occur before smoothing them.

### Entity interpolation

Renders remote entities at a delayed time between known snapshots.

- **Say this to an AI:** “Smooth remote characters between known snapshots and state how interpolation behaves at a teleport or empty buffer.”
- **Tune / apply:** Set the delay from send cadence and measured jitter. Define what happens on buffer underrun and teleport.
- **Check:** Replay a repeatable snapshot cadence with a gap and a teleport. Record the presentation delay, underruns and visible jump separately.

### Extrapolation / dead reckoning

Estimates a present or near-future remote state from prior motion when newer state is unavailable.

- **Say this to an AI:** “Bound how long remote entities can coast without a fresh snapshot and recover without indefinite drift.”
- **Tune / apply:** Bound the extrapolation horizon and define recovery for disagreement.
- **Check:** Test abrupt stops, turns, and prolonged loss.
- **Distinguish:** [Interpolation](#entity-interpolation) uses two known states; extrapolation estimates motion beyond the latest known state.

### Lag compensation / rewind

The server evaluates a time-sensitive action using bounded historical state.

- **Say this to an AI:** “Evaluate delayed hits using bounded authoritative history and verify the fairness window for both shooter and target.”
- **Tune / apply:** Map action time to the authoritative clock, clamp it to a defensible window.
- **Check:** Validate action eligibility. Check delayed, stale, and duplicate inputs under the project's fairness rules.
- **Distinguish:** Historical hit evaluation answers whether an action was valid. Rollback restores and simulates progression forward again.

### Rollback netcode

Predicts missing inputs or state, restores prior simulation state when actual data disagrees, and resimulates.

- **Say this to an AI:** “Test rollback with late inputs, deterministic replay and side effects that should occur only once.”
- **Check:** Confirm deterministic behavior over the supported builds, complete snapshots, bounded resimulation cost, and safe replay of side effects.
- **Reference:** [GGPO rollback SDK](https://github.com/pond3r/ggpo)

## Authority and replication

### Authoritative server

The server makes final gameplay and persistence decisions, validates client requests, and replicates outcomes. Client-side prediction can improve feedback.

- **Say this to an AI:** “Keep inventory consequences server-authoritative even when the client predicts the interface response.”
- **Check:** Test invalid or stale requests and check that reconnect rebuilds the client view from authoritative state.

### Tick rate

Frequency of simulation steps, measured in Hz.

- **Say this to an AI:** “Measure simulation, input-send, snapshot-send and render rates independently before increasing any frequency.”
- **Tune / apply:** State separately how often clients send input, servers send snapshots, and devices present frames. Set each from gameplay needs, processing capacity, and measured latency.
- **Check:** Record simulation steps, outbound snapshots and rendered frames during the same interval; verify heavy loads do not silently reduce effective simulation rate.

### Snapshot compression / delta encoding

Quantizes or packs state and sends differences against a known baseline.

- **Say this to an AI:** “Quantize a representative movement snapshot and prove the client can resume after missing its delta baseline.”
- **Tune / apply:** Choose precision and value bounds, define how the receiver obtains a valid baseline.
- **Check:** Test loss, reordering, and recovery from a missed baseline.

### Interest management / relevancy

Chooses which entities and updates each client receives.

- **Say this to an AI:** “Reduce distant updates without dropping party members, bosses, or objective state that remains relevant.”
- **Tune / apply:** Include ownership and visibility rules as well as distance.
- **Check:** Test boundary movement, re-entry after culling, and cases such as parties or objectives that remain relevant.

## Timing, transport and world boundaries

### Jitter buffer

Buffers arrivals to absorb variation in delivery timing.

- **Say this to an AI:** “Choose an interpolation buffer using measured jitter and show how added delay trades off against underruns.”
- **Tune / apply:** Tune delay against measured jitter, underruns, and end-to-end latency. Snapshot interpolation and voice can use different buffering policies.
- **Check:** Replay one fixed arrival pattern at two buffer sizes and compare empty-buffer events, delay and continuity.

### Clock synchronization

Estimates the offset and drift between client and server clocks.

- **Say this to an AI:** “Track client/server clock offset and drift without rewinding the displayed simulation clock.”
- **Tune / apply:** Account for round-trip delay and possible path asymmetry, and keep the derived simulation time monotonic.
- **Check:** Test clock drift and changes in network conditions.

### Input-to-photon latency

Elapsed time from physical input to the relevant change on the display.

- **Say this to an AI:** “Measure physical button-to-display change on target hardware and identify which stage dominates the delay.”
- **Tune / apply:** Include polling, simulation, render queue, and scanout. This applies to offline games too.
- **Check:** Measure on target hardware with a suitable end-to-end method.

### Bandwidth budget

Limits bytes per second by direction, client, and server.

- **Say this to an AI:** “Measure bytes per player in both directions during the busiest supported encounter, including overhead and bursts.”
- **Tune / apply:** Include headers, retries, bursts, and the worst supported entity load.
- **Check:** Capture representative traffic before changing update rates.

### Cheat resistance

Protects competitive or persistent state with authoritative validation, minimum necessary replication, and abuse controls.

- **Say this to an AI:** “Verify the server makes the final decision for inventory and movement limits and still accepts legitimate edge cases in a local test.”
- **Tune / apply:** Treat detection as evidence.
- **Check:** Verify that impossible requests fail and legitimate edge cases still work. Review false positives before enforcement.

### Reliable vs unreliable channels

Reliable delivery retransmits according to the transport's contract. Order guarantees are separate. Unreliable delivery can lose or reorder data unless the chosen mode says otherwise.

- **Say this to an AI:** “Use replaceable updates for fresh positions and durable acknowledgement for rewards; test loss and reconnect separately.”
- **Tune / apply:** Choose by semantics, such as fresh state replacing old snapshots.
- **Check:** Test reconnect with application-level acknowledgements for durable operations.
- **Distinguish:** Transport delivery guarantees do not make an inventory award idempotent; test the [application outcome](systems-correctness.md#idempotency).

### Network condition simulation

Recreates latency, jitter, loss, duplication, or reordering in a controlled session. Model uplink and downlink separately when relevant.

- **Say this to an AI:** “Replay the same test profile for delay, jitter and loss and include a lost acknowledgement after a committed reward.”
- **Tune / apply:** Keep a repeatable profile and include the lost-acknowledgement case for operations that may commit before the client disconnects.
- **Check:** Re-run an identical local fixture and impairment profile, then confirm the test actually observed the intended lost or delayed packet.

### Zoning / sharding / instancing (MMO)

Zones partition areas, shards split populations into separate worlds or partitions, and instances create copies of particular content.

- **Say this to an AI:** “State who owns a character during a zone handoff and verify a retry cannot leave it active in both destinations.”
- **Tune / apply:** Define which service owns state during handoff, how retries resolve, and what happens if a destination fails.
- **Check:** On a disposable environment, interrupt a handoff once on each side of acknowledgement; verify only one host owns the reconnected character.
