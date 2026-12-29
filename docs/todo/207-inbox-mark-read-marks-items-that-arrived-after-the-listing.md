---
id: 207
title: "`jamasp inbox --mark-read` marks every unread row, including items ingested after the run's `inbox` listing — they are consumed without any run having seen them"
status: open
opened: 2026-11-21
owner: unassigned
closed:
---

## What happened

Scan 2026-11-21 07:00Z. `jamasp inbox` listed **12 unread** at 07:00:08Z.
The close-out `jamasp inbox --mark-read` at 07:00:30Z reported
**"marked 16 items read"**. Three of the extra four rows have
`fetched_at = 2026-11-21T07:00:27Z` — the 15-minute ingest landed between
the listing and the mark:

- gulf_news — "Middle East war: 5 things UAE residents need to know today (Nov 21, 2026)"
- gulf_news — "Passenger plane makes emergency landing in Philippines…"
- national_business — "Anthropic's post-IPO slide shows hype not enough to ease AI investor fears"

(The fourth, national_business "Oil prices post third weekly decline…",
was fetched 05:00:19Z and not shown in the listing — probably a deduped
cluster member; not verified.)

None was urgent this time; the run found them only because the count
mismatch (12 listed vs 16 marked) prompted a manual query of `items` by
`read_at`.

## Why it matters

`mark_read` (`jamasp/inbox.py:85`) is
`UPDATE items SET read_at = ? WHERE read_at IS NULL` — no upper bound. The
scan timer and the ingest timer both fire on the hour, so every scan slot
races an ingest: anything that lands during the run (seconds for a silent
scan, up to 15 minutes for a brief or deepdive) is marked read unseen. With
todo-184 (silent scans leave no trace for the brief) this is a second way a
headline can vanish before any run reads it — and on a live-market slot the
unseen item could be the wire flash the scan exists to catch.

## What should change

Bound the mark to what was listed. Options, cheapest first:

1. `inbox` prints a high-water mark (max `fetched_at` or rowid) in its
   header and `--mark-read --upto <mark>` only marks rows at or below it.
2. `inbox` records the listed high-water mark in the DB (per run) and
   `--mark-read` uses the last recorded one by default.
3. At minimum, have `--mark-read` print how many of the marked rows were
   fetched after the last listing, so the run knows to look.

Add a test: insert an item after the listing, assert it stays unread.

## Workaround used

When "marked N" exceeds the listed count, query
`select published_at, fetched_at, source, headline from items where read_at like '<mark ts>%'`
and read the rows the listing did not show before exiting.

## Recurrence log

- **Scan 2026-11-21 09:00Z — count mismatch without a race.** Listed 15
  at 09:00:06Z and again 15 at 09:00:24Z (re-list immediately before the
  mark, no new ids); mark at 09:00:25Z reported **20**. All five extras
  have `fetched_at = 08:31:29Z` — 29 minutes *before* the listing: four
  actionforex "EUR/xxx Weekly Outlook" rows and a second mehr_en copy of
  the CITEX photo item (the listed row carried it under `also`). So the
  listing hides rows on its own (cluster duplicates, and apparently
  FX-cross technical outlooks), which settles the unverified fourth row
  above and means "marked N > listed" is **not** a clean race signal —
  option 3 should report rows *fetched after the listing*, not the raw
  difference. None of the five was gold-relevant.
- **Scan 2026-11-21 11:00Z — same pattern, again no race.** Listed 16 at
  11:00:06Z; mark at 11:00:27Z reported **23**. All seven extras are
  actionforex FX-pair "Weekly Outlook/Report" rows with `fetched_at`
  09:01:31Z / 09:31:35Z — 90+ minutes before the listing, so hidden by
  the listing, not late arrivals. None gold-relevant.
- **Scan 2026-11-21 13:00Z — same pattern, cluster-duplicate kind.** Listed
  15 at 13:00:05Z; mark at 13:00:16Z reported **16**. The extra is a
  mehr_en re-headline ("…recent two wars") of a row already read at
  11:00Z, same `cluster_id`, `fetched_at` 12:45:57Z — 14 minutes before
  the listing, so hidden as a duplicate of an already-read cluster head
  (no `also` to show it under). Not a race; not gold-relevant.
- **Scan 2026-11-21 17:00Z — same pattern, first content-bearing hidden
  row.** Listed 18 at 17:00:07Z; mark at 17:00:25Z reported **20**. Both
  extras were fetched before the listing (16:16:26Z, 16:45:46Z) — not a
  race. One is a northern_miner re-headline of the Angola / De Beers row
  (same `cluster_id`, head read 03:35Z; not gold-relevant). The other is
  Gulf News "Middle East war: 8 things UAE residents need to know
  tonight, November 21" (`1113b3e6020910aa`), clustered
  (`c73a6ed9bffffbb3`) with the **20 Nov** edition "6 key updates … this
  evening, November 20" and hidden as a duplicate of that already-read
  head. That is a false cluster: a dated daily digest whose body is new
  every day. Its body carried the day's Gulf items (UKMTO: two tanker
  incidents near Khasab on Saturday; CENTCOM's denial of the F-16 claim;
  an Iranian navy mine claim). None met the scan's alert test, but this
  is the first hidden row that was gold-relevant, and the scan read it
  only because of the manual count check. For the fix: besides reporting
  hidden rows, either the clusterer should not merge serial digests
  across dates (date token in the headline differs, `published_at` ~24h
  apart), or the listing should show an unread row whose cluster head is
  already read.
- **Scan 2026-11-23 11:00Z — largest gap so far, and the first true race.**
  Listed 35 at 11:00:08Z; `--mark-read` at 11:00:17Z reported **"marked
  58 items read"**. Of the 23 extra rows, ~19 carry `published_at`
  10:23Z–10:58Z and were not in the listing at all: an ingest pass landed
  inside the nine seconds between the two commands (the scan and ingest
  timers both fire on the hour). The rest are cluster duplicates (UK /
  eurozone flash PMI siblings, the MarketWatch re-headline). Read after
  the fact from the `items` table by `read_at`; none met the alert test
  (Ackman on a Fed-hike recession, Nvidia / Huang rehiring, Saxo COT, ECB
  DLT collateral). The brief will not see them either. For the fix: this
  is the case the title describes — `--mark-read` should take the
  listing's cut-off (max `fetched_at` or an explicit `--until`) rather
  than marking everything unread at call time.

- **Recurrence — scan 2026-11-23 13:00.** Listed 27 at 13:00:06Z;
  `--mark-read` at 13:00:18Z reported **"marked 33 items read"**. The six
  extra rows are actionforex pair outlooks (EUR/USD, USD/JPY, GBP/USD,
  USD/CHF, USD/CAD, GBP/JPY; `published_at` 11:01Z–11:48Z) that were not
  in the listing. Read after the fact from `items` by `read_at`; none met
  the alert test. Same on-the-hour collision of the scan and ingest
  timers as at 11:00.

- **Recurrence — scan 2026-11-23 17:00.** Listed 24 at 17:00:07Z;
  `--mark-read` at 17:00:23Z reported **"marked 31 items read"**. Not a
  race this time (all seven extras were fetched 15:15Z–16:01Z): every one
  is an unread row hidden behind a cluster head already read at 11:00Z,
  13:00Z or 15:03Z — four Nvidia / Huang re-headlines, the investing.com
  gold and oil wraps, and the **US flash services PMI print post
  (forexlive, 54.7 vs 55.7), which was clustered under the France /
  eurozone flash PMI head read at 11:00Z**. That last one is the
  mis-cluster variant: a scan-marker print hidden from the listing by a
  different country's print. Read after the fact from `items` by
  `read_at`; none met the alert test (the 15:00Z alert already covered
  the move and the PMI).

- **Recurrence — scan 2026-11-23 19:00.** Listed 39 at 19:00:09Z;
  `--mark-read` at 19:00:56Z reported **"marked 45 items read"**. Both
  variants in one run. Four extras are the on-the-hour race (fetched
  19:00:31–32Z, after the listing: two MarketWatch items, and mining.com's
  AngloGold / Sitka and Springpole pieces). Two are cluster-hidden unread
  rows: a gcaptain Costa Concordia item and the **investing.com oil wrap
  "Oil drops more than 3% on increased Middle East flows, Libyan pipeline
  restart" (17:30Z)** — the one row in the delta that bears on a live
  stance clause (Monday's Brent settle vs 92.10), and it was not in the
  listing. All six were read from `items` *before* marking this time (a
  count check between the listing and `--mark-read`); none met the alert
  test. The Tue brief will not get the oil wrap from `inbox`; it reads the
  Brent settle directly, but the "increased Middle East flows" reason
  reaches it only if it sweeps `items` by keyword.
- **Recurrence — brief 2026-11-24.** Listed 109 at 03:30:17Z;
  `--mark-read` at ~03:35:50Z reported 130. All 21 extra rows were
  published before the listing (23 Nov 11:08Z – 24 Nov 02:25Z), so this is
  the cluster-hidden kind, not a race. Read from `items` *after* marking
  this time (the brief did not run the count check first). Three carried
  content the brief had not seen: the PBoC fix 6.7111 against a 6.6757
  estimate (forexlive 01:16Z), Mehr's "Iran dismisses reports about move to
  break US blockade" (bears on prediction `843b39e4`), and the Investing.com
  oil wrap's "increased Middle East flows" reason — the same wrap the 19:00Z
  scan flagged as one the brief would miss. Added to the report as an
  addendum, headline-only.
- **Recurrence — scan 2026-11-24 05:00.** Listed 26 at 05:00:06Z;
  `--mark-read` at 05:00:43Z reported **"marked 27 items read"**. One
  cluster-hidden row, no race row this slot (count check at 05:00:33Z,
  before marking): gulf_news "How an Abu Dhabi teacher turned childhood
  anxiety into books that help children feel seen" (published 02:00Z,
  fetched 03:46:10Z — after the brief's mark, before this listing). Benign.
- **Recurrence — scan 2026-11-24 07:00.** Listed 38 at 07:00:06Z;
  `--mark-read` at 07:00:55Z reported **"marked 50 items read"**. Ten race
  rows (fetched 07:00:41–48Z, mid-run) and two cluster-hidden rows
  (national_business "US deepens Gulf partnerships with Qatar critical
  minerals agreement"; investing_commodities "Oil prices near three-month
  lows as rising supply offsets Hormuz threat"). Count check ran before
  marking; all twelve read by headline, none met the alert test. Race rows
  the Wed brief will not get from `inbox`: gulf_news "Brent drops to $88,
  WTI at $79: Why oil is sliding despite Iran's tanker attacks" (extracted
  — flows/supply piece, no UKMTO or operator text on the IRGC three-tanker
  mine claim), mehr_en "Iran not to engage in talks till its conditions
  met: Ghalibaf", gulf_news "Israeli transport ministry approves resumption
  of flydubai flights after attack", national_business "Iraqi oil minister
  demands federal control of northern fields held by Kurdistan region",
  gold_eagle "Gold SWOT: UBS and Goldman Sachs see gold recovering by late
  2027". The mine claim itself (Mehr 04:02Z, IRGC Navy PR; investinglive
  03:58Z "not independently confirmed") bears on prediction `4cab4fd3` —
  an Iranian claim, not scoring; Brent 89.08 (−0.32%), gold 3617.3.
- **Recurrence — scan 2026-11-24 09:00.** Listed 120 (the cap) of a
  header "158 unread" at 09:00:06Z; 242 rows unread at the 09:02:39Z count
  check, before marking. Of the 122 unlisted: 94 are 2012–13
  `national_business` archive rows (38 cut by the cap, 56 landed
  09:00:16Z — todo 209), 20 race rows fetched 09:00:16–17Z (Gulf News
  local, Maritime Executive corporate, actionforex daily pair outlooks,
  national_business "Manus on Markets: Nvidia's $1 trillion man braces for
  Congress grilling" and a duplicate of the Iraqi-PM Kurdistan takeover
  order) and 8 cluster-hidden rows. All read by headline; none met the
  alert test. One cluster-hidden row the Wed brief will not get from
  `inbox` and should: gulf_news "Mid-East war: What IRGC claimed, what
  JMIC reported…" (published 07:05Z, fetched 07:30:56Z; extracted
  `--fresh`) — **JMIC's log lists "unknown projectiles" and says Iran's
  mine claims remain unverified**, so the IRGC three-tanker mine claim
  does not score `4cab4fd3`; it names hulls for the stance's owed
  "fresh attacks on shipping" reference — *Torkel* (stern, 11 nm N of
  Khasab, fire), *Arina* (engine room, 17 nm E of Khasab), a third
  unidentified 8 nm N of Khasab — within JMIC's seven tanker attacks
  16–21 Nov (incident dates per hull not given: date-check before
  counting); threat level "severe", further attacks on the Omani side
  "highly likely" within 24–48 h. Also listed and marked: The National,
  Iraqi PM orders federal takeover of Kurdistan oil exports, border
  crossings and disputed-area oilfields (escalates the 07:00Z oil-minister
  row; Kurdistan nodes are outside `72c244f9`). Gold 3622.6 at 08:50Z.
- **Recurrence — scan 2026-11-24 11:00.** Listed 32 at 11:00:07Z;
  "marked 37 items read" at 11:00:34Z. All five extras were fetched
  *before* the listing (09:31:28Z ×4, 09:46:02Z ×1) — hidden by the
  listing, not a race: four actionforex daily technical outlooks
  (EUR/USD, USD/JPY, GBP/USD, USD/CHF) and investing_commodities "Oil
  touches three-month lows as rising supply offsets Hormuz threat"
  (consistent with the stance; not read — Investing.com 403s). Read
  before marking; none urgent. Also listed and marked, for the Wed brief's
  owed hull reference: Mehr 09:35Z relays a **UKMTO time-late report — a
  bulk carrier struck on the port side by an unknown projectile while
  anchored at Dibba OPL, 23 nm NE of Khor Fakkan, UAE; fire onboard, no
  casualties** (no warning number, vessel name or incident date in the
  relay — date-check before counting toward the "further UKMTO hull hit"
  leg). Projectile class is reached: a count, no alert. Gold 3624.6 at
  11:00Z.
- **Recurrence — scan 2026-11-24 13:00.** Listed 44 at 13:00:30Z;
  "marked 52 items read" at 13:01:00Z. Six extras were fetched *before*
  the listing (11:01:02Z–12:45:55Z) — hidden by the listing, read before
  marking; two were a race (fetched 13:00:37Z / 13:00:39Z), read after.
  **The listing hid, and the race swallowed, the only kinetic rows in the
  delta — both Mehr:** (1) hidden, published 10:02Z: Iranian Army PR — two
  "violating" tankers that entered a restricted zone east of Hormuz with
  AIS off "caught fire and were left immobilized following a collision
  with a naval mine" (the text says "early on Wednesday" — today is
  Tuesday; date unverified), plus "the Strait of Hormuz will not open
  until Iran's objectives and demands are met"; (2) race, published
  12:50Z: IRGC Navy — a **fourth** tanker exploded east of Hormuz early
  Tuesday on an "unauthorized shipping route", two others turned back
  after a radio warning. Both are principal claims with no UKMTO /
  operator / flag-state text, so neither scores `4cab4fd3` and the
  laid-mine class stays a held claim (UKMTO attributes the week's hits to
  projectiles — 09:00 entry above); a count for the Wed brief, no alert.
  Other hidden rows, benign: investing_commodities "Oil touches
  three-month lows before recovering on Hormuz threat" and "Oil prices
  inch higher…" (Investing.com 403s, not read), MarketWatch BofA 2027
  bull/bear cases, Gulf News ×2 (RAK); race row MarketWatch beef prices.
  Gold 3642.5 at 12:44Z (+9 vs the stance's 3633.5).
- **Recurrence — scan 2026-11-24 15:00.** Listed 48 at 15:00:07Z;
  "marked 59 items read" at ~15:02Z. Four extras were fetched *before*
  the listing (hidden by it, enumerated from the DB before marking):
  investing_commodities "Oil rebounds from three-month lows on Hormuz
  threat" (14:37Z) and "Oil prices choppy amid improving supplies,
  Mideast disruption fears" (13:25Z) — Investing.com 403s, not read;
  fxempire "Crude Oil Price Forecast: Rising Supplies Threaten WTI and
  Brent"; an actionforex ETH Elliott-wave duplicate. The other seven were
  this scan's own `ingest` (run to look for the 15:00Z consumer-confidence
  print): Mehr ×2 (IRGC chief — "war will not be 'merely regional'",
  intent not an act; Pezeshkian tribute), gcaptain ×3 (Healy; Ukraine /
  Russian ships off Libya and in the Gulf of Finland), MarketWatch ×2.
  All 59 enumerated before marking — no unseen race row this time. None
  urgent. **The print itself was not readable by ~15:02Z** (forexlive /
  actionforex inside the ingest interval until ~15:15Z; MarketWatch
  calendar actual still blank, consensus 92.2 / prior 91.7; Trading
  Economics calendar returned boilerplate only; conference-board.org
  errored) — the relay post lands unread for the 17:00Z scan. Tape two
  minutes after the print: 2y 4.677 (+1.1bp vs 4.666), DXY 103.80
  (−0.50%), GC 3629.5 at 14:50Z (−4.9 vs the Mon row 3634.4).
- **Recurrence — scan 2026-11-24 17:00 (ALERT scan).** Listed 44 at
  17:00:06Z; the mark reported **52**. Six were listing-hidden (fetched
  15:16Z–16:46Z, enumerated from `items` before marking): MarketWatch
  401(k) millionaires; mining_weekly Transalloys; mining.com ×2 (Osisko
  Gaspé; a cyberattack on Peninsula's Wyoming uranium mine); Gulf News
  Ras Al Khaimah bus crash; fxempire "U.S. Dollar Retreats On Tariff
  Hike". Two were race rows (fetched 17:00:29Z, seen in a second listing
  before the mark): gcaptain "Used Supertankers Now Cost More Than New
  Ships…" and Mehr "Relocation of US bases will not make them secure"
  (rhetoric, not an act). None changed the alert. **Trace for the Wed
  brief (the alert itself is `notify_log` 17:0xZ):** GC 3569.6 at 16:50Z,
  day low 3563.9 at 16:21Z (−1.9% vs the brief's 3633.5; high 3642.5 at
  12:44Z — a touch above 3638, not a close); Nasdaq Composite −2.35%
  (23,524) at 12:00 ET, 2y 4.662 (−0.4bp vs 4.666; range 4.629–4.699),
  DXY 103.835 (−0.46%), Brent 90.29 (+1.03%). Consumer confidence 103.3
  vs 92.5 (prior 91.9 rev.). **Dated rates sentence:** investinglive
  "Stock markets fall as Trump pivots…" (Tue 24 Nov ~16:00Z) — "priced
  for 26 bps in December and 58 bps through March" (no 12-month level).
  Riyadh financial-district tower hit, 11 injured (Saudi civil defence
  via SPA, Gulf News) — the office-tower class, not a supply node. Both
  margin-setter legs were met intraday at 17:00Z; the closes decide.
