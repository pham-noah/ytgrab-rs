# ADR 0011 — Is there a newer ytgrab?

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/update.rs` → the item it documented

Is there a newer ytgrab?

yt-dlp keeps itself fresh (`tools::newer_ytdlp`), but the app is what ties the pieces
together: when YouTube moves and the interface needs a fix, this is the only way the app
can say so. One request a day against the releases API, stamped in the data dir so a
launch loop does not turn into a request loop.
