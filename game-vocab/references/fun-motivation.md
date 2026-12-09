# Fun and motivation

Treat a tuning idea as a hypothesis about a particular player experience. Name the target audience and observe behavior, then ask what the player understood or valued. Combine behavioral measures with player reports before inferring enjoyment.

**Browse:** [What keeps players engaged](#what-keeps-players-engaged) · [What players can discover](#what-players-can-discover) · [Rewards, challenge and choice](#rewards-challenge-and-choice) · [Meaningful worlds and onboarding](#meaningful-worlds-and-onboarding) · [Longer-term engagement](#longer-term-engagement)

## What keeps players engaged

### Core loop

The repeated sequence of core actions, feedback, and outcomes.

- **Say this to an AI:** “Map the first ten minutes into repeatable player actions and payoffs; identify which step players stop wanting to repeat.”
- **Tune / apply:** Define the smallest useful cycle.
- **Check:** Observe whether players recognize what to do next and why it matters.
- **Distinguish:** A [meta loop](#meta-loop) changes later play across attempts; the core loop repeats during a playable session.

### Meta loop

A progression cycle that spans several core loops, sessions, or milestones. Trace how play advances the longer-term goal and whether the reward leads to a meaningful new decision.

- **Say this to an AI:** “Show how upgrades change later runs without making the moment-to-moment loop a chore to unlock them.”
- **Check:** Compare two successive runs with and without the earned upgrade; ask players what it changed about their next decision.

### Flow

A state of absorbed engagement associated with factors such as clear goals, feedback, and challenge suited to skill.

- **Say this to an AI:** “Check where the challenge stops feeling learnable and starts feeling arbitrary; compare observed play with players' explanations.”
- **Check:** Observe interruptions and difficulty spikes, and ask players how the session felt.

### Emergence

Outcomes arise from the interaction of reusable rules.

- **Say this to an AI:** “Try combining existing tools and world rules to produce a new solution without scripting every outcome.”
- **Check:** Check that apparent combinations follow consistent rules and watch for both surprising strategies and unintended dominant outcomes.

### Systemic design

Builds features from shared verbs, properties, and rules that can combine.

- **Say this to an AI:** “Show how the same few mechanics interact in three situations before adding a one-off special case.”
- **Tune / apply:** State which interactions should work.
- **Check:** Test a few combinations outside the authored path.

## What players can discover

### Affordance

An action the environment makes possible for a particular player or agent. A perceived affordance is what the player believes is possible.

- **Say this to an AI:** “Make it possible to tell which ledges can be climbed without showing a tutorial popup every time.”
- **Check:** Test whether the visible design suggests the real action.
- **Distinguish:** An affordance is the possible action; a [signifier](#signifiers) is the cue that makes it discoverable.

### Signifiers

Perceivable cues communicate where or how to act, such as a handle, label, or sound.

- **Say this to an AI:** “Give climbable ledges a consistent readable cue and playtest whether first-time players interpret it correctly.”
- **Check:** Test cue recognition in context and use redundant channels for essential information.

### Discoverability / secrets

Discoverability describes whether a player can find a feature or route. Secrets intentionally reward investigation.

- **Say this to an AI:** “Keep the treasure optional, but give observant players a learnable clue that makes the discovery feel earned.”
- **Tune / apply:** Use distinct hint levels.
- **Check:** Check that required actions are clearer than optional discoveries.

## Rewards, challenge and choice

### Variable reward

The reward's size, type, or timing varies across repeated actions.

- **Say this to an AI:** “Compare predictable reward progress with random drops; communicate the uncertainty and protect the intended pacing.”
- **Tune / apply:** Specify the distribution and how bad-luck protection works.
- **Check:** Evaluate whether the reward serves the intended play experience and disclose odds where applicable.

### Intrinsic vs extrinsic motivation

Intrinsic motivation comes from interest or enjoyment in the activity itself. Extrinsic motivation comes from a separable outcome such as a rank or reward.

- **Say this to an AI:** “Check whether players keep exploring once the points stop; separate enjoyment of the activity from earning its rewards.”
- **Check:** Test whether the activity still engages players when external incentives are removed.

### Mastery curve

Describes how skill and available strategies develop through play.

- **Say this to an AI:** “Build three encounters that teach, then combine, then test the same skill; note where newcomers plateau.”
- **Check:** Measure improvement on recurring challenges and give feedback that makes the improvement legible to the player.
- **Distinguish:** Mastery describes the player's improving skill; a [difficulty curve](#difficulty-curve--pacing) describes challenge over time or progression.

### Difficulty curve / pacing

Describes changes in challenge, tension, and recovery over time.

- **Say this to an AI:** “Plot difficulty through the level and add a recovery beat after the toughest encounter without removing the challenge.”
- **Tune / apply:** Tune around the intended rhythm.
- **Check:** Compare player success, retries, and perceived difficulty by segment and skill group.

### Rubber-banding (difficulty)

Adjusts competitor performance relative to the player's position or recent success.

- **Say this to an AI:** “Check whether AI racers are adjusting pace based on player position, rather than assuming a network correction.”
- **Tune / apply:** Define when adjustment starts and ends, how far it can go, and whether players perceive it as fair.
- **Check:** Compare AI pace on the same track at different player gaps; log position, pace and any adaptive parameter before concluding that it adjusts difficulty.
- **Distinguish:** Difficulty adaptation changes opponent behavior; the [network symptom](netcode.md#rubber-banding-network) is visible state correction.

### Risk vs reward

Trades the probability or cost of failure against a potential benefit. Show enough of the tradeoff to support informed choice and check if one option dominates across contexts.

- **Say this to an AI:** “Offer a safer route and a riskier shortcut with readable costs and a clear reason to choose either.”
- **Check:** Explain both routes without naming a preferred one, then check that players can predict the cost and choose different routes for grounded reasons.

### Meaningful choice

A choice whose alternatives lead to distinct valued consequences.

- **Say this to an AI:** “Make the two upgrades create different play strategies, not one obvious numerical winner.”
- **Check:** Look for viable choices across different goals and whether players understand the stakes before deciding.
- **Distinguish:** Agency is the capacity to influence play. A meaningful choice gives options with materially different consequences.

### Player agency

The player's capacity to make decisions that affect the experience.

- **Say this to an AI:** “Let both stealth and direct play change the route outcome, and make those consequences visible.”
- **Check:** Check both the real range of outcomes and whether players can see the effect of their decisions.

### Player expression

Ways players communicate identity or preference through choices such as builds, appearance, or creations.

- **Say this to an AI:** “Give players visibly different ways to express the same build without making style choices mandatory for power.”
- **Check:** Observe whether the options support meaningfully distinct styles.

## Meaningful worlds and onboarding

### Sandbox / toybox

Provides systems or tools for open-ended experimentation.

- **Say this to an AI:** “Build a small space where existing tools combine freely; observe what players invent before adding objectives.”
- **Check:** Verify that common actions have legible effects and that players can recover from failed experiments.

### Environmental storytelling

Communicates events, relationships, or history through space, props, and traces. Ask players what they infer from the scene and check which cues support that inference.

- **Say this to an AI:** “Show that a settlement was abandoned quickly using props and layout rather than an explanatory text box.”
- **Check:** Ask first-time visitors what they infer from the scene before showing quest prose; separate the intended inference from invented detail.

### Ambient life

Background activity that makes a space feel inhabited.

- **Say this to an AI:** “Add short background routines that make town feel inhabited without blocking key NPCs or interrupting dialogue.”
- **Check:** Assess believability, repetition, and the CPU or audio cost at peak density.

### Points of interest density

Measures how closely meaningful discoveries are spaced by distance or travel time.

- **Say this to an AI:** “Measure whether quiet stretches build anticipation or feel empty; adjust meaningful encounter spacing, not just marker count.”
- **Check:** Inspect actual routes and vary clusters and quiet stretches to support the intended pacing.

### Weenies / landmarks (navigation magnets)

Prominent landmarks draw players or help orient them.

- **Say this to an AI:** “Give the player a landmark they can identify from several approach routes without filling the HUD with markers.”
- **Tune / apply:** Give them distinct silhouettes and sightlines at decision points.
- **Check:** Send first-time players toward the same goal from two entrances without a marker. Note which world cues they name at the next fork.

### Golden path

The intended primary route through content.

- **Say this to an AI:** “Playtest the main objective path with optional paths visible but clearly distinct; see where first-time players get lost.”
- **Check:** Check if first-time players can find it, understand why it matters, and return after optional detours.
- **Distinguish:** The golden path is the main route; [breadcrumbing](#breadcrumbing) is a cue sequence that can lead to either main or optional content.

### Breadcrumbing

Places a trail of cues or rewards to lead a player.

- **Say this to an AI:** “Lead players to camp through readable successive cues and check where the cue chain goes cold.”
- **Tune / apply:** Ensure the next cue is detectable from the preceding one.
- **Check:** Test that the route still reads under different lighting or camera views.

### Onboarding / first-time user experience (FTUE)

The initial experience introducing tools, concepts, and goals.

- **Say this to an AI:** “Get a new player into a real action early; measure comprehension and recovery as well as tutorial completion.”
- **Check:** Measure time to a meaningful action and whether first-time players can repeat it without coaching.

### Teach by doing

Introduces a mechanic through a low-risk opportunity to practice. Ask players to apply it in a new context afterward to check transfer.

- **Say this to an AI:** “Teach dodge through one safe, practical encounter, then check that players apply it without the tutorial cue.”
- **Check:** Remove the cue in the next encounter and see whether a new player transfers the action without coaching.

### Diegetic UI

An interface that exists within the fictional world, such as a vehicle instrument.

- **Say this to an AI:** “Test whether the in-world health cue stays readable in combat; provide an accessible alternative if it doesn't.”
- **Tune / apply:** Ensure the player can perceive the needed information at the right moment, with an accessible alternate presentation when needed.
- **Check:** Test the cue under bright and dark lighting, in motion, and with accessibility alternatives enabled.

## Longer-term engagement

### Social presence

The sense that others are present and acting in the shared world.

- **Say this to an AI:** “Make teammates feel present in the shared world and check that their coordination cues are useful, not distracting.”
- **Check:** Observe whether cues such as avatars or emotes support useful interaction and whether players can control unwanted contact.

### Collections / completionism

Collectible sets and tracked completion appeal to players who value finishing a set. Show progress and availability clearly.

- **Say this to an AI:** “Show which collectibles are missing and their broad locations without spoiling discovery or implying required completion.”
- **Check:** Check what a player can infer about missing, expired, or hidden entries.

### Daily rhythm / day-night routines

A repeating world clock can drive NPC activity, lighting, and events.

- **Say this to an AI:** “Give the town a readable day/night rhythm and let players recover access to important services they miss.”
- **Check:** Check how schedules communicate opportunities and what happens if the player waits, sleeps, saves, or reloads through a transition.

### Photo mode

Offers shot controls such as framing, lens settings, and HUD visibility.

- **Say this to an AI:** “Add an opt-in photo mode with readable controls; verify that exiting restores the previous player state and camera.”
- **Tune / apply:** Define world pause and camera bounds for each mode.
- **Check:** Test returning to play with the original state restored.

### Replayability

Reasons to return after a playthrough or session, such as alternate choices, mastery, or varied scenarios.

- **Say this to an AI:** “Check whether a second run offers meaningful new decisions instead of repeating the first run with shuffled props.”
- **Check:** Test whether repeat play creates new decisions the intended audience values.

### Pity timer

Bad-luck protection tracks unsuccessful attempts. Soft pity raises the chance of success. Hard pity guarantees a reward at the defined limit.

- **Say this to an AI:** “State when the guaranteed reward triggers, when pity resets, and whether duplicate or missed receipts can alter the count.”
- **Tune / apply:** Specify how counters carry over, reset, or persist.
- **Check:** Replay just before and at hard pity; verify the guarantee, the documented reset, and the persisted count after reconnect.

### Time-to-first-fun

An informal name for how soon a player first reports enjoying the experience.

- **Say this to an AI:** “Measure time from first control to the first moment players identify as fun, then shorten a verified source of delay.”
- **Tune / apply:** Use observable milestones as proxies. Report the starting event and the group being measured.
- **Check:** Timestamp candidate enjoyable moments in an uncoached session, then ask which moment the player first wanted to repeat.
