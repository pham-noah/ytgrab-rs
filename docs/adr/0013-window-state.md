# ADR 0013 — Where the window was last time

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/window_state.rs` → the item it documented

Where the window was last time.

The app used to open at a fixed 980×800 in the middle of the primary display, every launch.
The bounds are written to the data dir as they change (at most once a second) and read back
at startup; anything that does not land on a display that exists now is ignored, so
unplugging the second monitor cannot open the window off-screen.
