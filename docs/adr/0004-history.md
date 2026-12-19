# ADR 0004 — Download history: one JSON object per line

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/history.rs` → the item it documented

Download history: one JSON object per line in `<data dir>/ytgrab/history.jsonl`.
Appending is O(1); the file is trimmed when it grows large.
