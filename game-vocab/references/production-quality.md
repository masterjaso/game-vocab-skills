# Production and quality

Define the decision a test, capture, or metric will support. Record the build and enough state to repeat the comparison. Scope collection and rollout to the project's approved environments and settings.

### Kill switches / feature flags

Runtime configuration controls feature availability. A kill switch is a flag meant to disable a feature during an incident. Define default behavior, propagation time, access, stale config behavior, and the rollback check.

### A/B captures

Comparable images or videos of two configurations. Fix camera, time, input, and output settings so the intended change is visible. Randomized A/B experiments on players require additional study design.

### Blind review

Removes identifying labels or expected winners from a comparison. Randomize order where useful, define criteria, and record evaluator disagreement as well as preference.

### Reference matching (photo targets)

Compares a scene to a reference under comparable framing and lighting. Match exposure and display transform before diagnosing material differences. Check how the style target affects the comparison.

### Look development

Tests how assets, materials, lighting, and grading work together. Use a controlled setup before testing production scenes. Lock the reference camera and exposure when comparing revisions.

### Telemetry / heatmaps

Collects structured events or aggregates positions to understand player behavior. Define events, population, sampling, and the question in advance. Use authorized, minimized collection and check that distributions are interpretable across different play volumes.

### Playtesting

Observes representative players completing meaningful tasks. Select participants and prompts for the question, then record behavior separately from opinion. Exploratory findings and quantitative claims require different samples and analysis.

### Crash reporting

Captures crash signatures, relevant build identifiers, and diagnostic context. Verify symbols and grouping with a controlled crash. Review retention, redaction, and user-facing consent where applicable.

### Bisecting regressions

Narrows a change range by testing revisions between known good and bad states. Use a repeatable check and record flaky or infrastructure failures separately from the regression.

### Visual regression testing

Compares captures against approved baselines under stable settings. Fix the scene, timing, and output configuration, choose a meaningful tolerance, and review differences before approving a new baseline.

### Continuous integration builds / smoke tests

Automates builds and basic verification on changes. Test a representative export and essential startup or load behavior. Attach logs or artifacts with the build ID when a check fails.

### Save-data versioning / migration

Identifies the schema and transforms older saves to a supported format. Test real older fixtures, partial failure, retry, and the persistence of player data. Keep recovery available until migration succeeds durably.

### Debug overlays and cheat console

Expose measurements and controlled development commands. Verify access controls and release-build behavior, especially for commands that mutate persistent or multiplayer state.
