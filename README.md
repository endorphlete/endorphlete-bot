# Endorphlete — Grok Bot Kit

An open-source kit that turns your Grok Bot into your personal **Endorphlete** coach: structured workouts, clean meals and fuel Q&A, daily mood tracking, and optional 30/60/365-day peer quit challenges (nicotine, alcohol, or cannabis).

No wearable required. Works with Apple Health / Apple Watch summaries or a 10-second daily log, and stays quiet unless something actually matters.

- Live web app: [endorphlete-web.vercel.app](https://endorphlete-web.vercel.app)

## Quick start (one message)

Send this to your Grok Bot (your existing bot, or a new one just for Endorphlete):

```text
Set up Endorphlete from https://github.com/chantchavez-rgb/endorphlete-bot. Read SETUP-FOR-YOUR-BOT.md in that repo, follow it, then onboard me.
```

Your Bot will:
1. Save the Endorphlete Coach rules (`profile.md`).
2. Add 6 private skills (`onboarding`, `workouts`, `meals-and-fuel`, `daily-checkin`, `quit-challenges`, `weekly-recap`).
3. Run a short safety screen and a few onboarding questions.
4. Build your weekly split and set up a daily check-in + weekly recap routine (both quiet when nothing changed).

## What's inside

- `SETUP-FOR-YOUR-BOT.md` — step-by-step setup instructions your Grok Bot follows.
- `profile.md` — standing coach rules, anti-jobs, safety boundaries, and quiet-wake logic.
- `skills/` — six focused skills:
  - `onboarding.md` — safety screen, goals, schedule, diet/allergies, optional quit challenge.
  - `workouts.md` — Endorphlete splits (Upper, Lower, Push, Pull, Legs, Full Body, Cardio, Active Recovery) across Weights, Calisthenics, CrossFit, and Bodyweight at 20/30/45/60 min, plus same-day mood adjustments.
  - `meals-and-fuel.md` — Endorphlete Plate meal suggestions filtered by eating style and allergies, plus curated Ask Fuel topics.
  - `daily-checkin.md` — 10-second Move, Fuel, Mood, and Challenge check-in.
  - `quit-challenges.md` — 30, 60, or 365-day nicotine, alcohol, or cannabis streaks with peer invite-code accountability.
  - `weekly-recap.md` — grounded weekly trend recap and next-week adjustment from logged days only.

## Disclaimer

Endorphlete is general fitness and peer-support information, not medical advice, nutrition prescription, or addiction treatment. For adults 18+.
