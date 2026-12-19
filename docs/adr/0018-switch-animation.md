# ADR 0018 — An on/off switch whose knob's animation id carries `on`

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/main.rs` → the item it documented

An on/off switch: a track with a knob that sits left (off) or right (on).

The knob's animation id carries `on`, so flipping the switch replays a slide from the far side
to its new home — a state-keyed animation with no per-frame bookkeeping. The one side effect
is that the same slide also plays when a Settings page opens with the switch already on;
that reads as the page settling in, so it is left in.
