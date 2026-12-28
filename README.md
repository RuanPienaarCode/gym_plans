# Gym Plans

A small, open library of training plans and exercise definitions in plain
markdown — browsable on GitHub, and downloadable straight into the
[Gym Vault](https://github.com/RuanPienaarCode/Gym-Vault) Obsidian plugin.

Everything here is a file you can read, edit and fork. No accounts, no app.

## What's in it

### Programmes — a week you follow

| Plan | For |
|---|---|
| **Postpartum — Rebuild to Running** (4 phases) | Pelvic floor, core and strength after birth, through to running again |
| **Get Over The Bar** | At-home calisthenics built around one hard goal: the muscle-up |
| **Get Over The Bar · Phase 2** | The muscle-up itself — false grip, high pulls, transition negatives and attempts, once 10 pull-ups and 10 dips are in |
| **Pull-up · Grease the Groove** | Runs alongside any plan: a few easy pull-ups many times a day, never near failure, to climb toward ten |
| **Trail Base — Road to 15km** | Rebuilding to a comfortable 15km on trail, 12-week ladder |

### Running — one ladder each, easy / hard / long

| Plan | For |
|---|---|
| **Run · 5km** | Eight weeks, three runs a week, to a solid 5km |
| **Run · 15km** | Twelve weeks on the road — the tempo run is the engine at this distance |
| **Run · 21km Half Marathon** | Twelve weeks, four runs a week, longest training run 18km |
| **Run · 42km Marathon** | Sixteen weeks, longest run 32km, and a taper that is training rather than rest |

### Full body — three that people actually run

| Plan | For |
|---|---|
| **Full Body · Recommended Routine** | The r/bodyweightfitness classic: three identical full-body sessions a week, paired supersets, progress by making the movement harder |
| **Full Body · Simple & Sinister** | Pavel Tsatsouline's minimalist pair — 100 swings and 10 get-ups, one bell, twenty minutes |
| **Full Body · Evidence-Based Hypertrophy** | Three different full-body days built to the numbers the research supports: ~10+ hard sets per muscle per week, 1–3 reps in reserve, double progression |

### Athletic — superset blocks, the way team strength programmes are written

| Plan | For |
|---|---|
| **Athletic · Reinforce Day** | A basketball programme's durability day: landmine press, chest pass, swinging Pallof, glute med, KOT calf raises, Spanish squats and banded ankle work — plus a 12-minute ankle & tendon express |
| **Athletic · Power, Strength & Reinforce** | A whole week in that format: Power Monday (jumps, throws, explosive pulls), Strength Wednesday, Reinforce Friday — Tuesday and Saturday left for running |

### Lunch hour

| Plan | For |
|---|---|
| **Lunch Circuit · 30 Minutes** | A 5-minute run then four laps of jump squats, pull-ups, dips, lunges, push-ups, bridges and plank — built to leave time to shower and drive back to work |

### Postnatal — single sessions, no weekday

Timed sessions: set the clock to 10, 15 or 20 minutes and the list repeats until it runs out. Each carries the same see-your-physio-first and stop-signs note as the Postpartum series.

| Plan | For |
|---|---|
| **Postnatal · Core Level 1** | Breathing, pelvic tilts and gentle core, grouped by position |
| **Postnatal · Core Level 2** | Planks, side planks and longer levers, once Level 1 is easy |
| **Postnatal · Full Body Level 1** | Gentle full-body strength, no equipment |
| **Postnatal · Kettlebell Strength** | Full body with one kettlebell and bodyweight |
| **Postnatal · Dumbbell Strength** | Full body with dumbbells, the hardest of the five |

### Kettlebell

| Plan | For |
|---|---|
| **Kettlebell Legs & Arms** (4 phases) | A legs-and-arms course for someone new to kettlebells with two light bells (6 kg and 8 kg): foundations, then swings, then clean and press, then one-arm, double-bell and snatch work. No core accessories |
| **Kettlebell · Rite of Passage** | Enter the Kettlebell's clean-and-press ladders — the one-bell answer to getting strong rather than just conditioned |
| **Kettlebell · 10,000 Swing Challenge** | Dan John's month: twenty workouts of 500 swings, with an easy strength lift between sets |
| **Kettlebell · Armor Building Complex** | 2 cleans, 1 press, 3 front squats — the most copied complex on the internet |
| **Fullbody Workout Kettle Bell** | One full-body session, one kettlebell, no weekday — reach for it when you want it |
| **Kettlebell · Super Six Circuit** | Hinge, push, squat, pull, isolation and core — six patterns, five rounds |
| **Kettlebell · Advanced Full Body** | A hard one-bell strength session: swings, clean and press, squat, rows, presses, core |
| **Kettlebell · Core Strength** | Abs, core and back with one light bell, finished with back work |
| **Kettlebell · Strong Core** | Pilates mat work with a kettlebell block in the middle |

### Body part — accessory sessions with no weekday

Each is one full session plus a short express version, both on `(any)`, so they
never collide with the programme you are actually running.

| Plan | For |
|---|---|
| **Arms · Biceps, Triceps & Grip** | Direct arm work stacked on top of your pulling and pressing |
| **Legs · Squat, Hinge & Single-leg** | A standalone leg day, single-leg heavy, kind to long femurs |
| **Chest · Press & Push** | Four honest chest angles from a home rack with no bench press in it |
| **Shoulders · Press & Rear Delt** | Press first, raise second — plus a no-pressing shoulder-health day |
| **Back · Pull & Row** | Rowing volume for the weeks that are all pull-ups and no upper back |
| **Mobility · Hips, Back & Shoulders** | Every stretching session in one place: a full pass, a desk reset, a back-safe warm-up before the run, after the run, and targeted legs, shoulders and back |
| **Prehab · Back, Hips & Shoulders** | Strength, not stretching, for the usual trouble spots — McGill Big 3, hip abductors for the ITB, rotator cuff |

### Hands-free

| Plan | For |
|---|---|
| **Hands-free · Tap Counter Circuit** | Five exercises the app can count for you — nose on the glass for push-ups, a timed interval for the plank |

### Filler

| Plan | For |
|---|---|
| **9 Foundations** | Nine exercises you loop as a circuit for however long you have |
| **Rest & Recovery** | Mobility and recovery that fills whatever day your training plan leaves empty |

## Structure

```
plans/          one markdown file per plan
exercises/      one markdown file per exercise, with how-to steps
plans.json      generated index — what the plugin reads
scripts/        build-index.mjs regenerates the index from the files
```

### Plan format

Frontmatter, then prose, then a day per `## Heading (weekday)`:

```markdown
---
parallel: false      # true = runs alongside the active plan instead of replacing it
fallback: false      # true = fills any weekday nothing else claims
---

Anything you write up here is the plan's intro.

## Day 1 · Pull (mon)

Prose inside a day is kept exactly where you put it.

- Pull-ups | 4 x 5
- Inverted Rows | 3 x 10-12
```

`(any)` is a wildcard weekday — used by fallback plans, and by on-demand plans
that are a single session rather than a week. Everything after the first
`|` is free text — `submax`, `8/leg`, `3 x 8-10 @ 20kg` all work, because real
prescriptions are not numbers.

### Adding a plan

1. Write `plans/your-plan.md`.
2. Make sure every exercise it names has a file in `exercises/`.
3. Run `node scripts/build-index.mjs`.

The build **fails** if a plan references an exercise this repo doesn't
define — a downloadable plan whose exercises are missing is a broken plan.

## A note on the postpartum plans

They follow the widely used return-to-running-postnatal framework: connection
and breathing first, then strength, then load tolerance, then impact — with
running from around 12 weeks at the earliest, gated on symptom-free
load-tolerance tests rather than on the calendar.

They are general training guidance, not medical advice, and they cannot know
an individual history. The plans say so in their own text, and they say
plainly that a pelvic health physiotherapist assessment is the most useful
first step — a routine six-week check usually isn't one.

## Licence

Plan and exercise content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — use it, adapt it, credit it.

The CC BY 4.0 licence covers our text. It does not cover the linked photos and
videos. They come from three places:

- [free-exercise-db](https://github.com/yuhonas/free-exercise-db) photos. That
  project's exercise data is under the Unlicense. Its photos are different: the
  project says not to assume they are public domain. We do not know who owns
  them. We are replacing them.
- [wger](https://wger.de) photos and videos: CC BY-SA 4.0 (videos by Goulart).
- [Wikimedia Commons](https://commons.wikimedia.org) photos: CC BY-SA 4.0 and
  public domain (the burpee and kettlebell front squat sequences are by Taco
  fleur).

Notes that use wger or Wikimedia media credit it. A note also says so where the
photo shows a near variant rather than the exact movement.
