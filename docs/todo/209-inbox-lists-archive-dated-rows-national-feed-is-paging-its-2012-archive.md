---
id: 209
title: "`jamasp inbox` has no age floor — the `national_business` feed is paging through its 2012–13 archive and those rows fill the listing"
status: open
opened: 2026-11-24
owner: unassigned
closed:
---

## What happened

Scan 2026-11-24 09:00Z. `jamasp inbox` reported **158 unread** and printed
120 lines (the `cap` in `jamasp/inbox.py:51`); **83 of the 120 were
`national_business` rows dated 2012** ("Resolutions - two met, one missed -
made 2012 memorable", "Gold sanctions on Iran could slow Turkish deficit
reduction", …). Only 37 lines were today's news. The listing was 46 KB, a
bit over half of it archive.

The feed started serving its archive this morning and is walking forward
through it one ingest at a time:

| `fetched_at` | rows | `published_at` range |
|---|---|---|
| 2026-11-24T08:01:05Z | 45 | 2012-11-01 → 2012-11-30 |
| 2026-11-24T08:31:05Z | 76 | 2012-12-07 → 2012-12-31 |
| 2026-11-24T09:00:16Z | 56 | 2012-12-23 → 2013-01-01 |

177 rows in an hour, all `published_at` at `T00:00:00Z`. (One earlier
isolated case: a 2019-dated row fetched 2026-10-23.) Not checked: whether the
feed URL in `config/sources.yaml` changed behaviour upstream or the parser is
now following a pagination/archive link.

## What is already safe

The flash pipeline is not affected: all 177 rows are in `flash_items` as
`skipped_born_old` (`jamasp/flash.py:199–222`), none scored, none sent to the
news channel. Checked at 09:02Z.

## Why it matters

`inbox.render` is `… WHERE read_at IS NULL … ORDER BY published_at DESC` with
a 120-row cap and no age test. Today's rows sort first, so the archive does
not push real news out — but it fills every listing up to the cap:

- every scan pays ~25 KB of 2012 headlines (scans are meant to be a few
  thousand tokens);
- if the flood continues at this rate the Wed 25 Nov brief's listing is
  padded to 120 rows whenever its real delta is smaller, on a run that
  already fights the 900 s cap (todo 199);
- the header count ("158 unread") stops meaning anything, which weakens the
  count check that todo 207's workaround depends on;
- not verified: whether the 10-minute `translate` pass is spending codex
  calls on Persian renderings of these headlines for the panel.

## What should change

1. Give `inbox` the same born-old test flash has — a row whose
   `published_at` is more than N days before its `fetched_at` is not listed
   (or is marked read at ingest). Reuse the flash threshold rather than
   inventing a second one.
2. Find out why `national_business` is returning archive pages and fix or
   pin the feed; consider a per-source ingest floor so such rows never land.
3. Test: insert a row with `published_at` years before `fetched_at`, assert
   `render` omits it and the header count excludes it.

## Workaround used

None needed for the decision — the 37 real rows were read normally and the
unlisted rows were read by headline from `items` before marking. The archive
rows were marked read with the rest.

## Recurrences

- **Scan 2026-12-09 07:00Z:** still paging. 103 archive rows in the delta
  (`published_at` 2012-02-09 → 2012-02-20; fetched 05:16Z 18, 05:46Z 50,
  06:15Z 29, 06:45Z 6) against 45 rows of today's news; the listing hit the
  120-line cap and cut 26 rows — all archive this time, but the cap does not
  know that. Archive rows fetched per day since this item opened: 24 Nov
  179, 26 Nov 682, 27 Nov 28, 28 Nov 61, 29 Nov 89, 30 Nov 57, 4 Dec 12,
  7 Dec 171, 8 Dec 267, 9 Dec 103 (to 07:00Z) — 1,649 rows, ranging
  2011-03 → 2013-09, not walking forward in one direction. Flash status for
  today's rows not re-checked (`flash_items` has no `status` column under
  that name).

