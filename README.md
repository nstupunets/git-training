## `uiCommon/tokens/`
- `primitives.json`: spacing, radius, focus, opacity, elevation.
- `typography.json`: font configuration, sizes, text scaling.
- `components.json`: general-purpose control and dialog tokens (including generic component defaults).
- `themes/dark.json`, `light.json`, `high-contrast.json`: **shared UI semantic colors**.

## `buffic/tokens/`
- `components.json`: player-only controls, timeline, media dialogs, panels, and overrides of common component configuration.
- `themes/dark.json`, `light.json`, `high-contrast.json`: player-only theme-specific colors such as viewport backgrounds and fullscreen effects.

## Resolution rule
At build time, recursively merge shared general tokens, then player component tokens. For a chosen theme, recursively merge `uiCommon/tokens/themes/<theme>.json` with `buffic/tokens/themes/<theme>.json`. Theme files contain the raw color key/value dictionary, not a `themes` wrapper. Merge objects deeply; override scalar values with product values when applicable.

## Important implementation notes
- All source values, property names, descriptive notes, and references were preserved exactly. No CSS-to-QML conversion or semantic renaming has been performed.
- Entries such as `rgba(...)`, `radial-gradient(...)`, `linear-gradient(...)`, CSS shadows, `em` and browser-centric behavior notes need deliberate Qt Quick mappings.
- Some generic component notes refer to Player-specific use cases, retained verbatim by design.
- JSON key naming is unchanged, including strings containing hyphens; a generator may map them to QML property identifiers.
- This split was validated by reconstructing the full input JSON via recursive object merge and asserting complete value equality.

## Qt migration annotations
- JSON cannot contain `//` or `/* ... */` comments. CSS-specific entries have adjacent `<key>_comment` fields instead, prefixed `CSS-SPECIFIC` or `CSS-CONCEPT`.
- All existing values and original `note` text are unchanged.
- These comment keys are *metadata*, **not design tokens**; generators and recursive merges must ignore keys ending in `_comment`.
- Theme strings in CSS `rgba(...)` format must be converted to Qt-compatible colors; gradients and CSS shadow shorthand need Qt Quick implementations.
- Search for `CSS-SPECIFIC` and `CSS-CONCEPT` across JSON files to find migration work.
# git-training
