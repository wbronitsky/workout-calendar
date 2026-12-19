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

**Consistency plan, effective Mon Dec 14, 2026 (filled through Sun Feb 28, 2027):**

- **Mon / Fri — Trainer session, ~3pm.** Strenuous (~90 min). Non-negotiable anchors.
- **Wed — Solo lift, ~9:30am.** Moderate, 40–45 min — not trainer intensity.
- **Tue / Thu — Easy ride, ~9:30am**, ~30 min. Recovery between lifting days; keep Thu light before Fri trainer.
- **Sat — Ride, ~9:30am.** **Sun — Rest, or backup ride if Sat was missed.**
- Weekly target: 5 of 6 sessions. Never miss twice in a row. On a bad day, scale intensity rather than skip (20 min ride still counts).
- Workouts are tracked here only — not on his calendar.

### Previous phase

**Fixed gym schedule, effective Fri Sep 4, 2026** (started at the gym Mon/Wed/Fri; Jul 30–Sep 3 kept as previously scheduled, not rewritten):

- **Mon / Wed / Fri — Gym weight session.** These are the only lifting sessions of the week. Focus (Upper/Full/Lower/etc.) isn't decided yet — label generically "Gym weight session" until it is.
- **Tue / Thu / Sat — Cycling session.** Intensity/type not decided yet — label generically "Cycling session" until it is.
- **Sun — Rest day.**
- **Optional warm-up cycling on Mon/Wed/Fri**, alongside the gym session — a step toward eventually combining cycling with lifting days. Label it "Optional warm up cycling"; not required.
- Bend only for travel / festival / conference blocks (see table below); resume the normal weekday pattern on the next day after — no cadence to re-anchor since the pattern is weekday-based, not rolling.

### When a week is truncated (travel / festival / conference)

- Pre-festival: prefer fresh legs the day before travel
- Conference hotel: no cycling; keep gym sessions if energy allows; no workout on travel-home day
- These are exceptions layered on top of the fixed weekday pattern, not a cadence to rebuild afterward

## End-state

- The fixed weekly pattern above (3× gym + 3× cycling + 1 rest) **is** the end-state in terms of day count.
- Still open: what each gym session focuses on, and what intensity/type each cycling session is. Update the labels above once those are decided.

## Known travel blocks

| Dates | Type |
|-------|------|
| Aug 7–9, 2026 | Festival (past) |
| Aug 20–24, 2026 | Travel + festival (~22) |
| Sep 17–21, 2026 | Travel + festival (18–20) |
| Sep 21–25, 2026 | Conference hotel, no bike; Fri 25 travel home (no workout); Upper Tue/Thu only if energy |
| Jan 25, 2027 | No gym access — bike ride instead of trainer |
| Jan 26 – Feb 1, 2027 | NYC trip — no workouts except a Peloton studio class Thu Jan 28 (if booked); fly home night of Mon Feb 1 (no workout); regular schedule resumes Tue Feb 2 |

## Ride types

- Not decided yet — cycling sessions are labeled generically "Cycling session" (and "Optional warm up cycling" on gym days) until a specific type/intensity is chosen.

## Recovery feedback (update as it changes)

- Week of Aug 10–16, 2026: soreness ran higher than expected and 3-on blocks were hard to complete.
- Aug 26, 2026: a migraine cost a day, and the reshuffle left too many rest days. **Don't hand back rest days to be safe** — when a day is missed, re-anchor the 3-on/1-off blocks from the next training day and keep filling on-days.
- Illness Dec 16–20, 2026 (Wed–Sun): marked sick/rest.
- One-off misses (no time, one bad day) are not a signal to reduce volume; only repeated "still sore" reports are.
- Illness (food poisoning Aug 26–28, 2026): rest fully, then re-enter with an easy Low Impact ride **before** any lift, and mark the first lift back "easy" (Upper only — no Full or Lower on day one back). Re-anchor 3-on/1-off from the re-entry ride; don't hand back on-days as extra rest.

## Process

- HTML only unless ICS requested
- Local preview before deploy
- Keep on-page notes short; **this file** is the detailed AI reference
- Don’t rewrite past days unless asked
- Page shows only the current plan (past months removed Dec 12, 2026 at his request; history is in git). Page auto-scrolls to today, or the next upcoming day. Long-press drag moves a workout to another day (saved per browser in localStorage, "Undo all moves" resets); for permanent changes, edit the HTML.