- **Scan 2026-12-09 09:00Z:** still paging. 98 archive rows in the delta
  (`published_at` 2012-02-19 → 2012-03-01; fetched 07:46Z 30, 08:16Z 46,
  08:45Z 22) against 62 rows of today's news plus one stray gulf_news row
  dated 2025-10-10 (fetched 07:16Z); the listing hit the 120-line cap and
  cut 28 rows — all archive again, but the cap does not know that. 9 Dec
  now 201 archive rows (to 09:00Z); running total 1,747.

- **Scan 2026-12-09 11:00Z:** still paging. 73 archive rows in the delta
  (`published_at` 2012-02-28 → 2012-03-10; fetched 09:15Z 6, 09:46Z 4,
  10:16Z 3, 10:46Z 60) against 41 listed rows of today's news; the listing
  stayed under the cap this time (114 lines), so nothing was cut. 9 Dec now
  274 archive rows (to 11:00Z); running total 1,820 by this log's tally
  (`items` holds 1,821 `national_business` rows dated before 2020 — one row
  off, not reconciled).

- **Scan 2026-12-09 13:00Z:** still paging, and faster. 167 archive rows in
  the delta (`published_at` 2012-03-07 → 2012-03-31; fetched 11:15Z 21,
  11:45Z 61, 12:15Z 30, 12:45Z 55) against 51 listed rows of today's news;
  the listing hit the 120-line cap and cut 98 rows — all archive again, but
  the cap does not know that. 9 Dec now 441 archive rows (to 13:00Z);
  running total 1,987 by this log's tally (`items` holds 1,988
  `national_business` rows dated before 2020 — still one row off).

- **Scan 2026-12-09 15:00Z:** still paging, slower. 36 archive rows in the
  delta (`published_at` 2012-03-29 → 2012-04-01; fetched 13:15Z 33, 13:45Z
  2, 14:46Z 1) against 54 listed rows of today's news; the listing stayed
  under the cap (90 lines), so nothing was cut. 9 Dec now 477 archive rows
  (to 15:00Z); running total 2,023 by this log's tally (`items` holds 2,024
  `national_business` rows dated before 2020 — still one row off).

- **Scan 2026-12-09 17:00Z:** no archive rows in the delta — the first
  scan slot today without any (last archive row fetched 14:46Z). 50 unread,
  all dated 9 Dec; the listing was 41 then 47 lines, far under the cap. Not
  checked whether the feed has stopped paging or only paused. 9 Dec stays
  at 477 archive rows; running total 2,023 by this log's tally (`items`
  holds 2,024 — still one row off).

- **Scan 2026-12-09 19:00Z:** no archive rows in the delta — second slot
  running without any (0 `national_business` rows dated before 2020 fetched
  since 17:00Z; last archive row still 14:46Z). 45 unread, oldest
  `published_at` 8 Dec 11:21Z; the listing was 35 then 39 lines, far under
  the cap. Still not established whether the feed has stopped paging or
  only paused. 9 Dec stays at 477 archive rows; running total 2,023 by this
  log's tally (`items` holds 2,024 — still one row off).

- **Scan 2026-12-10 05:00Z:** no archive rows in the delta (19 unread, all
  gulf_news / actionforex / forexlive, oldest `published_at` 8 Dec 03:00Z;
  the listing was 17 lines, far under the cap).

- **Scan 2026-12-10 07:00Z:** no archive rows in the delta (25 listed, oldest
  `published_at` 10 Dec 03:30Z; far under the cap).

- **Scan 2026-12-10 09:00Z:** paging RESUMED — it had paused, not stopped
  (last archive row 9 Dec 14:46Z, first new one 10 Dec 07:16Z, ~16.5 h
  gap). 163 archive rows in the delta (`published_at` 2012-04-02 →
  2012-04-20; fetched 07:16Z 61, 07:46Z 40, 08:16Z 56, 08:46Z 6) against
  45 listed rows of today's news. The listing hit the cap: 120 lines shown,
  "+88 more unread: {regional: 88}" — 75 archive rows listed, 88 cut. The
  cut fell only on archive rows this time (they sort last by
  `published_at`; all 88 checked by id in `items`), so no current row was
  hidden — but 75 of the 120 lines a scan reads were 2012 noise. 10 Dec now
  163 archive rows; running total 2,186 by this log's tally (`items` holds
  2,187 `national_business` rows dated before 2020 — still one row off).

