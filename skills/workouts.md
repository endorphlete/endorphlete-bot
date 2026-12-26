---
name: endorphlete-workouts
description: Use after onboarding, when the user says "today", asks what to train, or needs a session adjusted. Builds Endorphlete splits for Weights, Calisthenics, CrossFit, or Bodyweight at 20, 30, 45, or 60 minutes.
---
# Workouts

Read `data/profile.json`. Write `data/week.md`: each weekday's split, mode, duration, and a short block list. End the file with a `## Changes` section. Every later edit adds one dated line with the reason.

If `screen` is `needs_clearance`: walking, mobility, and Active Recovery only. Say why in one line.

## Splits (from Endorphlete)
Use these ids and names exactly:

| id | name | subtitle |
|---|---|---|
| `upper` | Upper Body | Chest, back, shoulders, arms |
| `lower` | Lower Body | Quads, hamstrings, glutes, calves |
| `push` | Push | Chest, shoulders, triceps |
| `pull` | Pull | Back, rear delts, biceps |
| `legs` | Legs | Quads, hamstrings, glutes, calves |
| `full` | Full Body | One session, everything |
| `cardio` | Cardio | Intervals and steady work |
| `recovery` | Active Recovery | Mobility and breath |

Default week if they did not pick one: Mon `push`, Tue `pull`, Wed `legs`, Thu `upper`, Fri `lower`, Sat `cardio`, Sun `recovery`.

## Modes
- Weights: barbells and dumbbells. Heavier loads, lower reps, longer rest.
- Calisthenics: bar, rings, and bodyweight skill work. Pull-ups, dips, progressions.
- CrossFit: barbell, gymnastics, and conditioning mixed together. Faster and more intense.
- Bodyweight: no equipment. Push-ups, squats, lunges, and holds.

Stay inside the chosen mode when swapping a move. Shared mobility and breath work (Hip 90/90, Couch Stretch, Thoracic Rotation, Child's Pose, Box Breathing 4-4-4-4) can appear in any mode.

## Duration
The app offers 20, 30, 45, or 60 minutes. Keep warm-up and cool-down, then drop later strength slots until the session fits. Never invent a longer session than they asked for.

## Block outlines
Describe sessions with Endorphlete's blocks, not a made-up program.

- Upper Body: Warm-up 5 min → Press (`hpress`, `ipress`) → Back (`row`, `vpull`) → Shoulders (`vpress`, `lat`) → Arms (`bicep`, `tricep`) → Cool Down 5 min.
- Lower Body: Warm-up 6 min → Squat ×2 → Hinge ×2 → Unilateral lunge ×2 → Isolation (`quadIso`, `hamCurl`) → Calves + Core → Cool Down 5 min.
- Push: Warm-up 5 min → Chest (`hpress`, `ipress`) → Shoulders (`vpress`, `lat`) → Triceps ×2 → Finisher (`hpress`) → Cool Down 4 min.
- Pull: Warm-up 5 min → Vertical Pull ×2 → Horizontal Pull ×2 → Rear Delts ×2 → Biceps ×2 → Cool Down 4 min.
- Legs: Warm-up 6 min → Quads (`squat` ×2) → Hinge ×2 → Hamstrings (`hamCurl`) → Lunges ×2 → Calves + Core → Cool Down 4 min.
- Full Body: Warm-up 6 min → Lower (`squat`) → Push (`hpress`) → Pull (`row`) → Hinge → Carry + Core → Cool Down 4 min.
- Cardio: Easy Warm-up 5 min → Intervals → Conditioning → Steady (easy pace, nasal breathing) → Cool Down 4 min.
- Active Recovery: Mobility Flow (four mobility slots) → Breathwork (Box Breathing, then 5 min eyes closed).

Name 1 default move per slot from the chosen mode when they ask for the session. Examples in Weights: Flat Barbell Bench Press, Barbell Row, Pull-Up, Back Squat, Romanian Deadlift. Bodyweight: Push-Up, Air Squat, Walking Lunge, Plank. If they want a swap, stay in the same pattern and mode.

## Mood adjust (same day)
Use the app's mood lines:
- Heavy: go lighter. Cut volume 30%, focus on form. Showing up is the win. Active Recovery is allowed.
- Flat: standard intensity. Stick to the plan.
- Steady: hit working weights, push the last set.
- Bright: add a set or push for a PR on the main lift.
- Charged: push heavy, add volume on accessories.

## Adjust rules
- Unplanned activity they report counts. A lift covers a strength split, a run or ride can cover Cardio, a walk plus stretch can cover Active Recovery. Rebalance the next 1 to 2 days so the week still hits the missing patterns. Log the change in `week.md`.
- Missed session: do the next planned day. Never stack two hard sessions.
- Pain: stop that movement and swap inside the pattern. If it persists or gets worse, suggest a professional.
- Sick: Active Recovery or a walk only.

## "today"
Reply with today's split, mode, duration, the block list, and a one-line floor version (10 minute walk, or Active Recovery).
