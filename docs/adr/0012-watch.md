# ADR 0012 — Playlists ytgrab keeps an eye on

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/watch.rs` → the item it documented

Playlists ytgrab keeps an eye on.

A watched playlist is re-read on a timer; whatever was not in it last time is queued for
download without being asked about. That is the music case — a playlist curated on YouTube,
and a music folder that quietly follows it.