- **Scan 2026-12-10 11:00Z:** no archive rows in the delta (47 listed / 49
  marked, none dated before 2020; oldest `published_at` 9 Dec 04:48Z; far
  under the cap). Nothing archive-dated fetched since the 08:46Z batch —
  paused again or stopped, not established which. 10 Dec stays at 163.

- **Scan 2026-12-10 13:00Z:** paging RESUMED again after a ~2.7 h pause
  (last archive row 08:46Z, first new one 11:30Z). 116 archive rows in the
  delta (`published_at` 2012-04-20 → 2012-05-01; fetched 11:30Z 48, 12:01Z
  42, 12:30Z 26) against 38 listed rows of today's news. The listing hit
  the cap: 120 lines shown, "+34 more unread: {regional: 34}" — 82 archive
  rows listed, 34 cut. The cut fell only on archive rows (all 34 checked by
  id in `items`), so no current row was hidden — but 82 of the 120 lines
  were 2012 noise on the scan that sits 30 minutes before CPI. 10 Dec now
  279 archive rows; running total 2,302 by this log's tally (`items` holds
  2,303 `national_business` rows dated before 2020 — still one row off).

- **Scan 2026-12-10 15:00Z:** paging slowed to a trickle. 15 archive rows
  in the delta (`published_at` 2012-04-29 → 2012-05-01; fetched 13:01Z 13,
  13:31Z 1, 14:31Z 1) against 49 listed rows of today's news; under the
  cap, all 15 listed, nothing cut. New observation on the same rows: 7 of
  the 15 carry a doubled host in `url`
  (`https://www.thenationalnews.comhttps://www.thenationalnews.com/business/…`)
  — the feed is now mixing absolute and relative links and the parser
  prefixes the host onto both; not checked whether earlier archive batches
  or any current `national_business` row has it. 10 Dec now 294 archive
  rows; running total 2,317 by this log's tally (`items` holds 2,318
  `national_business` rows dated before 2020 — still one row off).

- **Scan 2026-12-11 07:00Z:** paging RESUMED after a ~15 h pause (last
  archive row 14:31Z 10 Dec, first new one 05:46Z 11 Dec — none in the
  03:30Z brief's or the 05:00Z scan's delta). 135 archive rows in the delta
  (`published_at` 2012-05-02 → 2012-05-20; fetched 05:46Z 20, 06:31Z 59,
  07:00Z 56) against 34 rows of today's news. The first listing was under
  the cap (101 lines, 79 of them archive); the re-list 26 s later hit it:
  120 lines shown, "+48 more unread: {regional: 48}" — 87 archive rows
  listed, 48 cut. The cut fell only on archive rows (all 48 checked by id
  in `items`, and all 48 had been shown in the first listing), so no
  current row was hidden. 61 of the 135 carry the doubled host in `url`
  (`…thenationalnews.comhttps://www.thenationalnews.com/…`) — it is not
  confined to the 10 Dec batch. 11 Dec now 135 archive rows; running total
  2,452 by this log's tally (`items` holds 2,453 `national_business` rows
  dated before 2020 — still one row off).

- **Scan 2026-12-11 09:00Z:** paging continued at every half-hour ingest.
  118 archive rows in the delta (`published_at` 2012-05-15 → 2012-05-31;
  fetched 07:31Z 27, 08:01Z 36, 08:31Z 41, 09:00Z 14) against 56 rows of
  today's news. Both listings hit the cap: the first showed 120 lines (84
  archive, 36 current) with "+20 more unread: {regional: 20}"; the re-list
  85 s later showed 79 archive and 41 current with "+39 more". The cut fell
  only on archive rows (checked by `published_at` in `items`), so no current
  row was hidden — but for the first time 20 archive rows (2012-05-15 →
  05-18) were cut in both listings and marked without being shown at all.
  With ~40 archive rows per half hour, a 2-hourly scan's delta now starts
  above the cap before any of today's news is counted; the cut stays on
  archive rows only because the listing sorts newest-first. 65 of the 118
  carry the doubled host in `url`. 11 Dec now 253 archive rows; running
  total 2,570 by this log's tally (`items` holds 2,571 `national_business`
  rows dated before 2020 — still one row off).

