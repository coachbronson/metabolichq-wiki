---
title: Training (workouts, programs, swaps)
summary: Programs, workout logging, swaps and usual swaps, moving workouts, notifications, reports, exercise library
updated: 2026-12-05
sources: ["#1784", "#1783", "#1767", CHANGELOG 2026-12-04, "#1696", "v8.136.0", "#1623", "#1642", "#1638", "#1637", "#1651", "#1650", CHANGELOG 2026-12-01, "#1148", "#1174", "#1208", "#1212", "#1220", "#970", "#1009", "#1010", "#1017", "#1038", "#1052", "#930", notes, CHANGELOG, mac-app README, "#172", "#478", "#479", "#655", "#847", "#848", "#863", "#864", "#1296", "#1336", "#1451", CHANGELOG 2026-11-29]
---

# Training

## Programs

- **Group program**: the "Metabolic Performance Training" program, shared at platform level. When it changes, every
  space's group clients get a **system message** ("Program updates"), not a Coach Bronson message.
- **One-on-one programming**: private to the client (and their coach). Partner coaches write their own group and
  one-on-one programming (v6.0); MPT programs come with the Premium add-on.
- **Template programs** a client starts on a date they pick (Profile → My program, start up to 30 days ahead, Day 1 on
  that date): **MPT Body Weight Training** (from his UKF bodyweight sample) and **Machine Masters** (his machine-only
  handout; no videos yet, the handout's pictures come later). At the end of a program, ask if they want something
  more challenging.
- Every workout has scaling and equipment options, so no minimum equipment or experience level is promised.
- Program loading and import rules: [Program library import](program-library-import.md). Any coach can import a
  program from the standard spreadsheet template or an AI assistant: [Program import](program-import.md) (#1650, done Dec 2).
- **Program assignment** (#863, done in PR #1313, Nov 28): coaches assign a program to one client, a group or
  everyone (Programs → Assign, a client's page → Change program, Groups → Assign a program / Change / Stop, and
  "Assign it now?" when a program goes live). A check first shows who switches and from which program; a group's
  program also goes to clients who join it later. Clients can still switch in Profile → My program: their coaches
  get a notice, the client's page says "Chosen by the client", and group or everyone assignments leave them on their
  choice unless the coach ticks Switch them too (his calls of Nov 28, on #863).
- **Deselect all: no program** (#1784, done in PR #1786, Dec 4; the owner: "a client may not want to use mpt
  programming … it just needs to have an option that says Deselect all. If their coach imports a one on one that would
  show up regardless"): Profile → My program → **Deselect all** (from today or next Monday). The client then follows no
  program: Workouts, the week and Home show only their own workouts, added exercises and any one-on-one workouts.
  **Follow** on any program brings one back. The coach gets the usual switch notice ("… switched from X to no
  program"), the client's page and Recent switches say "no program", program update notices skip them and the data
  export's roster says "No program". Stored as a `programLog` entry with pid `_none`, so earlier days keep their
  program. The kept-choice rule above applies (#1784 "How this was resolved").
- **Save to a program and Duplicate** (#864, done in PR #1270, Nov 28): in the portal, Save to a program copies a
  workout from One-on-one workouts, the Program calendar or the Workout library into one of the coach's programs (or a
  new draft) on a chosen date, asking Replace or Cancel if the day has a workout. Duplicate makes a draft "Copy of …"
  with every workout shifted to a new start date; no clients move. Partner coaches save to and duplicate only their own
  programs (MPT programs are view only) (#864).

## Logging and the workout screen

- **Phone tab bar** (#1296): Home · Workouts · Focus · Nutrition · More, with ‹ Back on inner pages; "Workouts"
  everywhere (no "WOD"). One timer on a workout day: Start workout is the only Start until a metcon or the session
  card's ⏱ Interval timer sets one; the card's Save chip is a status line (Saved ✓, Couldn't save · Retry save); 44 px
  tap areas for Swap, Skip, Ask MPT Coach and ▶ (CHANGELOG 2026-11-28).
- **Session times** (his calls, Nov 29; #1038, done in PR #1451): the session timer starts itself when the client logs
  the first set, score or tick on today's workout; a **Finish workout** button sits under the day's last card (on a
  past day it closes the day and asks for the time). The wrap-up shows Started and Length (Change start while it
  runs), checked against the session limit; Wrap-up on the card reopens it to edit later. Coaches see the time but
  don't edit it. Saved sessions hold start and end. (Previously a "Start your workout now?" nudge, Nov 25.) Length is
  an hours box and a minutes box either side of a fixed ":", so it takes hours on any phone (#1637, #1651).
- **The screen stays on** while a session or the interval timer runs, on any page of the app, with no setting (his
  rules, Dec 2; #1696, v8.136.0). Where the browser has no screen wake lock (iOS before 16.4; a Home Screen app
  before iOS 18.4) or refuses one (low battery) nothing changes; a coach viewing a client's day doesn't hold it.
- Cards by type (Warm-up, Strength, Metcon, Accessory, Cool-down), timers (For Time, AMRAP, EMOM, Tabata), session
  timer with a 2.5-hour limit, weight carry-forward, per-side / alternating reps, units from Profile, PR references.
- Clients can build their own workouts (visible only to them).
- **+ Add exercise** (#1623, done Dec 1, v8.131.0; his rules of Dec 1): a client adds one exercise to any day they open
  (today, ahead, past, a rest day, a skipped day): exercise, sets, reps, load, Total or Per side, a note. Added
  exercises go after every other card, in the order added, on one untitled card (its log key is "Added exercises"),
  each tagged **Added by you**, logged like any other set, with **Remove** instead of Swap and Skip. One of each
  exercise a day, at most 20. They're saved in the client's own day doc tagged `added`. They stay on their day when
  the workout is skipped or moved, and never change the programmed workout. Coaches see them marked **Added by the
  client**, read-only, in the app and the portal (log, One-on-one calendar, the day's editor and preview); a coach's
  save, move or delete keeps them, they're never copied, pasted or saved to a program, and a day with only them can
  be built on but not deleted. The new-client checklist's "Set their program" ticks only for a workout a coach built
  (CHANGELOG 2026-12-01).
- **Links in a coach's notes** on a block or an exercise are tappable, with ▶ Watch video for YouTube links played in
  the app, like the day's instructions; notes on a combined box (e.g. a metcon) now show in the app (#1650 part 4,
  v8.135.0).
- A card's **Skip** and **Undo** (e.g. the whole Warm-up) crashed with "reading 'original'" and didn't save until
  8.68.2 fixed it (#655). An end-to-end journey now uses every button, field and display on the workout screen
  (#657 stage 2).
- A workout day that loads slowly no longer draws over a page opened meanwhile, and of two days opened quickly
  the newer one shows; only the newest load draws, and only while Workouts is open. It was the intermittent
  "Self-start program" end-to-end failure on Nov 20 (#847, #848, CHANGELOG 2026-11-20).
- On a phone the workout's top bar folds away with a grip; it no longer folds itself again right after the grip
  opens it (#1358, #1418, #1431; PRs #1386, #1463, #1495). A one-off grip failure in the Nov 29 nightly is on the
  watch list #1365.
- Desktop layout for 1024 px+ with mouse/trackpad; phones and tablets get the phone layout.

## Swaps

- **Swap** or **Skip** an exercise per day; the programmed workout never changes.
- **Usual swaps (#172)**: an "Always swap this" checkbox that applies every time that exercise is programmed, at any
  location, plus a one-tap way to do the programmed exercise for one day. Turning one off asks permanent or temporary
  (temporary = that day). MPT Coach swaps also offer "Always swap this". Training locations in Profile only guide
  suggestions. Location-scoped swaps only if usage shows the need.
- Guided swaps recommended from each client's preferences are complete. Swap standards: see
  [Programming conventions](../rules/programming-conventions.md).

## Every day opens; Skip this workout

- Every day opens (#970; #1638, #1642, done Dec 1): ‹ › step one calendar day at a time, rest days included, from a
  week back through "Show workouts for", greyed at either end; Pick a day reaches any day in that window, past empty
  days included, so a missed workout is logged on its own date. An empty day offers **+ Add exercise** and **+ Create
  custom workout** (a custom workout made on a past day is saved on that day). Today opens today, even on a rest day; a
  coach can open any day. (Previously from today through "Show workouts for" only, #1009.)
- **Skip this workout** (his addition): skips the whole programmed workout in one tap; the day says "You skipped …"
  with **Bring it back**, the week tags it Skipped, and the client's own workout for that day shows instead. The
  coach's views say "Skipped this day's programmed workout to do their own". Refused once anything that day is
  logged (#1009). A coach editing a one-on-one day keeps the client's own rows tagged as theirs, so a skip no
  longer hides them (#1010, PR #1148, Nov 27). (Previously a coach's edit dropped the tag.)
- **A program's workout and a one-on-one on the same day stay apart** (#1783, done in PR #1785, Dec 4): when a day has
  both the program's workout and the client's own day (a coach's one-on-one, an import for one person, or a workout
  they built), each shows under its own heading ("Program · …", "One-on-one from your coach · …" or "Your workout"),
  with cards named apart (e.g. "Strength (one-on-one)") so their logs never mix. **Skip** names the program's workout
  ("Skip MPT Day 12") and skips only it; what's logged on the one-on-one no longer stops it. A day with no program
  workout is unchanged, and a day already logged before this keeps its old one-list layout (#1783 "How this was
  resolved"). (Previously Skip hid the coach's one-on-one rows too.)
- The end-of-session wrap-up says the rating, effort and notes are shared with the coach (#1017, #1052).
- Habit streaks earn achievements under **Habits** (v8.87.0; see [My Daily Focus](my-daily-focus.md), #1174).
- Leaving Workouts while a swap, skip or Training at change is still saving no longer pulls the client back
  (#1208, done in PR #1496, Nov 29), and coming straight back to a day whose change is still saving shows the
  change (#1208, PR #1647, Dec 1). Also fixed from the audit (#805): a tap under Reports' "avg"
  label now reaches the week (#1212); the app's unreachable coach workout-edit parts and Program for picker were
  removed, since coaches program in the portal (#1220); Pick a day works on a computer (#1224) (PR #1386).

## Moving a workout

Clients can move a day's workout up to 7 days back or ahead (every space, no setting). Onto a day that already has a
workout: client chooses to keep or skip the existing one. Coaches moving workouts for clients is out.

## Notifications

"Send update" button with a running count of unsent workouts, plus a daily digest at 7:03 AM Eastern
(the scheduled function `morningDigest` since Nov 22; GitHub had been sending it in the afternoon, #927, #930). Group program → everyone in
the group; custom work → only that client.

## Reports, history, achievements

- Client Reports: four tabs — **Progress** (with consistency), **Training** (Strength | Metcons switch, 4/12/All
  weeks), **Readiness**, **Nutrition**. Readiness and the coach views show Soreness and Stress the check-in's way
  round, 5 = good, labelled "5 = not sore" / "5 = calm"; saved values are unchanged (his call, Nov 28; #1336).
- History tables for strength and metcons; achievements.
- Backlog: estimated 1RM/3RM/5RM table (#478), suggested weights (#479), PDF download of a day (#413).

## Exercise library

Built-in exercise list with abbreviations and fuzzy matching; Coach Bronson's master video library (every space);
YouTube playlist sync; video tags can be audited and locked (skill `mpt-video-tags`). Coaches add, edit and remove
exercises from the portal's Exercises page, and an import can add a new exercise (#1767; see
[Coach portal](coach-portal.md#exercise-library) and [Program import](program-import.md)).

## Related

[MPT Coach](mpt-coach.md) · [Biometrics and signals](biometrics-and-signals.md) ·
[Programming conventions](../rules/programming-conventions.md)
