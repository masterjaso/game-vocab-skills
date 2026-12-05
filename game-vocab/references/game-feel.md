# Game feel

Check input-to-action timing in simulation, presentational timing on the display, and any side effects of pausing one clock while another keeps running. Compare changes in a repeatable situation using the same input, then playtest.

### Coyote time

A grace period after walking off a ledge during which a grounded jump is still allowed. Start it on a genuine grounded-to-air transition without a jump, consume it on jump, and rearm on landing. About 0.1 s is a starting point for a forgiving platformer. Test just inside and outside the window and verify there is no extra jump after takeoff.

### Jump buffering

Stores a jump press made before jumping becomes legal. Execute it once on the first eligible simulation step and clear it on use or expiry. About 0.12 s is a starting point. Define the behavior on stun and respawn, and test landing just before and after expiry. Vary render rates at fixed physics tick rate when checking both jump windows.

### Input buffering

Queues an input during a temporary action lock so it can run when permitted. Specify queue length, expiry, priorities, and which transitions clear it. Test two competing inputs and action locks longer than the buffer.

### Hitstop

A brief freeze or slowdown at contact that makes a hit register. Choose affected entities and clock domains explicitly, including input, simulation, camera, and audio. In multiplayer, test presentation and authoritative timing separately. A four-tick pause at 60 ticks/s lasts about 67 ms.

### Impact frame

A stylized pose, smear, or illustration at the instant of impact. Try a localized silhouette or directional accent synchronized to contact. Assess photosensitivity on the default build using rapid repeated hits and the full effect stack. Use the target platform's guidance. [Xbox XAG 118](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/118)

### Screen shake / trauma

Camera displacement from an event. A trauma-driven implementation accumulates and decays intensity, then scales noise by a curve such as intensity squared. Define translation and rotation limits, add a way to reduce or disable the effect, and check the HUD and aiming during sustained action.

### Camera lead / look-ahead

Offsets framing in the movement or aim direction so the player can see what is ahead. Choose lead distance in world units or screen proportion, clamp at level bounds, and check rapid direction changes and stationary aim.

### Camera damping / smoothing

Makes a camera approach its target over time. Tune the response time from a step change, and define exceptions such as teleports and respawns. Check fast turns and mismatched render and physics rates.

### Acceleration curves

Determine how speed approaches its target while input is held. Tune time to target speed and direction reversal, then compare ground and air response. Use world units per second squared for a constant acceleration.

### Deceleration / friction curves

Determine how speed falls when input stops or the surface changes. Tune stopping distance, settling time, and surface-specific response. Test a release and reversal on the same terrain.

### Air control

The ability to steer while airborne. Tune acceleration, braking, and turning independently of ground movement. Check short and long jumps, moving platforms, and any knockback state.

### Variable jump height

Jump height depends on how long the player holds the jump input. Use early release to cut upward velocity or change gravity during ascent. Test the tap and held heights and the exact boundary around the apex.

### Apex hang / gravity modulation

Modifies gravity around the jump apex or during different jump phases. Start from a target height and time to apex, then remeasure both after introducing the modulation. Check that the effect supports lateral control without an unintended sustained hover.

### Fast fall

A player-commanded faster descent. Define when it begins, how gravity and terminal speed change, and which states cancel it. Test quick reversal and landing on thin or moving platforms.

### Corner correction

Moves a character slightly to clear a near miss at an inward corner. Keep the displacement bounded and test the swept collision path before moving. Verify that the largest permitted correction still respects walls and ceilings.

### Ledge forgiveness

A small tolerance for near-edge landing or grabbing. Set the horizontal and vertical limits for the specific action, then validate the destination and collision path. Check success at the tolerance boundary and rejection through walls.

### Step-up / step offset

Allows a grounded character to traverse small obstacles without jumping. Define a maximum rise and check clearance above, ahead, and at the destination. Test descending stairs, a low ceiling, and a step just above the limit.

### Slope handling

Controls walking, stopping, and sliding on inclines. Set walkable angle, floor snap, downhill speed, and moving-platform behavior. Test just below and above the limit, both uphill and downhill, and while idle.

### Animation cancelling

Allows a new action to interrupt an existing action or its animation within an allowed window. Define the first and last permitted simulation ticks, the allowed follow-ups, and what happens to existing hitboxes and costs. Test both sides of each boundary.