- **Recurrence — scan 2026-11-24 19:00 (silent).** Listed 24 at
  19:00:12Z; the mark reported **37**. Three were listing-hidden (fetched
  17:46Z): Investing.com "Iraqi PM orders federal government to manage
  oilfields under control of Kurds, Kurds reject move" (403, not read);
  Gulf News ×2 (Oman school-bus crash; "8 things UAE residents need to
  know tonight" — not read). **Ten were race rows** (fetched
  19:00:32–34Z, twenty seconds after the listing; seen in a second
  listing at 19:01:41Z, enumerated before the mark): gcaptain ×3 — "Four
  More Ships Attacked as Iran Widens Hormuz Crackdown to Tugboats"
  (read), "Swedish Club Urges Ships to Avoid Strait of Hormuz as Security
  Situation Deteriorates" (headline only), the OPEC+ decision piece; Mehr
  "Cargo ship strikes sea mine, catches fire in south of Hormuz" (read);
  Maritime Executive ×2 (the WSJ cyber report, now headlined "US
  Investigates Iran"; a ports cyber op-ed); fed_press "Minutes of the
  Board's discount rate meetings on October 19 and October 28" (the
  release page is a stub; the PDF with the Reserve Bank request count is
  NOT read — Wed brief); CNBC Kalshi ×2; MarketWatch Las Vegas. This is
  the item's worst case in practice: the two rows that mattered most to
  a kinetic stance were race rows, visible only because the run re-listed.
  No alert. **Trace for the Wed brief:** gcaptain resolves Monday's
  "fresh attacks on shipping" reference — UKMTO warnings for **22 Nov**:
  three tankers struck by unidentified projectiles eastbound in the
  Strait (one warning reclassified as three; all continued, crews
  accounted for) and a bulk carrier at anchor off Khor Fakkan struck by
  a projectile, onboard fire, no casualties; vessels unnamed. JMIC's
  seven tankers since 16 Nov becomes 10; "Iranian claims that tankers
  have been struck by mines have not been independently confirmed"
  (Orbital: no evidence); PGSA added 26 tugboats to its non-compliance
  list (240 → ~266); IMO 141 incidents / 25 seafarer deaths as of 23 Nov;
  114 US-facilitated transits 19–21 Nov (38/day vs 27). Projectile
  class, reached — a count, not a new class. Mehr: an IRGC Navy statement
  that a cargo ship running dark "north of Khasab Port" on an
  "unauthorized route", "with support from US military aircraft", struck
  a naval mine (explosion, fire, halted) — an IRGC claim, no vessel
  name, no UKMTO / operator text: outside `4cab4fd3`, held. Tape
  ~19:01Z: GC **3555.6** at 18:50Z (new day low; −2.1% vs the brief's
  3633.5, −78.8 vs the Mon row 3634.4, −0.4% since the 17:00Z alert);
  Brent 91.09 (+1.92%, high 91.17); DXY 103.823 (−0.47%); Nasdaq
  Composite 23,684.8 (**−1.68%** at 2:00 PM ET — back inside the −2%
  margin-setter leg, the close decides); 2y 4.687 on a page stamped
  11:17 AM EST (stale; prev-close field 4.613 unrolled). Brent up with
  gold down: the kinetic tape clause is not met.
- **Recurrence — brief 2026-11-25.** Listed 110 at 03:30:22Z;
  `--mark-read` at 03:35:19Z marked **125**. The 15 rows outside the
  listing all carry `published_at` between 24 Nov 14:25Z and 25 Nov
  01:41Z — older than the listing, so listing-hidden (clustered or
  filtered rows) rather than arrivals during the run; the ingest inside
  the run reported 0 new items. Traced after the mark, all benign:
  mining.com ×5 (Marimaca / Sprott, "China extends reprieve" ×2, Tudor
  Treaty Creek, KSM), Northern Miner silver supply gap, The National ×2
  on Nvidia, Investing.com "Oil rises $1 on Hormuz ship attacks" (same
  story as the listed 20:00Z settle item) and soybeans, MarketWatch
  holiday spending, actionforex ×3 (eco data, CADJPY, Australia CPI
  quick take — the print itself was listed), investinglive PBoC
  estimate (the fix was listed). Nothing that changes the brief.
- **Recurrence — scan 2026-11-25 05:00.** Silent scan. Listed 15 at
  05:00:07Z; `--mark-read` at 05:00:24Z marked **16**. The one row
  outside the listing — fxempire_forecasts "Gold and Silver Price
  Forecast: AI Selloff Puts Key Support at Risk", published 04:19Z,
  fetched 04:31Z — predates the listing, so listing-hidden rather than
  a race arrival. Benign (a forecast piece, no level or event the
  stance lacks). Listed and held for the Thu brief, none urgent: Mehr
  claim that Iran destroyed US "Lucas" and MQ-9 drones over southern
  waters (Iranian claim, no US text); Gulf News "Trump says Iran war
  funded through January"; Maritime Executive on Caspian routes into
  Iran; Investing.com Brent back below $91; UBS $5,000 end-2027 call.
  Tape 05:00Z: GC 3548.4 (−1.4 vs the brief's 3549.8), DXY 103.976,
  USDJPY 159.29 — event-pending, core PCE 13:30Z.
- **Recurrence — scan 2026-11-25 07:00.** Silent scan. Listed 29 at
  07:00:07Z; `--mark-read` at 07:01:23Z marked **42**. All 13 extra rows
  were queried by `read_at IS NULL` *before* the mark, so none was
  consumed unseen. **Four listing-hidden** (fetched 05:01Z–06:01Z):
  Gulf News Miss Universe ×2, investinglive Asia-Pacific wrap "AI
  selloff returns", gold-eagle "Gold Near 3500 as Copper Tests Another
  Critical Fibonacci Support". **Nine race rows** (fetched
  07:00:54–55Z): Mining Weekly iron ore / coal, Gulf News ×3 (National
  Day trips, remittances, Dubai down payments), Mehr ×4 (armed forces
  "stronger", Shenzhou-24, US poll on the Iran conflict, Turkish
  helicopter crash), actionforex USD/JPY ahead of PCE. All benign.
  Listed and held for the Thu brief, none urgent: **Gulf News / AFP —
  the Saudi-led coalition says on record it struck "operational
  capabilities at the port of Hodeidah"; Saree had threatened "the port
  of Jeddah, along with all other Saudi enemy ports along the Red Sea
  coast" if it did, and told shipping companies to remove their
  vessels** (a principal's stated intent adjacent to `9b044520` —
  Yanbu / Jeddah / Rabigh sit on that coast; a threat, no act, no Saudi
  damage text); **Mehr — IRGC Navy claims two "violating" tankers
  struck naval mines on the southern and eastern coasts of the Strait
  early Wed** (second IRGC mine claim in two days; excluded from
  `4cab4fd3` without a UKMTO / operator / host-state attribution); US
  travel warning on Iranian / Houthi threats; fxempire "Fed hike bets
  firm, can $3,503 hold?" and Brent "can $87.39 hold?" (levels not
  read). Tape 07:00Z: GC 3520.7 (−29.1 / −0.82% vs the brief's 3549.8;
  window low 3519.9 at 06:06Z, above 3515.4 / 3503), DXY 104.005,
  USDJPY 159.44, BTC 59.0K — event-pending, core PCE 13:30Z.
- **Recurrence — scan 2026-11-25 09:00.** Alert scan (Ras Tanura). Listed
  29 at 09:00:06Z; `--mark-read` at 09:04:35Z marked **47**. All 18 extra
  rows were queried by `read_at IS NULL` *before* the mark. **Four
  listing-hidden** (fetched 07:15Z–08:16Z): investinglive FX option
  expiries, France consumer confidence 82 vs 82, "What are the main
  events for today?", actionforex Sunrise Market Commentary. **Fourteen
  race rows** (fetched 09:01:12–13Z): Mining Weekly Botswana 5% free
  stake, Gulf News ×9 (sport / entertainment / DXB 5G / IUX licence),
  The National "Aramco opens $7bn Shaheen chemicals project in Seoul",
  Mehr ×3 (Cuba blockade, "exports show Iran's ability to resist sea
  blockade", 26 tugboats on the non-compliance list — already in the
  stance). All benign. The one listed item that mattered — Maritime
  Executive "Riyadh, Hodeidah and Ras Tanura Hit", published 04:32Z but
  **fetched 08:01Z** (3.5 h feed lag, so two scans could not see it) —
  went to the desk as the 09:00Z alert and into the stance's delta-owed
  line. New item filed from this scan: todo 210 (GC row contract roll).
- **Recurrence — scan 2026-11-25 11:00.** Silent. Listed 41 at
  11:00:08Z; `--mark-read` at 11:01:09Z marked **55**. All 14 extra rows
  were queried by `read_at IS NULL` *before* the mark, and a re-query
  immediately before the mark found none newer. **Twelve
  listing-hidden** (fetched 09:16Z–10:16Z): investinglive France
  consumer confidence, actionforex FX-pair Daily Outlooks ×11. **Two
  race rows** (fetched 11:00:46Z): Mehr "Population growth key to
  achieve stronger Iran" and **Mehr "Iran Army to impose stricter
  control over Hormuz Strait" — extracted: Army spokesman Akraminia
  says vessels transiting "without coordination with the Armed Forces
  have faced heightened risks and exploded while hitting the naval
  mines", and that passage requires coordination with Iran's armed
  forces** (third Iranian mine statement in two days, now from the Army
  as well as the IRGC Navy; a principal's claim, excluded from
  `4cab4fd3` without a UKMTO / operator / host-state attribution; no
  new class, not urgent). Listed and held for the Thu brief, none
  urgent: investinglive "Gold erases gains as Nvidia optimism fades and
  US moves to restore tariffs to 2025 levels" (body not read — the
  tariff item owed to the Thu brief); Gulf News "Trump says Iran regime
  change 'probably doable'" (statement, no act); Investing.com "Oil
  extends losses amid supply surplus expectations" (Brent level not
  read; the ≤89.5 settle line is a brief test); Mehr PIF video (already
  in the stance). Tape 11:00Z: GC row 3557.2 (roll-contaminated basis
  per todo 210 — not like-for-like with the brief's 3549.8), window low
  unchanged at 3515.0 (08:06Z), 3503 / 3500 untested; DXY 104.05,
  USDJPY 159.43, BTC 59.0K — event-pending, core PCE 13:30Z.
- **Recurrence — scan 2026-11-25 13:00.** Silent. Listed 46 at
  13:00:06Z; `--mark-read` at 13:01:25Z marked **58**. All 12 extra rows
  were queried by `read_at IS NULL` *before* the mark (the last re-query
  ran at 13:01:24Z, one second ahead of it). **Seven listing-hidden**
  (fetched 11:15Z–12:30Z): Investing.com "Gold holds near 15-month lows
  on Fed hike bets; PCE inflation awaited" (a wrap, body 403), an
  investinglive sponsor post, MarketWatch ×2 (a JPMorgan S&P 8,200
  duplicate, a bond-model piece), Mehr handball ×2, a duplicate of The
  National's Kurdistan oil-smuggling report. **Five race rows** (fetched
  13:01:19–20Z): MarketWatch bond-model duplicate, CNBC "Liesman:
  Nvidia whiplash tests Kevin Warsh's push to read market signals" (body
  not read — commentary, for the Thu brief if it carries a dated odds
  figure), Mehr ×3 — two sport / chemicals-fund items and **Mehr "How
  many drones and ships did you lose today?" — extracted: an IRGC
  spokesman's X taunt at CENTCOM, plus an Iran Army claim that two US
  drones (a "Lucas" and an MQ-9) were shot down over the Strait of Hormuz
  on Tuesday** (a principal's claim, no CENTCOM text, the drone-shootdown
  class is already reached; not urgent). Listed and checked: The National
  "Saudi defences destroy drones in Ras Tanura as footage shows smoke
  from refinery" — extracted `--fresh`: the coalition says four drones
  intercepted and "did not say the refinery had been struck"; Saree
  claims fires; **still no Saudi / Aramco damage text**, so `9b044520`
  stands unscored and nothing is added to the 09:00Z alert. Listed and
  held for the Thu brief: Investing.com "Trump set to add new sweeping
  tariffs, undeterred by midterms defeat" (sources, 403 — the tariff item
  already owed), fxempire "Supply Glut Fears Weigh on Crude Despite Saudi
  Refinery Attack" (Brent level not read). Tape 13:00Z: GC row 3552.8
  (roll-contaminated basis per todo 210), window low unchanged at 3515.0
  (08:06Z), 3503 / 3500 untested; DXY 104.02, USDJPY 159.28, BTC 58.5K —
  event-pending, core PCE 13:30Z, deepdive #84 at 14:15Z. Side effect of
  the same ingest overlap: the first `git commit` of this scan died with
  "confused by unstable object source data" because the 13:01Z ingest was
  writing `state/jamasp.db` while git hashed it; an immediate retry
  succeeded. Sign-in (todo 204), expiry fields read 13:00Z: refresh token
  lapsed 10:04Z and **not renewed**; access token still ends 16:10Z.
- **Recurrence — scan 2026-11-25 15:00.** Alert scan (gold through 3500).
  Listed 61 at 15:00:06Z; a re-list at 15:02:22Z showed 62 with 73 unread
  in the DB; `--mark-read` at 15:02:43Z marked 73. One race row (gcaptain
  "Most Large Fuel Tankers Now Ship 'Dirty' Crude", fetched 15:01:15Z) and
  eleven listing-hidden rows, all read before the mark, none urgent. The
  hidden Gulf News "7 things… tonight, November 25" roundup was the only
  carrier in this delta of the coalition strike on Hodeidah port and the
  Houthi threat to Jeddah / Red Sea ports (the listing showed only Mehr's
  one-line warning) — traced into `state/stance.md` for the Thu brief;
  Riyadh still has not confirmed Ras Tanura struck. Other hidden rows:
  duplicate-cluster members (Iraq court, tariffs, CNBC PCE, National on
  Kurdistan oil smuggling ×2) and noise. Sign-in (todo 204), expiry fields
  read 15:01Z: refresh token lapsed 10:04Z, **not renewed**; access token
  ends 16:10Z — said again in the 15:00Z desk alert.

- **Recurrence — scan 2026-12-01 17:00.** Silent. Listed 43 at
  17:00:06Z; `--mark-read` reported **55**. The 12 unlisted rows were read
  from `items` after the mark (race vs listing-hidden not split): Northern
  Miner ×3 (Galiano/Lac Gold, uranium licence, Pan American sales), The
  National "Oil up nearly 5% on supply concerns" and Investing "Oil gains as
  Mideast attacks offset surplus" (both already in the 15:48Z stance: Brent
  +4.4%), fxempire ×2, actionforex Sunset commentary, noise ×4. Nothing on
  the scan markers (no UKMTO / operator / CENTCOM mine-hull text).

- **Recurrence — scan 2026-12-01 19:00.** Silent. Listed 32 at
  19:00:06Z; `--mark-read` at 19:00:23Z reported **38**. The 6 unlisted
  rows were read from `items` after the mark (race vs listing-hidden not
  split; newest published 18:48:40Z): Investing "Western allies to weigh
  more ship boardings to disrupt Russia's shadow fleet", fxempire ×2 (gold
  retreats as dollar tests new highs; dollar / JOLTS — both already in the
  15:48Z stance), The National on Nvidia, mining.com Galiano / Lac Gold,
  Northern Miner on the US-China minerals race. Nothing on the scan
  markers.
- **Recurrence — brief 2026-12-02.** Listed 120 item lines at 03:30:19Z
  (header said 123 unread); `--mark-read` at 03:36Z marked 134. The
  fourteen unlisted rows were all fetched BEFORE the listing (19:30Z Tue –
  02:46Z Wed), so this instance is listing-side suppression (clustered
  near-duplicates), not late arrivals: investing_commodities ×4 on the US
  House energy-permitting bill and "Oil rises nearly 5% as demand rebounds,
  Middle East supply disrupted" (the listed oil stories carry it),
  mining.com ×5 (incl. "Gold price rebound faces a test of investor
  faith"), fxempire on the Nasdaq / AMD, Northern Miner on Vale,
  MarketWatch on Cerebras, The National on Nvidia, actionforex "Eco Data
  12/2/26". Nothing on the scan markers or the stance lines.
- **Recurrence — scan 2026-12-02 07:00.** Silent. Listed 26 at
  07:00:06Z, `--mark-read` marked 27 at 07:00:21Z. The one unlisted row:
  forexlive `45686a4adc11078b` "FX option expiries for 2 December 10am
  New York cut" (published 05:44:01Z, so fetched between the listing and
  the mark). Nothing on the scan markers or the stance lines.
- **Recurrence — scan 2026-12-02 09:00.** Silent. Listed 39 at
  09:00:07Z, `--mark-read` marked 44 at 09:00:39Z. The five unlisted
  rows were all fetched BEFORE the listing (07:16Z–08:30Z; cluster-hidden
  rows, not late arrivals): fxempire `7749b74636e94dcd` "DXY Eyes 104.78
  at 21-Month High", gulf_news `62095469fb30b00b` (Umm Al Quwain inmate
  release), actionforex `1dff344fee1d26e1` "Sunrise Market Commentary",
  forexlive `97009848ceb4f2b2` "What are the main events for today?",
  investing_commodities `5006e47aa4f3b57f` "Oil prices rise about 1% on
  shipping attacks in Strait of Hormuz" (press repeat of the IRGC claim;
  the listed Mehr and Saxo rows carry the story). Nothing on the scan
  markers or the stance lines.
