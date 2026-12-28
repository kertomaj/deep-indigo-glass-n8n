# Changelog

## [1.0.2] — 2026-12-28

### Performance

- Limit 61 settings-specific relational-selector rules to Settings URLs to reduce their impact on the workflow editor.
- Replace fixed background attachment with scroll attachment and remove the success-marker drop shadow.
- Keep the lightweight styling from the tested Performance Test build.
- Remove nine exact duplicate CSS rules and consolidate the success-marker styles.

### Fixed

- Restore green success checkmarks and the native execution animation for clearer workflow status.
- Round all corners of the standalone Execute button while preserving the split-button layout.
- Keep all styles within the intended n8n URL scopes.

### Interface

- Refine input schema node icon backgrounds, Options controls, expression result popovers and execution hints.
- Style binary data cards, View and Download buttons, and Edit Notes.
- Improve compact Schema / Table / JSON controls and keyboard shortcut tooltips.

### Validation

- Author-confirmed improvement during a large workflow execution in Firefox.
- CSS rule and declaration parsing checked before publication.
- Documented custom-domain configuration for the separated Settings scopes.

## [1.0.1] — 2026-12-21

### Fixed

- Match execution rings to node corners and keep the rotating indigo accent outside the icon area. Preserve n8n's running and waiting speeds and respect reduced motion.
- Keep all styles inside the n8n URL scope.

### Performance

- Remove the duplicated 5,367-line block, backdrop blur and broad transitions.
- Simplify canvas shadows and limit the loading shimmer to one cycle.

### Interface

- Style webhook URLs, the publication dialog, Add first step and resource list hover states.

## [1.0.0] — 2026-12-21

Initial stable UserCSS version.

### Added

- Deep indigo glass-inspired theme for the n8n interface.
- Styling for workflow canvas, node editor, chat, logs, credentials, executions, data tables and settings.
- Consistent dropdowns, dialogs, notifications, context menus, code editors and AI-defined parameter fields.
- Hover and focus styling.
- UserCSS installation support and MIT license.
- Custom-domain installation instructions.

### Validation

- Six beta iterations and two release candidates.
- RC 2 passed the author's visual checklist on self-hosted n8n 2.48.7 in Firefox.
- Wider compatibility remains unverified.
- Large-scale CSS optimization is deferred to a future version.