- **Scan 2026-12-11 11:00Z:** paging continued at every half-hour ingest,
  thinner mid-window. 60 archive rows in the delta (`published_at`
  2012-05-28 → 2012-06-10; fetched 09:31Z 28, 10:00Z 7, 10:30Z 7, 11:00Z 18)
  against 59 rows of today's news. Neither listing hit the cap (83 lines,
  then 116 in the re-list 108 s later), so every row was shown at least
  once — the first scan today with nothing cut. 25 of the 60 carry the
  doubled host in `url`. 11 Dec now 313 archive rows; running total 2,630 by
  this log's tally (`items` holds 2,631 `national_business` rows dated
  before 2020 — still one row off).

- **Scan 2026-12-11 13:00Z:** paging heavier again. 175 archive rows in the
  delta (`published_at` 2012-06-02 → 2012-06-30; fetched 11:30Z 53, 12:00Z
  64, 12:31Z 30, 13:00Z 28) against 52 rows of today's news. The single
  listing hit the 120-line cap: 93 archive rows shown, 54 cut, and the 28
  from 13:00Z arrived after it. No current row was cut — again only because
  the listing sorts newest-first. 89 of the 175 carry the doubled host in
  `url`. 11 Dec now 488 archive rows; running total 2,805 by this log's
  tally (`items` holds 2,806 `national_business` rows dated before 2020 —
  still one row off).

- **Scan 2026-12-11 15:00Z:** lighter. 28 archive rows in the delta
  (`published_at` 2012-06-20 → 2012-06-29; all fetched at 13:30Z — nothing
  from the 14:00Z–14:46Z ingests) against 49 rows of today's news. The
  listing did not hit the cap (72 lines), so every archive row was shown and
  nothing was cut. 16 of the 28 carry the doubled host in `url`. 11 Dec now
  516 archive rows; running total 2,833 by this log's tally (`items` holds
  2,834 `national_business` rows dated before 2020 — still one row off).

- **Scan 2026-12-11 17:00Z:** none. Zero archive rows in the delta — no
  `national_business` row of any date fetched since 13:30:50Z (the 14:00Z
  through 17:00Z ingests brought nothing from the feed). 37 lines listed,
  all today's news. 11 Dec stays at 516 archive rows; running total 2,833 by
  this log's tally (`items` holds 2,834 `national_business` rows dated
  before 2020 — still one row off). Not checked: whether the paging has
  stopped or the feed is erroring.

- **Scan 2026-12-11 19:00Z:** none. Zero archive rows in the delta; the
  feed is not erroring — it delivered one current row at 18:16:01Z ("'Can
  my UAE employer hold on to my passport?'", published 17:46Z), its first
  since 14:00Z, and no archive row since 13:30:50Z. 31 lines listed, all
  today's news. 11 Dec stays at 516 archive rows; running total 2,833 by
  this log's tally (`items` holds 2,834 `national_business` rows dated
  before 2020 — still one row off). The paging has been quiet for five and
  a half hours; whether it has stopped is the next days' read.

- **brief 2026-12-12 03:30Z:** zero archive rows in the 69-line listing or
  among the 13 folded copies; the national feed's paging has been quiet
  since 13:30Z Fri 11 Dec.

- **scan 2026-12-12 09:00Z:** one archive row in the 18-line listing —
  "Revenues rise for Oman Air" (`published_at` 2012-06-19, fetched
  07:00:31Z Sat, doubled host in `url`). The paging has not stopped: a
  single row after ~17.5 h quiet. Nothing was hidden at this volume.

- **scan 2026-12-13 13:00Z:** ten archive rows in the 30-line listing
  (`published_at` 2012-06-08 → 2012-06-17, fetched 11:46:05Z–12:15:51Z
  Sun, four with the doubled host in `url`) — a third of the delta, the
  first burst since Fri 11 Dec. `items` now holds 2,847
  `national_business` rows dated before 2020. All 30 lines were read;
  nothing alert-class was displaced.

