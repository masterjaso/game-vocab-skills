# Interface

Evaluate the player task with the target input device, display, UI scale, and locale. Check navigation and meaning with redundant cues so the interface works across the project's accessibility settings.

### Progressive disclosure

Shows essential information first and reveals details when needed. Test whether a new player can complete the primary action and whether an experienced player can still locate advanced options.

### Information scent

Cues that help players infer whether a label, icon, or path leads to what they want. Test whether players pick the right branch before opening it.

### Visual hierarchy

Communicates importance through position, scale, contrast, and grouping. Compare competing elements in representative gameplay frames and check that critical prompts retain priority when text scales.

### Gestalt principles

Describe how people group visual elements through proximity, similarity, continuity, and common regions. Check that layout grouping matches which items and controls function together.

### Fitts's law

For pointing tasks, acquisition time tends to increase with target distance and decrease with effective target width. Measure touch or pointer targets under the platform's sizing rules. Controller focus instead needs reachable, predictable navigation.

### Hick's law

Choice response time can increase as the number and uncertainty of alternatives grow. Group options by a player's goal and test task time. A fixed menu item count is a design choice.

### Recognition over recall

Presents options and labels so players can identify them without memorizing commands or prior screens. Test glyphs, recent items, and controls with new players and with remapped inputs.

### Consistency / standards

Common elements should have predictable appearance and behavior, in line with applicable platform conventions. Check confirm and back actions, terminology, input glyphs, and reusable states across screens.

### Mental model

The player's understanding of how the system works. Ask players what a control or state means and compare the prediction with what actually happens.

### Wayfinding

Helps players establish where they are, where to go, and which route gets there. Use mutually reinforcing landmarks, signs, maps, or directional cues. Test at real decision points and after a detour.

### Minimap / compass

A minimap conveys local spatial layout. A compass conveys heading and direction. Choose the information and orientation the task needs and check clarity when markers cluster.

### Waypoints / markers

Identify destinations, objects, or objectives in the world or on a map. Define visibility, off-screen indication, priority, and arrival behavior. Use shape or text in addition to colour for essential states.

### Contextual prompts

Surface the available action in the current context. Use the player's current input binding and settle competing prompts predictably. Test discoverability after changing input devices or remapping.

### Focus states / controller navigation

Focus identifies the currently operable control for directional or keyboard navigation. Provide visible focus, logical neighbors, initial and restored focus, and a route out of modal dialogs. Test with only the supported navigation device.

### Readable text at distance (legibility)

Check body height, contrast, scaling, and layout on the actual display at the intended distance. As one platform example, Xbox XAG 101 uses 26 px rendered body height for console text at 1080p and supports scaling to 200% of the minimum. Measure contrast on gameplay backgrounds using the applicable guidance. [Xbox XAG 101](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/101), [Xbox XAG 102](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102)

### Safe area / overscan

The usable region after display cropping, system insets, and device cutouts. Use the target platform's reported or required safe area. Check UI at common aspect ratios and at maximum text scale.

### Accessibility (remapping, subtitles, colour-blind modes, motion comfort)

Identify the barrier and provide an equivalent way to perceive information or act. Check remapping, controller focus, subtitles and captions, non-colour cues, motion settings, and photosensitive effects where relevant. Test the affected task with the relevant options enabled. [Xbox Accessibility Guidelines](https://learn.microsoft.com/en-us/xbox/accessibility/guidelines)

### Localization

Adapts text, formats, audio, glyph coverage, and layout for each locale. Test expansion, plural rules, text shaping, and right-to-left layouts as applicable. Include scaled UI and long dynamic strings in acceptance checks.

### Visibility of system status

Communicates ongoing state and outcomes such as saving, syncing, loading, or cooldown. Distinguish pending, confirmed, and failed states and keep important status available without colour or sound alone.

### Error prevention and forgiveness (undo / confirm)

Reduces costly mistakes through constraints, previews, confirmation, or undo. Choose the control from reversibility and cost. Test recovery and provide an accessible alternative when an input gesture holds or repeats.
