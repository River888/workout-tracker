# Workout Tracker

A single self-contained `index.html` workout tracker. No build step, no
dependencies — open the file in a browser. Data persists in `localStorage`
(falls back to in-memory if storage is blocked, e.g. sandboxed previews).

## Running

Open `index.html` in any modern browser, or serve the folder:

```
python -m http.server 8000   # then visit http://localhost:8000
```

> **localStorage is per-origin.** Opening the file from a different path
> (e.g. `Downloads/` vs this folder) is a different origin, so old data
> won't appear automatically. Use **Programme → Backup → Export** in the
> old copy and **Import** in the new one to carry history + routines across.

## Data model (localStorage keys)

| Key              | Shape | Purpose |
|------------------|-------|---------|
| `routines`       | `Routine[]` | All workout routines you've defined |
| `activeRoutine`  | `string` (routine id) | Which routine drives the Today tab |
| `workoutHistory` | `Session[]` | Every logged session |
| `activeSession`  | `ActiveSession \| null` | The workout currently in progress (see below) |

```jsonc
// Routine
{
  "id": "seed-ppc",
  "name": "Fasted Push / Pull / Conditioning",
  "days": [
    {
      "code": "A", "focus": "Push", "color": "#E8590C",
      "muscles": "Chest · Shoulders · Triceps · Quads", "duration": "~50 min",
      "exercises": [
        { "name": "Dumbbell Bench Press", "sets": 4, "reps": "8–10",
          "rest": 90, "equipment": "...", "cues": "...", "why": "...",
          "superset": "Lateral Raise" }
      ]
    }
  ]
}

// Session (one entry per completed workout)
{
  "date": "2026-06-13T08:30:00.000Z",
  "day": "A",                 // day code at time of logging
  "focus": "Push",            // snapshot — so old sessions render correctly
  "color": "#E8590C",         //   even after the routine is changed/deleted
  "routine": "Fasted PPL",    // routine name snapshot
  "routineId": "seed-ppc",
  "exercises": {              // keyed by EXERCISE NAME (see below)
    "Dumbbell Bench Press": [ { "w": 30, "reps": 9 }, { "w": 30, "reps": 8 } ]
                              // a set may also have "t": "W" | "D" | "F" (see Set types)
  },
  "notes": {                  // optional, one note per exercise
    "Dumbbell Bench Press": "Left shoulder tight — drop a notch next time"
  },
  "swaps": {                  // optional, substitutions made during the workout
    "Pull-ups": { "name": "Lat Pulldown", "sets": 4, "muscle": "Back" }
  },
  "extraEx": [                // optional, exercises added on the fly that day
    { "name": "Seated Calf Raise", "sets": 3, "reps": "15–20", "muscle": "Calves" }
  ],
  "order": [                  // optional, this-workout-only exercise ordering
    "Bench Press", "Goblet Squat"
  ]
}
```

## In-progress workouts

Starting a day creates an `activeSession` in storage, rewritten on **every**
logged/edited set, note and toggle — so a refresh, a phone lock or an accidental
back-swipe never loses progress. Leaving the day (back button) deliberately does
*not* finalise it; the Today tab shows a **Resume** card instead.

