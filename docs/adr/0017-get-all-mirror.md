# ADR 0017 — "Get all" mirrors the folder; a check queues only new ids

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/main.rs` → the item it documented

"Get all" mirrors the folder: every song the playlist holds that is not there,
noted or not, which is what makes the button safe to press twice. A check queues
only ids it has never seen.
A song added at the top of a playlist takes the number of a file that is already
there. It goes to the end of the folder instead: arrival order is what the numbers
mean once the playlist starts moving, and nothing already downloaded is renamed.
