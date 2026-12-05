---
title: Versions and release history
summary: Version scheme, what each major version introduced, current version, release process after beta
updated: 2026-12-05
sources: ["#1767", "#1764", "#1772", "#1778", "#1765", "#1783", "#1784", "#1776", "#1780", "#1787", "v10.2.0", CHANGELOG 2026-12-05, "#1757", "#159", "#1747", "#1748", "#1741", "v10.0.0", CHANGELOG 2026-12-04, "#1690", "#1696", "#1705", "#1715", "v9.2.0", CHANGELOG 2026-12-03, "#1650", "#1623", "#1564", "#1667", "#1625", public/js/releasenotes.js, CHANGELOG 2026-12-02, "v8.128.0", "#1521", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01, "#570", "#602", "#634", "#643", "#699", "#174", "#1537", "#1564", "v8.110.0", "#256", "#1163", "#1421", "#1472", CHANGELOG 2026-11-29, "#1174", "#1183", "#1205", "#1210", "#1213", "#1134", "#1136", "#1138", "#1139", "#1129", "#1163", CHANGELOG 2026-11-27, CHANGELOG 2026-11-28, "#1081", "#1085", "#1086", "#1093", "#1107", "#1110", "#1112", "#410", "#575", "#603", "#681", "#1005", "#1017", "#1020", "#1022", "#1024", "#1025", "#1026", "#1035", "#1052", "#1073", "#1076", "#993", "#996", "#999", "#1004", "#1068", "#1069", CHANGELOG 2026-11-25, CHANGELOG 2026-11-26, "#666", "#681", "#960", "#967", "#971", "#973", "#975", "#976", "#977", "#978", "#979", "#983", CHANGELOG 2026-11-24, "#951", "#956", "#960", "#962", "#964", "#966", "#967", CHANGELOG 2026-11-23, "#919", "#920", "#922", "#925", "#928", "#939", "#946", CHANGELOG 2026-11-22, CHANGELOG, public/js/config.js, notes, "#575", "#320", "#645", "#649", "#653", "#654", "#655", "#681", "#700", "#701", "#722", "#620", #751–#755, #806, CHANGELOG 2026-11-20, CHANGELOG 2026-11-21, "#815–#849", "#865", "#872", "#874", "#878", "#880", "#883", "#891", "#893", "#897", "#902", "#904", "#905"]
---

# Versions and release history

- Shown as **Version x.y.z** at the bottom of Help and in the portal sidebar (`APP_VERSION` in `public/js/config.js`).
  **Out of beta since 10.0.0** (Dec 4, 2026; #1757): no BETA label and no stage setting any more (`APP_STAGE`
  removed). (Previously shown as "BETA x.y.z".)
- Major number = big feature area, middle = new features, last = fixes. Bump with every release.
- Current on main, 2026-12-05: **10.2.0** (an import's Needs a look can swap to a new exercise that's added to the
  library, #1767 part 3; `APP_VERSION` in `public/js/config.js`). Merged Dec 4 and on staging; medium or high risk,
  so it goes live 24 hours after its staging run passes unless promoted sooner (#1767 "How this was resolved").
  (Previously 10.0.0 on Dec 4, out of beta, #1757.)
  Merged is not live: medium- and high-risk changes wait 24 hours on staging, so release notes carry the day each is
  dated the day its PR merges (#1163). (Previously 10.0.0 on Dec 4; 9.2.0 on Dec 3; 8.135.1 on Dec 2; 8.128.0 on Dec 1; 8.110.0 on Nov 30; 8.87.0 on Nov 28; 8.83.1 on Nov 27; 8.77.0 on Nov 26; 8.71.1 from
  Nov 23, #951.) The notes dated Dec 1–10 for changes live Nov 25–27 were re-dated (#1163 closed, PR #1350).
- **Release notes** for people who use it: `public/js/releasenotes.js` (104 notes backfilled from 5.0), shown on
  **What's new** in the app (tap the version at the bottom of Help), in the coach portal (Help → What's new, or the
  version under the menu) and publicly at **metabolichq.app/releases**. Clients see their own notes; coaches see
  clients' and coaches'; internal notes are never shown. Every visible change adds one (#320, #919, #920, #922; see
  [Engineering rules](../rules/engineering-rules.md#release-notes)).
- Full detail: mac-app's change log, one file per entry under `changelog/` since Nov 22 (`CHANGELOG.md` is the
  index; #939).

| Major | Area |
|---|---|
| 1.0 | Training (workouts, logging, timers, history, reports) |
| 2.0 | Coach portal |
| 3.0 | Biometrics |
| 4.0 | Nutrition (food diary, macros) |
| 5.0 | Coaching calls on video in the app (Daily) |
| 6.0 | Coaches write their own programming; MPT Programming becomes an add-on |
| 7.0 | Signals from combinations of a client's numbers |
| 8.0 | MPT Coach (AI coach) |
| 9.0 | Integrations: coaches' AI assistants, webhooks and API (Dec 2, 2026; #1690) |
| 10.0 | Out of beta (Dec 4, 2026; #1757), shipped with import for one person (9.5.0) and You in the portal (9.6.0) |

A major version gets a full end-to-end test before rollout.

## Timeline

- 2026-10-29: first in-app session form on the Google Sheet version.
- 2026-10-30: moved to Firebase; change log moved into the repo.
- 2026-11-14/15: 8.66.0 Masters Collective removed (#608); 8.66.1 account switch fix (#404).
- 2026-11-15: 8.66.2 Help review (#616); 8.66.3 "Provided by MetabolicHQ" instead of "Hosted by" (#618); 8.66.4
  badge images cache fix (#621); 8.67.0 Help in the coach portal (#645); 8.67.1 portal Help video (#649).
- 2026-11-16: 8.68.0 Program calendar workout menu: Approve, Approve all pending this week, Edit, Copy, Delete (#653);
  8.68.1 Help review (#654); 8.68.2 workout screen card Skip/Undo crash fixed (#655).
- 2026-11-17: 8.69.0 coaches change their business name on Your brand (#700); 8.70.0 Change the main coach card that
  opens a support request (#701). Same day: Content-Security-Policy enforced on metabolichq.app and the portal
  (#693, #697), then the app on Nov 18 (#708).
- 2026-11-18: 8.70.1 Help review (#722). Same day: `functions/index.js` split into area files with no behaviour
  change (#724–#739; see [Acquisition readiness](acquisition-readiness.md)).
- 2026-11-19: server split finished (#762–#779); app split started (#780, #809); the Nov 19 nightly review's fixes for
  payments, partner sign-up, memberships, privacy and calls (#751–#755, #787–#804); a page tapped right after a
  refresh stays open (#806, #811, #814). No version bump.
- 2026-11-20: the app split finished (3.3–3.13, #815–#846; `start.js`, #849); the Nov 20 nightly review's 13 fixes
  (#816, #817–#830); Trust page at metabolichq.app/trust and Help links to it (#865, #872); deploys one at a time
  (#833); late Workouts load fixed (#848). No version bump.
- 2026-11-21: the portal split, start to finish (#874–#903, tidy-up #905); report names escaped (#880); server calls
  matched to their triggers and nearly all tested (#785, #873, #884–#892); the unused-function tripwire `apiUsage`
  (#893); the code map (#883); the coach app's Clients list no longer goes blank for a client with no name or email
  (#891); the e2e runner's emulator-memory and midnight-UTC fixes (#897, #904). No version bump.
- 2026-11-22: 8.71.0 What's new and release notes (#919, #920, #922); status page linked from Trust and Help (#917,
  #918); Privacy Policy and Terms moved to metabolichq.app and worded for MetabolicHQ (#925); type checking with no
  type errors (#909–#913); every scheduled job moved to Google Cloud (#928, #930–#938); CoachRx on the Compare page
  (#908); change log one file per entry (#939).
- 2026-11-23: one deploy workflow for production and staging (#946); 8.71.1 Help review (#951); staging as a
  production mirror, demo data reset weekly, and a staging preview of each PR (#681, #950–#965); the owner's first
  sign-in without two-step shows the set-up screen (#964, #966).
- 2026-11-24: **the staging gate is on** (#681 build step 4, #971–#979): merges deploy to staging first, with smoke
  tests, Promote and the Releases page in the Monitor and the portal; the Staging inbox fix (#967); food diary ‹ Back
  keeps the day (#666, #981); Payments page shows the newest load (#976, #980); staging demo clients with real Stripe
  test-mode billing (#960, #982, #985); scheduled Claude jobs and the owner's reminders run from Google Cloud (#983,
  #984, #986, #989). No version bump.
- 2026-11-25: **#575 and #681 closed.** The drift check (#993, #994, #996, #1006), the post-deploy watch and Roll
  back (#999, #1004), Releases updating by itself (#1000–#1002, #1070, #1071), feature switches (#1064–#1066) and
  release messaging (#1036, #1040, #1042, #1043, #1051). Check-ins become a self check-in: 8.72.0 private notes
  (#1020), 8.73.0 save partway and Skip (#1025), 8.74.0 check-in reminders (#1026), 8.74.1 the wrap-up sheet says
  it's shared with the coach (#1052). 8.75.0 client groups stage A1 (#1035); groups A2 through the server (#1059).
  Also every day opens and Skip this workout (#970, #1009), phase angle and visceral fat (#856), drip sections in
  Resources (#860), Name in the app and who can change the brand (#710, #1033).
- 2026-11-26: 8.76.0 groups A3, a group's coaches are its clients' coaches (#1073); 8.77.0 groups A4, coach views by
  group (#1076); Files back buttons (#1060, #1045, #1062). 8.78.0 groups B1, Resources shared with a group (#1081);
  8.79.0 B2, message a group (#1086); 8.80.0 one custom check-in per space (#157, #1093); 8.81.0 B4, group calls
  (#1107); 8.82.0 C1, a group's own Community feed (#1110); 8.83.0 C2, Cohort reports by group (#1112); 8.83.1 Help
  review (#1085). **#410 client groups closed.** Also MetabolicHQ social media (#1101–#1104, #1114–#1116, #1120),
  blog Approve on a draft behind main (#1117, #1123), the Releases end-to-end banner (#1084, #1103), the demo video
  out of the repo (#1105, #1109), and more portal journeys for #657 (#1078, #1083, #1087, #1088, #1096, #1118).
- 2026-11-27: 8.83.2 Help review (#1129); 8.84.0 Resources drip for existing clients (#491, PR #1134); 8.84.1–8.84.3
  client view shows Resources on Files, your own Signals and the clients' What's new card (#1135, PRs #1136, #1138,
  #1139). Also group call recording and coaches-only AI notes (#1095), body comp signals (#1016), the track record
  (#620 §1, #1137; **#620 closed**), the blog go-live from production's commit (#679, #1122), the issue-label rules
  and workflow (#1141), the naming and yearly-audit rules (#1154, #1157), and the 2026 full functional audit started
  (#805).
- 2026-11-28: My Daily Focus (#1174, closed): data and rules (PR #1183), 8.85.0 the client page (PR #1205), 8.86.0
  the coach side (PR #1210), 8.87.0 habit-streak achievements (PR #1213). Calls → New call search (#1177). The audit's
  checks and new end-to-end journeys (#805). Then: 8.88.0–8.89.0 SOAP notes and SOAP AI drafts (#857); 8.90.0 Save
  to a program and Duplicate (#864); 8.91.0 and 8.94.0 clients edit, remove and restore default habits (#1292);
  8.92.0 Community engagement badges (#533); 8.92.1 Help review; 8.93.0, 8.95.0, 8.98.0 and 8.100.0 the coach UX
  review (shorter portal menu, Clients, the 7-tab client page, Your brand in two parts; #1297); 8.96.0 program
  assignment (#863); 8.97.0 voice notes in messages and 8.99.0 in check-ins (#334). The client UX review (#1296) went
  live the same evening. The merge queue's work began (#1472).
- 2026-11-29: 8.101.0 recipes (#356); 8.102.0–8.103.0 coach achievements and their editor (#532); 8.104.0 custom
  reports (#358); 8.105.0 Main / Head coach / Coach roles and 8.107.0 Remove from team (#861); 8.106.0 the
  MetabolicHQ newsletter switch (#1244); 8.108.0 the new-client checklist (#332); 8.109.0 session times (#1038);
  **8.110.0 AI assistants** (#256, #1491). Also the Home order and no daily quote (#1434), Nutrition's + sheet
  (#1447), the merge queue live at 1:37 PM (#1472) (`public/js/releasenotes.js`; CHANGELOG 2026-11-29).
- 2026-11-30: the portal's AI assistants page became Integrations (#1498). 8.111.0 and 8.115.0 the coach directory
  and metabolichq.app/coaches (#570); 8.113.0–8.114.0 changing a space's main coach and re-joining (#699);
  8.116.0–8.118.0 and 8.120.0 body fat from a tape measure, the Navy method (#1537); 8.119.0 Leads and discovery calls
  (#643); 8.121.0–8.122.0 progress photos in the app and portal (#602); 8.123.0 Webhooks and API (#174). Also the
  Groups page for a computer and type-to-complete pickers (#1502), metabolichq.app/integrations (#1506), the AI
  assistant import (#1564), MetabolicHQ instead of "Metabolic Performance Training" in shared text (#1560), desktop
  layouts (#1569), and the Actions budget fix (#1521) (CHANGELOG 2026-11-30).
- 2026-12-01: 8.124.0–8.125.0 more than one progress photo set a day (#602); 8.126.0 and 8.128.0 importing a
  returning client's history, app and portal (#634); metabolichq.app/developers and the API at /api/v1 (#174);
  8.129.0 the Imported tag in the app and 8.130.0 Client Data Import from a spreadsheet (#1564, #1666); 8.131.0
  + Add exercise (#1623); 8.131.1 Help matches the new Settings groups (#1625); 8.132.0 program import in the portal,
  8.134.0 exercise videos in the template, 8.135.0 tappable links in exercise notes and 8.135.1 the public guide
  (#1650; see [Program import](program-import.md)); 8.133.0 Leads & calls, one portal page (#1667). Also two-step
  entries named MetabolicHQ (#1560), every day from ‹ › and Pick a day (#1642), progress photo fixes (#1614, #1677)
  and the barcode scan (#1639) (CHANGELOG 2026-12-01, 2026-12-02).
- 2026-12-02: 8.136.0 the screen stays on during a workout (#1696); **9.0.0 Integrations**, the owner's call: AI
  assistants (#256, #1491) and webhooks and API (#174), after a full end-to-end run (159 of 159, #1690); the 9.0
  announcement draft waits on the Content page for him to send or skip (#1024); 9.1.0 finished workouts no longer
  post to Community (#1705); 9.2.0 the Leads tab's email list and Export CSV (#1715, with the site's email box,
  `GET /v1/leads` and the assistant's `leads` tool). Also the site's new screenshots and /switch (#1660), the
  Content page in the portal (#1721) and Instagram posting only to @metabolichq (#1711) (CHANGELOG 2026-12-02).
- 2026-12-03: the MetHQ Monitor's Content page gets Blog, Social and Newsletter tabs (#1721); the nightly review's
  fixes (empty Community feed wording, the screen kept on on a day with no cards) (CHANGELOG 2026-12-03). Then
  9.2.1 the Help review's Community answers (#1741); client journeys on behind the feature switch `journeys`, with
  9.3.0 the Getting started collection in place of the Getting started emails (#159; see
  [Client journeys](client-journeys.md)); 9.4.0 benchmarks in custom reports (#1747); the program template's
  `metcon_title` column (#1748); 9.5.0 program import for one person (#1757 part 1) (CHANGELOG 2026-12-03).
- 2026-12-04: 9.6.0 **You**, the main coach's own training, first in the portal's Clients (#1757 part 2);
  **10.0.0 out of beta** (#1757 part 3; full run 163 of 163); the 10.0 announcement draft waits on the Monitor's
  Content page for him to send or skip (CHANGELOG 2026-12-04). Later the same day: **10.1.0** the exercise library's
  Exercises page and Add an exercise in the portal (#1767 parts 1–2; see [Coach portal](coach-portal.md)); **10.2.0**
  swap an import's exercise to a new one, added to the library (#1767 part 3; see [Program import](program-import.md));
  the program template in plain ASCII with `#` guide rows (#1764) and its score column renamed `metcon_score` (#1772);
  program imports and their Undo listed in Programs (#1778); the swap picker no longer faded (#1765); My program →
  Deselect all (#1784) and a program's workout kept apart from a one-on-one (#1783) (see [Training](training.md));
  the prospect demo pages deleted (#1780) and program import marketed as "a whole program in one upload" (#1776);
  MetabolicHQ's Instagram renamed @metabolichq.app (#1787) (CHANGELOG 2026-12-04).
- 2026-12-05: the nightly review's fixes: Swap for after Keep the name keeps the new exercise, and an undone import
  lists the new exercises it left in the library (#1767; CHANGELOG 2026-12-05).
- 2026-10-31 → 11-14: desktop layout, backups, achievements, reports, check-ins, video library, then the 2.0–8.x
  releases above, plus spaces (multi-coach), memberships, partner program, Monitor.

## After beta (#575, done Nov 25)

Continuous delivery, not scheduled releases (#575, closed Nov 25): the staging gate (#681), the post-deploy watch
and Roll back, feature switches (#1022), a public release page (#320) and release messaging (#1024). Left in #1005:
watch the first real watches on production, see the alert email arrive, do one Roll back drill, and review the
50-request floor after a week (#575 "How this was resolved"). Nov 27: the watch runs on production, mostly "too
quiet to tell", with two "worse" verdicts from slow requests right after a deploy (likely cold starts); a reminder
on Dec 2, 9:41 AM counts a week of verdicts and decides the floor (PR #1152); the Roll back drill waits for him
(#1005).

**Development and staging area** (#681, closed Nov 25): a preview link on staging for every PR; staging as a true
mirror of production; seeded demo data reset weekly; the staging gate; the nightly drift check. His decisions
(Nov 22, #681):
- Low-risk changes go to production as soon as the staging smoke tests pass; medium- and high-risk changes wait on
  staging **24 hours**, then go on their own unless he taps **Promote** in the Monitor sooner.
- Urgent incident fixes skip the 24 hours once smoke tests pass (medium/high still need his OK).
- A waiting medium/high change holds back what merged after it.
- No partner coaches on staging or preview links yet; revisit when early-access coaches are chosen (#575).
- Staging data resets weekly by a scheduled Cloud Function, plus a reset link (portal Maintenance page).
- Full journeys against live staging, instead of the smoke tests, get their own issue when wanted (#681).

**How it works now (gate on since about 5:45 PM, Nov 24; #681, mac-app CLAUDE.md, #979):** a merge to main
deploys to staging, not production. The staging smoke tests run there (11 checks: app, portal and site load on phone
and desktop, a sign-in link email reaches the Staging inbox, a sign-in works, food search and MPT Coach answer;
`staging-smoke.yml`, #971). A scheduled function, `releasePromote`, checks every 15 minutes and starts **Promote**
(`promote.yml`), which deploys one exact commit that passed on staging (#971, #975):
- **Low risk:** within 15 minutes of its staging run passing. **Medium and high:** 24 hours after that, each on its
  own clock. The risk is the PR's Blast radius "Risk:" line; a PR without one counts as high (#975, #979).
- Changes go out **in merge order**; a low-risk change behind a waiting one waits with it. **Hold** stops a change and
  everything after it. A promote that failed is never retried on its own; the owner gets a security alert and a
  **Try again** on its card (#975, #988).
- "Merged" no longer means "live": status updates say "merged; on staging". An urgent fix is labeled `incident` and
  the owner promotes it once the smoke tests pass. Undo: delete the repository variable `RELEASE_GATE` (mac-app
  CLAUDE.md).

**The Releases page** (MetHQ Monitor on the phone, #977; portal Platform → Releases on a desktop, #978): stages PR
open, On staging, Promoting, Being watched, Live; **Promote now**, **Promote all on staging**, Hold, Release the hold,
Re-run smoke tests (#988).
- Staging cards say when each change goes live by itself ("Live 12:15 AM Thu", "In line · live …", "On hold",
  "Needs you"), and the Next line names the change it waits for (#995).
- **Live** lists everything that went live in the last 24 hours, newest first, each with the changes it took
  (owner, Nov 25; #1068, #1069).
- **It updates by itself** (owner, Nov 25: "I have to keep hitting refresh"): a Google Cloud check, `releaseCheck`,
  reads GitHub every 15 seconds while a Releases page is open (once a minute otherwise); the pages ask the server every
  5 seconds and change a run's card as soon as it starts or finishes, without waiting for the view's rebuild (#1521,
  PRs #1534, #1536, #1561). (Previously, Nov 25–30, the `release-signal.yml` workflow posted each change to a public
  `releaseSignal` endpoint and pages checked every 20 seconds (#1000–#1002, #1070, #1071); it ran about 2,500 times a
  day and helped use up the Actions budget on Nov 30, so he OK'd switching it off at 5:57 PM and it was removed.) The view loads in a few seconds (#1029, #1030).
- **Drift check:** `drift-check.yml` compares staging with production every night at 3:07 AM (started from Google
  Cloud, `driftCheckStart`): Firestore indexes and rules, Storage rules, functions and their settings, scheduled jobs
  and sign-in settings. Read only; a part it couldn't read never counts as a match. The one expected difference:
  text-message two-step codes are on production only (owner, Nov 23). Its status sits next to Refresh, with **Run it
  again** (#993, #994, #996, #1006, #1069).
- The drift check now reports a rules difference as "differs: staging and production differ from line N", plus which
  side has main's rules (previously everything was "only on production"; #1421, PR #1422).
- The Releases views read GitHub through one shared view, refreshed at most every 90 seconds; Promote now and the
  scheduled promote always read fresh (#1283, PR #1284).
- **Being watched** (owner's decisions, Nov 25; #999, #1004): for an hour after each deploy to production,
  `releaseWatch` (every 5 minutes) compares requests, server errors and the slowest 5% with the same length of time
  before. "Worse" needs 50 or more requests: server errors at least double, at least 1 point higher and 5 or more; or
  the slowest 5% at least 50% and 0.5 s slower. The first time it looks worse, the owner gets one email and the
  scheduled promote pauses. Its ⋯ menu has **Roll back** (puts back the previous version through Promote, holds the
  changes that came off, never undoes saved data; asks first) and **It's fine**. Nothing rolls back on its own.
- **Feature switches** section (#1066): see below.

**Feature switches** (#1022, closed Nov 25; merged with his OK, medium risk). His spec (Nov 25): only for feature
issues; a feature is on at deploy unless he uses its switch; just a turn-on date and an instant off; no staged
rollout, because MPT is a working coach space, not a test space (this replaced #575's MPT-first rollout).
- The switches are listed in `functions/features.json`; each feature PR that wants one adds it. The first is
  `journeys` (Client journeys, Dec 3; #159; see [Client journeys](client-journeys.md)). (Previously none.) Screens
  check `API.featureOn(key)`.
- In Releases, each switch's ⋯ menu: **Set a date** (Eastern, 9:00 AM by default, his choice), **Turn off now**,
  **Turn on now**; plus a turn-on calendar.
- Coaches get notices by email 7 days, 3 days and the day of a turn-on date (`featureWork`, daily 8:23 AM), Coach
  Home shows a **Coming up** card for the next 7 days, and the Monday digest has a Turning on soon section.
- A switched feature's release note stays hidden while it's off, and is dated the day it turns on.
- 30 days after a feature turned on, `featureWork` opens a backlog issue to take its switch out (his choice).
- Open: #1079, the Monitor's live refresh resets a half-filled Set a date form.

**Release messaging** (#1024, closed Nov 25; his decisions Nov 25):
- **What's new card** on the app's Home (clients) and the portal's Coach Home (coaches): new features (release notes
  of kind New) since the person last had the card, once. No "notable" flag: every feature counts as a change to how
  coaches work; Improved and Fixed go only to the What's new page, /releases and the digest (#1036).
- **Monday coach digest**, 8:17 AM Eastern, to every coach (main and team, every space, MPT too): last week's notes,
  For you and For your clients. A **Weekly MetabolicHQ updates** switch in Settings → Notifications turns it off
  (#1040). The first real one goes out Mon Nov 30.
- **Service status**: he sets Operational / Degraded / Incident in the MetHQ Monitor, for every space or the ones he
  picks. A banner shows in the app and the portal, and on the Trust page for every-space status (which keeps the
  Better Stack link). An incident emails the affected spaces' coaches when it starts and when it's resolved
  (#1042, #1043).
- **Major version announcement**: from 9.0, the Monitor's Content page has a draft email listing the new version's
  features; he edits it, then sends it to coaches (clients optional) or skips it (#1051).

## Related

[Architecture](architecture.md) · [Engineering rules](../rules/engineering-rules.md)