### Animation principles (anticipation, follow-through, overshoot)

Anticipation signals the coming action, follow-through carries motion after the main action, and overshoot moves past a target before settling. Tune pose readability and response together, especially when a wind-up determines a player's reaction window.

### Squash and stretch

Deforms a character or object to communicate force or flexibility while preserving perceived volume. Apply the deformation to the visual representation with the intended pivot, and verify that gameplay collision stays consistent.

### Easing curves

Map normalized time to transition progress. Ease-out emphasizes an immediate start, and overshoot can emphasize a landing or arrival. Check the start, end, reversal, and interrupted transition.

### Root motion

Motion extracted from an animated root track and applied to the character. Apply the extracted displacement in the intended space and step interval, then resolve it through the movement controller. Test sliding, interruption, and obstacle contact.

### Motion matching

Selects frames from an animation database based on the current pose and desired trajectory. Assess animation coverage, feature weights, blend strategy, and CPU and memory cost. Compare to the existing controller on starts, stops, and abrupt direction changes.

### Inverse kinematics (IK) / foot planting

IK solves joint poses to reach targets. Foot planting uses targets and constraints to keep feet in contact. Check uneven terrain, unreachable targets, stance locking, and transitions to animation-driven motion.

### Procedural animation

Generates or adjusts motion from rules, input, or physics. Define update rate, blend weight, limits, and how it resets on teleports or animation transitions. Compare results across render rates.

### Ragdoll / active ragdoll

A ragdoll uses articulated physics bodies. An active ragdoll applies forces or motors to follow a pose while interacting with physics. Test initial velocity, joint limits, collision, sleep, and performance when multiple bodies activate.

### Juice

Colloquial term for extra feedback and polish that makes an action feel satisfying. Choose effects that emphasize the relevant event and scale them by importance. Check repeated use and reduced-effects modes so required signals remain clear.

### Feedback layering (sound + visual + haptic)

Uses several perceptual channels to signal the same event. Drive layers from one semantic event, choose priorities, and test that each critical cue remains understandable when a channel is unavailable.

### Haptics / rumble

Tactile feedback from a controller or handheld. Specify duration, strength, and supported devices. Keep controls usable with haptics disabled and check competing effects.

### Adaptive triggers

Controller triggers with programmable resistance or force effects. Verify hardware, input library, and platform support. Provide the same gameplay action and an accessible default when the effect is unavailable or disabled.

### Aim assist / magnetism

Aim slowdown changes look sensitivity near a target, assistance can steer aim, and projectile magnetism changes a shot's trajectory. Specify which mechanism, input device, strength, and target visibility rules apply. Check target switching and fairness in each relevant mode.

### Input dead zones / response curves

A dead zone suppresses small inputs. A response curve maps the remaining deflection to output. Test neutral drift, slow diagonals, smooth entry into the active range, and maximum turn.

### Turn rate / sensitivity curves

Maps input to angular change or speed. Define mouse sensitivity in angle per input displacement and stick response in angle per second. Test scoped and normal fields of view and different frame rates.

### Readability / telegraphing

Consistent signals communicate an upcoming action and when it becomes active. Set timing from the intended skill and input-to-action delay. Test recognition without sound or colour alone and confirm the active state begins when the cue promises.

### Weight / heft

The perception of mass created by acceleration, animation, sound, and how objects respond. Separate the animation and feedback choices from physical mass. Compare matched light and heavy actions in a repeatable sequence.

### Momentum preservation

Retains some velocity through movement-state changes such as sliding into a jump. Specify preserved axes, limits, and decay per unit time. Test the same transitions on static and moving surfaces.

### Frame-rate-independent smoothing

For exponential smoothing, use a per-step weight of `1 - exp(-rate * dt)`, with rate in inverse seconds and dt in seconds. Compare response after the same elapsed time at multiple render rates. Reserve fixed-step simulation and render interpolation for the state they actually govern.

### Hitbox / hurtbox

A hitbox is a region that can deliver a hit and a hurtbox is a region that can receive one. They can be separate from movement collision. Define active windows, collision filters, and how repeated overlaps are counted, then verify startup, active, recovery, and cancel transitions.