- **Recurrence — scan 2026-12-02 11:00.** Silent. Listed 31 at
  11:00:07Z, `--mark-read` marked 33 at 11:00:42Z. The two unlisted rows
  were both fetched BEFORE the listing (10:31:14Z; cluster-hidden rows,
  not late arrivals): gulf_news `7775f10a2d646c20` "UAE 55th Eid Al
  Etihad: Watch official ceremony live" and national_business
  `c7d6fb17c127ecab` "Nvidia's Jensen Huang believes he did not share
  sensitive information". Nothing on the scan markers or the stance
  lines.
- **Recurrence — scan 2026-12-02 13:00.** Silent. Listed 42 at
  13:00:07Z, `--mark-read` marked 56 at 13:01:18Z. Thirteen unlisted
  rows were fetched BEFORE the listing (11:00Z–12:01Z; cluster-hidden
  rows, not late arrivals): ten actionforex daily-outlook rows (cluster
  `e657333134914b01` ×9, `7e18d630e75ce225` ×1), gulf_news
  `1311ffa1e19e0b52` (Abu Dhabi GP workers) and `4f5bff72778aca7a`
  ("Rewind to 1986", twin of the listed row), investing_commodities
  `ce139473f5e02c6c` "Oil rises as tanker attacks threaten to disrupt
  Gulf crude exports" (press repeat of the IRGC claim; the listed
  gcaptain and Investing.com rows carry the story). The fourteenth is a
  true late arrival: marketwatch_top `689d4ec2e91151f6` (Domino's,
  fetched 13:01:18Z by the ingest running under the mark, twin of a
  listed row). Nothing on the scan markers or the stance lines.
- **Recurrence — scan 2026-12-02 15:00.** ALERT run (gold through the
  3695 marker, UKMTO-verified LNG hull hit). Listed 42 at 15:00:07Z,
  `--mark-read` marked 60 at ~15:03Z. Fifteen of the eighteen unlisted
  rows are true late arrivals, fetched 15:00:55–57Z by the ingest that
  ran under the scan (mining_weekly ×4, gulf_news ×3, fxempire ×2,
  actionforex ×2, investing_commodities ×2, mining_com, northern_miner);
  three are cluster-hidden marketwatch_top twins of listed rows (fetched
  13:46Z–14:45Z). One late arrival WAS on the stance lines and was read
  only because the scan diffed the marked set by hand: gulf_news
  `81af26aef339ca7b` "Middle East war: 9 things UAE residents need to
  know tonight" — it names the struck hull (*MT Glasgow*,
  Liberia-flagged) and is the second outlet for Trump's "no longer
  seeking an agreement" that the stance had owed since Tue. First
  recurrence where an unlisted marked row carried stance-relevant text.
- **Recurrence — scan 2026-12-02 17:00.** Silent run. Listed 24 at
  17:00:07Z, `--mark-read` marked 29 at 17:00:35Z. All five unlisted
  rows were fetched BEFORE the listing (15:16Z–16:45Z; cluster-hidden,
  no late arrival this time): investing_commodities `7a05aff0c26165d6`
  "Gold extends gains as traders look ahead to U.S. jobs report" and
  `0bad9d8322c34fb4` "Oil extends rally as mounting attacks on Gulf
  shipping raise supply concerns" (press repeat of the tanker-attack
  cluster read at 15:00Z; a headline query of rows fetched since 15:00Z
  shows no UKMTO / CENTCOM / operator text), actionforex
  `0d9276cd488bcf4e` "Sunset Market Commmentary", and two
  marketwatch_top Berkshire twins (`8edc8f500ad72eeb`,
  `780d2be016c6105f`) that the listed row does show under `also`.
  Nothing on the scan markers or the stance lines.
- **Recurrence — scan 2026-12-02 19:00.** Silent run. Listed 19 at
  19:00:06Z, `--mark-read` marked 27 at 19:00:31Z. Eight unlisted rows:
  six fetched BEFORE the listing (17:31Z–18:31Z; cluster-hidden) —
  gold_eagle `b0f1255d447e538c` "Gold Holds Up as the Dollar's Breakout
  Waits for Confirmation", fxempire_forecasts `b16edbef887f560d` "U.S.
  Dollar Tests New Highs As Traders Bet On Hawkish Fed" and
  `a5221b7c1d034694` "Gold Tests The $3650 Level", mining_com
  `d76feacb4c6d221c`, national_business `56513aa927f6c906` (Nvidia),
  gulf_news `880383c6fde71bef` (Eid Al Etihad) — and two late arrivals
  under the 19:00Z ingest (fetched 19:00:08Z, two seconds after the
  listing): gulf_news `cb93c5e855de4444` (fireworks) and
  national_business `8fa4f1b70bc82345` "IMF flags inflation risks to
  Syria's 'solidifying' economic recovery". Nothing on the scan markers
  or the stance lines.
- **Recurrence — brief 2026-12-03.** Listed 98 at 03:30:47Z, marked 106
  at 03:38Z. All eight unlisted rows were fetched BEFORE the listing
  (20:00Z Wed – 02:30Z Thu) — withheld from the listing, not late
  arrivals: northern_miner ×3, fxempire "NASDAQ Retreats As Nvidia Pulls
  Back", gcaptain "Western Allies to Weigh More Ship Boardings to
  Disrupt Russia's Shadow Fleet", gulf_news weather, maritime_executive
  P&I merger, and actionforex `75b29dc7010c3813` "Eco Data 12/3/26" —
  the day's data calendar, which carried the ISM services consensus
  (54.5) the brief had just recorded as unavailable. Folded into the
  stance and report after the Telegram note had gone out. Second
  recurrence where an unlisted marked row carried run-relevant content.
- **Recurrence — scan 2026-12-03 05:00.** Listed 12 at 05:00:06Z, marked
  14. Both unlisted rows were already unread in the DB before the mark
  (checked by query between listing and mark) — withheld from the
  listing, not late arrivals: national_business `8ec3026a6c538741`
  "Huang makes unscheduled stops at Capitol Hill and GTC as Nvidia vows
  to 'answer any questions' from Congress" (published Wed 16:12Z) and
  marketwatch_top `1140d07780248e56` (personal-finance column). Nothing
  on the scan markers or the stance lines.
- **Recurrence — scan 2026-12-03 07:00.** Listed 18 at 07:00:06Z, marked
  21. All three unlisted rows were fetched before the listing (05:31Z,
  06:01Z, 06:30Z) — withheld from the listing, not late arrivals:
  fxempire_forecasts `74ed38474d39f62a` "Natural Gas and Oil Forecast:
  Hormuz Attacks Lift Oil a Third Day, Can Brent Clear $96.51?"
  (published 05:55Z), national_business `366ba6366adfb3ea` "Nvidia vows
  to 'answer any questions' from Congress" (published Wed 16:12Z, a
  second row of the story withheld at 05:00) and gulf_news
  `fe1fefc808f3412d` (music obituary). Nothing on the scan markers; the
  fxempire row is an oil-level read for the Brent ≥97.24 setter-failure
  count, which is taken at the settle, not intraday.
- **Recurrence — scan 2026-12-03 09:00.** Listed 24 at 09:00:07Z, marked
  28. All four unlisted rows were fetched before the listing (07:00Z,
  07:16Z, 08:01Z, 08:16Z) — withheld from the listing, not late arrivals:
  forexlive `5db897afdebe9e1b` "What are the main events for today?"
  (published 07:08Z), actionforex `3ec16d044614ea8e` "Sunrise Market
  Commentary" (07:35Z), forexlive `9d68c9c27e912825` "FX option expiries
  for 3 December 10am New York cut" (06:14Z) and fxempire_forecasts
  `c4dca724cddfb4e3` "US Dollar Price Forecast: DXY Eyes 105.17 at
  21-Month High as EUR/USD, GBP/USD Slide" (06:46Z). None is on the scan
  alert list. The forexlive main-events post is the likeliest place for
  the day's consensus figures (claims, ISM services sub-indices — the
  stance still carries prices paid 73 / employment 51.4 as "column
  unlabelled"); it is now marked read without having been shown, so the
  17:00Z scan or the Fri brief must query `items` by headline to reach
  it. Third recurrence where a withheld row is plausibly run-relevant.
- **Recurrence — scan 2026-12-03 11:00.** Listed 34 at 11:00:07Z, marked
  42. Seven of the eight unlisted rows were fetched at 11:00:32Z — late
  arrivals from the ingest pass that ran 25 s after the listing (the
  title case): six gulf_news rows (Egypt collision, National Day, museum
  design, Ajman traffic, cricket, France heat record) and actionforex
  `407fb6a1aac25f59` "EUR/CHF Daily Outlook". The eighth, gulf_news
  `1867681058d480bd` (India dowry-death story, published 03:25Z), was
  fetched 09:30:57Z — withheld from the listing, not late. None is on
  the scan alert list. This scan alerted (gold +2.0% on the day, +66
  inside 09:20–10:20Z) with no catalyst headline in the feed; the
  unlisted rows were checked by direct `items` query before marking and
  none carried one.
- **Recurrence — scan 2026-12-03 13:00.** Listed 36 at 13:00:07Z; a
  second listing taken immediately before marking (~13:01:10Z) showed 42
  — six late arrivals from the 13:00 ingest pass (mining_weekly Mali
  gold output and Zeb nickel, actionforex "Bitcoin Crashes on
  Cryptography Fears", three gulf_news rows incl. the Binance hack
  apology), read before marking. Marked 54 at 13:01:13Z: twelve rows
  were in neither listing — withheld, not late. Ten are actionforex
  daily-outlook rows (published 10:58–11:36Z); one is gulf_news
  `3f0fb93ca96dc109` (Riyadh missile-debris story, published 02:52Z,
  already in the stance from the brief); one is marketwatch_top
  `0e58595b97faab15` "Cybersecurity stocks jump, bitcoin slumps, after
  Big Tech warns of encryption dangers" (published 10:48Z) — the
  catalyst headline the 11:00 alert reported as absent from the feed.
  Fourth recurrence where a withheld row is plausibly run-relevant. None
  is on the scan alert list; this scan did not alert. Workaround used:
  re-list to a file right before `--mark-read`, then diff the marked
  rows (`read_at >=` the mark time) against the listed ids.
- **Recurrence — scan 2026-12-03 15:00.** Listed 34 at 15:00:07Z; a
  second listing right before marking (15:02:31Z) showed 43 — nine late
  arrivals fetched 15:00:19–21Z by the 15:00 ingest pass (actionforex
  "Fed Preview: Another Hike with More to Follow in 2027", gulf_news
  "Democrats reluctant to risk US shutdown over Iran war funding",
  national_business, northern_miner, mining_com, fxempire and three
  more gulf_news rows), read by headline before marking. Marked 48: five
  rows were in neither listing — withheld, not late (fetched
  13:16–14:31Z, i.e. one to two hours before the listing):
  investing_commodities `e433cf7a00d327cb` "Gold surges as AI security
  warnings fuel haven demand; U.S. jobs data ahead" (14:15Z),
  marketwatch_top `b3bd8aee511afe16` "Cybersecurity stocks jump and
  bitcoin slumps after Big Tech warns of encryption dangers",
  marketwatch_top `d78b0c168253e9b7` (AI scare / bonds stressed),
  marketwatch_top `ab7120e2f9182508` (Citigroup S&P target) and
  gulf_news `03b35f5256930fdc` "Bitcoin plunges to $52,000 as
  quantum-security fears rattle crypto markets". Fifth recurrence where
  a withheld row is run-relevant: this scan alerted (gold Feb'27 day
  high 3803.6, beyond the stance's 3800 line) and the withheld
  Investing.com row is the gold-specific catalyst headline — reached
  only by a direct `items` query, which is what the alert cites. Same
  workaround (re-list, mark, diff on `read_at`).
- **Recurrence — scan 2026-12-03 17:00.** Listed 25 at 17:00:06Z; a
  second listing right before marking (17:01:26Z) showed 26 — one late
  arrival fetched 17:00:16Z by the 17:00 ingest pass (marketwatch_top
  `09d08af8dbe4a60d` "The economy is growing rapidly as the year comes
  to an end, but high inflation is an Achilles heel"), read by headline
  before marking. Marked 29: three rows were in neither listing —
  withheld, not late (fetched 15:31–16:31Z): actionforex
  `1d00622a5aca1a9c` "Sunset Market Commentary", gulf_news
  `4ca9bd307b8abd35` "Middle East war: 8 things UAE residents need to
  know tonight, December 3" and cnbc_finance `113de176460fb1c4` "Gold
  jumps almost 3% as bitcoin slides on latest encryption panic". The
  CNBC row shares its URL with the listed row `f2117b175cf9f5c5`
  ("Gold jumps 2% …", `also: ["cnbc_finance"]`), so
  that one is a retitled cluster duplicate folded by the listing — an
  explained withholding. The Gulf News war roundup is not: it is the
  one row in the pass that could carry an alert-class kinetic item, and
  it was reached only by a direct `items` query (keyword-read via
  `extract` before marking — nothing beyond the stance: Riyadh
  interception, the unverified IRGC mine claim, CENTCOM's Hawkins). No
  alert this scan; the ISM services rows (the 17:00Z marker) were
  listed. Same workaround (re-list, mark, diff on `read_at`).
- **Recurrence — scan 2026-12-03 19:00.** Listed 33 at 19:00:07Z; a
  second listing right before marking (19:01:25Z) showed 34 — one late
  arrival fetched 19:01:02Z by the 19:00 ingest pass (marketwatch_top
  `88f91bd298105d5d` "How to invest your retirement account like Warren
  Buffett"), read by headline before marking. Marked 36: two rows were
  in neither listing — withheld, not late (fetched 17:15Z and 18:45Z):
  fxempire_forecasts `59095aa603e743cd` "U.S. Dollar Tests Yearly Highs
  As ISM Services PMI Beats Estimates: Analysis For EUR/USD, GBP/USD,
  USD/CAD, USD/JPY" and northern_miner `0c1d8b646c7064a1` "Met coal
  miners plan 51% capacity boost: report". Both were found by a direct
  `items` query on `read_at is null` before marking and read by
  headline; neither is alert-class (the ISM services beat was the
  17:00Z scan's marker). No alert this scan. Same workaround (re-list,
  query unread rows, mark, diff on `read_at`).
- **Recurrence — brief 2026-12-04.** Listed 95 at 03:30:20Z (ingest ran
  first: 0 new items); marked 108 at 03:37Z with no ingest in between.
  All 13 extra rows were withheld, not late — published 15:09Z Thu to
  01:45Z Fri and found by a direct `items` query on `read_at is null`
  before marking. Two would have served the brief directly: forexlive
  `99815324ca9776b4` "WTI crude oil settles at $84.36 as sellers eye the
  200-hour moving average" and investing_commodities `6ffafa860b9498f6`
  "Oil settles $2 per barrel lower as market weighs mounting supply and
  Gulf tanker attacks" (the settle sentences the brief had to take from
  the wrap), plus forexlive `12ba48000a53f0cb` "Nasdaq leads mixed US
  stock close as Nvidia slips". The rest: Gulf News Huang hearing and
  two local items, actionforex "Eco Data 12/4/26", gcaptain Panama
  Canal, Maritime Executive Libya, mining.com, three northern_miner.
  Read by headline; none alert-class, none changes the brief. Same
  workaround (query unread rows, mark, diff).
- **Recurrence — scan 2026-12-04 05:00.** Listed 10 at 05:00:07Z; marked
  12 at 05:00:40Z. Both extra rows were withheld, not late — fetched at
  03:45:07Z, 75 minutes before the listing: maritime_executive
  `8a53ac5a54634e74` "Canada Strengthens Arctic Presence with New Arctic
  Offshore Patrol Ship" (published 2 Dec 23:41Z) and `f0b3d49690afe235`
  "MAIB: Crew Removed Container Locks Causing Loss Of Boxes While
  Maneuvering" (published 4 Dec 00:36Z). Found by a direct `items` query
  on `read_at is null` before marking and read by headline; neither is
  alert-class. No alert this scan. Same workaround (query unread rows,
  mark, diff on `read_at`).
- **Recurrence — scan 2026-12-04 07:00.** Listed 41 at 07:00:06Z; marked
  47 at 07:00:20Z. All six extra rows were withheld, not late — fetched
  05:00:52Z to 06:30:40Z, 30 to 120 minutes before the listing:
  national_business `e5da25daa6c16780` "UAE unveils long-term digital
  protection amid global encryption concerns", forexlive
  `29f93e3999fb22a2` "Gold chart of the day: Buyers lose some shine ahead
  of the US jobs report", cnbc_economy `0e13d8d8ecb9012d` (the RBI 50bp
  hike under a rewritten headline — the listed `1bca8aa12b0e8865` is the
  same story, todo 002), gold_eagle `f76c225fa6832141` "What Japan's Yen
  Interventions Did to Gold and the Miners" (commentary on past
  operations, not an intervention text; USDJPY 160.83, flat on the day),
  forexlive `37f63dad7cc5eded` "FX option expiries for 4 December 10am
  New York cut", and a gulf_news local feature `587ab8f31e9425e0`. Found
  this time AFTER marking, by diffing the rows stamped `read_at`
  07:00:20Z against the listed ids, and read by headline; none is
  alert-class. No alert this scan.
- **Recurrence — scan 2026-12-04 09:00.** Listed 37 at 09:00:06Z; marked
  46 at 09:00:43Z. All nine extra rows were withheld, not late — fetched
  07:30:33Z to 08:30:49Z, 30 to 90 minutes before the listing:
  actionforex `583467a593c473a6` "Sunrise Market Commentary", forexlive
  `3682475c55fa4b1b` "What are the main events for today?", and seven
  actionforex daily cross outlooks (AUD/USD `9e18e7269484c3e4`, USD/CAD
  `140177752cb13a3a`, GBP/JPY `d4ed0ee1088b8cbc`, EUR/JPY
  `77779c296d2376e9`, EUR/GBP `dccbde3a9cb3fd53`, EUR/AUD
  `559165bdb31e777a`, EUR/CHF `532340120eba847f`). Found this time
  BEFORE marking, by querying `items` for `read_at IS NULL` and diffing
  against the listed ids; read by headline, none is alert-class. No
  alert this scan.
- **Recurrence — scan 2026-12-04 11:00.** Listed 28 at 11:00:07Z; marked
  34 at 11:00:50Z. All six extra rows were withheld, not late — fetched
  09:01:34Z to 10:16:10Z, 45 to 120 minutes before the listing: four
  actionforex daily outlooks (EUR/USD `4efffca5ed52f908`, USD/JPY
  `81b6779756a5042b`, GBP/USD `53b7a2d43bb0b670`, USD/CHF
  `062b2aa267e3a59d`) and two national_business rows — `a6b781dfa4753935`
  "Oil prices edge lower as rising US supply offsets Strait of Hormuz
  disruption" and `5646f415a3b02be3` "UAE unveils long-term digital
  protection plan amid global encryption concerns". Found BEFORE
  marking, by querying `items` for `read_at IS NULL` and diffing against
  the listed ids; read by headline, none is alert-class. No alert this
  scan.
- **Recurrence — scan 2026-12-04 13:00.** Listed 38 at 13:00:07Z; marked
  42 at 13:00:48Z. All four extra rows were withheld, not late — fetched
  11:01:24Z to 12:16:12Z, 44 to 119 minutes before the listing:
  investing_commodities `29ee3225f2084e33` "Oil extends decline as
  rising US inventories offset Middle East disruptions", marketwatch_top
  `f092380f3d1014e4` (the cybersecurity-stocks piece, a retitled twin of
  listed `ecaf6c1a4f505ed0`, which carried it under `also`),
  northern_miner `eb7e9b5292d7a841` "Chile restores permit for $3.5B
  Collahuasi expansion" and marketwatch_top `bba9a2e3206c7be8` (a 2027
  real-estate playbook). Found AFTER marking this time, by querying
  `items` for `read_at >= 13:00Z` and diffing against the listed ids;
  read by headline, none is alert-class. No alert this scan.
