# ADR 0015 — Where the file goes, and where its half-written pieces go

- Status: accepted
- Date: 2026-12-19 (recorded; the decision predates it)
- Moved from: `src/engine.rs` → the item it documented

Arguments for a single video, minus the URL itself.
Where the file goes, and where its half-written pieces go.

yt-dlp's `-P temp:` only takes effect when `-o` is relative — with an absolute output path
the fragments are written beside the finished video anyway, which is how `Title.f616.mp4`
ended up in the download folder. So the folder moves into `-P home:` and `-o` keeps just the
name. The temp folder sits inside the download folder on purpose: yt-dlp merges there and
then *moves* the result, and a move across volumes is a second full copy of the file.
