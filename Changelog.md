# Changelog

## 2026-07-25
- Added <seed-control> component for setting, randomizing, copying, and sharing specimen seeds via URL
- Added <property-checks> custom element to display specimen invariants with pass/fail indicators, auto-re-evaluates on generation-change events, and provides a 'Re-check all' button.
- Added <generation-stepper> custom element with current generation display, step forward/back buttons, jump-to-generation input, play/pause auto-step (default 500ms), keyboard shortcuts (←/→/Space), max-generation auto-pause, and 'generation-change' event emission.

- Added core growth engine for specimen generation
