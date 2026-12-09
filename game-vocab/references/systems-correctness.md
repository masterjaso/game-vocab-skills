# Systems correctness

State the invariant or progress property first. For a duplicate reward, reproduce both a repeated request and two distinct requests for the same source reward. These exercise application retry handling and the underlying ownership rule.

**Browse:** [Correctness and progress](#correctness-and-progress) · [Concurrency, delivery and state guarantees](#concurrency-delivery-and-state-guarantees) · [Simulation consistency](#simulation-consistency) · [Invariants and regression evidence](#invariants-and-regression-evidence) · [Reliable state transitions](#reliable-state-transitions)

## Correctness and progress

### Systems correctness

A system satisfies its specification across allowed inputs and interleavings. Express what must always hold and what the system must eventually do.

- **Say this to an AI:** “State the inventory rule that must hold before and after every reward, trade and retry, then test it directly.”
- **Check:** Induce an interruption in a local fixture; verify ownership stays valid throughout and the operation eventually resolves after recovery.

### Liveness

A progress property, such as a queued request eventually obtaining a result under stated assumptions. If the player needs a deadline, specify the outcome at that deadline and how an in-flight operation is resolved afterward.

- **Say this to an AI:** “Describe the conditions under which a pending trade eventually succeeds or fails and test each supported interruption.”
- **Check:** With the named preconditions present, interrupt and resume one pending operation; check that it reaches a terminal outcome within the test window.
- **Distinguish:** A safety invariant says a bad state never occurs. Liveness says expected progress eventually occurs under stated conditions.

### Deadlock freedom

The system avoids a state in which blocked participants wait indefinitely on each other or on unavailable resources.

- **Say this to an AI:** “Exercise two concurrent trades in a timeout-bounded local test and report the wait cycle if neither can finish.”
- **Tune / apply:** A system can be deadlock-free while an individual request starves.
- **Check:** Check acquisition order and all waits across threads or services.

### Livelock

Participants continue acting or retrying without achieving progress.

- **Say this to an AI:** “Show whether workers keep retrying without making progress and verify the revised retry policy converges.”
- **Check:** Reproduce the repeated conflict and test that retry bounds, backoff, or a tie-breaker eventually let a participant proceed.
- **Distinguish:** With livelock participants continue reacting without progress. With deadlock the relevant participants are blocked from advancing.

### Starvation

One participant waits indefinitely while other work progresses.

- **Say this to an AI:** “Check whether one player's request can be postponed indefinitely while others keep succeeding at sustained load.”
- **Check:** Check fairness, quotas, and worst-case wait under sustained higher-priority load.

## Concurrency, delivery and state guarantees

### Race conditions

An outcome incorrectly depends on the timing or order of concurrent actions. Identify the shared state and interleavings that violate an invariant.

- **Say this to an AI:** “Run two local operations against the same account under a controlled schedule and verify each observed state against the invariant.”
- **Check:** Test at the competing read and write boundaries.

### Linearizability

Concurrent operations can be explained by a legal sequential history that preserves real-time order of non-overlapping calls.

- **Say this to an AI:** “Check whether players see operations as if each took effect at one point between request and response, respecting real-time order.”
- **Tune / apply:** Serializing writes alone is insufficient evidence.
- **Check:** Check reads and writes together across the actual authoritative path.
- **Reference:** [Herlihy and Wing](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf)

### Serializability

Concurrent transactions produce a result equivalent to some serial execution. Strict serializability adds real-time ordering of non-overlapping transactions.

- **Say this to an AI:** “Verify concurrent trades match some valid serial ordering; check the separate real-time requirement only if the design needs it.”
- **Check:** Check the database's actual isolation and retry semantics on conflicts.
- **Distinguish:** A serializable execution matches some sequential order; [linearizability](#linearizability) additionally respects real-time order for its operations.

### Eventual consistency

Replicas are expected to converge when updates stop and remaining updates are delivered.

- **Say this to an AI:** “State what can be stale, for how long under the test conditions, and what players see until replicas converge.”
- **Tune / apply:** Define allowable staleness and conflict handling.
- **Check:** Verify reconnect and recovery under the project's data model.

### Idempotency

Repeating the same operation has the same effect as doing it once. Scope the operation ID to the actor and intent. Commit the ID, effect, and recorded result together where durability is required.

- **Say this to an AI:** “Repeat the same reward request after a simulated lost response and verify its durable result appears only once.”
- **Tune / apply:** Define retention and reject a reused ID with different input.
- **Check:** Recover the same recorded result after losing the response and prove the inventory ledger contains no second award.
- **Distinguish:** Idempotency constrains repeated effects; [atomicity](#atomicity) constrains partial effects within one operation.
- **Reference:** [AWS Builders' Library on idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

### Atomicity

An operation's related mutations succeed or fail as a unit. For a resource transfer, commit consumption and grant together. For file saves, distinguish atomic replacement from crash durability and test interruption on supported filesystems.

- **Say this to an AI:** “Force a local interruption between award and inventory updates and verify either the entire change takes effect or none does.”
- **Check:** Observe durable state after a forced interruption between steps in the test fixture. Accept the old state or the complete new state, not a partial change.

## Simulation consistency

### Determinism

The same specified initial state and input sequence produce the same result in the supported environment. Control ordering, randomness, and clocks. Replay with the same seed and compare state hashes at each step. A fixed step is only one ingredient.

- **Say this to an AI:** “Replay the same seed and inputs from the same starting snapshot and compare relevant state rather than rendered frames alone.”
- **Check:** Replay identical initial state, inputs and seed twice under the stated build; report the first differing gameplay state, not just an image mismatch.

### Fixed timestep

Advances the simulation by constant increments and samples or interpolates it at render time.

- **Say this to an AI:** “Drive the simulation on a stable tick independent of display rate and bound recovery when the frame loop stalls.”
- **Tune / apply:** Specify simulation frequency and catch-up behavior.
- **Check:** Test identical scripted input across render caps before varying simulation frequency.
- **Distinguish:** A fixed simulation step helps repeatability but does not establish determinism, which also depends on state, inputs, order and numerical behavior.

### Floating-point determinism

Reliably reproducing numeric results despite compiler, instruction, platform, or operation-order differences. If cross-platform replay matters, establish reproducibility on every target build and control math and reduction order. Fixed-point is an option with its own overflow and rounding rules.

- **Say this to an AI:** “Compare state hashes on supported builds and record where floating-point operations first desynchronize if strict replay is required.”
- **Check:** Hash relevant simulation state at matching ticks across intended builds and isolate the first divergence before changing numeric code.

### Large-world coordinates / origin rebasing

Large positions can exceed useful floating-point precision. Options include a nearby origin, chunk-local coordinates, or higher precision.

- **Say this to an AI:** “Move the origin during traversal and verify that actors, particles and network coordinates stay consistent across the shift.”
- **Check:** Check physics, rendering, persistence, and network coordinates across boundary transitions.

## Invariants and regression evidence

### Invariants

Conditions that hold in every valid state, such as unique ownership of an item instance.

- **Say this to an AI:** “Write the equipment or currency rule as an invariant and assert it after transitions, failures and retries.”
- **Tune / apply:** Define the exact state scope, then assert the property across concurrent changes, retries, and interrupted operations.
- **Check:** Assert the same ownership or balance rule after success, rejection and restart; verify the negative fixture can actually violate it.

### Vacuously true

A property may pass because its condition was never exercised, such as checking every reward in an empty result.

- **Say this to an AI:** “Prove the test actually exercises an eligible reward before trusting the assertion that no duplicate rewards appeared.”
- **Check:** Confirm that tests reach the intended state and fail if the invariant is deliberately violated in the test fixture.
- **Distinguish:** A negative assertion can pass because its triggering condition never occurred. Verify the trigger as well as the outcome.

### Fuzzing

Generates varied or malformed input to detect crashes and violated properties.

- **Say this to an AI:** “Generate edge-case inputs for our local reward parser and preserve seeds and minimal failures for reproducible defensive regression checks.”
- **Tune / apply:** Bound the run.
- **Check:** Test an authorized parser or save loader in an isolated harness. Capture the seed and smallest reproducible input.
- **Distinguish:** Both strategies can generate cases, but property-based tests explicitly assert a named invariant across generated inputs.

### Property-based testing

Generates input cases and verifies a general property, often shrinking failures to a small example.

- **Say this to an AI:** “Generate valid action sequences for a small local inventory and assert balance and ownership properties after every update.”
- **Tune / apply:** Define generators that reach boundary cases. For inventory, generate transfer sequences.
- **Check:** Assert ownership and item conservation after each generated transition, then rerun a minimized failing seed unchanged.

### Golden / snapshot tests

Compare output with an approved baseline. Fix inputs, random seeds, and environmental conditions.

- **Say this to an AI:** “Capture a stable expected output from an intentional baseline and review the delta before updating the snapshot.”
- **Check:** Review changes to the baseline and choose tolerances that expose meaningful regressions.

### Regression gates

Automated checks enforce an agreed release or merge threshold.

- **Say this to an AI:** “Give the bug a minimal fixture that fails before the fix and passes after, then put it in the smallest dependable CI gate.”
- **Tune / apply:** Keep evidence for failures and handle intermittent results explicitly.
- **Check:** Record workload, metric, and threshold; verify a known pre-fix case fails and the corrected case passes the same gate.

## Reliable state transitions

### Exactly-once vs at-least-once delivery

At-most-once allows loss and at-least-once allows repeat delivery. Scope any exactly-once guarantee to the broker or transaction that provides it. To obtain a single business effect under retries, commit durable deduplication with the mutation and verify loss of the acknowledgement after commit.

- **Say this to an AI:** “Replay a message after a lost acknowledgement on a local fixture; show that the application produces one effect despite duplicate delivery.”
- **Check:** Deliver a valid local test message twice across a consumer restart; distinguish receipt count from committed effect count.

### Transactions (ACID) and item duplication

Atomicity, consistency, isolation, and durability describe different transaction guarantees. Enforce unique ownership and repeat-safe grants where state is committed.

- **Say this to an AI:** “Apply the item transfer and ownership changes together and verify interruption never leaves two owners or no owner.”
- **Check:** Test concurrent claims with different request IDs and retries with the same ID after timeouts, reconnect, and service restart.
