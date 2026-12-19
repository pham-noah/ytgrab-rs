# ADR 0008 — A single-line text input adapted from GPUI's example

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/textinput.rs` → the item it documented

A single-line text input with caret, mouse selection, drag-select, word-wise
movement, clipboard, horizontal scrolling and IME composition.

Adapted from the `input.rs` example shipped with GPUI (Apache-2.0), with these changes:
word movement and word delete, shift+Home/End, horizontal scrolling for long links,
a read-only mode, paste collapsing whitespace so a pasted list stays on one line,
and events so the app can react to Enter / edits / paste.
