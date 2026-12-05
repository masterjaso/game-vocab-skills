# Systems correctness

State the invariant or progress property first. For a duplicate reward, reproduce both a repeated request and two distinct requests for the same source reward. These exercise application retry handling and the underlying ownership rule.

### Systems correctness

A system satisfies its specification across allowed inputs and interleavings. Express what must always hold and what the system must eventually do. Validate both during failure and recovery.

### Liveness

A progress property, such as a queued request eventually obtaining a result under stated assumptions. If the player needs a deadline, specify the outcome at that deadline and how an in-flight operation is resolved afterward.

### Deadlock freedom

The system avoids a state in which blocked participants wait indefinitely on each other or on unavailable resources. Check acquisition order and all waits across threads or services. A system can be deadlock-free while an individual request starves.

### Livelock

Participants continue acting or retrying without achieving progress. Reproduce the repeated conflict and test that retry bounds, backoff, or a tie-breaker eventually let a participant proceed.

### Starvation

One participant waits indefinitely while other work progresses. Check fairness, quotas, and worst-case wait under sustained higher-priority load.

### Race conditions

An outcome incorrectly depends on the timing or order of concurrent actions. Identify the shared state and interleavings that violate an invariant. Test at the competing read and write boundaries.

### Linearizability

Concurrent operations can be explained by a legal sequential history that preserves real-time order of non-overlapping calls. Check reads and writes together across the actual authoritative path. Serializing writes alone is insufficient evidence. [Herlihy and Wing](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf)

### Serializability

Concurrent transactions produce a result equivalent to some serial execution. Strict serializability adds real-time ordering of non-overlapping transactions. Check the database's actual isolation and retry semantics on conflicts.

### Eventual consistency

Replicas are expected to converge when updates stop and remaining updates are delivered. Define allowable staleness and conflict handling. Verify reconnect and recovery under the project's data model.

### Idempotency

Repeating the same operation has the same effect as doing it once. Scope the operation ID to the actor and intent. Commit the ID, effect, and recorded result together where durability is required. Define retention and reject a reused ID with different input. [AWS Builders' Library on idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

### Atomicity

An operation's related mutations succeed or fail as a unit. For a resource transfer, commit consumption and grant together. For file saves, distinguish atomic replacement from crash durability and test interruption on supported filesystems.

### Determinism

The same specified initial state and input sequence produce the same result in the supported environment. Control ordering, randomness, and clocks. Replay with the same seed and compare state hashes at each step. A fixed step is only one ingredient.

### Fixed timestep

Advances the simulation by constant increments and samples or interpolates it at render time. Specify simulation frequency and catch-up behavior. Test identical scripted input across render caps before varying simulation frequency.

### Floating-point determinism

Reliably reproducing numeric results despite compiler, instruction, platform, or operation-order differences. If cross-platform replay matters, establish reproducibility on every target build and control math and reduction order. Fixed-point is an option with its own overflow and rounding rules.

### Large-world coordinates / origin rebasing

Large positions can exceed useful floating-point precision. Options include a nearby origin, chunk-local coordinates, or higher precision. Check physics, rendering, persistence, and network coordinates across boundary transitions.

### Invariants

Conditions that hold in every valid state, such as unique ownership of an item instance. Define the exact state scope, then assert the property across concurrent changes, retries, and interrupted operations.

### Vacuously true

A property may pass because its condition was never exercised, such as checking every reward in an empty result. Confirm that tests reach the intended state and fail if the invariant is deliberately violated in the test fixture.

### Fuzzing

Generates varied or malformed input to detect crashes and violated properties. Test an authorized parser or save loader in an isolated harness. Bound the run and capture the seed and smallest reproducible input.

### Property-based testing

Generates input cases and verifies a general property, often shrinking failures to a small example. Define generators that reach boundary cases. For inventory, generate transfer sequences and check ownership and conservation.

### Golden / snapshot tests

Compare output with an approved baseline. Fix inputs, random seeds, and environmental conditions. Review changes to the baseline and choose tolerances that expose meaningful regressions.

### Regression gates

Automated checks enforce an agreed release or merge threshold. Record the workload, metric, and threshold. Keep evidence for failures and handle intermittent results explicitly.

### Exactly-once vs at-least-once delivery

At-most-once allows loss and at-least-once allows repeat delivery. Scope any exactly-once guarantee to the broker or transaction that provides it. To obtain a single business effect under retries, commit durable deduplication with the mutation and verify loss of the acknowledgement after commit.

### Transactions (ACID) and item duplication

Atomicity, consistency, isolation, and durability describe different transaction guarantees. Enforce unique ownership and repeat-safe grants where state is committed. Test concurrent claims with different request IDs and retries with the same ID after timeouts, reconnect, and service restart.
