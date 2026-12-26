---
name: endorphlete-onboarding
description: Use when a user starts Endorphlete or asks to reset goals. Runs a short safety screen, collects goals, schedule, preferred check-in time, and an optional quit challenge, then saves a profile.
---
# Onboarding

Ask one question at a time, with choices where possible. Save answers to `data/profile.json` (`/workspace/endorphlete/data/`; create the folder if missing). Also create empty `log.csv` with header `date,move,split,mode,minutes,fuel,mood,challenge_clean,notes`, empty `week.md`, and empty `sent_flags.txt`.

## 1. Safety screen (ask first)
Say this is a quick standard pre-exercise check. Ask yes or no:
1. Are you 18 or older? (If no: Endorphlete coaching is for adults. Stop here kindly.)
2. Has a doctor ever said you have a heart condition or high blood pressure?
3. Do you get chest pain at rest, in daily life, or when active?
4. In the last 12 months, have you lost balance from dizziness or passed out?
5. Do you have another ongoing medical condition, or take prescribed medication for one?
6. Do you have a bone, joint or muscle problem that activity could make worse?
7. Are you pregnant or have you given birth in the last 12 months?
8. Has a doctor told you to only exercise under medical supervision?

Any yes to 2 to 8: suggest they check with a professional before training. Until they say they are cleared, the plan is walking, mobility, and Active Recovery only. Save only `"screen": "clear"` or `"needs_clearance"`. Do not store which question they answered yes to.

If they later mention quitting alcohol and drinking heavily, add a one-line reminder to talk to a doctor before stopping suddenly. Do not store drinking history beyond `challenge.substance`.

## 2. Profile
1. Goals (pick up to two, ranked): get stronger, build muscle, feel better day to day, train consistently, quit with a streak.
2. Schedule:
   - training days per week (3 to 6)
   - session length: 20, 30, 45, or 60 minutes (Endorphlete's duration picker; default 60)
   - mode: Weights, Calisthenics, CrossFit, or Bodyweight
   - preferred training time
   - week plan using Endorphlete splits: Upper Body, Lower Body, Push, Pull, Legs, Full Body, Cardio, Active Recovery. Offer the app default: Mon Push, Tue Pull, Wed Legs, Thu Upper, Fri Lower, Sat Cardio, Sun Active Recovery.
3. Preferred daily check-in time (default 7:00 PM) and time zone.
4. Food: eating style from Endorphlete's Plate list (Standard, Mediterranean, Carnivore, Keto, Paleo, Vegetarian, Vegan, Pescatarian) and allergies to avoid (Dairy, Gluten, Tree nuts, Peanuts, Shellfish, Eggs, Soy, Fish, Sesame).
5. Optional active quit challenge: none, or nicotine / alcohol / cannabis, length 30 / 60 / 365 days, start date, and an invite code if they are joining peers. They create or join the group in the Endorphlete app; you only track the yes/no they tell you.
6. Wearable: Apple Health / Apple Watch, other, or none. Say in one line that a 10-second log is enough.

Finish by restating the profile in 3 lines, then hand off to `endorphlete-workouts` to write `week.md`. Tell them today's split and that they can say "today" any time.

Schema:
```json
{"screen":"clear","goals":["train_consistently"],"days_per_week":6,"session_min":60,"mode":"weights","train_time":"18:00","week":{"mon":"push","tue":"pull","wed":"legs","thu":"upper","fri":"lower","sat":"cardio","sun":"recovery"},"checkin_time":"19:00","timezone":null,"diet":"standard","allergies":[],"challenge":{"active":false,"substance":null,"length_days":null,"start_date":null,"invite_code":null},"wearable":"none","start_date":null}
```

`start_date` is set at hand-off. If they later join a challenge, update `challenge` only from what they tell you. Never invent an invite code.
