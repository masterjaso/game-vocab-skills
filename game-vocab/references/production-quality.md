# Production and quality

Define the decision a test, capture, or metric will support. Record the build and enough state to repeat the comparison. Scope collection and rollout to the project's approved environments and settings.

**Browse:** [Rollout and comparison](#rollout-and-comparison) · [Art, telemetry and playtest evidence](#art-telemetry-and-playtest-evidence) · [Regression, build and save gates](#regression-build-and-save-gates)

## Rollout and comparison

### Kill switches / feature flags

Runtime configuration controls feature availability. A kill switch is a flag meant to disable a feature during an incident.

- **Say this to an AI:** “Put the new encounter behind a scoped switch and prove rollback without losing existing saves or pending rewards.”
- **Tune / apply:** Define default behavior, propagation time, access, stale config behavior, and the rollback check.
- **Check:** Turn the feature off in a disposable test after it has saved state; verify old and newly created saves still open as intended.

### A/B captures

Comparable images or videos of two configurations. Fix camera, time, input, and output settings so the intended change is visible. Randomized A/B experiments on players require additional study design.

- **Say this to an AI:** “Capture old and new versions at the same camera, timing and quality settings before judging the change.”
- **Check:** Capture the unchanged build twice to establish noise, then compare against the changed build with matched state.
- **Distinguish:** Matched A/B captures isolate the difference; blind review additionally hides which sample came from which build.

### Blind review

Removes identifying labels or expected winners from a comparison. Randomize order where useful, define criteria, and record evaluator disagreement as well as preference.

- **Say this to an AI:** “Show matched builds to reviewers without saying which is newer; record their independent criteria and judgments.”
- **Check:** Randomize sample order, hide build labels and collect independent judgments before discussing which sample is newer.

## Art, telemetry and playtest evidence

### Reference matching (photo targets)

Compares a scene to a reference under comparable framing and lighting.

- **Say this to an AI:** “Match the reference's scale, lens and lighting intent and state where the game deliberately diverges.”
- **Tune / apply:** Match exposure and display transform before diagnosing material differences.
- **Check:** Check how the style target affects the comparison.

### Look development

Tests how assets, materials, lighting, and grading work together.

- **Say this to an AI:** “Judge material appearance under repeatable neutral and production lighting before retuning the entire scene.”
- **Tune / apply:** Use a controlled setup before testing production scenes. Lock the reference camera and exposure when comparing revisions.
- **Check:** Use the same surfaces under neutral, bright and dark key lighting; record which material choices hold rather than compensating with a grade.

### Telemetry / heatmaps

Collects structured events or aggregates positions to understand player behavior.

- **Say this to an AI:** “Collect only the event data needed to answer the design question; name the scope, consent policy and known blind spots.”
- **Tune / apply:** Define events, population, sampling, and the question in advance. Use authorized, minimized collection.
- **Check:** Check that distributions are interpretable across different play volumes.

### Playtesting

Observes representative players completing meaningful tasks.

- **Say this to an AI:** “Give players a goal but no coaching on the route; record where they hesitate before asking why.”
- **Tune / apply:** Select participants and prompts for the question. Exploratory findings and quantitative claims require different samples and analysis.
- **Check:** Log first actions, pauses and task completion before interviewing players about their expectations; keep observations and explanations separate.

## Regression, build and save gates

### Crash reporting

Captures crash signatures, relevant build identifiers, and diagnostic context.

- **Say this to an AI:** “Capture enough version and trace information to reproduce crashes while excluding player content and sensitive identifiers.”
- **Check:** Verify symbols and grouping with a controlled crash. Review retention, redaction, and user-facing consent where applicable.

### Bisecting regressions

Narrows a change range by testing revisions between known good and bad states.

- **Say this to an AI:** “Use a deterministic reproduction to narrow down the first bad build, and confirm behavior immediately before and after.”
- **Tune / apply:** Use a repeatable check.
- **Check:** Record flaky or infrastructure failures separately from the regression.

### Visual regression testing

Compares captures against approved baselines under stable settings. Fix the scene, timing, and output configuration, choose a meaningful tolerance, and review differences before approving a new baseline.

- **Say this to an AI:** “Compare stable visuals from a controlled camera and draw a useful tolerance boundary for changes that matter.”
- **Check:** Expect the unchanged fixture to pass and a planted meaningful visual change to fail before accepting a new baseline.
- **Distinguish:** Visual comparisons detect changed output; a packaged-build smoke test verifies basic operation, not visual parity.

### Continuous integration builds / smoke tests

Automates builds and basic verification on changes.

- **Say this to an AI:** “Smoke-test the packaged build's first launch, input and load path in CI, and record what the smoke does not cover.”
- **Tune / apply:** Attach logs or artifacts with the build ID when a check fails.
- **Check:** Test a representative export and essential startup or load behavior.

### Save-data versioning / migration

Identifies the schema and transforms older saves to a supported format.

- **Say this to an AI:** “Start from an actual previous-version save and verify the migration preserves the intended progress and handles an interrupted upgrade.”
- **Tune / apply:** Keep recovery available until migration succeeds durably.
- **Check:** Test real older fixtures, partial failure, retry, and the persistence of player data.

### Debug overlays and cheat console

Expose measurements and controlled development commands.

- **Say this to an AI:** “Show tick, latency or state information in a gated developer build and verify the shipping build exposes no debug control.”
- **Check:** Verify access controls and release-build behavior, especially for commands that mutate persistent or multiplayer state.
