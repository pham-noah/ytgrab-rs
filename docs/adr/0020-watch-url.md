# ADR 0020 — The address a watch should actually be checked at

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/watch.rs` → the item it documented

The address a watch should actually be checked at.

YouTube hands out `watch?v=…&list=…` when a song is started from inside a playlist, and that
URL makes yt-dlp read one video: a watch added from one recorded nothing and would never see
a new song. `list=` is pulled out into the playlist address it belongs to; everything else is
left as it was, so a single video can still be watched.
