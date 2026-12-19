# ADR 0014 — The Windows binary carries its own identity

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `build.rs` → the item it documented

The Windows binary carries its own identity: Explorer, the taskbar, alt-tab and the
uninstall list read the icon, product name and version from the .exe's resource section,
not from the window title. Without this the app shows the generic Rust icon everywhere.
