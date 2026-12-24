# Design principles: Week of Us

Draft from `src/app/globals.css` and `README.md`. Correct anything that is wrong.

## Visual system

- Light and dark, both designed. Accent is green: `--accent #176b55` in light, `#61c59f` in dark, with `--accent-strong`, `--accent-soft` and `--accent-wash` steps for emphasis and fills.
- Danger has its own family (`--danger-ink`, `--danger-mark`, `--danger-muted`, `--danger-surface-hover`).
- The native apps use `CWTheme` with the same accent.

## Patterns

- Presentation controls come in a fixed order: **List / Calendar** first, then **Day / Week**.
- Calendar is an hourly timeline in the household's time zone. All-day items sit above the hours; overlapping events sit side by side; empty space is meaningful because it shows a gap.
- **Tasks & Notes** is a collapsible pane under the timeline with its own scrolling. On phones it starts collapsed, showing counts.
- On a phone, the Week timeline scrolls horizontally and a day header opens that day.
- Dragging: touch and hold first on iPhone.

## Rules

- Sorting in the task workspace is a view choice and never changes saved order. Default order is the server's order.
- Reset view choices at account and household boundaries.
- Read the installed Next.js docs before using its APIs; do not rely on memory of older versions.
