---
id: 199
title: The 900s brief timeout cuts the run between the state rewrite and delivery on 4 of the last 10 days - the blind retry re-runs the whole brief and only a memory note stops it duplicating predictions and the Telegram summary
status: open
opened: 2026-10-12
owner: unassigned
closed:
---

## Problem

`config/settings.yaml` sets `runs.timeouts_seconds.brief: 900`. A normal
brief at `--effort xhigh` takes 12-15 minutes end to end (context load,
micro-retro scoring, 2-3 extracts, report, stance, predictions, wakeups,
Telegram, mark-read, commit), so the first attempt is killed at 15:00 on
roughly every other day - always late, after the report and most state files
are on disk but before the Persian summary is sent, the inbox is marked read
and the commit lands.

`jamasp/runner.py#run` (lines 156-160) then retries immediately with the
identical command. The retry has no idea it is a retry: nothing in the prompt,
environment or working tree tells it the report already exists. The only
thing that currently stops it re-scoring yesterday's predictions, re-adding
today's claims, appending the lessons bullets a second time and sending a
second Telegram brief is the agent's own memory note
(`brief-retry-resume.md`, written after the 8 Oct recurrence), which depends
on the model reading `git status` first and recognising the pattern.

## Why it matters

- Each cut-off burns a second agent run from `max_agent_runs_per_day: 20`
  and 3-7 extra minutes; four cut-offs in ten days is ~4 runs/week of budget
  spent on re-reading state that was already written.
- The resume path is a memory note, not code. A brief that starts from the
  skill text alone (new host, memory dir lost, a model that skips the
  `git status` check) would duplicate predictions in `state/predictions.jsonl`
  (poisoning the retro scorecard), double the lessons bullets, and send the
  desk two briefs with different numbers. The 10 Oct recurrence already
  showed the step order varies between attempts (that one was cut BEFORE the
  stance rewrite), so a naive "report exists => skip to delivery" check is
  not sufficient either.
- The kill lands inside the window where state is half-written: on 12 Oct
  the stance and lessons were modified at 03:44:14Z and the process was
  killed at ~03:44:37Z. A kill 20 seconds earlier would have left a
  truncated `state/stance.md` for the retry to read as yesterday's view.
- The alert channel never sees it: the retry succeeds, so `agent_runs` gets
  one `ok` row and no notice. The pattern is invisible unless someone
  compares `finished_at - started_at` against the timeout.

## Evidence

`agent_runs` brief rows (started -> finished; cap 900s; a total over ~15:00
means the first attempt timed out and the retry finished the run):

| date | run id | started | finished | total | cut? |
|---|---|---|---|---|---|
| 2 Oct | 632 | 03:30:01Z | 03:42:24Z | 12:23 | no |
| 3 Oct | 643 | 03:30:00Z | 03:42:53Z | 12:53 | no |
| 4 Oct | 652 | 03:30:00Z | 03:51:34Z | 21:34 | **yes** |
| 5 Oct | 662 | 03:30:01Z | 03:41:54Z | 11:53 | no |
| 7 Oct | 680 | 03:30:01Z | 03:44:02Z | 14:01 | no |
| 8 Oct | 689 | 03:30:01Z | 03:47:38Z | 17:37 | **yes** (memory note written) |
| 9 Oct | 698 | 03:30:02Z | 03:44:25Z | 14:23 | no |
| 10 Oct | 707 | 03:30:02Z | 03:52:02Z | 22:00 | **yes** (cut before the stance rewrite) |
| 11 Oct | 716 | 03:30:01Z | 03:45:00Z | 14:59 | no - finished with ~1s to spare |
| 12 Oct | 727 | 03:29:37Z | ~03:48Z | ~18:30 | **yes** (this run; cut after stance+lessons, before notify) |
| 17 Oct | 775 | 03:30:00Z | ~03:50Z | ~20:00 | **yes** (cut at 03:45:00Z, 30s after the stance/report rewrite, before notify) |

