---
name: game-vocab
description: Use to explain game-development terms or turn vague game feedback into a diagnosis, implementation brief, or acceptance check. Covers game feel, progression, UI and accessibility, networking, performance, rendering, audio, and production QA.
---

# Game Vocabulary

Use the player's symptom or the team's question to find the relevant terms. For a definition request, give the term, its meaning, and the distinction that matters. For a brief or implementation request, use the workflow below.

1. Identify the player-visible behavior and the system involved. For a diagnosis, distinguish observations from hypotheses and name the first check that could rule a cause in or out.
2. Open the matching reference and read the relevant entries, grouped by subtopic. Use the table for symptom-based routing and search reference headings for named terms. Read additional references when the evidence implicates another system. For duplicate loot after reconnect, trace pending UI, network replay, and durable inventory separately.
3. Turn the relevant terms into a brief that states the behavior, scope, constraints, tuning knobs with units, and observable acceptance checks. Use targets from the project, baseline measurements, or applicable platform guidance. Label proposed values as starting points and state how to tune them.
4. For engine-specific choices, confirm the project's engine version, renderer, and target platform before naming APIs or enabling features. Use [Godot 4 notes](references/godot-4.md) for Godot work. Check installed features and versioned documentation for the selected implementation.

## Find the relevant terms

| Symptom or question | Read |
| --- | --- |
| Missed jumps, loose movement, weak hits, camera follow, animation timing, aim assist, haptics | [Game feel](references/game-feel.md) |
| Core loop, difficulty, rewards, onboarding, exploration, replayability | [Fun and motivation](references/fun-motivation.md) |
| Slow acknowledgement, pending actions, progress, loading masks and prefetch | [Responsiveness](references/responsiveness.md) |
| HUD, menus, focus and navigation, text readability, accessibility, localization | [Interface](references/interface.md) |
| Prediction, correction snaps, RTT, replication, reconnects, server authority | [Netcode](references/netcode.md) |
| Duplicate items, retries, race conditions, persistence, determinism and testing | [Systems correctness](references/systems-correctness.md) |
| Low FPS, traversal stutter, slow loads, CPU/GPU budgets, LOD, shader compilation | [Performance](references/performance.md) |
| Indirect light, exposure inputs, light types, radiance, ray and path tracing | [Lighting](references/lighting.md) |
| Shadow acne, detached shadows, penumbra, cascades or ambient occlusion | [Shadows](references/shadows.md) |
| Base colour, roughness, surface detail, terrain layers, wetness, texture packing | [Materials](references/materials.md) |
| Off-screen gaps, mirror accuracy, probes, SSR and reflection fallbacks | [Reflections](references/reflections.md) |
| Sky, fog, weather, underwater effects, waves, shoreline and refraction | [Sky, air and water](references/sky-air-water.md) |
| Tone mapping, exposure controls, lens effects, TAA, ghosting and image stability | [Camera and lens](references/camera-lens.md) |
| Transparency sorting, meshlets, skinning, cloth, hair, silhouettes and mesh budgets | [Geometry and detail](references/geometry-detail.md) |
| Foliage, wind, scattering, biomes, erosion and terrain transitions | [Nature](references/nature.md) |
| Spatial sound, obstruction, mix, loudness, voice limits and adaptive music | [Audio](references/audio.md) |
| Playtest design, telemetry, feature flags, regression captures, crashes and save migration | [Production and quality](references/production-quality.md) |

## Use the entry

- **Explain:** Give the definition and the nearest useful distinction. A request to define a term does not authorize tests or edits.
- **Diagnose:** Adapt **Say this to an AI** into a request to inspect a concrete symptom. Use **Check** to separate causes or test an observable result; report what you could not verify.
- **Plan or implement:** Adapt the example to the actual project and preserve the requested scope. Use **Tune / apply** for tradeoffs and values, and **Check** for evidence. Do not silently treat example limits or suggested experiments as project requirements or authorization.

## Distinguish similar symptoms

- A local character that reacts slowly calls for [game feel](references/game-feel.md) or input-to-display latency. A click acknowledged late calls for [responsiveness](references/responsiveness.md). Corrections from the server call for [netcode](references/netcode.md).
- Rubber-banding can mean [adaptive opponent difficulty](references/fun-motivation.md#rubber-banding-difficulty) or [network correction snaps](references/netcode.md#rubber-banding-network).
- For camera movement read [game feel](references/game-feel.md). For the rendered image read [camera and lens](references/camera-lens.md). For the cost of either read [performance](references/performance.md) once there is a measurable symptom.

See [sources and scope](references/sources.md) for term provenance, published guidance, and technical references.