A workout is written to `workoutHistory` only by the **Finish workout** button at
the bottom of the day. Reopening that day later the same calendar day loads the
saved session back for editing and finishing again *overwrites the same history
entry* (matched on `date`) rather than logging a second workout — so
`ActiveSession.resumeDate` is the date of the entry being continued, and
`startedAt` is when the workout began (it becomes the entry's `date`).

A session left open from a previous day is committed to history on next launch
rather than being discarded.

While a workout is in progress, any already-logged set stays editable in place —
the weight/reps pickers are live, and changing one updates the stored set.

## Exercise library & swapping

`EXERCISE_LIBRARY` in `index.html` is a curated list of established movements
grouped by the same muscle groups the volume balance uses (Chest, Back,
Shoulders, Side Delts, Rear Delts, Triceps, Biceps, Quads, Hamstrings, Calves,
Core, Conditioning). Each entry carries its equipment and sensible set/rep/rest
defaults; anything added from it is stamped with an explicit `muscle`, so volume
balance and swapping never depend on name-matching.

**Adding** happens in two places, mirroring the swap split below:

- **During a workout** — **+ Add exercise to this workout** at the bottom of the
  session appends a library exercise to today only. The routine is untouched, the
  card is tagged **+ ADDED**, and a **remove** link drops it again (discarding any
  sets logged against it). Stored in `ActiveSession.extraEx`.
  - **Keep in programme** (a switch in the picker, or a link on the card
    afterwards) also writes a copy into the routine day, so it's a normal part
    of that day from the next workout on. It's inserted after the same routine
    exercise it follows today, without splitting a superset. Today's session
    still records it in `extraEx` like any other addition, so the history format
    is unchanged. While that `extraEx` entry exists, `sessionDay()` hides the
    routine copy so it never shows twice. **this workout only** undoes it.
    Removing or swapping the card does the same to the routine copy.
- **In the routine editor** — Manage routines → edit a day → **📚 From library**
  adds it permanently. **+ Custom** still opens the free-text form for anything
  not in the list.

Because history is keyed by exercise name, the same name can't appear twice in
one workout — adding a duplicate is rejected with a toast.

When adding during a workout, exercises you've previously added on the fly *to
that same day* appear first under **Added before on this day**, newest first,
with the date you last added them. They're hidden once already in the session,
and only shown on the unfiltered (**All**) view so a muscle chip keeps meaning
exactly what it says.

A newly added exercise is inserted **directly after whichever card is open**,
not appended to the bottom — so adding a finisher mid-workout lands where you
are. With nothing open it appends, and adding under a superset clears both
halves of the pair.

## Look and feel

All styling is driven by the tokens at the top of the `<style>` block, defined
once for light and once for dark:

- Surfaces are flat (page → card → fill). Shadows are only for things that float.
- `--ink` is the primary button, `--accent` marks where you are and progress, and
  `--good` means logged.
- A day's own colour appears only in its badge, never on buttons or text, so
  any user-chosen colour works in both themes.

**Programme → Settings → Appearance** picks System (default), Light or Dark. It's
saved under its own `set_theme` key. The look never affects stored data:
routines, sessions and backups have the same format, and older versions of the
app can still read them.

## Reordering

**Hold an exercise card's header, then drag it up or down.** This reorders the
current workout only — the routine is untouched.

- Ordering works on *blocks*, not individual exercises, so a superset pair
  always travels together and can never be split.
- A ~280 ms hold starts the drag (with a haptic tick). Moving more than 10 px
  before that cancels it, so ordinary scrolling still works anywhere on a card.
- Picking a card up **collapses every expanded card**, so you drag over a short
  list of uniform rows instead of scrolling past an open set logger. Whatever
  was open is re-opened once you drop, so you don't lose your place. (The
  collapse re-renders, so the card is re-found by `data-ex` afterwards and the
  drag re-anchors to the pointer to avoid a jump.)
- The click that trails a drag release is swallowed, so dropping a card doesn't
  also toggle it open.
- Dragging near the top or bottom edge auto-scrolls the list.
- Geometry is tracked in document coordinates, so auto-scrolling can't throw
  off the drop position, and `render()` runs only once — on drop.

The order is stored as a list of names in `ActiveSession.order` and applied as a
stable sort, so anything not in the list keeps its relative place. Swapping an
exercise renames it within the order; removing one drops it.

To reorder a routine *permanently*, use the ↑/↓ buttons in Manage routines →
edit a day.

**Swapping** happens in two places:

- **During a workout** — **⇄ Swap exercise** on the exercise card, defaulted to
  that exercise's muscle group (e.g. Pull-ups → Lat Pulldown when the bar is
  taken). This applies to the current workout *only*: the routine is untouched,
  the card is marked **⇄ SWAP**, and an **undo** restores the original. Sets are
  logged under the exercise you actually did, so progress lands on the right
  chart. Swaps live in `ActiveSession.swaps` (keyed by the original routine name,
  so swapping twice still resolves to one slot) and are recorded on the session
  so continuing that workout later keeps them.
  - **Keep in programme** works like it does for added exercises. It's a switch
    in the swap picker, or a link on the card's "Swapped in for…" note. It
    replaces the routine slot too, and repoints any superset partner. Today's
    session still records a normal swap, so the history format is unchanged. The
    replaced exercise is held in `ActiveSession.keptSwaps`, which never goes into
    history, so **this workout only** or **undo** can put it back. Swapping a
    kept exercise again carries the programme along with it.
- **In the routine editor** — the **⇄** button on an exercise row swaps it
  permanently, keeping your programmed sets/reps/rest when the tracking type is
  unchanged, and repointing any superset partner at the new name.

## Exercise notes

Each exercise takes one free-text note per workout (not per set), via **Add note**
below *Add set*. The most recent note for that exercise from any earlier session
appears as a pressable **📝 Last note** pill next to the Last/PR line, and notes
are shown read-only in the History detail view.

## Key design decision: history is keyed by exercise *name*

