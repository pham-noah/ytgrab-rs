# ADR 0019 — The numbers already sitting in a folder

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/main.rs` → the item it documented

The numbers already sitting in a folder, read from the names the engine writes.

A watch that holds most of its playlist must not walk the songs it already has: each one
costs a YouTube lookup only to be told the file is there. The file-name prefix is the record
of it -- `007 - Title.ext` means position 7 is home -- so this is one directory read instead
of two hundred round trips.
