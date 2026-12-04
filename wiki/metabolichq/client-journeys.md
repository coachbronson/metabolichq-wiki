---
title: Client journeys
summary: In-app milestones, re-engagement nudges and welcome back; the Getting started collection that replaced the Getting started emails; the coach's settings and Inbox tab; the feature switch
updated: 2026-12-04
sources: ["#159", "PR #1739", "PR #1740", "PR #1743", "PR #1744", "PR #1761", "v9.3.0", CHANGELOG 2026-12-03, CHANGELOG 2026-12-04, functions/journeys.js, functions/features.json]
---

# Client journeys (#159, done Dec 3)

The app celebrates a client's milestones and checks in after a quiet spell, **in the app only** (bell and push, no
email; his call, Dec 3). Built in four parts on Dec 3 and turned on by the last one, behind the feature switch
`journeys` (#159 "How this was resolved").

## What clients see

- **Milestones:** each achievement level newly earned (built-in and the coach's own; not habit streaks), 1, 3, 6
  and 12 months since the client was approved, and win signals (#159, PR #1739).
- **A milestone card** at the top of Home for 3 days, with **Nice!** and **Achievements**; several at once give one
  card with "+N more under the 🔔 bell". A win gets only a bell row, since Home's Signals card already shows it
  (PR #1740).
- **Re-engagement:** after 7 days with nothing logged following an active month (the Pulling away rule), a nudge at
  day 7 ("Still here when you're ready") and day 14 ("Pick up where you left off"), then nothing until they log
  again. A **Welcome back** card offers Today's workout, a 30-second check-in, or Not now; it goes once they log
  anything that day (PR #1739, PR #1740; a finished session counts, PR #1761).
- At most one milestone push a day. Nothing is back-dated: the first time the job sees a client, what's already
  earned is recorded as seen (PR #1739).
- Off for one client: **Settings → Notifications → Under the 🔔 bell → Milestones and welcome-back nudges**
  (`settings.push.journeys`) (PR #1740).

## Getting started (in place of the emails)

- **Every space has a Getting started collection in Resources**, MPT included, and each new space gets one at go-live:
  five short notes (Welcome, Your first workout, The 30-second check-in, Your first week, Two weeks in) opening on
  days 0, 1, 3, 7 and 14 after the client joined. Clients find it in More → Files → Getting started. Made once
  (marker `spaces/{sid}.gettingStartedCol`): a deleted one isn't remade, a coach's edits are kept, and a space with
  its own "Getting started" collection keeps it (PR #1744, v9.3.0).
- **The client Getting started emails stopped** in every space; old stop links still work. They weren't branded to
  the coach and MetabolicHQ paid to send them for every space (#159). The coach's day-5 "hasn't started" heads-up is
  now a push plus the Inbox note, no email (PR #1744). See [Resources and files](resources-and-files.md).

## What coaches do

- **Space settings → Client journeys** (head coaches; others read it): Milestones and Re-engagement on or off, their
  words (up to 160 characters, `{first}` for the first name), a Clients see preview, Edit in Resources › (PR #1743).
- **Inbox → Milestones**: each client's milestone, nudge and return, with **Send a note**, **Mark handled** and
  **Reopen**; coaches in the app get a Client milestones section under the bell. No coach push or email (PR #1743,
  PR #1739). See [Coach portal](coach-portal.md).

## How it runs

- `clientJourneys`, daily at 10:23 AM Eastern, in every open space for active clients, not demo accounts
  (`functions/fn-journeys.js`, logic in `functions/journeys.js`) (PR #1739).
- **Feature switch `journeys`** (Releases → Feature switches → Client journeys → Turn off now): off, the job does
  nothing; it doesn't bring the emails back (PR #1744). See [Versions](versions.md).
- Data: `spaces/{sid}/users/{uid}/journeys/state` per client (written only by the server; in Download my data;
  deleted with the account) and `spaces/{sid}/config/journeys` (head coaches write). Notice kinds `journey`
  (client) and `journeyCoach` (coach) (PR #1739). See [Research and privacy](research-and-privacy.md).
- Cost: achievements are worked out only when the client used the app, a month milestone is due, or a week has
  passed; re-engagement reads only the last 40 days (PR #1739).

## Related

[My Daily Focus](my-daily-focus.md) · [Biometrics and signals](biometrics-and-signals.md) ·
[Resources and files](resources-and-files.md) · [Coach portal](coach-portal.md) · [Spaces and roles](spaces-and-roles.md)
