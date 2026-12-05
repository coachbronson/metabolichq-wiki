---
title: Help, how-to videos and support
summary: The app's Help page, tagged how-to videos, Ask MPT Coach, support tickets, review rules after e2e runs
updated: 2026-12-05
sources: ["#1780", "#1767", "#1784", "#1783", "#1778", "#1764", "#1772", CHANGELOG 2026-12-04, "#1757", "#1741", "#159", CHANGELOG 2026-12-03, CHANGELOG 2026-12-04, "#1701", "#1696", "#1705", "#1715", "#1721", CHANGELOG 2026-12-02, "#1625", "#1129", "#1168", "#1174", "#1214", "#1085", "#998", "#1036", "#1040", "#972", "#951", "#910", "#918", "#920", "#925", "#320", "#321", notes, mac-app CLAUDE.md, public/js/help.js, e2e/howto/, "#616", "#618", "#645", "#649", "#654", "#655", "#685", "#700", "#701", "#722", "#834", "#872", "#840", "#885", "#1335", "#1407", "#1484", "#1452", CHANGELOG 2026-11-29]
---

# Help, how-to videos and support

- Everything lives on the app's **existing Help page** (no separate support page): Help topics plus how-to videos,
  tagged and searchable by topic/functional area. All spaces may see the MPT/Coach Bronson-branded videos.
