---
id: 214
title: "The `treasury_press` RSS source 404s on every ingest tick and has delivered no item since 22 Jul — nothing but `source_errors` says so"
status: open
opened: 2026-12-06
owner: unassigned
closed:
---

## What happened

The 6 Dec 2026 Sunday brief logged "`treasury_press` feed 404" under
sourcing health. The retro the same day measured it in `state/jamasp.db`:

- `source_errors`: 483 `treasury_press` rows lifetime, 471 of them since
  1 Dec 20:00Z; the dense run starts 2026-12-01T17:15:24Z and the latest is
  6 Dec 16:00:46Z. Error text: `404 Not Found for url
  'https://home.treasury.gov/rss.xml'`.
- `items`: 10 rows from this source in total, the newest published
  22 Jul 2026.

`config/sources.yaml` carries a 31 Jul note that `/rss/press.xml` was
retired and the source was pointed at the sitewide `/rss.xml` as "the only
working RSS endpoint left". That endpoint now 404s as well. The source is
set to `interval_minutes: 60` but the errors land every ~15 minutes — a
failed fetch is retried on each ingest tick. The retro did not fetch the
URL by hand (hard rule 1); the status code is the one `source_errors`
recorded.

## Why it matters

Treasury statements (buybacks — todo-185 — refunding, sanctions, any
FX-intervention language) have no direct source; they reach Jamasp only
through relays. Same silent-feed shape as todo-203 (`fed_press`): a source
can be dead for months and only a hand query notices.

## What to do

Find a working Treasury endpoint or retire the source in
`config/sources.yaml`; give a feed that fails N ticks running (or yields
no item for N days) a watchdog line, as todo-203 asks for `fed_press`.

**Recurrence — retro 13 Dec 2026.** `source_errors` holds 682 rows for `treasury_press` between 6 Dec 16:00Z and 13 Dec 16:00Z — one 404 on `https://home.treasury.gov/rss.xml` per ingest tick, no item delivered. Nothing has changed since this was filed.


**Recurrence — retro 27 Dec 2026.** `source_errors` holds 680 `treasury_press` rows for 20 Dec 16:00Z – 27 Dec 15:45Z, every one `404 Not Found` on `https://home.treasury.gov/rss.xml`. Still no item, still no alert.