- **Recurrence — scan 2026-12-04 15:00.** Listed 58 at 15:00:07Z; marked
  63 at 15:00:20Z. Five extra rows, and this time BOTH kinds. Two were
  genuinely late — fetched 15:00:17Z by the ingest that ran between the
  listing and the mark: investing_commodities `eca61a50c55de983` "Gold
  recoups some losses after U.S. jobs data shows unexpected employment
  decline" (a retitled twin of listed `cc7cd017c267be21`) and
  marketwatch_top `1312b985b706024e` (a stock-market 'buy' signals
  piece). Three were withheld — fetched 13:01:08Z to 14:31:34Z, 29 to
  119 minutes before the listing: investing_commodities
  `cf469f2353fdcdfd` "Why are Brent Oil Futures sliding today?" (the
  twin carried under `also` of listed `4d4aaf1f7266d67c`), northern_miner
  `94f25710a7e33ddb` "Santacruz keys on Mexico with Southern Silver
  deal" (a retitled twin of listed `1c2636eb8516536a`) and
  fxempire_forecasts `48a533af1f1664c6` (a daily FX watch list). Found
  AFTER marking, by querying `items` for `read_at >= 15:00Z` and diffing
  against the listed ids; read by headline, none is alert-class. No
  alert this scan.
- **Recurrence — scan 2026-12-04 17:00.** Listed 38 at 17:00:07Z; marked
  44 at 17:01:02Z. Six extra rows, ALL withheld — fetched 15:16:26Z to
  16:46:05Z, 14 to 104 minutes before the listing; none was late.
  cnbc_economy `359a2b14b7c25c4c` "Jobs market hits the brakes with
  'shocking' 6,000 drop in November, clouding the picture for the Fed"
  (the print deepdive #83 already read), mining_weekly
  `18f5322f5430db4d` (the hydrogen-projects twin carried under `also` of
  listed `42d72a0828d2aada`), northern_miner `db828ce4dea4ea78` "Gold
  Fields hits back at Northern Star's deal claims", gold_eagle
  `047c37915d6d9b90` and `a117dc0a9ab680b3` (the twins carried under
  `also` of listed `3c9b436c8575699f` and `c1ea027a1f00f694`), and —
  the one that is not a twin and not harmless by construction —
  gulf_news `728b0d3099dead1c` "Middle East war: 10 things UAE residents
  need to know tonight, December 4" (fetched 16:46:03Z). A war roundup
  cannot be cleared by headline, so it was extracted after the mark (874
  words): IRGC Navy CLAIMS three tankers struck mines in Hormuz since
  Thursday night ("not independently verified"); UKMTO reports an
  engine-room fire on a tanker in the Gulf of Oman, cause unknown, crew
  injured; a second-night Houthi cruise missile at Riyadh intercepted.
  None is the stance's alert class (UKMTO / operator / CENTCOM mine-hull
  text), so no alert — but this is the first withheld row whose BODY
  carried kinetic content the listing never showed, and it is now marked
  read, so the Sat 5 Dec brief's delta will not carry it either.
- **Recurrence — scan 2026-12-04 19:00.** Listed 25 at 19:00:06Z; marked
  36 at 19:01:08Z. Eleven extra rows, both kinds. Seven were late —
  fetched 19:00:29Z to 19:00:30Z by the ingest that ran 23 seconds after
  the listing: cnbc_finance `e2394b66bf81d511` "Odds that Jensen Huang
  departs Nvidia again rise after congressional testimony", mining_com
  `310a98575f9c5a9c` (Kavango, Zimbabwe gold deal), gulf_news
  `42a8f9fb173735ea` (ADX 24-hour trading from 2027), national_business
  `7f56bfc04b77b24f` "Christine Lagarde elected as next World Economic
  Forum chair", and fxempire_forecasts `70d43e6e563f07c9` (oil retreats
  ahead of the weekend), `e98338ed634a4c29` "Nasdaq Index: Nvidia Slides
  8% as Traders Question AI Growth Outlook" and `44ca6408f1c8720c`
  "Bitcoin Sank Toward $50,000. Gold Jumped $352. Is $5,000 Next for
  Gold?". Four were withheld — fetched 17:16:31Z to 18:45:50Z, 14 to 104
  minutes before the listing: investing_commodities `5f8b71449f2b1377`
  "Gold rebounds after U.S. jobs data shows unexpected employment
  decline", northern_miner `6bc337451a939238` "London Symposium: Gold to
  gain from rearmament", marketwatch_top `19b9c093aaf071c7` (the
  ultraprocessed-foods twin carried under `also` of listed
  `8f938db2b3495b11`) and marketwatch_top `309b5d69902db268` (a 401(k)
  tax column). This time the diff was taken BEFORE the mark — unread
  rows in `items` not among the listed ids, queried at ~19:00:40Z — so
  all eleven were read by headline before they were marked, and the
  post-mark query (`read_at` = 19:01:08Z) returned the same eleven. No
  war roundup among them, nothing needing a body read; none is
  alert-class. No alert this scan. The pre-mark diff is a workable
  manual stopgap for the withheld-row half of this item: one read-only
  query, ~1 second.

- **Recurrence, brief 2026-12-05 (03:30Z listing, 03:36Z mark):** 70 listed,
  76 marked. All six extra rows were withheld rows fetched 19:30–22:31Z Fri
  (none arrived between listing and mark): maritime_executive "U.S. Destroys
  Second Iranian Mine-Laying Sea Drone This Week" (twin of the listed
  gcaptain piece, which a subagent read in full), gulf_news "Outgoing ECB
  president Christine Lagarde named next World Economic Forum chair", an
  fxempire "NASDAQ Retreats As Nvidia Dives 7%" forecast, two northern_miner
  sponsored-video rows and a marketwatch 401(k) tax column. The diff was
  taken AFTER the mark this time (post-mark `read_at` query against the
  listed ids); all six read by headline, none changes the brief, none is
  alert-class. The pre-mark diff from the 4 Dec 19:00Z scan was not run —
  the brief's 900 s cap (todo 199) left no slot for it before delivery.

- **Recurrence, scan 2026-12-05 05:00Z (05:00:07Z listing, 05:00:51Z mark):**
  10 listed, 11 marked. The one extra row was a withheld row fetched
  04:00:24Z: gulf_news `4a82ee67a44f263f` "China fire kills 26 trapped in
  tunnel". Pre-mark diff taken at 05:00:30Z (read by headline before the
  mark); the post-mark `read_at` query returned the same row. Not
  gold-relevant, not alert-class. No alert this scan.

- **Recurrence, scan 2026-12-05 07:00Z (07:00:06Z listing, 07:00:49Z mark):**
  11 listed, 16 marked. All five extra rows were withheld rows fetched
  05:01–06:30Z (none arrived between listing and mark; pre-mark diff at
  07:00:20Z and again at 07:00:48Z, post-mark `read_at` query matched):
  gulf_news `3ce969fbfbc2878b` "China tunnel fire kills 26 after dozens
  trapped", gulf_news `dd7f6af1f26d6d9d` "Middle East War: US fighter jet
  crashes near Iran, Riyadh targeted for third straight night" (the live
  piece the 03:45Z brief already carried), gulf_news `e4bade3f5f41088b`
  "Pakistan mine attack: Two Australians among 30 hostages at Reko Diq"
  and national_business `4309f61c17727084` "Bitcoin nears three-year low
  as AI encryption fears grow" (both twins of listed rows), and mehr_en
  `b743b91e3eac8123` "Yet another tanker explodes in east Hormuz as
  smuggling oil". **The Mehr row is the first withheld row that touched a
  named scan alert marker** (mine/hull text in Hormuz) and had no listed
  twin — the listing alone would have closed the delta without it. Read in
  full before the mark (207 words): an IRGC Navy PR claim, no vessel name,
  no UKMTO/operator text — joins the held IRGC claims, not alert-class. No
  alert this scan, but this raises the withheld-row half of this item from
  housekeeping to a coverage risk: whatever rule withholds rows is
  dropping marker-class headlines, not only twins and filler.

- **Recurrence, scan 2026-12-05 09:00Z (09:00:07Z listing, 09:00:53Z mark):**
  17 listed, 21 marked — **both halves of this item in one run.**
  *Withheld half (two rows, read before the mark; pre-mark diff at
  09:00:39Z):* mehr_en `7b814c5cce7baaf8` "Regional countries' coop. to
  strengthen sustainable security" (fetched 07:15Z; same URL as the listed
  `a3f80f8e204c2255`) and gulf_news `d5005a86b988930e` "Middle East war: 4
  things UAE residents need to know today" (fetched 07:31Z; read in full —
  a roundup of Friday's F-16 / Riyadh / mine-drone / Brent 91.63 items,
  plus AP: UAE and Qatari officials met Vance on Iran, "no new agreement").
  *Race half (two rows fetched 09:00:52Z — 45 s after the listing, ONE
  SECOND before the mark; the 09:00 ingest tick collided with the scan;
  unread count went 19 → 21 between the 09:00:39Z diff and the 09:00:53Z
  mark):* gulf_news `cb14f92400fc0cb4` "GITEX 2026 … parking" (filler) and
  gulf_news `a310e564bcdec12b` **"India confirms 33 crew safe after tanker
  attack near Strait of Hormuz"** — a marker-touching row that was marked
  read without ever being listed or diffed; caught only by the post-mark
  `read_at` query and read in full AFTER the mark. Content: India's
  shipping ministry — Indian-flagged crude tanker MT *Desh Viraat*
  "targeted by an unknown projectile" on 5 Dec, all 33 crew safe, no damage
  detail, no attribution; UKMTO (5 Dec update) reclassified a 4 Dec tanker
  incident near Hormuz as an attack — "unknown projectile" caused an
  engine-room fire, some crew injured, vessel unnamed, not established as
  the same hull. Projectile-on-hull class (already reached — JMIC 3 Dec),
  NOT laid-mine hull text: not alert-class, no alert this scan. **Owed to
  the Sun 6 Dec brief** (the row is now read, so the brief's inbox will not
  list it): *Desh Viraat* / UKMTO engine-room-fire incident. This is the
  first race-half row to touch a scan marker: with the scan timer and the
  15-minute ingest both firing on :00, the collision is structural, not a
  coincidence — the fix (mark only the listed ids) covers both halves.
- **Recurrence, scan 2026-12-05 11:00Z (11:00:08Z listing, 11:00:26Z mark):**
  15 listed, 23 marked. *Withheld half (eight rows fetched 09:31–10:02Z,
  unread in `items` but not in the listing):* actionforex weekly
  cross-rate outlooks — GBP/JPY `f534590032ed4522`, EUR/JPY
  `be338cc09bf6f072`, EUR/GBP `98fdd3bbef4a4bd9`, EUR/AUD
  `ca83bcdb1df58169`, EUR/CHF `ba1dfffc73403665`, USD/CHF
  `d75e7f0adece01b3`, AUD/USD `e71ca6d1d3cc8bc3`, USD/CAD
  `754dec474b386d5a`. Read by headline before the mark (pre-mark diff of
  `read_at is null` against the listing: 23 unread vs 15 listed); technical
  cross outlooks, no gold or marker content, not alert-class. *Race half:*
  none — the pre-mark count (23) equals the marked count (23); no row
  fetched after 10:47:04Z carries this scan's `read_at`. Nothing owed to
  the Sun brief from this scan beyond the stance's existing list (the
  actionforex weekly REPORT the stance owes is a different row from these
  cross outlooks).
- **Recurrence, scan 2026-12-05 13:00Z (13:00:07Z listing, 13:00:27Z mark):**
  17 listed, 22 marked. *Withheld half (five rows fetched 12:01–12:16Z,
  unread in `items` but not in the listing):* actionforex weekly outlooks —
  EUR/USD `383210a27fb8dca4`, USD/JPY `fd5ffed1f02913d4`, GBP/USD
  `6dee4a40242ea9bf`; a Mehr piece, "ECO Summit in Tehran sign of defeat
  of US economic war" `822b441f6d0e2a78`; and the Gulf News Sheikh Rashid
  Road twin `ea77e03708aaf8ef` (folded into the listed row's `also`). Read
  by headline before the mark (pre-mark diff of `read_at is null` against
  the listing: 22 unread vs 17 listed); technical outlooks and rhetoric, no
  intervention text, no marker content, not alert-class. *Race half:* none
  — the pre-mark count (22) equals the marked count (22); no row fetched
  after 12:31:27Z carries this scan's `read_at`. Nothing owed to the Sun
  brief from this scan beyond the stance's existing list.
- **Recurrence, scan 2026-12-05 15:00Z (15:00:07Z listing, 15:00:39Z mark):**
  24 listed, 27 marked. *Withheld half (three rows fetched 13:00:49Z and
  13:16:33Z, unread in `items` but not in the listing):* a Gulf News piece,
  "Umrah tragedy: Indian expat family from UAE loses four members in Saudi
  crash" `f1a785fca7500758`; and two Mehr pieces, "3 EU states among 5
  permanent UNSC members 'unjustified'" `15c3d34f0a36530b` and "Iran
  seeking peace, never bows to US sanctions and bullying"
  `17b6046f99d0b78a`. Read by headline before the mark (pre-mark diff of
  `read_at is null` against the listing: 27 unread vs 24 listed); a road
  accident and rhetoric, no Hormuz text, no marker content, not
  alert-class. *Race half:* none — the pre-mark count (27) equals the
  marked count (27); no row fetched after 14:30:55Z carries this scan's
  `read_at` (the top-of-hour ingest had not landed by the mark). Nothing
  owed to the Sun brief from this scan beyond the stance's existing list.
- **Recurrence, scan 2026-12-05 17:00Z (17:00:07Z listing, 17:00:37Z mark):**
  16 listed, 18 marked. *Withheld half (two rows fetched 16:30:38Z, unread
  in `items` but not in the listing):* two Gulf News pieces, "Umrah
  tragedy: Indian expat family from UAE loses four members in Saudi Arabia
  accident" `47931257d64d5cd8` (a re-fetch of the 15:00Z scan's road-crash
  story under a new id) and "Abu Dhabi GP: Five things to look out for in
  Saturday's qualifying" `52e42779b8cb7bd4`. Read by headline before the
  mark (pre-mark diff of `read_at is null` against the listing: 18 unread
  vs 16 listed); a road accident and a sports preview, no marker content,
  not alert-class. *Race half:* none — the pre-mark count (18) equals the
  marked count (18); no row fetched after 16:30:39Z carries this scan's
  `read_at` (the top-of-hour ingest had not landed by the mark). Nothing
  owed to the Sun brief from this scan beyond the stance's existing list.
- **Recurrence, scan 2026-12-05 19:00Z (19:00:06Z listing, 19:00:29Z mark):**
  11 listed, 13 marked. *Withheld half (two rows unread in `items` but not
  in the listing):* a Mehr piece, "Iran's Barbat wins gold at IJF Si Hui
  Asian Open 2026" `b5442c64a3418a58` (fetched 17:16:55Z; a judo medal —
  "gold" in the sporting sense), and a CNBC piece, "Trump just signed a law
  to speed up energy projects. What it means for consumers and businesses"
  `c7145c28acc93504` (fetched 17:01:53Z). Read by headline before the mark
  (pre-mark diff of `read_at is null` against the listing: 13 unread vs 11
  listed); a sports result and a consumer explainer of a permitting law, no
  marker content, not alert-class. *Race half:* none — the pre-mark count
  (13) equals the marked count (13); the newest row carrying this scan's
  `read_at` was fetched 18:46:04Z (the top-of-hour ingest had not landed by
  the mark). Nothing owed to the Sun brief from this scan beyond the
  stance's existing list.