- Version number at the bottom, no longer labeled BETA since 10.0.0 (#1757); "Provided by MetabolicHQ" mark beside it (v8.66.3; previously
  "Hosted by", #618). Under them, links to the **Privacy Policy** and **How your data is handled** (the Trust page,
  metabolichq.app/trust), each in a new tab; new FAQ answers for clients and coaches link the Trust page, and the Help
  journey checks both links and that searching "trust page" finds the FAQ (#319, #872). A **Status** link sits
  beside them, and the FAQ "Is the app down?" (in the app and the portal's Help) points to status.metabolichq.app,
  then your own connection, then Contact support (#321, #918).
- The version line reads "Version 10.0.0 · What's new" (on main, Dec 4; previously "Version BETA x.y.z", #1757) and opens **What's new**, the release notes grouped by
  day; coaches see clients' and coaches' notes with Everything / For clients / For coaches chips. The portal's Help has
  a third tab, **What's new** (#320, #920; see [Versions](versions.md)).
- **What's new card** (#1036): new features show once on the app's Home (clients) and Coach Home (coaches); See
  what's new opens the page. Coaches also get the Monday digest by email, which they can turn off (#1040).
- The Privacy Policy and Terms are site pages now (metabolichq.app/privacy and /terms); the app's old addresses
  redirect, so Help's links keep working (#925).
- **Ask MPT Coach** from Help (Premium spaces only; see [MPT Coach](mpt-coach.md)).
- Help topics: `public/js/help.js`. Video scripts: `e2e/howto/videos.py`; re-made by the "How-to videos" workflow.
- **Coach portal Help** (v8.67.0, #645): the same `help.js` feeds a ? on every portal page, with **Coach portal** and
  **Client app** tabs. Coach walkthroughs name their portal pages in a `portal` field. How-to video **Help in the
  coach portal** (`portal-help`, 32 s) and the end-to-end journey **Portal Help** (areas portal and messaging) came
  with v8.67.1 (#649).
- **After every full end-to-end run**, check Help and video steps against what changed; fix and re-make as needed
  (first job of the next working session after a nightly run). The review now covers the portal's Help too: a new
  portal page gets a coach walkthrough, and portal videos (`PO` in `videos.py`) are checked like the app's (mac-app
  CLAUDE.md rule 8, #649).
- Help review Nov 16 (v8.68.1): the Program calendar walkthrough explains pending review workouts and approving them
  from the workout menu; One-on-one workouts gets the same shortcut (#654). The "skip" how-to video taps card Skip, so
  its recording may show the old error and should be re-made (#655).
- Help review Nov 17: nothing to change (#685). The "Your brand and sign-up link" topic and the `your-brand` video
  steps were updated with the Business name and Change the main coach cards (#700, #701).
- Help review Nov 18 (v8.70.1): the Your brand walkthrough and video already matched; the coach portal walkthrough's
  menu list now says Your brand holds the sign-up link, business name, logo and colors. No MPT Coach changes (#722).
- Help review Nov 20: Help walkthroughs, portal Help and video scripts still matched (mostly code moves and the
  #816 fixes); MPT Coach's rules now say the owner's report shows no question or answer text (#834).
- Help review Nov 21: everything still matched, including the new Privacy Policy and Trust page links and their FAQ
  answers (#872). MPT Coach got test question 50: who can see my data and where to read how it's handled (#885).
- Help review Nov 22: Help, videos and MPT Coach still matched the portal moves, the Clients list fix (#891) and the
  tripwire (#910).
- Help review Nov 23 (v8.71.1, #951): a new client walkthrough **What's new in the app** (the version line at the
  bottom of Help is the way in; no Take me there button); the portal walkthrough **Help in the coach portal** now
  describes the What's new tab and the version line under the menu; MPT Coach test question 51 (where to see what
  changed). The portal Help video's steps are unchanged and it doesn't show the What's new tab (CHANGELOG 2026-11-23).
- Help review Nov 24: nothing to change; review marker moved to 5b65fe1 (#972).
- Help review Nov 25: nothing to change; review marker moved to fd2680e (#998). Help topics changed with the
  features since (check-ins, groups, Your brand, Finances, Resources, biometrics; CHANGELOG 2026-11-25).
- Help review Nov 26 (v8.83.1, #1085): filled the gaps from 61 commits: the Home What's new card, Groups and the
  What's new and Coming up cards in "The coach portal", shared check-in notes on a client's overview, new FAQs for
  the service status banner and the coaches' Monday updates email, check-in "answers" (custom check-ins). MPT Coach
  gets seven new app-help test questions (58 in all). How-to videos still matched (CHANGELOG 2026-11-26).
- Help review Nov 27 (v8.83.2, PR #1129): "Using Community" says team feeds have no topics or @ tags and finished
  workouts aren't shared there; "Daily check-in" says the coach sees your answers (not "ratings"); owner-only Social,
  Releases, Add-ons and Roadmap pages have no Help entries (CHANGELOG 2026-11-27).
- My Daily Focus (#1174, Nov 28) rewrote the check-in topic and added a Goals and habits topic, two coach walkthroughs
  and a portal video script (`client-goals-habits`). The videos were made once it reached production (#1214 closed,
  PR #1387): new client video **goals-habits** ("Change your goals and habits") on the Goals and habits topic, the
  coach video client-goals-habits, and daily-check-in re-made.
- Help review Nov 28: the data export topics list goals, habits and habit_days; new MPT Coach questions; two video
  captions (CHANGELOG 2026-11-28).
- The client how-to videos were re-made after the client UX changes (#1335, PR #1389). New videos Nov 29: voice notes
  and recipes (PR #1469, #334, #356), and "Did you know?" how-tos for clients and coaches (CHANGELOG 2026-11-29).
- Help's app tour says Home shows "your coach's deals and discount codes when your coach has added some" (#1168, done
  in PR #1492; previously it said Coach Bronson's deals to every client).
- **Help review Dec 1** (#1625, 8.131.1): Settings on a phone is a short index of groups (Notifications, Workouts &
  timer, Nutrition, Units & look, Devices & calendar, Privacy & security) and Help names the group in every Settings
  path; the portal Help names the client page's sub-tabs. Still to fix in the app: the Settings index's "Units & look"
  row says "Theme, units and the daily quote", though the daily quote was removed (#1625).
- **Help review Dec 2** (#1701): each feature PR since Dec 1 had already updated its Help and video captions, so Help
  and the videos were unchanged; MPT Coach gets three app-help test questions (76 in all): adding an exercise to a
  day, logging a missed workout from earlier in the week, and watching a video linked in the coach's instructions.
- **Help review Dec 3** (#1741, 9.2.1): two Community FAQ answers still said finished workouts are shared
  automatically; they now say only what you post shows, and only your coach sees your workouts. MPT Coach reads the
  same FAQ; its app-help test questions are now 78 (a workout that didn't show in Community, the screen staying on)
  (CHANGELOG 2026-12-03).
- New Help topics Dec 3–4: Milestones and welcome back (clients) and the coach walkthrough Client journeys
  (#159); Import workouts for one person (#1757 part 1); Your own training in the portal (You) (#1757 part 2);
  benchmarks in Build your own reports (#1747); the `metcon_title` column in Fill in the program template (#1748).
- New Help since: "Does my screen stay on during a workout?" (#1696), Community's "Why didn't my workout show up in
  Community?" (#1705), the Leads email list and Export CSV steps and a new "Your email list" step in the Leads video
  (#1715), and a portal Help topic for Content, owner only (#1721).
- **The daily help-review Claude job (7:45 AM) also keeps the interactive demo in sync** (#1452, PR #1453; narrowed
  to /demo by his call, Dec 4, #1780, PR #1782): it checks only metabolichq.app/demo's guided tours
  (`site/demo/tours.js`) and page text (`site/demo/index.html`) against the day's app and portal changes, fixes drift
  in its own demo-sync PR touching only those files, and reports "Demo: up to date". (Previously it also checked the
  one-prospect pages in `site/demos/`, deleted Dec 4.)
- **Help review Dec 4** (CHANGELOG 2026-12-04): Help was already current; MPT Coach got two app-help test questions
  (the "3 months in!" milestone card and turning it off; where the Getting started notes are, in Files), 80 in all;
  the app tour video's Home caption now says new things come first, like a milestone card.
- New Help since: Deselect all and the program's workout kept apart from a one-on-one (#1784, #1783); the Exercises
  page walkthroughs (Add an exercise to your library; Your exercise list: edit, rename or remove; Exercises spaces
  added: promote or merge, owner only) (#1767); the import topics' Swap for a new exercise, where program imports'
  Undo is, the template's `#` guide rows and `metcon_score` (#1767, #1778, #1764, #1772).
- **"Did you know?" tips** (#1407, PRs #1440 and #1443): the Monday coach digest ends with one coach tip a week,
  skipping what the space already uses; clients' Home gets a Did you know? card, one tip a week, with Show me / Got
  it. Since his rule of Nov 29 they are **how-tos for less-used functions** (15 for clients, 14 portal ones for
  coaches), each a short version of a Help topic, not feature descriptions (#1484, PRs #1486 and #1488).
- New Help topics Nov 28–29: coaches' AI assistants (four topics), Build your own reports, the new-client checklist,
  your own achievements for clients, the MetabolicHQ newsletter switch; for clients, Build and log a recipe. Help
  topics can carry `owner: true` for owner-only pages such as Leads (CHANGELOG 2026-11-28, 2026-11-29).
- Code: Help, the FAQ and contact support are in `public/js/page-help.js` since the app split (#840).
- Support: main coaches open tickets to MetabolicHQ (free-tier tagged); replies in portal and email; Support is also
  answerable from [MetHQ Monitor](methq-monitor.md).
- Planned: tell suggesters when their request ships, and announce launches (#423). (User-facing release notes done
  Nov 22, #320.)

## Related

[Engineering rules](../rules/engineering-rules.md)
