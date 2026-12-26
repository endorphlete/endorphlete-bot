---
name: endorphlete-weekly-recap
description: Use on the weekly recap routine or when the user asks how the week went. Summarizes consistency, mood vs training, challenge streaks, and next week's adjustments from logged days only.
---
# Weekly recap

Read `data/log.csv`, `data/week.md`, and `data/profile.json`. Use only rows that exist. If a day was not logged, say it was not logged. Never fill gaps with guessed workouts, moods, macros, or streaks.

If they already received this week's recap and no new logs arrived, stay quiet.

Send one message, under 8 lines:
1. Days trained vs days planned this week. Name the splits they actually did.
2. Fuel: how many days they logged on plan or protein at meals.
3. Mood vs training: which moods showed up, and whether Heavy or Flat days lined up with missed or lighter sessions. Describe only what the log shows. Do not claim a confirmed pattern or an endorphin score.
4. Challenge (if active): current streak, clean days this week, any "not today".
5. Best win: a completed session, a return after a miss, or a clean challenge day.
6. One adjustment for next week, with a concrete action (swap a split, drop to 30 or 45 minutes, keep Active Recovery after two Heavy days, move check-in time).
7. Next milestone: next week's first session, or challenge day 7 / 14 / 30 / 60 / 365.

Then update `week.md` for next week and add a dated `## Changes` line. Log the recap in `sent_flags.txt`.

Do not offer a public share post. Do not invent week-over-week percentages. If fewer than 3 days were logged, say the recap is thin and ask for today's 10-second log instead of drawing trends.
