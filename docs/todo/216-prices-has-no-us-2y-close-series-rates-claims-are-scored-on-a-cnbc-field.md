---
id: 216
title: "`prices` has no US 2y close series — every rates claim is scored on a CNBC quote field whose roll time is unknown at the 03:30Z read"
status: open
opened: 2026-12-13
owner: unassigned
closed:
---

## Problem

The 2y Treasury yield is the second link of the playbook's regime chain
(oil → 2y → DXY → gold) and the co-trigger on every rates flip line, yet
`prices` stores no 2y series at all. `select distinct symbol from prices`
on 13 Dec returns `^TNX` (10y), `DFII10` (real yield) and the dollar and
gold symbols — nothing for the 2y. Every 2y claim is therefore scored by
extracting `cnbc.com/quotes/US2Y` at the 03:30Z brief and guessing which
field is yesterday's close.

That guess failed twice in two days:

- **10 Dec** — claim `7a3248e6` named the CNBC 5:05pm ET "Yield" line. By
  03:30Z the line had rolled into Asia. 'Yield Prev Close' read 4.78 (an
  earlier stamp), 'Yield Open' 4.803, the investinglive wrap 4.8006. The
  claim was scored MISS on the wrap; on the Prev Close field it would have
  been a HIT.
- **11 Dec** — claim `ce360485` named 'Yield Open' as its fallback on the
  strength of the day before. This time 'Prev Close' (4.771) was the real
  close — its 10y sibling 4.929 matched the wrap's 4.93 — and 'Open'
  (4.748) was Friday's Asia open. The wrap printed no 2y close that day.

Playbook rule 17 now carries a workaround ("the field that matches the
wrap's 10y"), which is a procedure for inferring a number the system
could simply record.

## Suggested fix

Capture the 2y (and 10y) close into `prices` once per US session, after
the CNBC 5:05pm ET line prints and before it rolls — e.g. a `US2Y_CLOSE`
row taken at ~22:10Z by the ingest timer — or add a daily official series
if one is reachable (FRED `DGS2` alongside the existing `DFII10`; check
its publication lag first). Either gives claims a basis that prints once
and can be read by any later run. Related: todo-192 (no Brent/WTI
series), todo-187 (GC_CLOSE is not the COMEX settle), todo-189 (no agent
run between 19:00Z and 03:30Z).