- **Recurrence, brief 2026-12-06 (03:30:22Z listing, 03:36:32Z mark):**
  23 listed, 25 marked. *Withheld half (two rows unread in `items` but not
  in the listing):* a Northern Miner piece, "Attack on Barrick's Pakistan
  site leaves at least 8 dead" `ffeac09c7fac4dbb` (fetched 20:17:04Z Sat),
  and a Gulf News piece, "Manchester United beat Coventry 3-1 after fan
  protests delay Premier League kick-off" `95f04f40578e1d89` (fetched
  20:17:04Z Sat). This run's pre-mark check re-ran `jamasp inbox` (23 = 23)
  rather than diffing `read_at is null`, so the two rows were read by
  headline AFTER the mark, not before — the listing-level recount cannot
  see withheld rows; the diff against `items` is the check that does. A
  mine-site attack (Reko Diq, already carried by the mining.com and Gulf
  News rows the Sat scans read) and a football result: no marker content,
  not alert-class, nothing changed in the brief. *Race half:* none — both
  rows were fetched seven hours before the listing; the 03:30Z ingest
  landed 0 new items.
- **Recurrence, scan 2026-12-06 09:00 (09:00:05Z listing, 09:00:15Z mark):**
  20 listed, 23 marked. *Withheld half (three rows unread in `items` but not
  in the listing):* two Gulf News rows of one article, "Middle East war: 5
  things UAE residents need to know today (Nov 6, 2026)" `6405551fdc9f7f3a`
  (fetched 07:31:31Z, mis-dated headline) and its corrected "(Dec 6, 2026)"
  re-title `0b406ac466b0fb23` (fetched 08:31:36Z), and a Mehr piece,
  "Araghchi, Pakistani counterpart discuss region in Doha" `688161184aef1efb`
  (fetched 08:31:36Z). No pre-mark diff was run, so all three were read
  AFTER the mark. *New diagnostic — the withheld half is not only
  re-titles:* the Mehr row is a typo-fix re-title of `1b0ef38a8b06d25a`
  (read at the 03:36Z brief), a true duplicate; but the Gulf News digest
  sits in cluster `1c39fe2662d5f444` with EVERY daily "N things UAE
  residents need to know" digest since 28 Nov (nine rows) — the templated
  headline clusters each new day's digest onto an already-read cluster, so
  the daily war roundup carries new content every day and never reaches a
  listing. Its headline says nothing about that content, so it was
  extracted (573 words): Riyadh drone interceptions early Sunday, a
  launch platform destroyed in Sanaa, Farasan pier, the IRGC five-tanker
  claim, Araghchi–Faisal bin Farhan in Doha, Qatar's PM on mediation
  "facing serious difficulties", a Houthi warning on Saudi airspace; "No
  breakthrough or agreement … has been announced". No marker content, not
  alert-class. Fix candidate: cluster on headline AND publication day (or
  exempt a cluster whose newest read member is >24h old) so a recurring
  template is not suppressed as a duplicate. *Race half:* none — all three
  rows were fetched before the listing (newest row carrying this `read_at`
  fetched 08:31:36Z); 20 + 3 = 23.
- **Recurrence, scan 2026-12-06 13:00 (13:00:06Z listing, 13:00:15Z mark):**
  17 listed, 19 marked. *Withheld half (two rows unread in `items` but not
  in the listing):* a National re-title, "The 15 job roles expected to
  incur the biggest losses by 2032" `6e703a35c34cfac4` (fetched 11:30:35Z;
  a one-word re-title of `98be5ce18c6f1a59`, read at the 11:00Z scan — a
  true duplicate), and a Mehr piece, "Iran, Qatar FMs discuss ties, recent
  developments in Doha" `0f1a69ca6a9da0e2` (fetched 12:30:38Z). *Second
  instance of the template-cluster diagnostic, and this one is not a
  digest:* the Mehr row sits in cluster `600337df5696eb23` with Saturday's
  "Iran, Egypt top diplomats discuss ties, developments in Doha" (read
  5 Dec 11:00Z) — a DIFFERENT meeting with a different counterpart,
  suppressed as a duplicate because Mehr's bilateral-meeting headlines
  share a template. With "a co-confirmed Hormuz text out of Doha" a live
  alert marker, a Doha-dated Araghchi row is exactly the row a scan should
  list. Extracted after the mark (five lines): views exchanged on
  bilateral relations and regional developments, forum boilerplate — no
  Hormuz, proposal or US text; no marker content, not alert-class. The
  09:00Z fix candidate (cluster on headline AND publication day) would
  have listed it. *Race half:* none — newest row carrying this `read_at`
  fetched 12:30:38Z; 17 + 2 = 19.
- **Recurrence, scan 2026-12-06 15:00 (15:00:07Z listing, 15:00:43Z mark):**
  18 listed, 20 marked. *Withheld half:* none — a pre-mark query of
  `items where read_at is null` at ~15:00:36Z returned the same 18 ids
  as the listing (newest fetched 14:31:25Z). *Race half (two rows, both
  `fetched_at` 15:00:43Z — the hourly ingest landed in the ~7 s between
  that re-check and the mark, same second as the mark's `read_at`):*
  Gulf News "Expired flavouring found at Muttiah Muralitharan-linked
  factory in India" `ce210be78505a33c`, and Gulf News "Middle East
  conflict: 10 key developments for UAE residents this evening
  (December 6, 2026)" `41955ee423c40b0e`. *First race-half row carrying
  marker-adjacent content:* the digest (extracted after the mark, ~800
  words) has two tanker items no standalone row has carried yet —
  (1) UKMTO: a tanker "struck by an unknown projectile while anchored
  near the Strait of Hormuz", reported 05:56 UTC Sunday by the CSO, crew
  safe, no environmental impact (a further count in a reached class; no
  name, no position); (2) IRNA citing the Iranian Navy: "another tanker
  caught fire after striking a naval mine in the Strait of Hormuz", a
  "rogue tanker" in a restricted area east of the strait with AIS off,
  "not independently verified". The alert marker is UKMTO / operator
  mine-hull text; this is an Iranian-navy claim in a template gcaptain's
  `?s=mine` index shows used since 14 Nov, and gcaptain's front page and
  Maritime Executive's carried no Sunday UKMTO mine text at 15:01Z — so
  no marker met, not alert-class. Also in the digest: Khatibzadeh (Doha
  Forum) — no US response yet, the proposal "remained on the table" (no
  co-confirmed text); Fidan — Turkish air-defence assistance to Saudi
  Arabia; coalition drone interceptions through Sunday incl. toward
  Riyadh, no damage text; Iran CAA aviation warning over the Gulf of
  Oman / northern Arabian Sea to 10 Jan 2027; Ratcliffe — the IRGC
  "calling the shots". The Mon 7 Dec brief's time-late check should pick
  up (1) and (2) from gcaptain, since this row is now read. *What this
  instance shows:* the pre-mark re-check workaround narrows the window
  but cannot close it — only a bounded mark (option 1 or 2 above) does;
  and had item (2) been a UKMTO text, the scan's one alert marker for
  this class would have been consumed unseen but for the count check.
  18 + 2 = 20.
- **Recurrence, scan 2026-12-06 19:00 (19:00:06Z listing, 19:00:18Z mark):**
  15 listed, 18 marked — both halves in one run. *Race half (2):*
  mining.com "When a test becomes a crisis" (fetched 19:00:15Z, no lede
  yet) and The National "US stock exchanges move to 23-hour trading"
  (fetched 19:00:16Z) — the ingest landed in the 12 s between listing
  and mark. *Withheld half (1):* Mehr "Iran, Norway FMs discuss intl.
  developments in Doha meeting" (fetched 18:46:35Z, cluster
  `a8235f54462833c7`, i.e. present at listing time but folded into
  another cluster and not shown). All three read after the mark from the
  `items` table; the mining.com piece opened via `extract` — a column on
  the BLF attack and hostage-taking at Barrick's Reko Diq copper-gold
  project (development stage, no gold-supply channel). No marker met,
  not alert-class. 15 + 3 = 18.

- **Recurrence, brief 2026-12-07 03:30Z:** 83 listed, 88 marked. One race
  row fetched 03:30:31Z, eleven seconds after the listing
  (investing_commodities: "US lawmakers agree on farm bill text, urge
  legislation to be advanced by year-end" — not alert-class, no marker
  met); the other four were not fetched after the listing, i.e. present
  at listing time and not shown (cluster-folded, as on 6 Dec). 83 + 1 + 4
  = 88.

- **Recurrence, scan 2026-12-07 05:00 (05:00:07Z listing, 05:02:31Z mark):**
  17 listed, 26 marked — all nine are race rows, fetched 05:00:25–27Z,
  eighteen seconds after the listing. The gap was wider than usual
  (2 min 24 s) because the scan repaired prediction scores before the mark
  (todo 215). Two rows sat on scan markers and were read via `extract`
  after the mark: Mehr "Explosion hits oil tanker escorted by US in Strait
  of Hormuz" — the IRGC Navy PR's version of the Army's Sunday mine claim
  ("escorted by U.S. fighter jets", "struck a naval mine in the eastern
  Strait of Hormuz", no vessel name, no UKMTO or operator text; claim
  held) — and Mehr "Iran ready to reopen Strait of Hormuz if US meets
  demands" (Araghchi to Al Araby: US implements seven demands on day one,
  Iran reopens on day two; "the ball is in America's court" — one-sided,
  no US half). The other seven: Mehr ×3 (11th MQM-170 claim, two
  commentary), investing_commodities farm bill, Gulf News, The National
  "Is the US Federal Reserve behind the curve?", actionforex EUR/USD.
  No marker met, not alert-class. 17 + 9 = 26.

- **Recurrence, scan 2026-12-07 07:00 (07:00:06Z listing, 07:00:17Z mark):**
  34 listed, 35 marked — no race row this time. The one extra row was
  fetched 05:31:56Z, ninety minutes before the listing, and not shown:
  investing_commodities "Oil prices rise after two-day decline as Gulf
  tensions persist" (cluster `82ae48ce8b702666`, a different cluster from
  the listed "Oil rises over $1 a barrel on supply concerns, tanker
  attacks" fetched in the same second) — cluster-folded, as on 6 Dec and
  in the brief. Not alert-class, no marker met. 34 + 1 = 35.

- **Recurrence, scan 2026-12-07 09:00 (09:00:07Z listing, 09:00:21Z mark):**
  54 listed, 57 marked — no race row. All three extra rows were fetched
  before the listing and not shown: maritime_executive "U.S. Forces
  Disable Iran-Linked LPG Carrier in Gulf of Oman" (fetched 07:00:33Z,
  cluster `e5832dbf63a7696d` — the M/T Fogas disabling, on record in the
  stance since the brief), mehr_en "18th National Regional Music Festival
  wraps up in Kerman" (fetched 07:00:33Z, cluster `4852892c165b3768`),
  and national_business "EGA's Al Taweelah alumina refinery ramps-up to
  full production" (fetched 08:31:22Z, cluster `c1e87c1687da046d` — the
  listed Gulf News row carried it as `also`). Cluster-folded; the first
  two have no listed sibling in this delta. Not alert-class, no marker
  met. 54 + 3 = 57.

- **Recurrence, scan 2026-12-07 11:00 (11:00:07Z listing, 11:00:19Z mark):**
  41 listed, 45 marked — no race row. All four extra rows were fetched
  before the listing and not shown, two clusters with two rows each and
  no listed sibling in this delta: investing_commodities "Oil rises as
  much as $1.50 a barrel on supply concerns, tanker attacks" (fetched
  09:00:28Z) and "Oil rises almost 2% on supply concerns, tanker attacks"
  (fetched 09:46:02Z), both cluster `36f59bf6154be197` — the cluster of
  the "over $1 a barrel" row listed at 07:00Z, so a re-headlined update
  is folded behind a sibling that is already read; and national_business
  "Matt Damon: solving global water crisis…" twice (fetched 09:00:30Z and
  10:01:26Z, cluster `c25f7627cedc412a`). The "almost 2%" row was this
  delta's only carrier of the Brent marker (+2% = 93.46, settle-based,
  marker-only per the stance) — not alert-class, but it shows the fold
  hiding a headline whose number changed. 41 + 4 = 45.

- **Recurrence, scan 2026-12-07 13:00 (13:00:10Z listing, 13:00:44Z mark):**
  88 listed, 100 marked — no race row. All twelve extra rows were fetched
  before the listing and not shown: investing_commodities "Oil rises 1%
  as tanker attacks add to supply concerns" (fetched 11:15:02Z, cluster
  `36f59bf6154be197` — the third re-headlined update of the 07:00Z oil
  row folded behind a read sibling; the number moved from "almost 2%"
  back to "1%", i.e. Brent off the +2% marker, and no listed row carried
  it); nine actionforex daily-outlook rows (EUR/USD, USD/JPY, GBP/USD,
  USD/CHF, USD/CAD, GBP/JPY, EUR/JPY, EUR/GBP, EUR/AUD — all fetched
  11:45:53Z, one cluster `3c67d28c33cfcf68`, folded behind the listed
  "EUR/CHF Daily Outlook" row, so distinct pairs share a cluster on the
  title template); national_business "UAE Investment Minister expects
  growth in FDI for 2026 despite 'correction'" (fetched 11:45:52Z,
  cluster `9748144b4d6d6661`); and mining_com "Op-Ed: When a test becomes
  a crisis" (fetched 12:45:37Z, cluster `59f3c43efdba5298`). Not
  alert-class, no marker met. 88 + 12 = 100.

- **Recurrence, scan 2026-12-07 15:00 (15:00:07Z listing, 15:01:01Z mark):**
  187 listed, 191 marked — no race row (latest fetch 14:46:58Z). All four
  extra rows were fetched before the listing and not shown:
  investing_commodities "Oil rises as tanker attacks add to supply
  concerns" (fetched 13:15:58Z, cluster `36f59bf6154be197` — the fourth
  re-headlined update of the 07:00Z oil row; the percentage has now
  dropped out of the headline altogether, and no listed row carried the
  oil move); marketwatch_top "Tesla's stock slides as SpaceX merger talks
  are called off…" (fetched 14:00:35Z, cluster `6de632a06121c59f`);
  boe_news "FCA and Bank of England set out path to transform UK
  wholesale markets through tokenisation" (fetched 13:45:40Z, cluster
  `72240b377635b7a8`); and gulf_news "First look inside Dubai Metro's
  Blue Line trains…" (fetched 14:16:56Z, cluster `b69237b80d139c84` — a
  case-variant re-post of the listed 13:45:38Z row). 142 of the 187
  listed were the national_business 2012 archive page (todo 209). Not
  alert-class; gold 3787.8 sat inside every gold marker, the Brent level
  was not read this scan. 187 + 4 = 191.

- **Recurrence, scan 2026-12-07 17:00 (17:00:10Z listing, 17:00:24Z mark):**
  32 listed, 36 marked — no race row (all four extras were fetched
  15:16Z–16:46Z, before the listing). Two were disclosed by the listing's
  `also` field: fxempire_forecasts "The Dollar Finally Turns Lower, but
  Gold Lags" (fetched 15:47:10Z, cluster `41acc1fba9044371`) and the
  gulf_news re-post of "Dubai Police seize 24kg of drugs…" (fetched
  16:46:13Z, cluster `ec8ee5e44a12c6d2`). Two were hidden behind READ
  siblings: a third gulf_news copy of "First look inside Dubai Metro's
  Blue Line trains…" (fetched 15:16:04Z, cluster `b69237b80d139c84`), and
  gulf_news "Middle East conflict: 10 key developments for UAE residents
  today, December 7, 2026" (fetched 15:46:04Z, cluster
  `cd1b4994f888cb12` — folded behind the 5 Dec and 6 Dec evening digests,
  so the title template clusters three different days' digests and each
  new day's digest is invisible to the scan). The digest is the one place
  a Saudi interception / damage text is summarised, so it was extracted
  by hand: Al Malki interception of a drone toward western Saudi Arabia
  (no damage text), a Houthi claim of nine killed in Saudi strikes,
  Eslami "no permission regarding nuclear negotiations", Eisenkot's party
  backing a joint US–Israeli operation in Iran — none alert-class.
  Markers at 17:01Z: gold Feb'27 3784.4 (low 3774.5), Brent 90.69
  (−1.03%, day high 93.50), Composite 23,819.70 (−1.52%, in progress).
  32 + 4 = 36.
- **Recurrence, scan 2026-12-07 19:00 (19:00:06Z listing, 19:00:37Z mark):**
  35 listed, 37 marked — no race row (both extras were fetched before the
  listing). One was disclosed by the listing's `also` field: the mining_com
  re-headline "Barrick's $8 billion gold dream faces a $136 million final
  chapter" (fetched 18:16:03Z, cluster `aed17e148db6f2e5`). One was hidden
  behind a READ sibling: northern_miner "Opinion: Lobito's promise starts
  with land rights" (fetched 17:15:43Z, cluster `4a03b660c8630b60`).
  Neither alert-class. Read by hand against the scan's alert list: gcaptain
  "Six Tankers Attacked in Four Days" carries a Monday UKMTO text — a
  tanker "struck by an unknown projectile" in the Strait of Hormuz, crew
  safe, no damage or pollution — a projectile, not a mine-hull text; JMIC
  raised the Gulf of Oman to SUBSTANTIAL on Sunday and names the
  Indian-flagged Desh Viraat as the hull struck off Fujairah on Saturday.
  Mehr: the Iranian Army Navy's Monday-afternoon statement repeats a
  mine-strike-and-fire claim east of the strait (no name, no UKMTO) —
  still a claim. Markers at 19:01Z: gold Feb'27 3787.1 (low 3771.6),
  Brent 90.49 (−1.24%, day high 93.50), Composite 23,763.47 (−1.75%, low
  23,720.30 vs the 23,703.0 line, in progress). 35 + 2 = 37.
