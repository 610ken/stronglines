# Strong Lines — Program Format (the Claude bridge)

This is how a training block moves between Claude and the app. When we build a new block here, Claude produces a `.json` file in this shape; in the app she taps **⋯ → Import program → Replace program only**, picks the file, and it loads. Her logged history and measurements are preserved across imports.

## The loop
1. We design a block here.
2. Claude outputs a program JSON file (this format).
3. She imports it in the app and runs it for the target weeks.
4. Any time, she taps **⋯ → Export results for Claude** → sends you the file.
5. You upload that file here; Claude analyzes actual sets/reps/RPE + measurements and builds the next block.

## Minimal program schema

```json
{
  "name": "Lower-Biased Recomp — Block 2",
  "weeks": 8,
  "notes": "Optional coaching notes shown nowhere critical.",
  "measureSites": ["Waist","Hips","Glutes","L Thigh","R Thigh","L Arm","R Arm"],
  "days": [
    {
      "name": "Lower A",
      "focus": "Glute-focused",
      "exercises": [
        { "name": "Goblet Squat", "sets": 3, "reps": "8–10", "rpe": "7–8" },
        { "name": "Hip Thrust",   "sets": 4, "reps": "8–12", "rpe": "8" }
      ]
    },
    {
      "name": "Upper",
      "focus": "Slimming / tone",
      "exercises": [
        { "name": "DB Shoulder Press", "sets": 3, "reps": "10–12", "rpe": "8" }
      ]
    }
  ]
}
```

### Field notes
- **name** — block title. The part before "—" shows as the header tag.
- **weeks** — target block length; drives the Week X/Y progress bar.
- **days[]** — one entry per training day in the split (order = display order).
  - **name** — short label shown on the day chip (e.g. "Lower A").
  - **focus** — sub-label on the chip (optional).
  - **exercises[]** — in performance order.
    - **name** — exact name; the app matches on this to show "last time" numbers, so keep names consistent across blocks for continuity.
    - **sets** — number (target set count; she can add more on the fly).
    - **reps** — string, so ranges and units work: `"8–10"`, `"10–12 ea"`, `"30–45s"`.
    - **rpe** — string: `"8"`, `"7–8"`, or `"—"` for things like planks.

Claude can also import a **bare** program (just the object above) or a full backup export; the app auto-detects which.

## Results export shape (what comes back to Claude)

Two formats, both under ⋯:

### CSV (preferred — "Export results — CSV")
One row per logged set, plus a measurements block at the bottom. Columns:

`Date, Week, Day, Exercise, Set, Weight_lb, Reps, RPE, Est_1RM, Weight_PR, e1RM_PR, Exercise_Note, Session_Focus`

- **Week** is computed from the program start date.
- **Est_1RM** uses the Epley formula (weight × (1 + reps/30)); only meaningful when weight and reps are both present.
- **Weight_PR / e1RM_PR** say "PR" on the row where that record was first set — so you can see progression milestones at a glance.
- The measurements block follows, with `Date, Bodyweight_lb, <each site>`.
- UTF-8 BOM + CRLF, so it opens cleanly in Excel/Sheets and parses like the Strong app export.

### JSON (backup / full fidelity)

```json
{
  "app": "strong-lines", "version": 1,
  "program": { ... },
  "logs": { "2026-08-13": { "dayName":"Lower A",
    "exercises":[ { "name":"Goblet Squat",
      "sets":[ { "w":"45","r":"10","rpe":"7","done":true } ] } ] } },
  "measures": [ { "date":"2026-08-01","weight":150,"sites":{"Waist":29} } ],
  "exNotes": { "Goblet Squat": { "text":"Heels on plates","pinned":true } },
  "prs": { ... auto-computed ... }
}
```

When you bring either back here, Claude reads actual load/rep/RPE progression per lift, the PR milestones, per-exercise notes, and the measurement trend, then writes the next block.

## Notes on the app's behavior (so program design lines up)
- **Bodyweight is optional** in the app — her real weight trend comes from the smart-scale CSVs Ken already feeds Claude. The in-app field is just a convenience.
- **She can navigate to any date** (‹ › on Today) and back-date sessions — useful since she may start mid-week.
- **PRs are automatic** — both heaviest weight and best estimated 1RM per exercise, flagged live with a ★ as she logs.
- **Per-exercise notes** can be **pinned** to resurface every session (form cues, setup reminders). Keep exercise **names identical across blocks** so notes, "last time" hints, and PR history carry over.
