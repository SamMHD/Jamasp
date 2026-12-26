---
id: 218
title: "`inbox --mark-read` closes every unread item at close-out time, including items the ingest timer landed after the run's `inbox` read — the run never saw them and the next scan never will"
status: open
opened: 2026-12-22
owner: unassigned
closed:
---

## What happened

The Tue 22 Dec 2026 brief read its delta at 03:30:15Z (`jamasp inbox`:
93 unread) and closed out at 03:38:37Z (`jamasp inbox --mark-read`:
"marked 108 items read"). The 15 extra rows were ingested or re-clustered
by the 15-minute ingest timer during the run. They were marked read with
the rest although no part of the brief had read them.

The run noticed only because the two counts were printed eight minutes
apart, and checked the 15 by hand against the saved delta (ids in
`items` with `read_at = max(read_at)` that were not in the 03:30Z
output). This time they were noise — a PBOC fix, mining headlines,
re-clustered variants of stories already read. Nothing in the tooling
would have flagged it if one had been a UKMTO advisory.

## Why it matters

A brief runs 8–15 minutes and a deepdive up to 15; every run spans at
least one ingest tick. An urgent item that lands mid-run is closed by the
run that did not read it, and the next scan's `inbox` starts after it —
the same loss mode as todo-184, from a different cause (184 is about what
silent scans discard; this is a race between `inbox` and `--mark-read`).
It is most likely exactly when it is most costly: overnight Gulf headlines
cluster around the 03:30Z brief.

## Suggested fix

- Have `inbox` print a high-water mark (max `fetched_at` or rowid of the
  delta it returned) and have `--mark-read` accept it
  (`--mark-read --through <mark>`), marking only rows at or below it;
  the brief, scan and deepdive skills pass the mark from their own read.
- Or persist the mark server-side: `inbox` records the delta's ids for
  the current run id (`jamasp run` already knows it) and `--mark-read`
  closes only those.
- Until then, a run can compare the two counts and list the difference —
  that is a manual check, not a fix.

## Notes

Not todo-186 (the end-of-run commit racing timer DB writes): that one is
about the git commit, this one is about which rows get `read_at`.

## Recurrence 2026-12-26 (scan 07:00Z)

`inbox` listed 6 at 07:00:06Z; `--mark-read` closed 10 at 07:00:19Z. One
row (`mehr_en` `02f75261a5514034`, `fetched_at` 07:00:18Z) landed between
the two calls — the race itself, with the scan firing on the same minute
as the ingest timer. The other three were cluster `e5a00d801c4769f1`
duplicates the listing suppresses by design, among them a new-count Mehr
headline ("4 non-compliant oil tankers explode in Hormuz after mines hit",
`709eb3a1b34c7730`) — that half is todo-184's loss, not this one's. Manual
diff done in-run; none of the four met an alert class.
