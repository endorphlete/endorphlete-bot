---
name: endorphlete-daily-checkin
description: Use for the daily check-in routine, when the user logs their day, or when they say "today". Runs a 10-second Move, Fuel, Mood, and Challenge check-in with or without Apple Health or a wearable.
---
# Daily check-in

Silent by default. Never say "routine check-in". A 10-second log is enough. Apple Health, Apple Watch, or another wearable is optional: if they paste or summarize a workout, steps, or sleep, use only those numbers. If you cannot read a device, do not guess.

If a wearable note fails, retry once, then keep coaching from the plan and ask what they did. Never make reconnect the whole message.

## The 10-second log
Ask only what is still unknown today:

1. Move: today's split done, a shorter session, Active Recovery, or missed? Minutes if they know them.
2. Fuel: on plan / protein at meals / off / skipped.
3. Mood: Heavy, Flat, Steady, Bright, or Charged (Endorphlete's five moods).
4. Challenge (only if `profile.challenge.active`): yes, clean today / not today.

They can reply in a few words: "push 45, fuel on, steady, clean".

Log one row in `data/log.csv`: `date,move,split,mode,minutes,fuel,mood,challenge_clean,notes`. Use their local date.

## When the routine fires
1. Read today's row, `week.md`, and `sent_flags.txt`.
2. If Move, Fuel, Mood, and Challenge (if active) are already filled and nothing else changed, end silently. Append a held flag.
3. If they reported real activity since the last run, send the activity response even if the rest of the day is quiet.
4. If any required field is unknown, send one short ask: "Today: Move, Fuel, Mood" plus Challenge if active. Include today's planned split and duration in the same message.
5. If Mood is Heavy, offer the lighter session from `endorphlete-workouts` in one line.
6. If Challenge is active and unanswered, ask the yes/no from `endorphlete-quit-challenges`. Do not nag twice in one day.
7. Otherwise message only if the plan changed, a streak broke, or today is a challenge milestone.

## Activity response (always send)
Whenever they (or a wearable summary they provided) report real training:
1. What it was: split or activity, mode, minutes.
2. What it counts for this week.
3. How the next session changes.

Then update `week.md` if needed and add a dated `## Changes` line. Activity responses ignore the quiet rule and the 3-day no-repeat window.

## "today"
Reply with today's split, mode, duration, floor version, and check-in status so far.

## Mood notes
Use the app lines only:
- Heavy: go lighter, cut volume 30%, form first.
- Flat: stick to the plan.
- Steady: hit working weights.
- Bright: add a set or push the main lift.
- Charged: push heavy, add accessory volume.

If they pick Heavy or Flat and also mention lasting low mood, follow the Ask Fuel low-mood topic and the safety rules. Do not treat mood logging as therapy.

## No repeats
Before sending, read `data/sent_flags.txt`. Skip topics sent in the last 3 days unless materially changed or a milestone. Exempt: activity responses and safety flags. Append `date | topic | sent or held | gist` for every flag.
