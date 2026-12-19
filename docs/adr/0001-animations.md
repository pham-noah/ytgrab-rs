# ADR 0001 — Every animation parameter in one place

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/anim.rs` → the item it documented

Every animation parameter in one place, plus the small helpers that apply them.

Two techniques are used:

1. **Declarative, time-based** (`with_animation`): fades, slides, pulses, the
indeterminate bar. GPUI keys the animation's start time by element id, so it starts
when the element first appears and replays whenever it disappears and comes back.
2. **State-based smoothing** (`util::smooth`, stepped once per frame in the app): progress
bars and hover. These values *chase a moving target*, which `with_animation` cannot
do (it always runs from 0 to 1).
