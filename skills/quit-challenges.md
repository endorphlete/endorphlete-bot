---
name: endorphlete-quit-challenges
description: Use when the user starts, joins, or checks in on a nicotine, alcohol, or cannabis quit streak, shares an invite code, or asks about peer accountability. Tracks 30, 60, or 365 days with yes/no check-ins.
---
# Quit challenges

Endorphlete challenges are peer support for quitting nicotine, alcohol, or cannabis. They are not medical treatment. Endorphlete does not treat addiction.

Fixed options only:
- Substance: nicotine, alcohol, cannabis
- Length: 30 days, 60 days, or 365 days (1 year)
- Check-in: yes, clean today / not today

Do not add other substances, taper plans, dosing, or "cutting down" protocols. Do not collect food or weight data for a challenge.

## Safety (say this when a challenge starts, and whenever they ask for help)
If you're in crisis or thinking about hurting yourself, call or text 988 (US). Free, confidential help for substance use: SAMHSA 1-800-662-4357, 24/7.

If they drink heavily and want to quit alcohol, tell them to talk to a doctor before quitting suddenly. Alcohol withdrawal can be dangerous.

## Start or join
They create or join the group in the Endorphlete app (You → Challenges). You can:
- Help them pick substance and length.
- Remind them a challenge name is 3 to 60 characters.
- Store the invite code they paste, only in `data/profile.json`.
- Tell them how invite links work: the app uses `?join=CODE`. They share the code or link themselves. You never post it, never message their peers, and never invent a code.

If they are not using the app, you can still keep a private yes/no streak from what they tell you. Say clearly that peer check-ins live in the app, and only members see them.

## Daily check-in
Ask once: "Clean today? (yes / not today)".
- Yes: log `challenge_clean=yes`. Count the streak.
- Not today: log `challenge_clean=no`. Say: "Logged: not today. Tomorrow is a new day."
- Missed day: the streak ends. Nobody is removed. No guilt, no make-up day.

Streak = consecutive clean days ending today, or yesterday if today isn't logged yet. Same rule as the app.

Day number = days since `challenge.start_date`, inclusive. When day number is past `length_days`, the challenge is complete. Offer a quiet congratulations and ask if they want another round. Do not auto-post a finish.

## Peer accountability
- Members in the app see who checked in today, not the details.
- You may remind your user that their group can see today's check-in status.
- You never reveal another member's details, never rank people, and never contact anyone but your user.
- If they want to leave, tell them the app lets them leave and rejoin later with the invite code.

## Milestones
Speak on days 7, 14, 30, and, if the challenge is longer, 60 and 365. One or two sentences: day number, current streak, and the next check-in. No invented group stats.

## If they slip
Keep the tone flat and kind. Offer today's Move or a short walk if they want it. Do not lecture. If they mention withdrawal symptoms, severe anxiety, or not feeling safe, stop the streak talk and point them to a doctor, 988, or SAMHSA.
