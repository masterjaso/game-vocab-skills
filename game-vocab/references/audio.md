# Audio

Test on supported output devices and across several representative scenes. Compare signal audibility, mix balance, peak capacity, and performance. Give important cues an alternate channel when they communicate critical gameplay information.

### Spatial audio / HRTF

Spatial audio conveys source position through cues such as direction, attenuation, and delay. Head-related transfer functions model directional filtering at the ears, commonly for headphone rendering. Validate output modes, localization, and fallback behavior.

### Occlusion / obstruction

Geometry can attenuate or filter the direct and reflected paths by different amounts. Engine and middleware labels vary, so define which paths each parameter affects. Test moving through doors and around corners for smooth changes.

### Reverb zones / convolution reverb

A zone changes reverberation by spatial context. Convolution uses an impulse response to model acoustic behavior. Check transitions, voice audibility, and CPU cost with several simultaneous sources.

### Doppler effect

Changes perceived frequency with relative source and listener motion along their line of separation. Test approaching, passing, and receding sounds, and check that gameplay speed changes preserve readability.

### Ambience beds

Layers of background sound establish place or mood. Use transitions and varied spot sounds to limit obvious loops. Check how ambience yields to dialogue and gameplay cues.

### Randomized variation (pitch, volume)

Varies playback parameters and takes to reduce repetition. Limit variation so cue identity remains recognizable. Test dense repetition and measure how variants affect loudness.

### Audio LOD

Changes sound representation or update frequency according to relevance. Test distant cues, listener movement, and whether audio changes abruptly at thresholds.

### Adaptive / dynamic music

Changes music in response to game state using transitions, layers, or stems. Define transition timing and review rapid state changes, repeatability, and graceful fallback.

### Sound priority / voice limiting

Prioritizes which sounds play when voice budgets are reached. Set priority by gameplay relevance and test overload while dialogue and important warnings are active.

### Bus hierarchy, mixing and ducking

Routes related sounds through controllable buses. Ducking temporarily lowers a bus in response to another source. Compare intelligibility and recovery time, and check user-set volumes.

### Loudness and headroom (LUFS)

Integrated LUFS summarizes loudness over a defined capture. True peak in dBTP estimates signal peaks between samples, while sample peaks are measured in dBFS. Choose delivery targets by platform and mix brief. Measure representative gameplay and dense peak scenes separately. [ITU-R BS.1770](https://www.itu.int/rec/R-REC-BS.1770-5-202311-I)

### Surface-based footsteps

Selects footsteps using contact material and movement state. Use the surface at the actual contact point and test blended or changing surfaces, silence, and variant transitions.
