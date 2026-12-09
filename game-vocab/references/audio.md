# Audio

Test on supported output devices and across several representative scenes. Compare signal audibility, mix balance, peak capacity, and performance. Give important cues an alternate channel when they communicate critical gameplay information.

**Browse:** [Space and world beds](#space-and-world-beds) · [Variation, scoring and mix](#variation-scoring-and-mix)

## Space and world beds

### Spatial audio / HRTF

Spatial audio conveys source position through cues such as direction, attenuation, and delay. Head-related transfer functions model directional filtering at the ears, commonly for headphone rendering.

- **Say this to an AI:** “Compare directional and height cues on supported headphones and speakers, using a neutral fallback when spatial processing is unavailable.”
- **Check:** Validate output modes, localization, and fallback behavior.

### Occlusion / obstruction

Geometry can attenuate or filter the direct and reflected paths by different amounts. Engine and middleware labels vary, so define which paths each parameter affects.

- **Say this to an AI:** “Make the wall muffle the source appropriately without silencing important cues or fluttering at a doorway.”
- **Check:** Test moving through doors and around corners for smooth changes.
- **Distinguish:** Occlusion and obstruction affect a source path; reverb adds space response and can still be present when the direct path is attenuated.

### Reverb zones / convolution reverb

A zone changes reverberation by spatial context. Convolution uses an impulse response to model acoustic behavior.

- **Say this to an AI:** “Choose a room reverb response and blend it across the doorway without accumulating tails or changing source loudness unexpectedly.”
- **Check:** Check transitions, voice audibility, and CPU cost with several simultaneous sources.

### Doppler effect

Changes perceived frequency with relative source and listener motion along their line of separation.

- **Say this to an AI:** “Tune the passing vehicle's Doppler shift to its relative speed and test listener/camera swaps.”
- **Check:** Test approaching, passing, and receding sounds, and check that gameplay speed changes preserve readability.

### Ambience beds

Layers of background sound establish place or mood.

- **Say this to an AI:** “Build an ambience layer that survives loops and camera cuts without masking navigation or combat cues.”
- **Tune / apply:** Use transitions and varied spot sounds to limit obvious loops.
- **Check:** Check how ambience yields to dialogue and gameplay cues.

## Variation, scoring and mix

### Randomized variation (pitch, volume)

Varies playback parameters and takes to reduce repetition.

- **Say this to an AI:** “Vary repeated footsteps just enough to reduce sameness while keeping the surface and character identity recognizable.”
- **Tune / apply:** Limit variation so cue identity remains recognizable.
- **Check:** Test dense repetition and measure how variants affect loudness.

### Audio LOD

Changes sound representation or update frequency according to relevance.

- **Say this to an AI:** “Lower the cost of distant crowds while preserving critical audible cues and smooth transitions as the player moves.”
- **Check:** Test distant cues, listener movement, and whether audio changes abruptly at thresholds.
- **Distinguish:** LOD changes how a source is represented at a distance; voice priority decides what survives a capacity limit.

### Adaptive / dynamic music

Changes music in response to game state using transitions, layers, or stems.

- **Say this to an AI:** “Change music on a musical boundary and verify rapid combat changes don't trigger abrupt or contradictory transitions.”
- **Tune / apply:** Define transition timing.
- **Check:** Review rapid state changes, repeatability, and graceful fallback.

### Sound priority / voice limiting

Prioritizes which sounds play when voice budgets are reached.

- **Say this to an AI:** “Reserve voices for important sounds and test which cues survive a crowded fight when the voice limit is reached.”
- **Tune / apply:** Set priority by gameplay relevance.
- **Check:** Test overload while dialogue and important warnings are active.

### Bus hierarchy, mixing and ducking

Routes related sounds through controllable buses. Ducking temporarily lowers a bus in response to another source.

- **Say this to an AI:** “Separate dialogue, effects and music onto controllable buses and test how ducking recovers after an interruption.”
- **Check:** Compare intelligibility and recovery time, and check user-set volumes.

### Loudness and headroom (LUFS)

Integrated LUFS summarizes loudness over a defined capture. True peak in dBTP estimates signal peaks between samples, while sample peaks are measured in dBFS.

- **Say this to an AI:** “Measure level and true peak on target output paths; preserve headroom for overlapping effects rather than normalizing in isolation.”
- **Tune / apply:** Choose delivery targets by platform and mix brief.
- **Check:** Measure representative gameplay and dense peak scenes separately.
- **Distinguish:** Integrated loudness describes perceived programme level over time; true peak estimates the highest reconstructed signal, not average level.
- **Reference:** [ITU-R BS.1770](https://www.itu.int/rec/R-REC-BS.1770-5-202311-I)

### Surface-based footsteps

Selects footsteps using contact material and movement state.

- **Say this to an AI:** “Choose footstep samples from the surface actually under the foot and test seams, stairs, and fallback surfaces.”
- **Tune / apply:** Use the surface at the actual contact point.
- **Check:** Test blended or changing surfaces, silence, and variant transitions.
