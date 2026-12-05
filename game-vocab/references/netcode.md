# Netcode

Track simulation ticks, snapshot send rates, render cadence, RTT, jitter, and loss independently. Reproduce a problem under the measured conditions before adjusting a time window or transport setting.

### Client-side prediction

Locally simulates the effect of the player's inputs before the server responds. Tag inputs with sequence numbers, retain unacknowledged inputs, and compare predicted state at the acknowledged tick. Test with delay and dropped snapshots.

### Server reconciliation

Restores authoritative state on the client, discards acknowledged inputs, and replays outstanding inputs to recover the current prediction. Evaluate the resulting simulation state independently from visual smoothing. Check reordered snapshots and a correction during a state transition.

### Rubber-banding (network)

Visible movement snapping or springing back due to corrections or interrupted replication. Log correction size and frequency, snapshot arrivals, and client/server input histories. Verify why corrections occur before smoothing them.

### Entity interpolation

Renders remote entities at a delayed time between known snapshots. Set the delay from send cadence and measured jitter. Define what happens on buffer underrun and teleport.

### Extrapolation / dead reckoning

Estimates a present or near-future remote state from prior motion when newer state is unavailable. Bound the extrapolation horizon and define recovery for disagreement. Test abrupt stops, turns, and prolonged loss.

### Lag compensation / rewind

The server evaluates a time-sensitive action using bounded historical state. Map action time to the authoritative clock, clamp it to a defensible window, and validate action eligibility. Check delayed, stale, and duplicate inputs under the project's fairness rules.

### Rollback netcode

Predicts missing inputs or state, restores prior simulation state when actual data disagrees, and resimulates. Confirm deterministic behavior over the supported builds, complete snapshots, bounded resimulation cost, and safe replay of side effects. [GGPO rollback SDK](https://github.com/pond3r/ggpo)

### Authoritative server

The server makes final gameplay and persistence decisions, validates client requests, and replicates outcomes. Client-side prediction can improve feedback. Test invalid or stale requests and check that reconnect rebuilds the client view from authoritative state.

### Tick rate

Frequency of simulation steps, measured in Hz. State separately how often clients send input, servers send snapshots, and devices present frames. Set each from gameplay needs, processing capacity, and measured latency.

### Snapshot compression / delta encoding

Quantizes or packs state and sends differences against a known baseline. Choose precision and value bounds, define how the receiver obtains a valid baseline, and test loss, reordering, and recovery from a missed baseline.

### Interest management / relevancy

Chooses which entities and updates each client receives. Include ownership and visibility rules as well as distance. Test boundary movement, re-entry after culling, and cases such as parties or objectives that remain relevant.

### Jitter buffer

Buffers arrivals to absorb variation in delivery timing. Tune delay against measured jitter, underruns, and end-to-end latency. Snapshot interpolation and voice can use different buffering policies.

### Clock synchronization

Estimates the offset and drift between client and server clocks. Account for round-trip delay and possible path asymmetry, and keep the derived simulation time monotonic. Test clock drift and changes in network conditions.

### Input-to-photon latency

Elapsed time from physical input to the relevant change on the display. Include polling, simulation, render queue, and scanout. Measure on target hardware with a suitable end-to-end method. This applies to offline games too.

### Bandwidth budget

Limits bytes per second by direction, client, and server. Include headers, retries, bursts, and the worst supported entity load. Capture representative traffic before changing update rates.

### Cheat resistance

Protects competitive or persistent state with authoritative validation, minimum necessary replication, and abuse controls. Verify that impossible requests fail and legitimate edge cases still work. Treat detection as evidence and review false positives before enforcement.

### Reliable vs unreliable channels

Reliable delivery retransmits according to the transport's contract. Order guarantees are separate. Unreliable delivery can lose or reorder data unless the chosen mode says otherwise. Choose by semantics, such as fresh state replacing old snapshots, and test reconnect with application-level acknowledgements for durable operations.

### Network condition simulation

Recreates latency, jitter, loss, duplication, or reordering in a controlled session. Model uplink and downlink separately when relevant. Keep a repeatable profile and include the lost-acknowledgement case for operations that may commit before the client disconnects.

### Zoning / sharding / instancing (MMO)

Zones partition areas, shards split populations into separate worlds or partitions, and instances create copies of particular content. Define which service owns state during handoff, how retries resolve, and what happens if a destination fails.