- **Recurrence, brief 2026-12-08 (03:30:34Z listing, 03:36:30Z mark):**
  108 listed, 122 marked — no race row (all fourteen extras were fetched
  at or before 03:30:11Z, ahead of the listing; cluster-folded rows).
  Eleven are noise or re-headlines (mining_com ×3, marketwatch ×2,
  national ×2, investing.com oil ×2 — "Oil settles down almost 2% on mixed
  supply outlook" — actionforex "Eco Data 12/8/26", Gulf News weather).
  Three the brief would have wanted in the listing: forexlive "PBOC sets
  USD/ CNY central rate at 6.7062 (vs. estimate at 6.6635)" and its
  estimate post (the second day of a ~400-pip miss, carried into the
  stance's owed list only because this check surfaced it), and
  investing.com "Gold prices mixed as investors weigh Fed outlook ahead of
  policy meeting". None alert-class. 108 + 14 = 122.
- **Recurrence, scan 2026-12-08 05:00 (05:00:07Z listing, 05:00:18Z mark):**
  24 listed, 25 marked — no race row (the extra was fetched 04:00:27Z,
  ahead of the listing; a cluster-folded row): national_business
  "Gramercy gets approval for Abu Dhabi office" (published 7 Dec 14:32Z).
  Noise, not alert-class. 24 + 1 = 25.
- **Recurrence, scan 2026-12-08 09:00 (09:00:08Z listing, relist 09:01:03Z
  identical, 09:01:05Z mark):** 96 listed, 105 marked — no race row (the
  nine extras were fetched 07:01:23Z–08:30:38Z, all ahead of the listing;
  cluster-folded rows): fxempire "US Dollar Price Forecast: DXY Holds
  104.56 Before the Fed", gold_eagle ×4 (commentary), forexlive "FX option
  expiries for 8 December 10am New York cut" and "What are the main events
  for today?", actionforex "Sunrise Market Commentary", national_business
  "US removes Iran-linked tankers from sanctions list" (the OFAC delisting
  the stance already carries as housekeeping). None alert-class.
  96 + 9 = 105. (62 of the 96 listed were todo-209 archive rows.)
- **Recurrence, scan 2026-12-08 11:00 (11:00:06Z listing, 11:01:07Z mark;
  no relist):** 78 listed, 89 marked — TEN race rows (fetched
  11:00:59Z–11:01:03Z, the ingest pass that ran between listing and mark)
  plus one cluster-folded row (national_business "UAE–US AI Campus: Two
  completed buildings to generate 200 megawatts", fetched 09:01:23Z).
  Race rows, read by headline from `items` after the mark:
  investing_commodities "Oil prices steady as surplus concern outweighs
  Hormuz shipping risk", gulf_news ×2 (lifestyle; AI decree-law),
  saxo_research "Broadcom and the next big test for the AI boom",
  actionforex ×5 (four EUR-cross outlooks, "Crypto Market Stabilises at a
  Low Level"), bis_press "Basel Committee … Liquidity Risk Management".
  None alert-class. 78 + 10 + 1 = 89. (39 of the 78 listed were todo-209
  archive rows.)
- **Recurrence, scan 2026-12-08 13:00 (13:00:06Z listing, 13:01:44Z mark;
  no relist):** 107 listed, 147 marked — THIRTY race rows (fetched
  13:00:59Z–13:01:01Z, the ingest pass that ran between listing and mark)
  plus ten cluster-folded rows (fetched 11:31:42Z–12:31:47Z, ahead of the
  listing). Race rows, read by headline from `items` after the mark: 26
  todo-209 archive rows (national_business, dated 6–10 Feb 2012),
  marketwatch_top "Tech stocks are a 'screaming buy' right now…",
  gulf_news ×3 (UN Water Conference, a hotel promo, a September-dated
  ASUS advertorial). Cluster-folded: actionforex ×7 (daily FX outlooks),
  investing_commodities "Oil prices rise as Hormuz shipping risk outweighs
  surplus concern" (the rewritten-headline twin of the 10:36Z "steady"
  row, todo 002), marketwatch_top and gulf_news one each (headline
  rewrites of listed rows). None alert-class. 107 + 30 + 10 = 147.
  (67 of the 107 listed were todo-209 archive rows.)
- **Recurrence, scan 2026-12-08 15:00 (15:00:07Z listing, 15:00:45Z
  relist, 15:01:02Z mark):** 56 listed, 70 marked — TEN race rows (fetched
  15:00:09Z–15:00:10Z; this time the ingest pass was mid-flight when the
  listing ran — rows it fetched at 15:00:03Z–15:00:07Z made the listing,
  the rest did not) plus four cluster-folded rows (fetched
  13:16:49Z–14:31:01Z, ahead of the listing). This run relisted and read
  the unlisted rows from `items` BEFORE the mark rather than after. Race
  rows: gulf_news ×7 (Gitex AI agents, DHA single health record, the F1
  title sponsor, a humanoid-robotics ETF on ADX, a Bollywood interview,
  "EtihadWE secures $400m financing for Fujairah desalination plant", the
  Abu Dhabi Culture Summit), national_business "Abu Dhabi unveils Tamm
  5.0…", actionforex "US: Small Business Confidence Falls to Two-Year Low
  in November", fxempire_forecasts "Oil Price Forecast: WTI and Brent Stay
  Range-Bound Ahead of EIA Data". Cluster-folded: marketwatch_top
  (tax-loss harvesting), northern_miner ×2 (Africa / S. America
  forecasts), gulf_news "Youth leaders tackle water challenges at UN
  Conference in Abu Dhabi". None alert-class. 56 + 10 + 4 = 70. The relist
  showed 62, not 64: two rows listed at 15:00:07Z (mining_weekly's Glencore
  twin, investing_commodities "Oil prices edge higher…") had been folded
  into clusters by 15:00:45Z, and two of the race rows were folded on
  arrival — the listing is not stable across a concurrent ingest. (2 of
  the 56 listed were todo-209 archive rows.)
- **Recurrence, scan 2026-12-08 17:00 (17:00:06Z listing, 17:01:19Z DB
  relist, 17:01:34Z mark):** 40 listed, 51 marked — SIX race rows (fetched
  17:00:42Z–17:00:43Z, the ingest pass that started after the listing) plus
  five cluster-folded rows (fetched 15:30:58Z–16:00:46Z, ahead of the
  listing). The unlisted rows were read from `items` (`read_at is null`,
  ids not in the listing) BEFORE the mark. Race rows: gulf_news ×3 (Salik's
  expansion; the live blog "Middle East conflict: US unveils new sanctions
  on Iran; Houthis attack Saudi gas station", published 03:05Z; "Four
  injured in Houthi drone attack on Saudi gas station; UAE condemns
  strike", published 11:55Z and folded on arrival into the Khamis Mushait
  cluster the 13:00 scan read), mining_com "Canada takes centre stage in
  EU's critical minerals list", national_business "ADX depository joins
  Euroclear…", fxempire_forecasts "Silver Price Forecast: Rebound Stalls as
  Dollar Holds Firm". Cluster-folded: marketwatch_top and national_business
  one each (headline rewrites of listed rows, shown as `also`), and three
  folded into clusters whose heads earlier scans had already read, so the
  listing showed nothing for them — gulf_news "UAE condemns Houthi attack
  on Saudi gas station", gulf_news (Abu Dhabi Culture Summit rewrite),
  actionforex "Sunset Market Commentary". None alert-class. 40 + 6 + 5 = 51.
  (1 of the 40 listed was a todo-209 archive row.)
- **Recurrence, scan 2026-12-08 19:00 (19:00:08Z listing, 19:01:3xZ DB
  relist, 19:01:35Z mark):** 27 listed, 38 marked — SIX race rows (fetched
  19:01:18Z–19:01:21Z, the ingest pass that started after the listing) plus
  five cluster-folded rows (fetched 17:30:05Z–18:30:14Z, ahead of the
  listing). The unlisted rows were read from `items` (`read_at is null`,
  ids not in the listing) BEFORE the mark. Race rows: marketwatch_top "DOJ
  charges 3 people with smuggling Nvidia chips into China…", mining_com
  "Chile tightens oversight of Anglo American's Los Bronces mine",
  gulf_news ×3 (NAIA recruitment intercept; Children's & Family Emmys; a
  second row of the listed Guggenheim Abu Dhabi headline),
  fxempire_forecasts "Natural Gas, WTI Oil, Brent Oil Forecasts – Oil
  Rebounds Amid Tanker Attacks In The Middle East". Cluster-folded:
  marketwatch_top (the 401(k) headline rewrite, shown as `also`), and four
  folded into clusters whose heads earlier scans had already read, so the
  listing showed nothing for them — national_business "Scott Bessent says
  Iran economic collapse is in 'acceleration phase'", mining_com (the
  Canada / EU critical-minerals rewrite), maritime_executive "Q-Max LNG
  Carrier Burns in Strait of Hormuz" (published 02:29Z, fetched 18:15:36Z,
  the Umm Slal cluster), fxempire_forecasts "Gold (XAUUSD), Silver,
  Platinum Forecasts – Gold Pulls Back As Traders Prepare For Fed
  Decision". None alert-class. 27 + 6 + 5 = 38.
- **Recurrence, brief 2026-12-09 (03:30:19Z listing, 03:36:4xZ mark):**
  116 listed, 128 marked — NO race rows this time (the 03:30Z ingest pass
  returned 0 new items and nothing was fetched after the listing); all
  twelve are cluster-folded rows fetched 19:31Z Tue – 02:16Z Wed, ahead of
  the listing, which showed nothing for them. Read from `items` AFTER the
  mark (ids not in the listing, `read_at >= 03:36Z`) — the reverse of the
  scans' order, because the count only showed at the mark. Rows:
  northern_miner ×2 (the New Found Gold sponsored video; "Gold Fields
  drops $26B bid for Australia's top gold miner" — a rewrite of the listed
  mining_weekly headline), mining_com ×3 (Copperstone; Glencore / Horne
  smelter; the Fen rare-earths rewrite), marketwatch_top "4 reasons
  inflation may have peaked" (rewrite of a listed head), gulf_news "UAE
  President receives President of Belarus", investing_commodities ×2 ("Oil
  prices rise as tanker attacks revive Middle East supply concerns"; "Oil
  steadies as traders weigh tanker attacks against supply glut concerns" —
  both in one cluster with the listed oil heads), cnbc_economy (the Jensen
  Huang piece, listed under cnbc_finance), actionforex "Eco Data 12/9/26",
  forexlive "PBOC is expected to set the USD/CNY reference rate at 6.6698
  – Reuters estimate". None alert-class. 116 + 0 + 12 = 128.
- **Recurrence, scan 2026-12-09 05:00 (05:00:05Z listing, 05:00:43Z DB
  relist, 05:00:43Z mark):** 26 listed, 30 marked — NO race rows (the mark
  beat the 05:00 ingest pass) and four cluster-folded rows (fetched
  03:46:03Z–04:46:01Z, ahead of the listing). The unlisted rows were read
  from `items` (`read_at is null`, ids not in the listing) BEFORE the mark:
  gulf_news "UAE weather: Rain, sharp drop in temperatures and winds of up
  to 60km/h forecast", marketwatch_top "How to stop money anxiety from
  ruining your holidays", national_business "Abu Dhabi Finance Week: Day
  two wraps up major investments and deals with fintech next on agenda",
  investing_commodities "Gold prices rise as investors await Fed decision,
  assess rate outlook". None alert-class. 26 + 0 + 4 = 30.
- **Recurrence, scan 2026-12-09 07:00 (07:00:06Z listing, 07:00:30Z DB
  relist, 07:00:52Z mark):** 120 listed (the listing cap; header said 146
  unread, "+26 more"), 148 marked — NO race rows (the mark beat the 07:00
  ingest pass), two cluster-folded rows (both fetched 05:16:25Z) and 26
  rows cut by the cap. All 26 capped rows were `national_business` rows
  dated 2012 (todo 209), as were 77 of the 120 listed. The unlisted rows
  were read from `items` (`read_at is null`, ids not in the listing) BEFORE
  the mark: fxempire_forecasts "Gold and Silver Price Forecast: Fed Guidance
  Could Revive the Rally", gold_eagle "Gold's CPI-Day Rallies Rarely Lasted
  This Year". None alert-class. 120 + 0 + 2 + 26 = 148.
- **Recurrence, scan 2026-12-09 09:00 (09:00:06Z listing, 09:00:30Z DB
  relist, 09:00:50Z mark):** 120 listed (the listing cap; header said 148
  unread, "+28 more"), 161 marked — NO race rows (the mark beat the 09:00
  ingest pass; newest fetch among the marked rows 08:45:19Z), thirteen
  cluster-folded rows (fetched 07:16Z ×4, 07:46Z ×3, 08:16Z ×1, 08:45Z ×5,
  every one in a multi-row cluster) and 28 rows cut by the cap. All 28
  capped rows were `national_business` rows dated 2012 (todo 209), as were
  70 of the 120 listed. The unlisted rows were read from `items`
  (`read_at is null`, ids not in the listing) BEFORE the mark: five
  actionforex cross "Daily Outlook" rows, forexlive "What are the main
  events for today?" and "FX option expiries for 9 December", actionforex
  "Sunrise Market Commentary", investing_commodities "Oil prices little
  changed amid US crude stocks rise, shipping risks" and "Oil dips as
  traders weigh tanker attacks against supply glut concerns", gulf_news
  "Middle East war: 7 things UAE residents need to know today, December 9"
  and a duplicate sports row, fxempire_forecasts "Gold (XAUUSD) & Silver
  Price Forecast: Gold Holds $3,738 After $1.6bn ETF Outflow". None
  alert-class. 120 + 0 + 13 + 28 = 161.

- **Scan 2026-12-09 11:00Z:** 114 listed / 123 marked. Nine unlisted rows,
  all cluster-folded (every one in a multi-row cluster); the listing stayed
  under the 120-line cap, so no rows were cut, and there were no race rows
  (123 unread in `items` before the mark = 123 marked). 73 of the 114
  listed were `national_business` rows dated 2012 (todo 209). The unlisted
  rows were read from `items` (`read_at is null`, ids not in the listing)
  BEFORE the mark: mehr_en "Iran FM meets Iraqi president in Baghdad", six
  actionforex cross "Daily Outlook" / "Daily Report" rows, and two
  national_business rows (Abu Dhabi Finance Week; Gitex / du). None
  alert-class. 114 + 0 + 9 + 0 = 123.

- **Scan 2026-12-09 13:00Z:** 120 listed / 219 marked. 99 unlisted rows:
  98 cut by the 120-line listing cap (header: "+98 more unread:
  {"regional": 98}") and one cluster-folded (cluster of two). No race rows
  (219 unread in `items` before the mark = 219 marked; nothing fetched
  after the 13:00:07Z listing). 167 of the delta were `national_business`
  rows dated 2012 (todo 209) — 69 listed, and all 98 cut rows. The unlisted
  rows were read from `items` (`read_at is null`, ids not in the listing)
  BEFORE the mark: the 98 archive rows, and national_business "Work on new
  Etihad Rail connection between ADGM and DIFC already under way" (the
  duplicate of a listed row). None alert-class. 120 + 98 + 1 + 0 = 219.

- **Scan 2026-12-09 15:00Z:** 90 listed / 97 marked. Seven unlisted rows,
  all cluster-folded (every one in a multi-row cluster); the listing stayed
  under the 120-line cap, so no rows were cut, and there were no race rows
  (97 unread in `items` before the mark = 97 marked; nothing fetched after
  the 15:00:08Z listing). 36 of the 90 listed were `national_business` rows
  dated 2012 (todo 209). The unlisted rows were read from `items`
  (`read_at is null`, ids not in the listing) BEFORE the mark: two
  marketwatch_top "Microsoft security chief…" duplicates, two
  national_business rows (Tristan Thompson / Riyadh film; Etihad Rail
  ADGM–DIFC), investing_commodities "Oil turns higher as traders weigh
  tanker attacks against supply glut concerns" and "Oil climbs on Hormuz
  shipping risks", and gulf_news "Middle East war: 8 things UAE residents
  need to know tonight, December 9". None alert-class. 90 + 0 + 7 + 0 = 97.

- **Scan 2026-12-09 17:00Z:** 41 listed / 50 marked — **the race itself this
  time.** The 17:00:07Z listing showed 41; the hourly ingest landed at
  17:00:35–36Z and added six rows (marketwatch_top "These inflation numbers
  will be key to the Fed's interest-rate hikes in 2027" and "AI agents are
  now communicating…", mehr_en "Araghchi arrives in capital of Iraqi
  Kurdistan", forexlive "Atlanta Fed GDPNow falls to 1.6% from 3.1% for the
  fourth quarter", "Prop trading: Gold pulls back to its 100-bar MA" and a
  prop-trading explainer). They were caught only because the run re-listed
  at 17:00:46Z (47) and diffed against `items` before the 17:00:56Z mark;
  nothing was fetched after the second listing. Three further unlisted rows
  (investing_commodities "Gold prices rise as investors await Fed decision",
  mining_weekly "Platinum group metals needed by data centres…", actionforex
  "Sunset Market Commentary"; all fetched 15:15–15:16Z) — under the cap and
  not race rows, so cluster-folded by elimination; cluster membership not
  checked this run. All nine read BEFORE the mark; none alert-class. No
  archive rows in the delta. 41 + 0 + 3 + 6 = 50.

- **Scan 2026-12-09 19:00Z:** 35 listed / 45 marked — **the race again, on
  the FOMC slot.** The 19:00:07Z listing showed 35; the hourly ingest landed
  at ~19:00:35Z and added four rows (marketwatch_top "Bank stocks are
  flashing a warning about consumers…", investing_commodities "Gold prices
  tick up slightly amid a flat dollar ahead of expected Fed rate hike",
  mehr_en "Iranian embassy in London rejects UK allegations" and a Tehran
  photo set). Caught by a second listing at 19:00:49Z (39) diffed against
  `items` before the 19:01:12Z mark; the ids unread just before the mark
  were saved and the marked set matched them exactly (0 marked-unseen). Six
  further unlisted rows (mining_com "Lundin Gold approves $300M Fruta del
  Norte expansion" and "US permitting overhaul eases mine financing risks",
  cnbc_economy "Liesman: Amid renewed pressure, Warsh is set to defy Trump
  on rates…again", fxempire_forecasts "Nasdaq Climbs on Chip Gains…" and
  "Gold (XAUUSD)… Gold Gains Ground As Traders Prepare For Fed Decision",
  maritime_executive "Second Vestas 15MW Wind Turbine Blade Breaks…";
  fetched 17:16–18:16Z) — cluster membership CHECKED this run: each shares a
  `cluster_id` with an earlier, already-read sibling, so all six are
  cluster-folded. All ten read BEFORE the mark; none alert-class. No FOMC
  decision row had landed by the mark (print 19:00Z), so none was marked
  unread-unseen — deepdive #87 queries `items` ignoring `read_at`. No
  archive rows in the delta. 35 + 0 + 6 + 4 = 45.