Per-exercise progress (charts + PR) is computed by scanning **all** history
for a given exercise name, independent of which routine it belonged to. This
means:

- **Changing routines never affects history.** Routines and history are
  separate stores.
- **Reused exercises keep one continuous progress line.** If two routines
  both contain "Dumbbell Bench Press", they share the same chart and PR.
- Each session snapshots its day's `focus`/`color`/`routine` so historical
  workouts still display correctly after the routine is edited or deleted.

To keep names consistent across routines, the exercise-name field in the
routine editor offers autocomplete from every name you've ever used.

## Changing your routine

Programme tab → **Manage routines** (intentionally low-prominence — this is
a rare action). From there you can switch the active routine, create / edit /
duplicate / delete routines, and within a routine add/edit/reorder days and
exercises.

## Sharing routines

Manage routines → **Export routines** downloads just your routines (no history)
as `{ "type": "workout-routines", "version": 1, "routines": [...] }`. **Import
routines** adds routines from such a file without touching history or existing
routines (ids are regenerated so the same file can be imported repeatedly; a
clashing name gets an `(imported)` suffix).

[`routine-template.json`](routine-template.json) is a hand-editable starting
point with every field documented inline — edit it and import it.

## Weight entry

Weight and reps are native `<select>` pickers (Android shows its scroll wheel),
with −/+ steppers on weight. Dumbbell lifts snap to the user's adjustable
dumbbell stack (`2.5, 3.5, 4.5, 5.5, 6.5, 8, 9, 10, 11.5, 13.5, 16, 18, 20.5,
22.5, 24` kg, per dumbbell). Pick **Other…** in any picker to type an arbitrary
number. The **Dumbbell stack snapping** toggle (Programme → Settings) sets the
default; each exercise also has a per-session **Dumbbell / Other** switch and a
**1× / 2×** count. You log the weight of one dumbbell — at **2×** the tracked
load (PR, progress, volume) is doubled.

## Tracking types

Each exercise has a tracking type (set in the routine editor):

- **Weight + reps** (default) — the weight/reps pickers above.
- **Reps only** (e.g. Burpees) — logs reps, no weight; PR = best reps.
- **Timed** (e.g. Plank) — a **Start** button counts down the set duration, then
  auto-transitions into the rest timer. PR = longest hold.
- **Interval / boxing** — hands-free: one **Start** auto-cycles work → rest across
  all rounds (e.g. 3 × 3 min work / 1 min rest), beeping between phases so you
  never touch the screen.

## Rest timer

Logging a set starts the rest as a **bar above the tab bar**, so you can keep
logging, editing, swapping or reordering while it counts down. Tap the time for
the full-screen view, and the arrow there (or Android's back button) to go back.
Rests remember which one you last used (`set_timerMin`). Work phases (planks,
boxing rounds) always start full screen.

- **It runs off the clock.** Each phase stores the time it ends, and what's left
  is always worked out from that. Phones pause the page while the screen is off,
  so on waking the timer catches up, through several rounds if need be.
- If a timer ran out while you were away there's no late beep; it tells you how
  long ago it finished. A web app can't beep while the phone is asleep.
- The running timer is saved under its own `restTimer` key, so it survives the
  app being closed mid-rest. The key is removed when no timer is running.
- It's drawn in `#timerRoot`, outside `#app`, so a countdown that ends never
  re-renders the workout and loses a weight you'd dialled in.

## Set types

Tap a **set number**, in a workout or in History, to mark the set. The type is an
optional `t` on the set; normal sets don't have one, so older sessions need no
migration and older versions of the app simply ignore it.

| `t` | Type | Effect |
|-----|------|--------|
| –   | Normal | Counts everywhere |
| `W` | Warm-up | Doesn't use up a set number. Left out of PRs, charts, volume, set counts and the weights suggested next time |
| `D` | Drop set | Counts. Logging the set before it skips the rest timer (not in supersets) |
| `F` | Failure | Counts. A label only |

A warm-up still fills one of the exercise's rows, so use **Add set** to keep the
programmed number of working sets. Types chosen before a set is logged live in
`ActiveSession.types` and are copied onto the set when it's logged. Anything that
computes stats should read sets through `working()`.

## Programme insights

The **Weekly Volume Balance** is computed live: each exercise is classified to a
muscle group by name, then shown as *planned* sets (the active routine's main
days) against *logged* sets from the **last 7 days**.

## Backup

Programme → **Export all** downloads a JSON file containing `routines`,
`activeRoutine`, and `history`. Import merges by id/date without duplicates,
and still accepts old history-only (array) backups. **Clear all history**
(Programme → Backup) wipes logged workouts but keeps routines.
