---
id: 217
title: "No reachable primary for COMEX / Globex holiday hours — cmegroup.com fails in `jamasp extract`, so a holiday week's gold-futures halt and reopen times are unread while the stock and bond hours are known"
status: open
opened: 2026-12-20
owner: unassigned
closed:
---

## What happened

The Sun 20 Dec 2026 brief needed the trading hours for the week of 24–25 Dec.
The bond and equity hours extracted from their primaries
(`sifma.org` holiday schedule, `nyse.com` hours-calendars: NYSE closes 18:00Z
and bonds 19:00Z on Thu 24 Dec). The gold-futures hours did not: the CME
holiday calendar returned 403 at the brief, and the retro re-ran the check in
the same run (`uv run jamasp extract https://www.cmegroup.com/trading-hours.html`,
16:02Z Sun 20 Dec) — `extract_url` raised from `resp.raise_for_status()` in
`_proxy_fetch`. The stance and the desk-local paragraph therefore carry
"gold-futures hours not yet confirmed" into a holiday week.

## Why it matters

Playbook rule 23 requires a holiday flip line to say which close it reads —
the Globex halt or the next COMEX settle (26–27 Nov: gold −10 at the halt,
+65 at the next settle, the choice unwritten). Rules 17 and 25 name the row
slot and the reopen row. All three need the halt and reopen times, and for
the desk the hours are a plain operational fact it should not have to look
up elsewhere.

## Options

- Find a CME-hours relay that extracts (the exchange's holiday notices are
  republished by brokers and by the relays already in the allow-list) and
  record it in the brief skill's sourcing notes.
- Add a small static `config/holidays.yaml` for the handful of CME early
  closes per year, refreshed by hand each December, and have
  `jamasp calendar` print it beside the feed rows.
- Teach `_proxy_fetch` a fetch path that cmegroup.com accepts, if one exists.

## Notes

Not the same item as todo-001 (the economic-events feed's horizon): that one
is about what prints next week, this one is about when the market is open.