- **Recurrence, brief 2026-12-10 03:30Z** — 114 listed / 138 marked. All 24
  extra rows were published 9 Dec 12:21Z – 10 Dec 01:17Z, i.e. before the
  listing: cluster-folded or unlisted rows (FOMC decision / statement / dot-plot
  posts, the PBOC fix pair, The National's Fed and UAE-rate rows, mining and
  MarketWatch filler), not race rows from a later ingest. The decision and PBOC
  rows had been read in-run through an `items` query ignoring `read_at`; none
  was alert-class. No archive rows in the delta. 114 + 24 + 0 = 138.

- **Recurrence, scan 2026-12-10 05:00Z** — 17 listed (three listings,
  05:00:08Z / :22Z / :32Z, identical) / 19 marked at 05:01:16Z. No race
  rows: the unread ids saved just before the mark matched the marked set
  exactly (0 marked-unseen). Two unlisted rows, both fetched 04:31:49Z and
  both cluster-folded onto already-read siblings (membership checked):
  gulf_news "Middle East war: 7 things UAE residents need to know today,
  December 10" (cluster `f25272c6d7dccd58`, folded onto the 8–9 Dec
  editions) and a duplicate "Kapil Dev announces new chapter at 67". The
  roundup is a NEW day's edition, not a duplicate — extracted and read
  before the mark (13 wounded at Kingdom Tower in Gulf News' own narrative,
  still no Saudi text; Eisenkot submits his government Thursday; nothing
  alert-class). Daily-edition roundups folding onto the previous day's
  cluster is the same shape as the FOMC rows on 9 Dec. No archive rows in
  the delta. 17 + 2 + 0 = 19.

- **Scan 2026-12-10 07:00Z:** 25 listed (07:00:07Z) / 27 marked
  (07:00:18Z). No race rows: both unlisted rows were fetched before the
  listing (05:46:01Z and 06:16:00Z) and are the two re-titled copies of the
  national_business WEF water-security piece, folded onto the listed row
  `7749aeec46caac87` (its `also` field showed them; same URL, same
  `published_at`, membership checked after the mark). No gold relevance,
  nothing unseen. No archive rows in the delta. 25 + 2 + 0 = 27.

- **Scan 2026-12-10 09:00Z:** 120 listed (09:00:07Z; header "208 unread",
  "+88 more unread: {regional: 88}") / 215 marked (09:01:19Z). No race
  rows: the unread ids saved just before the mark matched the marked set
  exactly (0 marked-unseen, 0 saved-unmarked; newest `fetched_at`
  08:46:48Z). The 95 unlisted rows: 88 cut by the listing cap — every one a
  2012 `national_business` archive row (todo 209), headlines read from the
  `items` table before the mark — and 7 cluster-folded rows the header does
  not count, membership checked after the mark: two re-titled
  national_business copies and one gulf_news duplicate folded onto
  listed / already-read siblings; fxempire "Fed Hikes Rates & Signals More
  to Come" folded onto the already-read actionforex Fed review; and three
  NEW daily editions folded onto prior days' clusters (forexlive "What are
  the main events for today?", forexlive FX option expiries, actionforex
  "Sunrise Market Commentary") — titles seen, bodies NOT read (market
  dailies, none alert-class by title). 120 + 88 + 7 = 215.

- **Scan 2026-12-10 11:00Z:** 47 listed (11:00:07Z; header "47 unread") /
  49 marked (11:00:44Z). No race rows: the unread ids saved just before the
  mark matched the marked set exactly (0 marked-unseen, 0 saved-unmarked;
  newest `fetched_at` 10:46:46Z). The two unlisted rows are cluster-folded
  re-titled copies of siblings already read at the 03:37Z brief, membership
  checked after the mark: marketwatch_top "Broadcom's stock rises … — as
  analyst says SpaceX is mystery client" (fetched 09:31:12Z, on
  `0f6149be5b7dd839`) and maritime_executive "NTSB Details Frantic Efforts
  to Stop Tanker From Hitting River Cruise Ship" (fetched 10:31:33Z, on
  `7023042cc008efc5`). Neither alert-class, nothing unseen. 47 + 2 = 49.

- **Scan 2026-12-10 13:00Z:** 120 listed (13:00:07Z; header "154 unread",
  "+34 more unread: {regional: 34}") / 167 marked (13:00:53Z). No race
  rows: the unread ids saved just before the mark matched the marked set
  exactly (0 marked-unseen, 0 saved-unmarked; newest `fetched_at`
  12:30:51Z). The 47 unlisted rows: 34 cut by the listing cap — every one a
  2012 `national_business` archive row (todo 209), headlines read from the
  `items` table before the mark — and 13 cluster-folded rows the header
  does not count, titles read before the mark and membership checked after
  it: eleven actionforex pair dailies (ten "… Daily Outlook" on the n=40
  outlook cluster, "AUD/USD Daily Report" on its own n=4 cluster) — NEW
  daily editions folded onto prior days' clusters, so no member of today's
  set was listed; titles seen, bodies NOT read (pair technicals, none
  alert-class by title) — and two gulf_news re-titled copies of siblings
  already read ("Hafeet Rail passes 60% completion …", sibling read at the
  11:00Z scan; "Abu Dhabi UN Water Conference: Why safe childbirth …",
  sibling read at the 03:37Z brief). 120 + 34 + 13 = 167.

- **Scan 2026-12-10 15:00Z:** 64 listed (15:00:07Z; header "64 unread",
  under the cap) / 68 marked (15:00:49Z). No race rows: the unread ids
  saved just before the mark matched the marked set exactly (0
  marked-unseen, 0 saved-unmarked; newest `fetched_at` 14:31:18Z). The 4
  unlisted rows are cluster-folded copies the header does not count,
  membership checked after the mark: three re-titled copies of siblings
  read at the 11:00Z scan (marketwatch_top Adobe "… sends the stock
  lower", marketwatch_top Broadcom "… analysts weigh in on mystery
  client", mining_weekly "Gold's upside potential outweighs downside risks
  – World Gold Council") and one NEW edition folded onto yesterday's
  cluster (northern_miner "Spotlight: On the cusp in 2027 – Part 2";
  title seen, body NOT read, not alert-class by title). 64 + 4 = 68.

- **Scan 2026-12-10 17:00Z:** 35 listed (17:00:07Z, re-listed 17:01:11Z;
  header "35 unread" both times) / 45 marked (17:01:30Z). **7 race rows**:
  the on-the-hour ingest landed at 17:01:12–16Z, one second after the
  re-listing and 14–18 s before the mark, so all seven were marked without
  appearing in either listing (38 unread ids saved before the mark; 7
  marked-unseen, 0 saved-unmarked). Titles read from `items` after the
  mark, bodies NOT read, none alert-class: investing_commodities "US and
  Canada made no progress in trade talks since last month, says Carney",
  fxempire_forecasts "U.S. Dollar Tests Yearly Highs After CPI Report …",
  mehr_en "Iran, Tajikistan FMs discuss West Asia developments", mining_com
  "A closer look at Troilus and Hitachi's C$455 million deal", and three
  gulf_news lifestyle rows (Modi in Prague, Angelina Jolie in Varanasi,
  Guggenheim first look). The other 3 unlisted rows are cluster-folded
  copies the header does not count, membership checked after the mark:
  forexlive jobless claims "193K vs 191K expected. Jobs market is solid."
  (re-titled copy of a sibling read at the 15:00Z scan), gold_eagle
  "Gold's Rebound Now Matches 2013's …" (sibling read at the 13:00Z scan)
  and one NEW edition folded onto a prior cluster (actionforex "Sunset
  Market Commentary", n=7 sunrise/sunset cluster; title seen, body NOT
  read). 35 + 7 + 3 = 45. No archive rows in the delta (todo 209: paging
  paused, last archive row fetched 14:31Z).
- **Scan 2026-12-10 19:00Z:** 32 listed (19:00:07Z), re-listed 38
  (19:02:17Z, immediately before the mark), **41 marked** (19:02:18Z).
  7 race rows fetched 19:00:35–38Z, between the first listing and the
  mark. Six were surfaced by the re-listing, so title and lede were read
  BEFORE the mark (0 marked-unseen), bodies NOT read, none alert-class:
  mehr_en "Iran seizes second U.S. REMUS 600 UUV" (an Iranian claim — the
  held-claims class, not carried into the stance by this scan; the Fri
  brief will not see it in its delta), national_business "Jensen Huang
  'takes responsibility' for controversy surrounding Nvidia and export
  laws", fxempire_forecasts "Oil Pulls Back As Traders Bet On Supply Glut"
  and "Less than Half as Much Silver Left China This October",
  northern_miner "Aquitaine targets $100M IPO for French gold", gulf_news
  Guggenheim Abu Dhabi. The seventh race row is a cluster-folded re-title
  (marketwatch_top Caterpillar, folded onto listed `b6ab1a1dd941287e`).
  The other 2 unlisted rows are cluster-folded copies the header does not
  count, membership checked after the mark: gulf_news "Dubai Police, HPE
  join forces …" (onto listed `8feb01debca994bc`) and marketwatch_top
  "'I work full time': I'm 69 …" (cluster `1c93228278cb963d`, sibling read
  at an earlier scan). 38 + 3 = 41. No archive rows in the delta (todo
  209). This scan ALERTED (gold −1.6% since the stance snapshot), so the
  re-list-then-mark order held under a longer run (~2 min list-to-mark).

- **Recurrence — brief 2026-12-11 (03:30Z):** 89 listed / 100 marked. No
  race rows (all eleven extras were fetched before the 03:30:30Z listing);
  all eleven are cluster-folded copies, membership checked, none
  alert-class, no archive rows (todo 209). One fold is a MIS-CLUSTER worth
  its own look: actionforex "Gold Turns Lower from $3,860 Resistance"
  (`462ca8f8c588be45`) folded onto "EURJPY Turns Lower from 175.30
  Resistance" (`d3a22386e8152c47`) — a gold headline hidden behind an
  FX-cross sibling because the two share a template title. Not read by the
  brief before the mark (title only, technical note; no stance impact).

- **Recurrence — scan 2026-12-11 07:00Z:** 101 listed (07:00:06Z) / 168
  re-listed (07:00:32Z) / 169 marked (07:01:01Z). The ingest landed 67 rows
  at 07:00:29–31Z, 25 s after the first listing: 56 archive rows (todo 209)
  and 11 race rows of today's news, all read in the re-listing before the
  mark — investing_commodities "Oil slides more than 3% as Netanyahu exit,
  supply outlook weigh" (a form-B marker, not alert-class, but the one
  market headline a list-then-mark scan would have marked unseen),
  actionforex "Elliott Wave View: Gold (Xauusd) Turning Lower in Wave 5",
  fxempire_forecasts "US Dollar Price Forecast: DXY Clears 105.43 …",
  mining_weekly South Africa / US minerals deal, seven gulf_news lifestyle
  rows. A pre-mark query of `items` at 07:01:00Z matched the mark set
  exactly — nothing arrived between the re-list and the mark. The one
  unlisted row is a cluster-folded copy the header does not count,
  membership checked: gold_eagle "The Dollar and Gold Face a Crucial Test
  at the Close" (`fe446d0508386b9c`, onto cluster `2570ef3890f9a2b5`, the
  fxempire_forecasts original read at the 10 Dec 19:00Z scan) — a true
  syndicated duplicate, not a mis-cluster. 168 + 1 = 169. The re-list hit
  the 120-line cap ("+48 more unread: {regional: 48}"); all 48 cut rows are
  archive rows already shown in the first listing (checked by id). Silent
  scan, no alert.

- **Recurrence — scan 2026-12-11 09:00Z:** 140 listed (09:00:06Z) / 159
  re-listed (09:01:31Z) / 174 marked (09:01:52Z). The ingest landed 20 rows
  at 09:00:44–46Z, 38 s after the first listing: 14 archive rows (todo 209),
  5 race rows of today's news read in the re-listing before the mark
  (mining_weekly Glencore / New Caledonia nickel and MinRes / Posco, three
  gulf_news local rows — none market-relevant), and ONE cluster-folded
  re-title that no listing shows: investing_commodities "Oil falls 5% after
  US House vote to curb Iran war, Netanyahu ouster" (`553350d55681fcaa`,
  onto cluster `370dda213f63821d`, the "Oil falls after US House vote …"
  original read at the 03:37Z brief). Same story, new figure — a form-B
  marker, not alert-class (The National's "Oil prices slide 4%" was in the
  first listing), but it was read only in the post-mark query: the re-list
  cannot surface a folded copy, so a folded re-title that lands in the race
  window is marked before any run reads it. Nothing arrived between the
  re-list and the mark (latest `fetched_at` in the mark set 09:00:46Z).
  The other 14 unlisted rows are folded copies whose titles were read in a
  pre-mark `items` query: eleven actionforex pair outlooks and "Sunrise
  Market Commentary" (folded onto each other / onto "Sunset Market
  Commentary" — the standing technical-note mis-cluster, nothing hidden by
  it today), forexlive "FX option expiries for 11 December" (onto the 10
  December post) and "What are the main events for today?" (onto the prior
  same-title post). 159 + 15 = 174. Both listings hit the 120-line cap
  ("+20 more" then "+39 more", all `regional`); every cut row is an archive
  row by `published_at`, but 20 of them (2012-05-15 → 05-18, fetched 07:31Z
  / 08:01Z) were cut in BOTH listings and so were marked without being
  shown in either — at 07:00Z every cut row had at least been shown once.
  No current row was hidden. Silent scan, no alert.

- **Recurrence — scan 2026-12-11 11:00Z:** 83 listed (11:00:06Z) / 116
  re-listed (11:01:54Z) / 119 marked (11:01:56Z). The ingest landed 34 rows
  at 11:00:11–13Z, 5–7 s after the first listing: 18 archive rows (todo 209),
  15 race rows of today's news read in the re-listing before the mark
  (marketwatch Principal Financial cyber incident; fourteen gulf_news rows,
  the only political one "Sheikh Abdullah congratulates Israel's new foreign
  minister, invites him to UAE"; none alert-class), and one folded copy —
  national_business "Oil prices slide sharply after Netanyahu departs as
  Israeli PM" (`c7935dc3fc7a2cc9`, onto cluster `cbbff0fb7a3b462a`, a
  re-title of the "slide 4%" row read at 09:00Z). Two more folded copies had
  landed before the listing and were not shown in either: national_business
  "Gulf attacks wipe out October's oil supply recovery, IEA says"
  (`ca9968131702653c`, fetched 10:00:29Z, onto `fdf6a17e6334a4ad` — shown
  under its other title) and mining_weekly's corrected Kropz headline
  (`8c1c3adadb0078de`, fetched 10:30:53Z). 116 + 3 = 119. Unlike 09:00Z the
  three folded titles were read BEFORE the mark, by an `items` query for
  unread ids absent from the first listing run ahead of the re-list — that
  query, not the re-list, is what closes the folded-copy hole. Nothing
  arrived between the re-list and the mark (latest `fetched_at` in the mark
  set 11:00:13Z; no marked row absent from the pre-mark query). Neither
  listing hit the 120-line cap. Silent scan, no alert.

- **Recurrence — scan 2026-12-11 13:00Z:** 174 unread reported, 120 lines
  listed (13:00:07Z, cap hit: 27 of today's news + 93 archive, 54 archive
  cut) / 227 marked (13:01:47Z); no re-list. The ingest landed 45 rows at
  13:00:32–34Z, 25–27 s after the listing: 28 archive rows (todo 209) and 17
  race rows of today's news, all read before the mark in an `items` query
  for unread ids absent from the listing (the only market ones:
  investing_commodities "Oil falls over 5% after US House vote to curb Iran
  war, Netanyahu ouster", actionforex's ECB preview, fxempire silver; none
  alert-class). Eight folded copies had landed before the listing and were
  not shown in it — they are also outside the header's 174 (174 + 8 + 45 =
  227). Three matter: Mehr "Two more violating tankers explode in Hormuz:
  IRGC Navy" (`b7bac60e`, onto `772fa969891589e8`, the typo'd "Teo more"
  row read at 11:00Z), Mehr "IRGC Navy seizes 3rd US unmanned underwater
  vehicle" (`4043446b`, re-title of the 09:00Z row) and national_business
  "Oil prices fall below $85 for the first time since August" (`f99e7e28`,
  third title on `cbbff0fb7a3b462a`). All three are re-titles of rows an
  earlier scan read, so nothing new was hidden, and all were read before
  the mark by the same `items` query. Latest `fetched_at` in the mark set
  13:00:34Z; no marked row absent from the pre-mark query. Silent scan, no
  alert.

- **Recurrence — scan 2026-12-11 15:00Z:** 72 unread reported, 72 lines
  listed (15:00:06Z, cap not hit) / 77 marked (15:00:53Z); no re-list. No
  race rows this time: the 15:00Z ingest had not landed by the mark (latest
  `fetched_at` in the mark set 14:46:45Z), and no marked row was absent from
  the pre-mark `items` query. The gap of five is all folded copies that had
  landed before the listing and were not shown in it (72 + 5 = 77): two
  MarketWatch re-titles of rows the listing did show (Eisenkot / oil
  `df13a76e`, Texas data centres `7bac553d`), and three copies of rows an
  earlier scan read (MarketWatch personal-finance `7b44a315`, mining_com
  "Norway finds higher copper grades" `c38ec371`, Gulf News Global Village
  fireworks `f66c3ed3`). All five were read before the mark; none
  alert-class. Silent scan, no alert.

- **Recurrence — scan 2026-12-11 17:00Z:** 37 unread reported, 37 lines
  listed (17:00:08Z, cap not hit) / 38 marked (17:00:58Z); no re-list. The
  pre-mark `items` query (17:00:49Z) matched the listing exactly — 37 rows,
  no folded copies, latest `fetched_at` 16:45:29Z. **One race row, marked
  unseen:** the 17:00Z ingest landed at 17:00:49Z, between that query and
  the mark — cnbc_finance "Chicago Fed President Goolsbee worries that
  inflation is 'getting worse'" (`b392e132`, published 16:23:44Z). Found
  only by the post-mark query; headline and lede read then, article not
  extracted. It is a named no-alert marker in the stance (Goolsbee 14:40Z),
  not alert-class, but it is the first race row in this log that is a
  stance marker rather than noise, and Saturday's `inbox` will not list it —
  the Sat 12 Dec brief has to pull it from `items` by headline. Silent
  scan, no alert.

