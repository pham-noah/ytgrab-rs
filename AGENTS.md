# AGENTS.md — ytgrab

GPUI YouTube downloader that drives yt-dlp. Public repo.

## Before you touch anything

- **Read the project record `F:/work/projects/ytgrab.md` and the procedure `F:/work/projects/ytgrab/procedure.md` first.** The record gate on this machine
  refuses any read or edit inside a repo until its record has been read this session.
- **Then read this file and [`README.md`](README.md).** The docs gate refuses calls into this repo
  until both are read with `read_file` this session.

## Code intelligence — App tree (`F:/App Projects/*`)

- **CodeGraph first, Gortex second.** Start with
  `mcp__codegraph__codegraph_explore(query=…, projectPath="ytgrab")`; it returns verbatim source,
  callers and covering tests and lifts the shell block for that repo for ~8 minutes — batch reads
  inside that window. Gortex handles impact and edit checks.
- The hook blocks grep/read/patch of source files in this repo until that explore has run; docs,
  config values and asset lists stay plain reads.

## Facts for this repo

- Data dir `%APPDATA%\ytgrab`, cache `%LOCALAPPDATA%\ytgrab`; `watch_on_launch=true`
  downloads on launch.
- GPUI ignores synthetic key input; a download "in progress" in the UI is not a file on disk —
  check the path before calling a job done.

Verify: `cd "F:/App Projects/ytgrab" && cargo test`.
