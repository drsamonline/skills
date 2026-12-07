---
name: dumps-pre-merge-archive
description: The dumps-1..6 pre-merge backup archive: one folder per repository per snapshot, each holding the repository as a .tar.gz, plus manifest.json and state.json written by drsamonline/backup. Use when restoring a pre-merge state, auditing what a backup actually holds, or extending the backup rotation.
metadata:
  title: "The dumps archive — pre-merge repository backups"
---

# The dumps archive — pre-merge repository backups

Pre-merge backups, sharded across `dumps` and `dumps-2` … `dumps-6`, written by `drsamonline/backup`. One folder
per repository, one folder per snapshot named with the date and time, the repository inside it as a `.tar.gz`.

## When to use

- Restoring a repository to a state from before a merge.
- Finding out whether a given repository was backed up, and when.
- Extending the rotation: a new shard, or a change to what a snapshot holds.

## Method

1. Read `manifest.json` first: it lists `repositories`, `snapshots`, `bytes`, and per repository every snapshot
   with its timestamp. `state.json` records the commit each repository was last backed up at — a repository
   whose head matches is skipped, because backing it up again would store a copy of what is already there.
2. A snapshot lives at `drsamonline__<repo>/<YYYY-MM-DDTHHMMSSZ>/<repo>.tar.gz`. The timestamp is when the
   snapshot was written.
3. The commit each dump holds is **inside** the tarball — read it with `--restore-test` rather than guessing
   from the folder name.
4. `manifest.json` is derived from the shard's own tree, so it cannot go stale; regenerate it, never hand-edit it.
5. Deleting `state.json` makes the next run a full backup instead of an incremental one.

## Key files

- `manifest.json` — the index: repositories, snapshots, bytes, per-repo timestamps.
- `state.json` — last backed-up commit per repository; the skip list.
- `drsamonline__<repo>/<timestamp>/<repo>.tar.gz` — the payload.
- `README.md` — the shard's own one-line description ("Pre-merge backups (part N)").

## Gotchas

- **Not every shard holds tarballs.** Measured 2026-12-07: `dumps` holds 590 archives, `dumps-2` 4, `dumps-3`
  8, `dumps-4` 4, while `dumps-5` and `dumps-6` hold only `README.md`, `manifest.json` and `state.json` — an
  index with no payload. A manifest that lists 96 repositories and 217 snapshots is not proof the bytes are in
  that shard.
- **These are archives, not source.** Nothing here should be edited in place; a restore extracts a tarball into
  a working tree.
- **A snapshot's timestamp is the write time, not the commit time** — the two differ, and only the tarball
  knows the commit.
- **Do not clone a shard to look for one file.** Read `manifest.json` and fetch the single tarball.

## Source projects

- [dumps](https://github.com/drsamonline/dumps) — the largest shard, 590 archives.
- [dumps-2](https://github.com/drsamonline/dumps-2), [dumps-3](https://github.com/drsamonline/dumps-3),
  [dumps-4](https://github.com/drsamonline/dumps-4) — further payload shards.
- [dumps-5](https://github.com/drsamonline/dumps-5), [dumps-6](https://github.com/drsamonline/dumps-6) —
  index-only shards (`manifest.json`, `state.json`).