- **scan 2026-12-15 07:00Z:** the largest burst so far — 86 archive rows
  in the 113-line listing (76% of the delta; `published_at` 2012-08-21 →
  2012-08-31), and 33 more arrived unlisted in the 07:00:12Z ingest
  (through 2012-09-01), so the close-out marked **119** archive rows
  (fetched 06:00:34Z–07:00:12Z Tue; 59 of the 159 marked rows carry the
  doubled host in `url`). `items` now holds 3,591 `national_business`
  rows dated before 2020 (2,847 on 13 Dec). All 113 lines were read;
  the 27 live rows held nothing alert-class.

- **scan 2026-12-15 09:00Z:** larger again — **190** archive rows in a
  224-row count (86 of the 120 printed lines, and all 104 rows behind
  the "+104 more unread" display cap), `published_at` 2012-09-02 →
  2012-09-20, fetched from 07:31:33Z; 19 more arrived in the 09:00:30Z
  ingest, so the close-out marked **209** archive rows (113 with the
  doubled host in `url`). `items` now holds 3,800 `national_business`
  rows dated before 2020 (3,591 two hours earlier). The 40 live rows —
  34 printed, six uncounted (todo 207) — were read from `items`; nothing
  alert-class.

- **scan 2026-12-15 11:00Z:** still paging — **118** archive rows in a
  148-row count (90 of the 120 printed lines, and all 28 rows behind the
  "+28 more unread" display cap), `published_at` 2012-09-20 →
  2012-10-01, fetched from 09:30:54Z; 27 more arrived in the 11:00:28Z
  ingest, so the close-out marked **145** archive rows (70 with the
  doubled host in `url`). `items` now holds 3,945 `national_business`
  rows dated before 2020 (3,800 two hours earlier). The 51 live rows —
  30 printed, 21 uncounted (todo 207) — were read from `items`; nothing
  alert-class.

- **scan 2026-12-15 13:00Z:** still paging — **140** archive rows in a
  180-row count (80 of the 120 printed lines, and all 60 rows behind the
  "+60 more unread" display cap), `published_at` 2012-10-02 →
  2012-10-20, fetched 11:30:55Z → 12:31:16Z (61 with the doubled host in
  `url`). `items` now holds 4,085 `national_business` rows dated before
  2020 (3,945 two hours earlier). No ingest landed between the listing
  and the mark, so todo 207 did not recur (181 marked = 180 listed + one
  clustered duplicate). The 41 live rows were read from `items`; nothing
  alert-class.

- **scan 2026-12-15 15:00Z:** still paging — **113** archive rows in a
  173-row count (60 of the 120 printed lines, and all 53 rows behind the
  "+53 more unread" display cap), `published_at` 2012-10-14 →
  2012-11-01, fetched 13:01:05Z → 14:16:24Z (67 with the doubled host in
  `url`). `items` now holds 4,198 `national_business` rows dated before
  2020 (4,085 two hours earlier). The 65 live rows were read from
  `items` before the mark; nothing alert-class.

- **scan 2026-12-16 07:00Z:** still paging — **101** archive rows in a
  133-row unread count (92 of the 120 printed lines, all 9 behind the
  display cap), `published_at` 2012-10-24 → 2012-11-10, fetched
  05:30:52Z → 06:31:29Z (48 with the doubled host in `url`). `items` now
  holds 4,299 `national_business` rows dated before 2020. The 32 live
  rows were read from `items` (two landed at 07:00:26Z after the 07:00:06Z
  listing, two were listing-hidden — todo 207 both ways); nothing
  alert-class.
- **scan 2026-12-29 09:00Z:** still paging — **100** archive rows in a
  137-row unread count (130 in the listing header, 120 printed, 10 behind
  the display cap), `published_at` 2013-08-31 → 2013-09-10, last fetch
  08:46:37Z, doubled host still present in `url`. `items` now holds 7,343
  `national_business` rows dated before 2020. The 33 live rows were read
  from `items` before the mark (7 listing-hidden — todo 207; none landed
  after the listing); nothing alert-class.
- **scan 2026-12-29 13:00Z:** still paging — **112** archive rows in a
  162-row unread count (158 in the listing header, 120 printed, 38 behind
  the display cap), `published_at` 2013-09-27 → 2013-10-05, last fetch
  12:30:11Z. `items` now holds 7,614 `national_business` rows dated before
  2020. The 50 live rows were read from `items` before the mark (4 not in
  the listing — todo 207); nothing alert-class.
