# ADR 0007 — Desktop notifications on a short-lived thread

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/notify.rs` → the item it documented

Desktop notifications. Fire-and-forget on a short-lived thread so a slow
notification daemon can never stall the UI.
