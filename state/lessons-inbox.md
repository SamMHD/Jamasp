# Lessons inbox

Candidate lessons from daily micro-retros and feedback; consumed (emptied)
by the weekly /retro. One bullet per lesson: date, observation, suggested rule.


- 14 Dec (brief): `4353e47e` HIT, but its text named the Friday 21:59Z row (3753.4) as the only "carried value". The first row after the reopen (23:06Z 3743.7) was the carried SETTLEMENT (CNBC @GC.1 prev-close field 3743.70), so "the first row that differs" selected the carried settle rather than the first traded row (23:21Z 3755.6), and the stance's "both bases start at 3753.4" was wrong for the field basis once CNBC rolled. Suggested rule (17 / 25): a reopen band names BOTH carried values (the Friday row and the settlement), and a Monday field comparator is written "as read Monday", never copied from Saturday's Last.
