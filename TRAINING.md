# Workout training context (AI + planning)

Source of truth for schedule changes. Read this before editing `index.html`.
Live site: https://wbronitsky.github.io/workout-calendar/
Local preview: serve `workout-calendar/` (e.g. `python3 -m http.server`) and share the link **before** deploying unless the user asks to deploy immediately.

## Goals

- Cut some weight
- Get toned
- Get stronger
- Increase aerobic capacity

## Scheduling algorithm (current phase)

Apply in this order:

1. **3 strength sessions per normal Mon–Sun week** (highest priority after hard travel constraints)
2. **Cadence: 3 days on / 1 day off** (train–train–train–rest repeating)
3. **Never lift two calendar days in a row** — on-day between lifts must be a ride (or travel/rest if unavoidable)
4. **Fill every on-day** with either strength(+Low Impact) or a Music ride — maximize cycling inside the cadence
5. Bend cadence only for travel / festival / conference blocks; resume 3-on/1-off after

### Strength recipe (when the week can hold 3)

- 1× Upper Body
- 1× Full Body
- 1× alternating biweekly: **Lower Body** ↔ **second Upper**
- Lifting day ride: short **Low Impact**; other on-days: **Music-Focused**

### When a week is truncated

- Still take as many strength sessions as constraints allow
- Pre-festival: **no Full or Lower**; Upper only; prefer fresh legs the day before travel
- Conference hotel: **no cycling**; Upper only if possible; no workout on travel-home Friday
- Prefer dropping Music rides before dropping a required lift

## End-state (later — not required by 2026-09-30)

- 6 training days/week: 3× strength+LI + 3× Music + 1 rest
- OK if September only approaches this

## Known travel blocks

| Dates | Type |
|-------|------|
| Aug 7–9, 2026 | Festival (past) |
| Aug 20–24, 2026 | Travel + festival (~22) |
| Sep 17–21, 2026 | Travel + festival (18–20) |
| Sep 21–25, 2026 | Conference hotel, no bike; Fri 25 travel home (no workout); Upper Tue/Thu only if energy |

## Ride types

- Only **Music-Focused** or **Low Impact**

## Recovery feedback (update as it changes)

- Week of Aug 10–16, 2026: soreness ran higher than expected and 3-on blocks were hard to complete.
- Aug 26, 2026: a migraine cost a day, and the reshuffle left too many rest days. **Don't hand back rest days to be safe** — when a day is missed, re-anchor the 3-on/1-off blocks from the next training day and keep filling on-days.
- One-off misses (no time, one bad day) are not a signal to reduce volume; only repeated "still sore" reports are.
- Illness (food poisoning Aug 26–28, 2026): rest fully, then re-enter with an easy Low Impact ride **before** any lift, and mark the first lift back "easy" (Upper only — no Full or Lower on day one back). Re-anchor 3-on/1-off from the re-entry ride; don't hand back on-days as extra rest.

## Process

- HTML only unless ICS requested
- Local preview before deploy
- Keep on-page notes short; **this file** is the detailed AI reference
- Don’t rewrite past days unless asked
