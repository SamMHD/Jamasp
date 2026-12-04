---
id: 211
title: "`forexlive` rows land in hourly batches (~:15 past) despite `interval_minutes: 15` — the 13:30Z print posts are not in `items` when a print+45 deepdive starts"
status: open
opened: 2026-11-25
owner: unassigned
closed:
---

## What happened

Deepdive #84 (core PCE, 2026-11-25, started 14:15:06Z). The task reads the
investinglive print post body first, found by querying `items` by
source/headline from 13:25Z. At 14:15Z the newest `forexlive` row was the
12:43Z European wrap — none of the four 13:30Z print posts (PCE, GDP,
durables, claims) nor the 13:19Z tariff post was in the table, although
other sources had rows to 13:50Z and the `prices` snapshots ran at 13:51Z
and 14:06Z. A manual `uv run jamasp ingest` at 14:16Z brought in 20 items,
including all of them.

## Why it matters

Rule 14's relay order starts with the investinglive print post body — it is
where the component line and the dated odds sentence live. Every data-event
wakeup is booked at print+45 (13:30Z → 14:15Z), which is exactly where the
hourly batch lands, so the run either races the batch or reads nothing.
Deepdive #83 (NFP, Fri 4 Dec 14:15Z) has the same shape, and the Fed is in
blackout then: the print post is the only carrier.

## What a fix needs

- Find why a 15-minute source delivers hourly: the feed's own cache (the
  `forexlive.com/feed` → `investinglive.com/feed` redirect), a conditional
  GET that keeps returning 304, or the "within interval" throttle counting
  from the wrong timestamp.
- Until then the workaround is procedural: a print+45 run that sees no
  `forexlive` row after the print runs `jamasp ingest` once before
  concluding "no relay".

## Evidence

`fetched_at` for `forexlive` rows on 2026-11-25 (published → fetched):

- 11:33Z, 11:35Z → **12:15:49Z**
- 12:04Z, 12:43Z → **13:15:33Z**
- 13:12Z, 13:19Z ×2, 13:30Z ×4 → **14:16:04Z** (the manual ingest; ingest
  summary: "20 new items … 0 source errors, 25 within interval")

`config/sources.yaml`: `forexlive` is `interval_minutes: 15`.

## Recurrence — 4 Dec 2026 (NFP, deepdive #83)

At 14:15:06Z (print+45) the 13:30:13Z print post was not in `items`. One
manual `jamasp ingest` landed it at ~14:15:45Z with the two Canada rows
(13:30:18Z, 13:32:16Z); ingest summary: "5 new items … 1 source errors, 32
within interval". Cost ~40 s of the 900 s cap; the workaround carried in the
wakeup text held.
