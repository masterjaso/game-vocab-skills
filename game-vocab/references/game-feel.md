# Game feel

Check input-to-action timing in simulation, presentational timing on the display, and any side effects of pausing one clock while another keeps running. Compare changes in a repeatable situation using the same input, then playtest.

**Browse:** [Input and jump timing](#input-and-jump-timing) · [Impact and camera](#impact-and-camera) · [Movement and traversal](#movement-and-traversal) · [Animation and motion](#animation-and-motion) · [Feedback, control and readability](#feedback-control-and-readability)

## Input and jump timing

### Coyote time

A grace period after walking off a ledge during which a grounded jump is still allowed.

- **Say this to an AI:** “Make walking off a ledge forgiving: try 100 ms of coyote time after stepping off. Don’t grant a second jump after takeoff.”
- **Tune / apply:** Start it on a genuine grounded-to-air transition without a jump, consume it on jump, and rearm on landing. About 0.1 s is a starting point for a forgiving platformer.
- **Check:** Test just inside and outside the window and verify there is no extra jump after takeoff.
- **Distinguish:** Coyote time extends eligibility after step-off; [jump buffering](#jump-buffering) retains an early press before eligibility begins.

### Jump buffering

Stores a jump press made before jumping becomes legal.

- **Say this to an AI:** “Let a jump pressed just before landing fire once on contact; start near 120 ms and show which states clear the request.”
- **Tune / apply:** Execute it once on the first eligible simulation step and clear it on use or expiry. About 0.12 s is a starting point. Define the behavior on stun and respawn.
- **Check:** Test landing just before and after expiry. Vary render rates at fixed physics tick rate when checking both jump windows.
- **Distinguish:** This is a specific form of [input buffering](#input-buffering), not an extension to the grounded state.

### Input buffering

Queues an input during a temporary action lock so it can run when permitted.

- **Say this to an AI:** “Let a dodge pressed during recovery happen as soon as it is legal; expire old presses and specify which input wins.”
- **Tune / apply:** Specify queue length, expiry, priorities, and which transitions clear it.
- **Check:** Test two competing inputs and action locks longer than the buffer.

## Impact and camera

### Hitstop

A brief freeze or slowdown at contact that emphasizes a hit the game has already registered.

- **Say this to an AI:** “Make a heavy strike land harder with a short contact freeze; keep the HUD readable and leave server timing alone.”
- **Tune / apply:** Choose affected entities and clock domains explicitly, including input, simulation, camera, and audio. A four-tick pause at 60 ticks/s lasts about 67 ms.
- **Check:** Frame-step a light and heavy hit and measure which clocks pause and for how long. In multiplayer, test presentation and authoritative timing separately.
- **Distinguish:** Hitstop changes time for selected domains; an [impact frame](#impact-frame) changes the presented pose or image.

### Impact frame

A stylized pose, smear, or illustration at the instant of impact.

- **Say this to an AI:** “Give the strike one readable impact pose at contact instead of flashing the whole screen.”
- **Tune / apply:** Try a localized silhouette or directional accent synchronized to contact. Use the target platform's guidance.
- **Check:** Assess photosensitivity on the default build using rapid repeated hits and the full effect stack.
- **Reference:** [Xbox XAG 118](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/118)

### Screen shake / trauma

Camera displacement from an event. A trauma-driven implementation accumulates and decays intensity, then scales noise by a curve such as intensity squared.

- **Say this to an AI:** “Make explosions move the camera in proportion to distance and force, and provide a reduced-shake setting.”
- **Tune / apply:** Define translation and rotation limits, add a way to reduce or disable the effect.
- **Check:** Check the HUD and aiming during sustained action.

### Camera lead / look-ahead

Offsets framing in the movement or aim direction so the player can see what is ahead.

- **Say this to an AI:** “Show more track ahead of the player; ease the look-ahead through turns and clamp it to the level bounds.”
- **Tune / apply:** Choose lead distance in world units or screen proportion, clamp at level bounds.
- **Check:** Check rapid direction changes and stationary aim.
- **Distinguish:** Lead moves the target framing point; [camera damping](#camera-damping--smoothing) changes how quickly the camera reaches it.

### Camera damping / smoothing

Makes a camera approach its target over time.

- **Say this to an AI:** “Make camera follow settle smoothly after a reversal, but snap cleanly after a respawn.”
- **Tune / apply:** Tune the response time from a step change, and define exceptions such as teleports and respawns.
- **Check:** Check fast turns and mismatched render and physics rates.

## Movement and traversal

### Acceleration curves

Determine how speed approaches its target while input is held.

- **Say this to an AI:** “Keep the character's top speed but make ground movement reach it sooner; report time to speed and time to reverse.”
- **Tune / apply:** Tune time to target speed and direction reversal. Use world units per second squared for a constant acceleration.
- **Check:** Trace input and speed during identical ground and air reversals; compare time to the intended direction and target speed.

### Deceleration / friction curves

Determine how speed falls when input stops or the surface changes.

- **Say this to an AI:** “Make the character stop in less space when I release movement on stone, while keeping ice noticeably slippery.”
- **Tune / apply:** Tune stopping distance, settling time, and surface-specific response.
- **Check:** Test a release and reversal on the same terrain.

### Air control

The ability to steer while airborne.

- **Say this to an AI:** “Let players steer a missed jump a little without making air movement feel like movement on the ground.”
- **Tune / apply:** Tune acceleration, braking, and turning independently of ground movement.
- **Check:** Check short and long jumps, moving platforms, and any knockback state.

### Variable jump height

Jump height depends on how long the player holds the jump input.

- **Say this to an AI:** “Give taps a low hop and held presses a higher jump; show both trajectories and the release cutoff.”
- **Tune / apply:** Use early release to cut upward velocity or change gravity during ascent.
- **Check:** Test the tap and held heights and the exact boundary around the apex.

### Apex hang / gravity modulation

Modifies gravity around the jump apex or during different jump phases.

- **Say this to an AI:** “Make the jump apex easier to steer through without raising the jump or leaving the player hovering.”
- **Tune / apply:** Start from a target height and time to apex, then remeasure both after introducing the modulation.
- **Check:** Check that the effect supports lateral control without an unintended sustained hover.

### Fast fall

A player-commanded faster descent.

- **Say this to an AI:** “Add a deliberate fast-fall input and show where it becomes available, clears, and interacts with moving floors.”
- **Tune / apply:** Define when it begins, how gravity and terminal speed change, and which states cancel it.
- **Check:** Test quick reversal and landing on thin or moving platforms.

### Corner correction

Moves a character slightly to clear a near miss at an inward corner.

- **Say this to an AI:** “Make a slightly missed jump clear the corner, but never nudge the player through the ceiling.”
- **Tune / apply:** Keep the displacement bounded.
- **Check:** Test the swept collision path before moving. Verify that the largest permitted correction still respects walls and ceilings.
- **Distinguish:** This is displacement past a near miss, not a longer time window or permission to cross collision.

### Ledge forgiveness

A small tolerance for near-edge landing or grabbing.

- **Say this to an AI:** “Let fingertips close to the lip catch the ledge within a small stated tolerance, not through a wall.”
- **Tune / apply:** Set the horizontal and vertical limits for the specific action.
- **Check:** Validate the destination and collision path. Check success at the tolerance boundary and rejection through walls.

### Step-up / step offset

Allows a grounded character to traverse small obstacles without jumping.

- **Say this to an AI:** “Walk over stair lips below the chosen step height without jumping; reject taller rises and blocked head clearance.”
- **Tune / apply:** Define a maximum rise.
- **Check:** Check clearance above, ahead, and at the destination. Test descending stairs, a low ceiling, and a step just above the limit.

### Slope handling

Controls walking, stopping, and sliding on inclines.

- **Say this to an AI:** “Keep idle characters from jittering on walkable slopes and make slopes above the limit consistently slide.”
- **Tune / apply:** Set walkable angle, floor snap, downhill speed, and moving-platform behavior.
- **Check:** Test just below and above the limit, both uphill and downhill, and while idle.

## Animation and motion

### Animation cancelling

Allows a new action to interrupt an existing action or its animation within an allowed window.

- **Say this to an AI:** “Allow dodge to cancel attack recovery only within the approved window; keep the strike and resource cost consistent.”
- **Tune / apply:** Define the first and last permitted simulation ticks, the allowed follow-ups, and what happens to existing hitboxes and costs.
- **Check:** Frame-step just before, at, and just after each cancel boundary; confirm the existing hitbox and cost follow the defined rule.
- **Distinguish:** A cancel interrupts ongoing behavior. A buffer stores a request for later and need not cut an action short.

### Animation principles (anticipation, follow-through, overshoot)

Anticipation signals the coming action, follow-through carries motion after the main action, and overshoot moves past a target before settling.

- **Say this to an AI:** “Give heavy attacks a tell before contact and visible follow-through after it; don't delay the response to the player's button.”
- **Tune / apply:** Tune pose readability and response together, especially when a wind-up determines a player's reaction window.
- **Check:** Record the cue, first active frame and recovery end in one clip; have a player identify the opening before being told the timing.

### Squash and stretch

Deforms a character or object to communicate force or flexibility while preserving perceived volume.

- **Say this to an AI:** “Add a landing squash to the visual rig while keeping collision and the character's grounded location unchanged.”
- **Tune / apply:** Apply the deformation to the visual representation with the intended pivot.
- **Check:** Verify that gameplay collision stays consistent.

### Easing curves

Map normalized time to transition progress. Ease-out emphasizes an immediate start, and overshoot can emphasize a landing or arrival.

- **Say this to an AI:** “Make the reward panel settle with an ease-out that still behaves cleanly when reopened mid-close.”
- **Check:** Check the start, end, reversal, and interrupted transition.

### Root motion

Motion extracted from an animated root track and applied to the character.

- **Say this to an AI:** “Drive the lunge from its animation track, but stop at blocking geometry instead of dragging the character through it.”
- **Tune / apply:** Apply the extracted displacement in the intended space and step interval, then resolve it through the movement controller.
- **Check:** Test sliding, interruption, and obstacle contact.
- **Distinguish:** Root motion supplies displacement from animation; the controller can instead move first and let animation represent that motion.

### Motion matching

Selects frames from an animation database based on the current pose and desired trajectory.

- **Say this to an AI:** “Evaluate motion matching against our current walk/run controller in starts, pivots and stops before replacing it.”
- **Check:** Assess animation coverage, feature weights, blend strategy, and CPU and memory cost. Compare to the existing controller on starts, stops, and abrupt direction changes.

### Inverse kinematics (IK) / foot planting

IK solves joint poses to reach targets. Foot planting uses targets and constraints to keep feet in contact.

- **Say this to an AI:** “Plant feet on uneven steps without stretching legs or locking feet in midair when the character jumps.”
- **Check:** Check uneven terrain, unreachable targets, stance locking, and transitions to animation-driven motion.

### Procedural animation

Generates or adjusts motion from rules, input, or physics.

- **Say this to an AI:** “Add small aim-driven torso motion, with limits and clean resets on respawn and animation handoff.”
- **Tune / apply:** Define update rate, blend weight, limits, and how it resets on teleports or animation transitions.
- **Check:** Compare results across render rates.

### Ragdoll / active ragdoll

A ragdoll uses articulated physics bodies. An active ragdoll applies forces or motors to follow a pose while interacting with physics.

- **Say this to an AI:** “Make defeated characters go limp without jumping, tunneling, or keeping a pile of settled bodies awake.”
- **Check:** Test initial velocity, joint limits, collision, sleep, and performance when multiple bodies activate.

## Feedback, control and readability

### Juice

Colloquial term for extra feedback and polish that makes an action feel satisfying.

- **Say this to an AI:** “Make picking up a rare item feel satisfying using a brief layered cue; keep ordinary pickups and reduced-effects mode calm.”
- **Tune / apply:** Choose effects that emphasize the relevant event and scale them by importance.
- **Check:** Check repeated use and reduced-effects modes so required signals remain clear.

### Feedback layering (sound + visual + haptic)

Uses several perceptual channels to signal the same event. Drive layers from one semantic event, choose priorities, and test that each critical cue remains understandable when a channel is unavailable.

- **Say this to an AI:** “Drive hit sound, flash and rumble from one confirmed event so that each cue can work when another is muted.”
- **Check:** Repeat one event with each channel disabled in turn and confirm the cue still identifies what happened.

### Haptics / rumble

Tactile feedback from a controller or handheld.

- **Say this to an AI:** “Give the light and heavy hits distinct rumble; nothing essential may depend on rumble being enabled.”
- **Tune / apply:** Specify duration, strength, and supported devices. Keep controls usable with haptics disabled.
- **Check:** Play a short hit cue during a sustained effect. Verify the intended priority and that the cue is still usable with rumble disabled.

### Adaptive triggers

Controller triggers with programmable resistance or force effects.

- **Say this to an AI:** “Use adaptive trigger resistance only on supported controllers and preserve the same action with an ordinary trigger.”
- **Tune / apply:** Provide the same gameplay action and an accessible default when the effect is unavailable or disabled.
- **Check:** Verify hardware, input library, and platform support.

### Aim assist / magnetism

Aim slowdown changes look sensitivity near a target, assistance can steer aim, and projectile magnetism changes a shot's trajectory.

- **Say this to an AI:** “Tune stick aim slowdown separately from projectile steering and show how each behaves when a target leaves view.”
- **Tune / apply:** Specify which mechanism, input device, strength, and target visibility rules apply.
- **Check:** Check target switching and fairness in each relevant mode.

### Input dead zones / response curves

A dead zone suppresses small inputs. A response curve maps the remaining deflection to output.

- **Say this to an AI:** “Remove neutral stick drift while keeping slow diagonals usable; show the dead-zone shape and curve.”
- **Check:** Test neutral drift, slow diagonals, smooth entry into the active range, and maximum turn.

### Turn rate / sensitivity curves

Maps input to angular change or speed.

- **Say this to an AI:** “Match scoped and unscoped turn feel deliberately and verify a full stick turn is consistent across render rates.”
- **Tune / apply:** Define mouse sensitivity in angle per input displacement and stick response in angle per second.
- **Check:** Test scoped and normal fields of view and different frame rates.

### Readability / telegraphing

Consistent signals communicate an upcoming action and when it becomes active.

- **Say this to an AI:** “Give the enemy swing an unmistakable wind-up; show when the damaging frame starts and avoid using color as the only tell.”
- **Tune / apply:** Set timing from the intended skill and input-to-action delay.
- **Check:** Test recognition without sound or colour alone and confirm the active state begins when the cue promises.
- **Distinguish:** A telegraph signals an upcoming event; an impact cue confirms an event that has already occurred.

### Weight / heft

The perception of mass created by acceleration, animation, sound, and how objects respond.

- **Say this to an AI:** “Make the heavy door feel weighty through onset, settling and sound rather than just slowing all interaction.”
- **Tune / apply:** Separate the animation and feedback choices from physical mass.
- **Check:** Compare matched light and heavy actions in a repeatable sequence.
- **Distinguish:** Perceived heft does not require mass or damage changes; presentation can make otherwise identical actions feel different.

### Momentum preservation

Retains some velocity through movement-state changes such as sliding into a jump.

- **Say this to an AI:** “Carry forward the right share of sprint speed on takeoff without letting repeated transitions build unlimited speed.”
- **Tune / apply:** Specify preserved axes, limits, and decay per unit time.
- **Check:** Test the same transitions on static and moving surfaces.

### Frame-rate-independent smoothing

For exponential smoothing, use a per-step weight of `1 - exp(-rate * dt)`, with rate in inverse seconds and dt in seconds.

- **Say this to an AI:** “Make camera or aim smoothing settle in the same real time at different frame rates; compare step responses.”
- **Tune / apply:** Reserve fixed-step simulation and render interpolation for the state they actually govern.
- **Check:** Compare response after the same elapsed time at multiple render rates.

### Hitbox / hurtbox

A hitbox is a region that can deliver a hit and a hurtbox is a region that can receive one. They can be separate from movement collision.

- **Say this to an AI:** “Separate where the sword can hit from where the character can be hit, and overlay both in a frame-step test.”
- **Tune / apply:** Define active windows, collision filters, and how repeated overlaps are counted.
- **Check:** Verify startup, active, recovery, and cancel transitions.
