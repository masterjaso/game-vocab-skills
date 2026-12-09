# Interface

Evaluate the player task with the target input device, display, UI scale, and locale. Check navigation and meaning with redundant cues so the interface works across the project's accessibility settings.

**Browse:** [Finding and choosing actions](#finding-and-choosing-actions) · [Navigation and control](#navigation-and-control) · [Readability, access and recovery](#readability-access-and-recovery)

## Finding and choosing actions

### Progressive disclosure

Shows essential information first and reveals details when needed.

- **Say this to an AI:** “Keep routine actions visible and put advanced options behind an obvious route that experienced users can find again.”
- **Check:** Test whether a new player can complete the primary action and whether an experienced player can still locate advanced options.

### Information scent

Cues that help players infer whether a label, icon, or path leads to what they want.

- **Say this to an AI:** “Check whether wording and placement tell new players where a menu option will take them before they open it.”
- **Check:** Test whether players pick the right branch before opening it.
- **Distinguish:** Scent helps a player choose where to go; visual hierarchy decides what they notice first.

### Visual hierarchy

Communicates importance through position, scale, contrast, and grouping.

- **Say this to an AI:** “Make the current objective and selected action easiest to scan while keeping secondary stats legible.”
- **Check:** Compare competing elements in representative gameplay frames and check that critical prompts retain priority when text scales.

### Gestalt principles

Describe how people group visual elements through proximity, similarity, continuity, and common regions.

- **Say this to an AI:** “Group related status effects through spacing and alignment rather than requiring players to remember color coding.”
- **Check:** Check that layout grouping matches which items and controls function together.

### Fitts's law

For pointing tasks, acquisition time tends to increase with target distance and decrease with effective target width.

- **Say this to an AI:** “Make frequently used controls easier to acquire and test misses with the actual mouse, touch, or controller input.”
- **Tune / apply:** Controller focus instead needs reachable, predictable navigation.
- **Check:** Measure touch or pointer targets under the platform's sizing rules.

### Hick's law

Choice response time can increase as the number and uncertainty of alternatives grow. Group options by a player's goal and test task time. A fixed menu item count is a design choice.

- **Say this to an AI:** “Compare time to pick the common action with and without rarely used items in the first menu layer.”
- **Check:** Compare common-action choice time and wrong selections with a practiced group and unfamiliar players; do not count load time as choice time.

### Recognition over recall

Presents options and labels so players can identify them without memorizing commands or prior screens.

- **Say this to an AI:** “Show relevant options and input labels at the point of use instead of asking players to remember a code.”
- **Check:** Test glyphs, recent items, and controls with new players and with remapped inputs.

### Consistency / standards

Common elements should have predictable appearance and behavior, in line with applicable platform conventions.

- **Say this to an AI:** “Make equivalent confirms and Back actions look and behave consistently unless a difference is intentionally signaled.”
- **Check:** Check confirm and back actions, terminology, input glyphs, and reusable states across screens.

## Navigation and control

### Mental model

The player's understanding of how the system works. Ask players what a control or state means and compare the prediction with what actually happens.

- **Say this to an AI:** “Ask players what they think equip will do before they try it; resolve a mismatch in the UI, not in a tooltip alone.”
- **Check:** Ask a new player to predict what the action will change; compare the prediction with the real result and where it appears.

### Wayfinding

Helps players establish where they are, where to go, and which route gets there.

- **Say this to an AI:** “Help a player reach a landmark and then get back using world cues plus lightweight orientation aids.”
- **Tune / apply:** Use mutually reinforcing landmarks, signs, maps, or directional cues.
- **Check:** Test at real decision points and after a detour.

### Minimap / compass

A minimap conveys local spatial layout. A compass conveys heading and direction.

- **Say this to an AI:** “Use the compass for direction and the map for layout; check that players can navigate without relying on both.”
- **Tune / apply:** Choose the information and orientation the task needs.
- **Check:** Follow two nearby objectives from a crowded location and verify that clusters do not hide the selected target or route.
- **Distinguish:** A compass gives bearing; a minimap can show layout and relation between places. Neither is the same as a precise target marker.

### Waypoints / markers

Identify destinations, objects, or objectives in the world or on a map.

- **Say this to an AI:** “Show the goal marker when needed and avoid masking the door or approach hazard it refers to.”
- **Tune / apply:** Define visibility, off-screen indication, priority, and arrival behavior. Use shape or text in addition to colour for essential states.
- **Check:** Run two approaches with different camera angles and check that the marker does not obscure the entry cue.

### Contextual prompts

Surface the available action in the current context.

- **Say this to an AI:** “Show the interact prompt when the action is actually available, using the effective binding for the current input device.”
- **Tune / apply:** Use the player's current input binding and settle competing prompts predictably.
- **Check:** Test discoverability after changing input devices or remapping.

### Focus states / controller navigation

Focus identifies the currently operable control for directional or keyboard navigation. Provide visible focus, logical neighbors, initial and restored focus, and a route out of modal dialogs.

- **Say this to an AI:** “Make every inventory action reachable by controller and restore the expected focused row when a detail panel closes.”
- **Check:** Navigate the whole menu without a pointer, including wrap/order and restoring focus when a detail panel closes.
- **Distinguish:** Focus is where the next input goes; selection is a chosen item and can persist after focus moves.

## Readability, access and recovery

### Readable text at distance (legibility)

Check body height, contrast, scaling, and layout on the actual display at the intended distance. As one platform example, Xbox XAG 101 uses 26 px rendered body height for console text at 1080p and supports scaling to 200% of the minimum.

- **Say this to an AI:** “Make quest text readable at the expected TV distance and verify long names and UI zoom do not cut off meaning.”
- **Check:** Measure contrast on gameplay backgrounds using the applicable guidance. [Xbox XAG 101](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/101), [Xbox XAG 102](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102)

### Safe area / overscan

The usable region after display cropping, system insets, and device cutouts.

- **Say this to an AI:** “Keep critical HUD elements inside the platform safe area while allowing background art to extend to the edge.”
- **Tune / apply:** Use the target platform's reported or required safe area.
- **Check:** Check UI at common aspect ratios and at maximum text scale.

### Accessibility (remapping, subtitles, colour-blind modes, motion comfort)

Identify the barrier and provide an equivalent way to perceive information or act.

- **Say this to an AI:** “Test remapped input, subtitles, non-color cues and reduced motion on one real gameplay path, not just in settings.”
- **Check:** Check remapping, controller focus, subtitles and captions, non-colour cues, motion settings, and photosensitive effects where relevant. Test the affected task with the relevant options enabled.
- **Reference:** [Xbox Accessibility Guidelines](https://learn.microsoft.com/en-us/xbox/accessibility/guidelines)

### Localization

Adapts text, formats, audio, glyph coverage, and layout for each locale.

- **Say this to an AI:** “Check long and right-to-left localized strings, glyph coverage and text direction through the main menu and HUD.”
- **Tune / apply:** Include scaled UI and long dynamic strings in acceptance checks.
- **Check:** Test expansion, plural rules, text shaping, and right-to-left layouts as applicable.

### Visibility of system status

Communicates ongoing state and outcomes such as saving, syncing, loading, or cooldown.

- **Say this to an AI:** “Show whether an equipment change is pending, saved or rejected; never display success before it is known.”
- **Tune / apply:** Distinguish pending, confirmed, and failed states and keep important status available without colour or sound alone.
- **Check:** Trigger success, failure and a delayed result. The display should use different states and should not report a pending action as committed.

### Error prevention and forgiveness (undo / confirm)

Reduces costly mistakes through constraints, previews, confirmation, or undo.

- **Say this to an AI:** “Use undo for reversible inventory cleanup and a clear confirmation only for genuinely irreversible loss.”
- **Tune / apply:** Choose the control from reversibility and cost.
- **Check:** Test recovery and provide an accessible alternative when an input gesture holds or repeats.
