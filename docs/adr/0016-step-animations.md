# ADR 0016 — Advance every state-based animation by one frame

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/main.rs` → the item it documented

Advance every state-based animation by one frame and, if anything is still moving,
ask for the next frame. Called at the top of `render`, before any widget reads
`shown` / `overall_shown` / `primary_hover`.

The time-based effects (fades, pulses, the sweeping bar) run inside the element tree and
drive themselves; only values that *chase a moving target* need this step.
