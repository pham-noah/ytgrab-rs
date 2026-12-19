# ADR 0010 — Finds, installs and updates the programs ytgrab drives

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/tools.rs` → the item it documented

Finds, installs and updates the external programs ytgrab drives:
yt-dlp (downloads), ffmpeg (merging / conversion) and Deno (JS runtime yt-dlp
needs for full YouTube support).

Managed copies live in `<data dir>/ytgrab/bin` and are preferred over anything
on the PATH, so an update never depends on a system package. Everything we download is
checked against the hash its publisher ships, and run once afterwards to prove it works.
