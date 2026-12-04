---
title: Program import
summary: Coaches bring a whole workout program in from the standard spreadsheet template or an AI assistant; as a new draft program or one person's one-on-one workouts; review, videos, Undo; the public guide
updated: 2026-12-04
sources: ["#1748", "#1757", "PR #1758", "v9.5.0", CHANGELOG 2026-12-03, "#1650", "PR #1655", "PR #1656", "PR #1676", "PR #1682", "PR #1683", "v8.132.0", "v8.134.0", "v8.135.0", "v8.135.1", CHANGELOG 2026-12-01]
---

# Program import (#1650, done Dec 2)

Any coach can bring a workout program into MetabolicHQ from one standard spreadsheet template, by upload in the portal
or through their AI assistant. Built in five parts on Dec 1; open in production since part 2 (#1650). His own
2017–2018 library has its own process: [Program library import](program-library-import.md).

## The template

- One CSV for a whole program, the Build form's columns, one row per box: `week, day, workout, metcon_title, section,
  format, score, exercise, sets, reps, load, notes, benchmark, instructions`, plus an optional last column `video`
  (15 columns) (#1650, PR #1655, PR #1676; `metcon_title` added Dec 3, #1748; previously 14 columns).
- **Workout name vs metcon title** (his rules, Dec 3; #1748): `workout` is the day's name ("Test day"); `metcon_title`
  (right after it, up to 120 characters) is a card's own title ("Fran") and becomes the card's name on import; a row
  with its own title starts its own card. Files made before it import as before (they're read by header).
- Days are **Week 1–52 + Day 1–7**, not dates; a day with no rows is a rest day; example rows at Week 0 are skipped.
  Each row is checked and problems are listed with their row numbers. Up to 15 lines in a combined box ("• " lines),
  up to 60 rows a day (#1650).
- `video`: a YouTube link for an individual exercise, which becomes the coach's video for it (in the MPT space, the
  MPT video). Combined boxes don't take one; their links go in notes or instructions, which the app shows as tappable
  links with ▶ Watch video (#1650 parts 3–4).
- Download: in the portal, or metabolichq.app/program-template.csv (kept equal to the portal's by a test) (#1650).

## Importing and the review

- **Programs → Import from a spreadsheet** (the owner: Platform → Programs, for MPT): download the template, upload it,
  the program's details (name, level, equipment, days a week, what it is), then **On a start date** (Week 1 Day 1 on
  that date) or **Self-start** (each client's Day 1 is their first workout) (#1650, PR #1656, v8.132.0).
- **AI assistants** (tools version 8): `program_import_start`, `program_import_add`, `program_import_preview`,
  `program_import_submit`. Held for the coach's review like a history import, never "always" (#1650, PR #1655).
- **The review page**: a weeks × days grid with rest days, each workout's rows, **Needs a look** (exercises not in the
  library: swap for one, or keep the name), **Left out** with reasons, **Videos** (New / Already yours: **Keep mine**
  by default, or Replace), then **Import** or **Reject** (#1650).
- **Who is it for?** (9.5.0, #1757 part 1, PR #1758): **A new program**, or **One person's one-on-one workouts** from
  a start date (Week 1 Day 1 on it; no self-start). Head coaches pick any active client, other coaches their own
  clients; the main coach also sees **You (your own training)** (see [Coach portal](coach-portal.md)). A client on a
  shared program gets the workouts **alongside** it (the default) or is made **one-on-one**. Days that already have a
  one-on-one workout for the person are listed first and replaced, keeping rows the person added themselves. No
  program is made and no Send update is queued. Undo (30 days) restores the replaced days and the client's track.
  In MPT only Coach Bronson's imports set MPT videos. AI assistants still import programs only (#1757).
- A program import **always makes a new draft program** and never changes an existing one. MPT imports (only Coach Bronson's)
  arrive as a draft MPT program with its workouts in **Pending review** (#1650).
- **Undo for 30 days**, all or nothing, only while nothing has changed since; it takes off videos it added and brings
  back any it replaced. Unreviewed imports expire after 7 days. Program imports are listed with history imports on
  Integrations → Imports. Program import batches hold no client data (#1650).
- Help: "Fill in the program template", "Import a program from a spreadsheet", "Import a program with your AI
  assistant" (#1650), "Import workouts for one person" (#1757).

## Public guide

metabolichq.app/bring-your-programs ("Bring your programs over"): the template column by column, how to import it, and
a ready-made AI assistant prompt with Copy that converts any program (a PDF, another app's export, a sheet) into the
template exactly or sends it in with the program import tools. Linked from Integrations, Bring your clients over and
the three Help topics (#1650, PR #1683, v8.135.1).

## Related

[Training](training.md) · [Program library import](program-library-import.md) ·
[Importing client history](client-history-import.md) · [AI assistants](ai-assistants.md) ·
[Coach portal](coach-portal.md) · [metabolichq.app site](marketing-site.md)
