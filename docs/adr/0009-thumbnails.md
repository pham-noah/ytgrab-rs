# ADR 0009 — Thumbnails on demand, keyed by video id

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/thumbs.rs` → the item it documented

Thumbnail cache and on-demand fetching.

Rows ask for their picture when they render, so a 1,000-video playlist fetches only the
handful of thumbnails that are actually on screen. Results come back keyed by video id,
never by row number, so a late fetch can't land on the wrong video.
