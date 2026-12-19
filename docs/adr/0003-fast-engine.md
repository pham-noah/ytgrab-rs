# ADR 0003 — The optional fast engine: ytgrab-rs

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/grab.rs` → the item it documented

Optional fast engine: the `ytgrab` binary from github.com/fitzypopper/ytgrab-rs.

It speaks InnerTube directly instead of driving yt-dlp, which is why it is faster: it skips
the metadata/JS-challenge step entirely (0.15 s against 4.7 s) and fetches each stream as
eight bounded 8 MiB byte-ranges instead of one connection (~28 MB/s against ~11 MB/s on the
same file). What it does not have is any progress output when its stdout is a pipe, so the
bar here comes from watching the bytes it writes, and its `-o` mangles absolute paths, so
every fast download runs inside a private temp folder and is moved into place afterwards.
