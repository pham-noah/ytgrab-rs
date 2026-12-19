# ADR 0006 — No console window, in any build

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/main.rs` → the item it documented

No console window, in any build: this is a windowed app, so the only place a terminal used to
come from was the dev profile. `test` keeps the console, because the test harness prints its
results there and a GUI-subsystem test binary would silently swallow them.
