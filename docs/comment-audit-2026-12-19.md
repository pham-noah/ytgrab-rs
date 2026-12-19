# ytgrab — comment audit, 2026-12-19

The workspace comment-audit rule applied to this repo (its own code throughout — no upstream):
what the comments are, the tautologies cut, 20 decision blocks moved to `docs/adr/`, and a
comment-line ratchet over `src/` and `build.rs`.

## The numbers

`comment_audit.py src build.rs --repo .`:

| | files | lines | comment units | comment lines | share of lines |
|---|---|---|---|---|---|
| before | 16 | 11,987 | 717 (line threads) | 1,221 | 10.2 % |
| after | 16 | 11,886 | 708 (line threads) | 1,120 | 9.4 % |

The tool's guesses before: decision 597, tautology 100, stale 20, excuse 0 (after: 601 /
91 / 16 / 0 — the moves and cuts account for the shift).

## What the comments are

- **Decision Record** — the great majority. Measured numbers ("0.15 s against 4.7 s", "a
  move across volumes is a second full copy"), the failure each line prevents. Kept as
  written; the 597 the tool called decisions were not re-read one by one, the 100 it flagged
  as restatements were.
- **Tautology — 9 cut** (each restated the name or type on the next line):

  - `src/engine.rs` — "Every link has been looked up." over `FetchDone`
  - `src/settings.rs` — "Whether to draw with the light palette right now." over `is_light()`
  - `src/textinput.rs` — "Register the key bindings once at startup." over `bind_keys()`
  - `src/tools.rs` — "Argument that makes the tool print its version and exit." over `version_flag()`
  - `src/main.rs` — "The ✕ beside the queue filter." over `clear_queue_filter()`
  - `src/main.rs` — "Delete half-finished files from the partials folder." over `sweep_partials()`
  - `src/main.rs` — "One row, retried on its own." over `retry_one()`
  - `src/main.rs` — "Height of a playlist band in the queue." over `const GROUP_H: f32 = 34.0`
  - `src/main.rs` — "A row of the flattened queue: a playlist band, or one video." over `queue_row()`
- **Stale — 0 real** (16 candidates remain, all placeholders or other-document names):
  `<dir>/<playlist>/`, `<data dir>/ytgrab/history.jsonl`, `settings.json`, `latest/download`,
  `releases/latest`, `x/y/w/h`, `explorer /select,PATH`, `~/.mozilla/firefox` — plus
  `ytgrab-rs download.rs` (a file in the fast-engine repository, named on purpose) and
  `input.rs` (the GPUI example the text input is adapted from). None points at a missing
  file of this repo.

## The ADR move — 20 ADRs in `docs/adr/`

14 module headers and 6 function/field blocks whose comment was the only record of a design
choice. Each moved to `docs/adr/NNNN-<slug>.md` (index: `docs/adr/README.md`) and replaced
in the code by one pointer line, `//! See \`docs/adr/NNNN-slug.md\`.` (the prefix matches the
comment it replaces; the indent is kept).

| ADR | Decision | Source |
|---|---|---|
| [0001](adr/0001-animations.md) | Every animation parameter in one place | `src/anim.rs` module header |
| [0002](adr/0002-engine.md) | Everything that talks to yt-dlp | `src/engine.rs` module header |
| [0003](adr/0003-fast-engine.md) | The optional fast engine: ytgrab-rs | `src/grab.rs` module header |
| [0004](adr/0004-history.md) | Download history: one JSON object per line | `src/history.rs` module header |
| [0005](adr/0005-log.md) | The append-only log | `src/logfile.rs` module header |
| [0006](adr/0006-no-console.md) | No console window, in any build | `src/main.rs` top comment |
| [0007](adr/0007-notifications.md) | Desktop notifications on a short-lived thread | `src/notify.rs` module header |
| [0008](adr/0008-text-input.md) | A single-line text input adapted from GPUI's example | `src/textinput.rs` module header |
| [0009](adr/0009-thumbnails.md) | Thumbnails on demand, keyed by video id | `src/thumbs.rs` module header |
| [0010](adr/0010-tools.md) | Finds, installs and updates the programs ytgrab drives | `src/tools.rs` module header |
| [0011](adr/0011-update-check.md) | Is there a newer ytgrab? | `src/update.rs` module header |
| [0012](adr/0012-watch.md) | Playlists ytgrab keeps an eye on | `src/watch.rs` module header |
| [0013](adr/0013-window-state.md) | Where the window was last time | `src/window_state.rs` module header |
| [0014](adr/0014-windows-identity.md) | The Windows binary carries its own identity | `build.rs` module header |
| [0015](adr/0015-download-args.md) | Where the file goes, and where its half-written pieces go | `src/engine.rs` `download_args` |
| [0016](adr/0016-step-animations.md) | Advance every state-based animation by one frame | `src/main.rs` `step_animations` |
| [0017](adr/0017-get-all-mirror.md) | "Get all" mirrors the folder; a check queues only new ids | `src/main.rs` "Get all" block |
| [0018](adr/0018-switch-animation.md) | An on/off switch whose knob's animation id carries `on` | `src/main.rs` `switch` |
| [0019](adr/0019-numbers-on-disk.md) | The numbers already sitting in a folder | `src/main.rs` `numbers_on_disk` |
| [0020](adr/0020-watch-url.md) | The address a watch should actually be checked at | `src/watch.rs` `normalize` |

20 blocks out (112 comment lines), 20 pointer lines in, 9 tautology lines cut: 11,987 →
11,886 lines.

## The ratchet

`scripts/comment_ratchet.py` counts comment lines per file (the same scan as the audit tool,
inline) and fails when a file goes above `scripts/comment-baseline.json`:

- `scripts/comment-baseline.json` — 16 files, 1,120 comment lines (this commit is the first
  baseline; the before number was 1,221).
- Wired into `.github/workflows/ci.yml` as a step before `cargo test`
  (`python3 scripts/comment_ratchet.py`, seconds).
- `--write` lowers the baseline to the tree; a new file that carries comments fails until
  `--write` adds it.

## Verified

- `python3 scripts/comment_ratchet.py` → `comment ratchet: pass - 16 files, 1120 comment
  lines, none above its baseline`; a probe `//` line added to `src/notify.rs` fails it
  (`2 comment lines, baseline 1`), pass again once reverted.
- `comment_audit.py` after: 16 files, 11,886 lines, 708 units, 1,120 comment lines (9.4 %).
- `cargo test`: `test result: ok. 81 passed; 0 failed; 7 ignored` (88 tests, 583 s cold
  build: the first run died creating `target/` with "Access is denied", the second went
  through; the Windows SDK `rc.exe` was put on PATH for `build.rs`).
