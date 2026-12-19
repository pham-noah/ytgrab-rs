# ytgrab — architecture decision records

Decisions moved out of the code's comments by the 2026-12-19 comment audit
(`docs/comment-audit-2026-12-19.md`). Each one is linked from a one-line pointer where the
comment used to sit:

    //! See `docs/adr/NNNN-slug.md`.

| # | Decision | Source |
|---|---|---|
| [0001](0001-animations.md) | Every animation parameter in one place | `src/anim.rs` |
| [0002](0002-engine.md) | Everything that talks to yt-dlp | `src/engine.rs` |
| [0003](0003-fast-engine.md) | The optional fast engine: ytgrab-rs | `src/grab.rs` |
| [0004](0004-history.md) | Download history: one JSON object per line | `src/history.rs` |
| [0005](0005-log.md) | The append-only log | `src/logfile.rs` |
| [0006](0006-no-console.md) | No console window, in any build | `src/main.rs` |
| [0007](0007-notifications.md) | Desktop notifications on a short-lived thread | `src/notify.rs` |
| [0008](0008-text-input.md) | A single-line text input adapted from GPUI's example | `src/textinput.rs` |
| [0009](0009-thumbnails.md) | Thumbnails on demand, keyed by video id | `src/thumbs.rs` |
| [0010](0010-tools.md) | Finds, installs and updates the programs ytgrab drives | `src/tools.rs` |
| [0011](0011-update-check.md) | Is there a newer ytgrab? | `src/update.rs` |
| [0012](0012-watch.md) | Playlists ytgrab keeps an eye on | `src/watch.rs` |
| [0013](0013-window-state.md) | Where the window was last time | `src/window_state.rs` |
| [0014](0014-windows-identity.md) | The Windows binary carries its own identity | `build.rs` |
| [0015](0015-download-args.md) | Where the file goes, and where its half-written pieces go | `src/engine.rs` |
| [0016](0016-step-animations.md) | Advance every state-based animation by one frame | `src/main.rs` |
| [0017](0017-get-all-mirror.md) | "Get all" mirrors the folder; a check queues only new ids | `src/main.rs` |
| [0018](0018-switch-animation.md) | An on/off switch whose knob's animation id carries `on` | `src/main.rs` |
| [0019](0019-numbers-on-disk.md) | The numbers already sitting in a folder | `src/main.rs` |
| [0020](0020-watch-url.md) | The address a watch should actually be checked at | `src/watch.rs` |
