---
title: Program library import (2017–2018 programming)
summary: How his old programming library is converted into MPT program days, review-before-publish, import rules
updated: 2026-12-04
sources: ["#1753", "PR #1754", CHANGELOG 2026-12-03, notes, skill mpt-program-import, CHANGELOG, "#653", "#1650"]
---

# Program library import

## Source

His 2017–2018 programming library (Google Drive: Workout App → Programming folder). He works with Claude to import and
normalize it (previously ran imports himself). Skill: **`mpt-program-import`**.

## Main program rules

- Schedule starts **Sun Nov 8, 2026** with a rest day, going into the main group program.
- Partner and team workouts are made solo (#1753, Dec 3): one person working at a time → the time is halved; shared
  work in a fixed time, or teams of 3 → the work is divided by the team size; running clocks with windows → reps and
  distances halved, windows kept; partners working at the same time → unchanged. Halved hero workouts are named
  Half Bull, Half Eva, Half Girls Gone Wild; Mustang Sally Solo is a third of the team version.
- Scaling, beginner options, "or" alternatives, games, links and references to other weeks are dropped; notes are
  rewritten for the client; named metcons are benchmarks (#1753).
- Multi-exercise strength cells split into separate rows.
- Scaling levels (L1–L3/Rx+) removed (scaling lives in the app).
- He names each day's workout by hand.
- Notes referencing upcoming workouts are removed.
- Entry conventions (bullets, No Score warm-ups, bilateral defaults, barbell complexes): see
  [Programming conventions](../rules/programming-conventions.md).

## Review before publish

- The whole library is preloaded as **Pending review** in Metabolic Performance Training; published only after he
  approves. Weeks 2–8 were the first batch (approved rules); **weeks 9–55** (280 days, Mon Jan 4 – Sat Nov 27, 2027)
  went in on Dec 3 in six batches, so MPT's program runs through Nov 27, 2027 (#1753, PR #1754). On Dec 3 the review
  showed Approved 42 · still pending review 280. Waiting on him: reviewing the 280 days, and what to do with 23
  exercises the program uses that aren't in the library (listed on #1753). He can approve one at a time or a whole week from the Program calendar's
  workout menu (v8.68.0, #653; see [Coach portal](coach-portal.md)).
- Video tags changed on the way, each with his OK (Video tags workflow, locked): "Front Rack/Back Box Squat" also
  opens Front Box Squat; DB and KB front box squats are their own exercises; "Burpee Box Jump" is its own exercise
  (#1753).
- Changes he makes to pending workouts before approving are checked so the import rules get updated.
- Weekly email listing anything not yet approved (workouts plus blogs, social posts, newsletters).

## Other programs

**MPT Body Weight Training** and **Machine Masters** are imported as templates, each under its own rule set (not the
main program's). Ideas under consideration: a workout-instructions field at the start of each day, hyperlinks in the
exercise field, a reusable workout-sheet template (#267). Since then: a day's instructions take links, links in
exercise notes are tappable (#1650 part 4), and the standard program template for every coach is
[Program import](program-import.md) (#1650, done Dec 2; #267 was folded into #1564 on Nov 30).

## Related

[Training](training.md) · [Program import](program-import.md)
