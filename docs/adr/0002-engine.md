# ADR 0002 — Everything that talks to yt-dlp

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/engine.rs` → the item it documented

Everything that talks to yt-dlp. Runs on plain threads and reports back over a channel.

Every message carries the id of the session that produced it. A session's receiver stays
alive in a spawned task after that session ends, so without the tag a late progress line
could land on the rows of a newer list.