- **Recurrence — scan 2026-12-11 19:00Z:** 31 unread reported, 31 lines
  listed (19:00:05Z, cap not hit) / 38 marked (19:00:47Z); no re-list. **No
  race rows:** the 19:00Z ingest had not landed by the mark (latest
  `fetched_at` in the marked set 18:46:04Z; nothing fetched after it by
  19:02Z), and no marked row was absent from the pre-mark `items` query,
  run in the same process immediately before the mark. The gap of seven is
  all folded copies that had landed before the listing and were not shown
  in it (31 + 7 = 38): one fxempire copy of a row the listing did show
  (December seasonality `a47e168e`); four copies or re-titles of rows an
  earlier scan read (farm bill `c84bd947`, gold_eagle "Brief Pullback"
  `166ddac3`, MarketWatch Principal Financial `8ed490de`, MarketWatch
  Eisenkot / oil `7737997f` — the third title of that cluster); and two
  fxempire daily pieces folded into YESTERDAY's clusters under new titles
  ("U.S. Dollar Pulls Back From Yearly Highs" `9be11b44` into "Tests Yearly
  Highs After CPI"; "Gold Rebounds As Oil Dives 5%" `9030f1ea` into "Gold
  Dives 2.5%") — opposite-direction headlines a day apart sharing a cluster,
  hidden from the listing as duplicates. All seven were read before the
  mark; none alert-class. Silent scan, no alert.

- **Recurrence — brief 2026-12-12 03:30Z: 69 listed / 82 marked.** No race
  rows: nothing was fetched between the 03:30:46Z listing and the 03:39Z
  mark. All 13 extra rows were fetched before the listing (19:16Z Fri –
  02:16Z Sat) and hidden from it, i.e. cluster-folded; all 13 were read by
  headline in a pre-mark `items` query. Not checked: which cluster each one
  folded into, or whether that cluster's head was in today's listing or
  read by an earlier scan. Two mattered: Gulf News "US Congress passes
  funding bill to avert Christmas shutdown" (fetched 02:16Z) — the funding
  outcome reached the brief only through an `items` keyword query, never
  through `inbox`; and mining.com "Texas taps rainy-day fund for $500M gold
  buy" — missed in the first draft of the report, added in an addendum after
  this check. The other eleven: investing.com "Oil plummets 6%" and "Oil
  falls on US House vote", three fxempire dailies, Iamgold, and five
  off-topic rows. None alert-class.

- **scan 2026-12-12 09:00Z:** 18 listed at 09:00:06Z / 28 marked at
  09:00:48Z. All ten extras are race rows (fetched 09:00:28–29Z, the
  ingest that fired between the listing and the mark), read by headline
  after the mark via an `items` query: Gulf News "Russian bus strikes kill
  25 in Ukraine, as holiday truce takes shape", an Abu Dhabi cardiac
  network item, the Serbia blasts update (700 injured); Mehr "Trump raises
  voice at Zelensky in tense phone call: report" and a Serbia video row;
  five actionforex weekly cross outlooks (GBP/JPY, EUR/JPY, EUR/GBP,
  EUR/AUD, EUR/CHF). None alert-class. A scan on the :00 mark runs
  straight into the 15-minute ingest.

- **scan 2026-12-12 19:00Z:** 15 listed at 19:00:07Z / 22 marked at
  19:00:20Z. The seven extras were read by headline after the mark via an
  `items` query (`read_at = 2026-12-12T19:00:20Z`, ids not in the listing):
  Mehr "Iran air defense hunts 59th US MQ-9 drone over Bushehr" and "Iran
  has replaced air defense systems lost in previous wars"; Gulf News
  "War-hit Iran battles worsening energy crisis as winter cold grips the
  country", the Serbia blasts row (11 killed, 1700+ injured) and "Middle
  East war intensifies: Houthis threaten Saudi sites, Israeli strikes hit
  Gaza" (published 02:42Z); a gold_eagle daily; one MarketWatch off-topic
  row. None alert-class.

- **scan 2026-12-13 05:00Z:** 11 listed at 05:00:07Z and again at
  05:01:04Z / 12 marked at 05:01:11Z — a re-list seven seconds before the
  mark did not close the window. The extra, found by an `items` query
  (`read_at >= 2026-12-13T05:00`, ids not in the listing) and read in full
  after the mark: Gulf News "Middle East war: 5 things UAE residents need
  to know today" (published 03:41Z) — the Houthi five-operation claim with
  "Saudi authorities had not immediately commented". Not alert-class.

- **scan 2026-12-14 09:00Z:** 198 unread at 09:00:07Z (120 rows printed —
  the 78 not printed were all 2012 `national_business` archive rows,
  todo 209) / 203 marked at 09:00:58Z. The five extras, found by the
  `items` query after the mark: Mehr "3 violating oil tankers catch fire
  in Hormuz after mines hit" (published 07:03Z; extracted — an IRGC
  Public Relations statement only, no UKMTO / operator text, so a claim
  and not the MINE-hull alert class); investing_commodities "Dozens
  killed in Saudi strike on detention facility in Yemen, Houthi-run
  agency says" (07:36Z) and "Oil rebounds from 4-month lows on fear of
  more Houthi attacks" (07:42Z); two Gulf News off-topic rows. Not
  alert-class, but the Mehr row is the nearest miss so far: a headline
  one sourcing step from an alert condition was marked read unseen.

- **scan 2026-12-14 17:00Z:** 27 listed at 17:00:03Z / 36 marked at
  17:00:37Z. The nine extras, found by the `items` query after the mark,
  fall in two groups. Four were fetched at 17:00:10–11Z, after the listing
  (three northern_miner rows, one fxempire "The Fed Does the Dollar's
  Heavy Lifting, Pressing S&P 500 as Bitcoin Melts Below $47K"). **Five
  were fetched BEFORE the listing (15:16Z and 16:30Z) and still not
  printed** — presumably cluster duplicates hidden by the pre-dedup, so
  the mark's scope is wider than the listing's even with no race:
  investing_commodities "Oil rises after hitting 4-month lows amid
  disruption fears, supply glut worries" (14:35Z); actionforex "Sunset
  Market Commentary"; mining_com Rio Tinto; Gulf News Aldar; Gulf News
  "Middle East conflict: 8 key updates UAE residents need to know this
  evening, December 14" (14:19Z; extracted after the mark — Trump intent,
  unconfirmed IRGC claims on Ali Al Salem and Hengam, and an Indian
  Embassy text naming the vessel MSV Emirates 5 near Khasab on 13 Dec,
  six rescued, two missing). Not alert-class, but a roundup row is where
  a Saudi damage text or an on-record strike would sit, and it was
  hidden from the listing and marked read in the same run.

## Recurrence — 2026-12-15 brief (03:30Z)

`inbox` listed 124 unread at 03:30:32Z; `inbox --mark-read` at 03:39Z
marked 141. 21 marked rows were not in the listing, and they were not late
arrivals — most were fetched hours earlier (19:01Z Mon – 03:30Z Tue), i.e.
hidden by the listing's dedupe and then marked read. None was alert-class,
but one was actionforex "Eco Data 12/15/26" (00:00Z), the only row in the
delta carrying the day's PPI consensus: the brief wrote "consensus not
re-read" and found the row only by diffing the marked ids against the saved
listing. Others: investing.com "Trump says US working on deal to send oil to
China" (19:12Z), forexlive's PBOC fix estimate, CNBC's China data piece
(a duplicate of a listed cnbc_economy row).

## Recurrence — 2026-12-15 scan (05:00Z)

`inbox` listed 6 unread at 05:00:05Z; `inbox --mark-read` at 05:00:14Z
marked 12. The six unlisted rows were not late arrivals (published
04:21Z–04:48Z, one gulf_news row dated 2025-07-05): actionforex "China
Industrial Output Slows to 4.6%…" (04:33Z) and "GBP/USD Sinks Below
Support…" (04:39Z), plus four gulf_news rows. None alert-class; found only
by querying `items` on the max `read_at`.

## Recurrence — 2026-12-15 scan (07:00Z)

`inbox` listed 113 unread at 07:00:05Z; `inbox --mark-read` at 07:00:44Z
marked 159. Of the 46 unlisted rows, 45 were late arrivals (fetched
07:00:11Z–07:00:12Z: 33 `national_business` 2012 archive rows — todo 209 —
four mining_weekly, seven gulf_news, one fxempire DXY forecast) and one
was not: gulf_news "US/Israel-Iran war: What UAE residents need to know
today (Dec. 15, 2026)", fetched 05:31:03Z. Two were read by `extract`
after the mark — that digest (Riyadh intercept, the *MSV Emirates 5*
dhow; both already in the stance) and "UK warns over Iran chemical
weapons reports as Gulf attacks escalate" (a Streeting interview, no
act). None alert-class; found only by querying `items` on the max
`read_at`.

## Recurrence — 2026-12-15 scan (09:00Z)

`inbox` counted 224 unread at 09:00:05Z (120 printed, 104 behind the
display cap); `inbox --mark-read` at 09:00:57Z marked 258. Of the 34
uncounted rows, 28 were late arrivals (fetched 09:00:30Z–09:00:32Z: 19
`national_business` 2012 archive rows — todo 209 — eight gulf_news, one
marketwatch_top) and six were not (published 06:27Z–08:00Z, fetched by
08:16Z): investing_commodities "Oil little changed on surplus concerns,
even as Saudi Arabia cuts output" (08:00Z, topic `gold`), actionforex
"Sunrise Market Commentary", forexlive "What are the main events for
today?" and "FX option expiries…", a mehr_en duplicate and one gulf_news
row. This time all 258 were read from `items` (`read_at is null`) BEFORE
the mark — unseen after it: 0. None alert-class.

## Recurrence — 2026-12-15 scan (11:00Z)

`inbox` counted 148 unread at 11:00:06Z (120 printed, 28 behind the
display cap); `inbox --mark-read` marked 196. Of the 48 uncounted rows,
36 were late arrivals (fetched 11:00:28Z: 27 `national_business` 2012
archive rows — todo 209 — seven gulf_news, investing_commodities "Oil
holds near 4-month lows as supply glut fears outweigh Middle East risks",
fxempire "Brent Crude Oil Falls to $85 as War Risk Fades and Supply
Returns") and 12 were not (published 09:30Z–10:08Z, already in `items`
at the listing): eleven actionforex "Daily Outlook / Daily Report" rows
and investing_commodities "Oil prices edge lower on surplus concerns,
even as Saudi Arabia cuts output" (09:30Z). All 196 were read from
`items` (`read_at is null`) BEFORE the mark — unseen after it: 0. None
alert-class.

## Recurrence — 2026-12-15 scan (15:00Z)

`inbox` counted 173 unread at 15:00:07Z; `inbox --mark-read` marked 178
at 15:01:28Z. Of the five uncounted rows, three were late arrivals
(fetched 15:00:38Z: investing_commodities "Oil slips as supply glut
fears outweigh Middle East risks" and "European Commission proposes new
recycling rules to boost industry, security", marketwatch_top "AI boom
adds to stubborn U.S. inflation, wholesale-price report shows") and two
were clustered duplicates already in `items` at the listing. All 178
were read from `items` (`read_at is null`) BEFORE the mark — unseen
after it: 0. None alert-class.

- **16 Dec 03:39Z (Wed brief) — recurrence.** Listing printed 114, `--mark-read`
  marked 126. No ingest tick fell between the two (0 rows with `fetched_at`
  after the 03:30:47Z listing): all 12 extra rows were already in `items` at
  the listing and hidden from it (fetched 15 Dec 21:30Z – 16 Dec 02:16Z; among
  them investing_commodities "Oil settles at over four-month low as supply glut
  fears outweigh Middle East risks", forexlive "South Korea buys gold for first
  time in 13 years…", the two PBOC fixing rows, actionforex "Eco Data
  12/16/26"). Read from `items` after the mark; none alert-class, none changes
  the brief. So the count gap here is listing-side filtering, not late
  arrivals.
- **16 Dec 11:00Z (scan) — recurrence, same cause.** Listing printed 65 at
  11:00:07Z, `--mark-read` marked 73 at 11:00:26Z. All 8 extra rows were
  fetched 09:15Z–10:31Z (before the listing) and every one carries a
  `cluster_id` different from its own `id` — i.e. they are non-lead cluster
  members the listing dedupes away (five actionforex daily FX outlooks, two
  Gulf News IPL live-blog revisions, investing_commodities "Gold prices slip
  amid firmer dollar, Fed rate hike expectations"). Read from `items` after
  the mark; none alert-class. The 5 rows unread after the mark arrived on the
  next ingest tick and stay for the 13:00Z scan.
- **17 Dec 03:38Z (Thu brief) — recurrence, same cause.** Listing printed 103
  (03:30:24Z, and 103 again on a re-list at 03:38:43Z with no new ids);
  `--mark-read` marked 118. All 15 extra rows are non-lead cluster members
  (`cluster_id` ≠ `id`), fetched 16 Dec 19:16Z – 17 Dec 03:30Z. Read from
  `items` after the mark: Mehr "Four tankers explode in east and west of Strait
  of Hormuz" (the IRGC claim the brief already carries as a claim, via the oil
  settle piece), investing_commodities "Oil settles 3% higher…", two revised
  Maritime Executive titles, actionforex "Eco Data 12/17/26". None alert-class,
  none changes the brief. A re-list immediately before the mark is a cheap
  check that the gap is dedupe, not late arrivals.

- **Scan 2026-12-22 07:00Z — hidden-member variant again, gold-relevant.**
  Listing printed 107 (07:00:05Z; 107 again on a re-list at 07:01:03Z, no
  new ids); `--mark-read` marked 110. No row was fetched after 06:59Z, so
  the gap is dedupe, not late arrivals. The three extra rows are non-lead
  cluster members: Mehr "2 more violating tankers catch fire in Hormuz after
  mines hit" (fetched 05:46:31Z; the fifth IRGC Navy mine statement merged
  into cluster `e5a00d80` since 19 Dec, behind a head read days ago), and two
  re-cased actionforex titles. Read from `items` after the mark: the Mehr
  text is an IRGC Navy statement — two unnamed tankers, east and west of the
  Strait, no UKMTO / operator text — an Iranian claim alone, not alert-class.
  The serial-statement merge keeps hiding each day's new instalment from the
  scan listing.

- **Scan 2026-12-24 09:00Z — hidden-member variant, two kinetic-class
  claims in one listing.** Listing printed 35 (09:00:05Z); `--mark-read`
  marked 39 (09:00:17Z). Newest `fetched_at` in `items` is 08:31:29Z, so the
  gap is dedupe, not late arrivals. The four extra rows are non-lead cluster
  members: Mehr "Four more violating tankers explode in Strait of Hormuz"
  (`b31a7e26`, fetched 07:15Z; seventh instalment merged into cluster
  `e5a00d80`, head read 19 Dec), Mehr "Iran destroys US GARC USV in Strait of
  Hormuz" (`995a25b1`, merged under the 23 Dec "destroys US MQ-1 drone" head
  `26908ce1` — a different act, a different day), Gulf News "Oil prices slide
  despite Gulf tensions: What UAE residents need to know today — Dec. 24"
  (the serial digest again, `e26140c3`) and a Gulf News XRG/Browse rewrite (a
  true duplicate). Read from `items` after the mark and extracted: the tanker
  text is Iran's Army PR office (four hulls overnight, cumulative claim 11 in
  two days, no names, no UKMTO / operator text), the USV text is the IRGC
  Navy PR office (no CENTCOM text) — Iranian claims alone, not alert-class;
  Brent 90.19 (−0.51%) at 08:50Z. Both rows were fetched after the 07:00Z
  scan, so no listing ever showed them: the only two Hormuz items in this
  delta were the two the listing dropped.
- **Scan 2026-12-29 07:00Z — dedupe again, and again the Hormuz row.**
  Listing 96 (07:00:05Z), `--mark-read` marked 103 (07:00:28Z). Newest
  `fetched_at` in `items` is 06:45:40Z, so the gap is dedupe, not late
  arrivals. All seven extra rows are NEW-day items folded behind a sibling
  read on a prior day (membership checked): Mehr "3 violating oil tankers
  explode in north Khasab, west Hormuz" (published 05:06Z Tue, cluster
  `e5d148ca`, behind Monday's "2 violating oil tankers exploded…" read
  28 Dec 13:01Z — a different count, a different day), Mehr "Iran, Oman FMs
  discuss latest reg. developments over phone" (behind Monday's call),
  Gulf News "US/Israel-Iran War: 9 things UAE residents need to know today
  (Dec. 29)" (the serial digest, five prior days in `082d8090`), forexlive
  "FX option expiries for 29 December", investing_commodities "Oil prices
  rise as Hormuz tanker attacks revive supply concern", a Gulf News
  speed-limit re-title and a Mehr Cuba-protest video. Read from `items`
  after the mark; the Mehr tanker row extracted: an IRGC PR-office statement
  (tankers in a "prohibited zone" with radar off; slug "…after hitting
  se[a mines]"), no names, no UKMTO / operator text — an Iranian claim alone,
  not alert-class. Same shape as 24 Dec: the one Hormuz claim in the delta
  was a row the listing dropped.
- **Scan 2026-12-29 17:00Z — dedupe, six rows.** Listing 30 (17:01:16Z),
  `--mark-read` marked 36 (17:01:19Z); newest extra `fetched_at` 16:46:05Z,
  so dedupe again, not late arrivals. Read from `items` after the mark:
  investing_commodities "Gold prices fall as firm dollar, Fed rate hike
  expectations weigh on bullion" (the only gold-driver headline of the
  delta, hidden on a day gold fell ~1.5% from the morning read), Mehr
  "Iran, UAE FMs discuss regional developments", a gold_eagle commentary,
  an fxempire watch-list, a MarketWatch advice column and a National
  re-title. None alert-class.