12 Oct detail, checked in the same sitting: `ps -eo pid,etimes,cmd` at
03:45:17Z showed `jamasp run brief` at etimes 940 and the retry `claude -p`
at etimes 40; `reports/2026/10/2026-10-12-brief.md` mtime 03:42:xx,
`state/stance.md` and `state/lessons-inbox.md` mtime 03:44:14Z,
`state/predictions.jsonl` 03:38:42Z (five scorings + three new claims
present); `notify_log` max id 312 (Sunday's retro), 73 unread items, nothing
committed. The retry did only notify -> mark-read -> commit (notify_log 313,
commit 0a00129). The first attempt's stance header also carried the wrong
run number (#717 for max(agent_runs.id)+1 = 727) - a side effect of the
header being written under time pressure.

17 Oct detail (Sat brief, checked in the retry): `ps` at 03:46Z showed `jamasp run brief` at etimes 965 and the retry `claude -p` at etimes 64; report + `state/stance.md` mtime 03:44:30Z, lessons/calendar/watchlist 03:44:04Z, predictions 03:44:06Z (five scorings + three claims present, wakeup #75 booked); `notify_log` max id 325 (the 16 Oct brief), 63 unread, nothing committed. The retry did only todo-append -> notify -> mark-read -> commit. Fifth cut in sixteen days; the first attempt reached the end of step 4 with ~30s left - the cap is short by roughly 3-5 minutes on a heavy news day, not by a step.

The 6 Oct row (671, `failed`, 9:41) is the usage-limit failure of todo-198,
not a timeout. Scans (300s cap) and deepdives (900s) show no comparable
pattern in the same window; the retro cap is already 1200s.

Not checked: whether `jamasp run` writes the attempt's stdout tail anywhere
the retry could read (todo-007 says it does not).

## Fix

1. Raise `runs.timeouts_seconds.brief` to 1200 (the retro's value): the
   observed p90 is ~15:00 and the slowest clean run 14:59, so 1200 gives the
   first attempt the headroom to finish and leaves the retry for real
   failures. Cheap, one line, do this first.
2. Make the retry self-aware: in `runner.py#run`, when the first attempt
   ends `timeout` (not `failed`), set an environment variable or append a
   line to the prompt for the retry (`JAMASP_RETRY_AFTER_TIMEOUT=1`, or
   `/brief --resume`) and teach the `brief`/`scan`/`deepdive` skills a
   "resume" preamble that codifies what `brief-retry-resume.md` says:
   check `git status`, the report mtime, the stance header date, the
   `predictions.jsonl` tail, `notify_log` max row and the unread count, then
   do only the missing steps. The memory note then becomes documentation,
   not the safety net.
3. Record the attempt count on the run row (`agent_runs.attempts`, or a
   status `ok-after-timeout`) so the watchdog / retro can count cut-offs
   instead of inferring them from durations.
4. Optional: have the brief skill move the Telegram send before the stance
   rewrite (report -> predictions -> notify -> stance -> mark-read ->
   commit) so a kill in the state phase never costs the desk its summary.
   Only worth doing if (1) does not remove the cut-offs.

## Done when

- Two consecutive weeks of brief rows with `finished_at - started_at` under
  the configured cap and no retry (check via (3), or by the durations
  table above until (3) lands).
- A forced timeout (set the cap to 60s for one run on a dev host) produces a
  retry that sends exactly one Telegram message, adds no duplicate
  prediction ids and appends no duplicate lessons bullet - verified by
  `notify_log`, `predictions.jsonl` and `lessons-inbox.md` diffs.
- Or abandoned with a reason: if the brief is instead split into smaller
  runs or the effort level is lowered so that 900s is comfortably enough,
  record that here.

## Related

- `jamasp/runner.py` lines 88-126 (`_execute_once`, SIGKILL on timeout) and
  156-160 (blind immediate retry).
- `config/settings.yaml` `runs.timeouts_seconds`.
- Memory note `brief-retry-resume.md` (8 Oct, updated 10 Oct) - the
  current, model-side safety net this item should make redundant.
- todo-007 (run failure alerts cannot say why - output capture), todo-198
  (usage-limit failures - the other reason a retry is wasted), todo-013
  (a failed weekly run is never noticed).
- Brief commits that were retries: 0a00129 (12 Oct), 10 Oct and 8 Oct
  brief commits (`git log --format='%ci %s' -- reports/2026/10/`).

## Update 2026-10-18 (retro)

Two more this week, 2 of 7 briefs: Mon 12 Oct (`agent_runs` 727,
03:30:01Z → 03:49:07Z, 1146 s total; the Telegram summary landed 03:47:14Z,
i.e. from the retry) and Sat 17 Oct (775, 03:30:01Z → 03:47:52Z, 1071 s;
summary 03:47:29Z). Both `status: ok` — the runner records the retry's
exit, so the cap breach is invisible in the status column and only the
duration shows it. The other five briefs ran 599–888 s; the 13 Oct brief
at 888 s had 12 s of margin. Memory note `brief-retry-resume.md` still the
only duplicate-prevention. 6 of the last 17 brief days now.

## Update 2026-10-22 (brief)

Another one. Thu 22 Oct: the first attempt (started 03:30:01Z) wrote the
full report, scored `0a646c8b` / `55f22cae`, added `0575b2c0` / `ddf6e395`,
appended two lessons and amended calendar/watchlist — then was killed
before the stance rewrite, the Telegram summary and the commit. The retry
started 03:45:07Z and finished only the missing steps via the
`brief-retry-resume.md` memory rule (no duplicate predictions, no duplicate
Telegram). Same shape as 12 and 17 Oct: everything expensive done, the
cheap tail lost to the cap.

## Update 2026-10-23 (brief)

Second consecutive day. Fri 23 Oct: the first attempt (started ~03:30Z)
wrote the full report (03:41Z file mtime), scored `7ea8a0de`, added
`e7b83ef8`, appended one lesson, rewrote the stance and amended
calendar/watchlist — then was killed before the Telegram summary, the
mark-read and the commit. The retry started 03:45Z and finished only the
tail via `brief-retry-resume.md`. Shape identical to 12, 17 and 22 Oct:
all the expensive work survived, the cheap delivery tail was lost. The
stance rewrite now survives too (it did not on 22 Oct), so the cap is
landing ~1 min later each day as the retry-resume path gets cheaper —
7 of the last 18 brief days.

## Update 2026-10-25 (retro)

Weekly tally: 2 of 7 briefs over the cap this week — Thu 22 (`agent_runs`
821, 03:30:01Z → 03:49:06Z, 1145 s) and Fri 23 (830, 03:30:01Z →
03:47:56Z, 1075 s), both already logged above by the briefs themselves,
both rescued by the retry via the resume rule with no duplicate state. The
other five ran 618–781 s. 7 of the last 20 brief days. The resume rule is
holding, but the pattern is now "the day after a big session" (Thu after
the 2σ Wednesday-night headline, Fri after the 2σ Thursday), i.e. the days
the desk most needs the summary on time.

**Recurrence 2026-10-28 13:00Z (scan variant):** after the OAuth-expiry outage (Tue 12:02Z → Wed 11:00Z, nine runs failed incl. the Wed brief) the 13:00Z scan faced a 506-item / 26-hour delta. The first attempt scored `3f88c2b5` and `ddf6e395` at 13:04:47Z and was cut at the scan cap (~300s) before mark-read/commit; the retry (13:05:02Z) had to close out without verifying the Ras Tanura Saudi-confirmation class. Proposal: when the previous N runs failed, `jamasp run` should grant the first successful run the brief timeout, or the scan skill should cap its read to the last 2h of items and defer the backlog to the next brief.

## Update 2026-11-01 (retro)

Six briefs 26 Oct–1 Nov all finished under the 900s cap: 854 / 813 / 667 / 684 / 819 / 542 s (Mon–Sun, no Wed — the 28 Oct brief failed on auth, not on time; todo-204). 7 of the last 26 brief days over the cap, none this week. The 28 Oct 13:00Z scan-variant recurrence (506-item delta cut at the scan cap) stands as logged above.

## Update 2026-11-08 (retro)

Seven briefs 2–8 Nov all under the cap: 761 / 833 / ~763 (4 Nov — no ledger row, OOM-killed after its commit, todo-205) / 644 / 817 / 688 / 582 s — the second clean week. **Deepdive variant:** #77 (NFP, 6 Nov) has one `agent_runs` row of 1377 s from 14:15:01Z with status ok, while the deepdive's own report text says "run started 14:30Z (dispatcher +15 vs the 14:15Z slot)" and its single commit is 14:37:26Z — the shape of a first attempt cut at the 900 s deepdive cap having produced nothing visible, and the retry doing the work in ~7 min. Cause of the first attempt's 15 silent minutes unknown (journal unreadable from the run user). One Telegram note (notify_log 404, 14:36:43Z), no duplicate.

**Recurrence 2026-11-09 (brief):** the first attempt (03:30Z start) wrote the report, scored 6 and recorded 6 predictions (03:40Z), rewrote stance/watchlist, and sent the Telegram summary (notify_log 410, 03:44:59Z, ok) — then was cut before `inbox --mark-read` and the commit. The retry found the report uncommitted and 80 unread (76 at first start + 4 ingested since, all already covered), and closed out in ~1 min with no duplicate notify or prediction. Delivery survived this time; only the two-step tail was lost. 8 of the last 34 brief days over the cap; first since 23 Oct.

**Recurrence 2026-11-16 (brief, Monday):** the first attempt (03:30Z start) wrote the report, scored 7 predictions and rewrote stance/watchlist/calendar — then was cut at the 900 s cap BEFORE recording the 7 successor predictions, the Telegram summary, `inbox --mark-read` and the commit. The retry (03:45Z) found the report uncommitted, no notify_log row for the day and 80 unread, and finished the four missing steps (notify 03:48:05Z, 7 predictions recorded 03:49:08–03:49:12Z, mark-read, commit 03:49:29Z) in ~4.5 min. Worse than 9 Nov: delivery itself was lost to the cap this time, not just the two-step tail. Monday briefs carry the heaviest load (Monday prune + six class-negative scorings + six successors + reopen band + time-late check); the delivery steps should move ahead of the successor-prediction block in the skill, or the brief cap should be raised for Mondays.

**Recurrence 2026-12-01 (scan variant, 15:00Z — first run after the todo-204 outage):** the first attempt (15:00:02Z start) read a 2,702-item six-day delta, sent the desk alert (notify_log 607, 15:03:49Z, ok), registered `dc12a875` (15:03:51Z), booked catch-up deepdive #85 and rewrote the stance — then was cut at ~300 s, before `inbox --mark-read` and the commit. The retry (`claude -p` started ~15:05:03Z under the same `jamasp run scan`) found the stance uncommitted with its own 15:00Z scan marker, one alert row and nothing published after 14:57Z, and closed out in under a minute (2,927 marked read, commit `6d987c3` at 15:05:56Z) with no duplicate alert or prediction. Second scan-variant recurrence after 28 Oct 13:00Z; both were oversized deltas. An alert-path scan after an outage does not fit the scan cap — the mark-read + commit tail should run before the stance rewrite, or the cap should scale with the unread count.
