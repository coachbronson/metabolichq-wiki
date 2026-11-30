---
title: Roadmap and backlog
summary: Where the backlog lives, priority rules, the current shape of open work, and the member/coach roadmap
updated: 2026-11-30
sources: ["#256", "#332", "#334", "#356", "#358", "#532", "#533", "#857", "#861", "#863", "#864", "#1222", "#1240", "#1244", "#1249", "#1296", "#1297", "#1434", "#1447", "#1472", "#1491", "#1498", "#1502", "#1503", "#1506", "#620", "#1174", "#1197", "#1163", "#1173", "#1185", "#1217", "#1153", "#1140", "#1131", "#1214", "#1215", "#1141", "#1154", "#1157", "#157", "#512", "#983", "#1089", "#1090", "#1095", "#1097", "#1099", "#1100", "#1111", "#1113", "#1119", "#1122", "#410", "#575", "#603", "#681", "#970", "#1005", "#1007", "#1010", "#1016", "#1038", "#1079", "#983", GitHub issues in mac-app, notes]
---

# Roadmap and backlog

- **Source of truth:** GitHub issues in `coachbronson/mac-app` labeled `backlog`. Pick work with the
  `mpt-backlog-picker` skill. Priority rules: [Engineering rules](../rules/engineering-rules.md#backlog-priorities).
- Lanes: `lane: features`, `lane: ops`, `lane: bugs`, `lane: rnd`. Other labels: `roadmap`, `needs-decision`,
  `client-request`, `priority: …`.

## Snapshot (2026-11-30)

90 open `backlog` issues (93 open issues in all): 56 features, 22 ops, 10 R&D, 1 bug (#1503); #678 has no lane; 11 on the
roadmap; 31 need a decision. No critical, 2 high, 27 medium, 60 low; #1100 has no priority yet. 118 issues closed
since Nov 28 (much of it built with the auto-code skill, #1222), including 11 roadmap items and 93 of the 98 opened.
**Roadmap** (he took #630, #640 and #155 off on Nov 29 and added #1502; #864, #863, #861, #857, #533, #532, #358,
#356, #334, #332 and #256 left it by closing): #1502, #805, #699, #678, #667, #643, #602, #570, #174, #167, #162.

**Closed since 2026-11-28** (each "How this was resolved" read):
- **Roadmap features:** #256 MCP server for coaches' own AI assistants (see [AI assistants](ai-assistants.md); #1491 more
  actions, tools v6; #1498 the portal page is now Integrations) · #332 new-client checklist · #334 voice notes in
  messages · #356 recipes · #358 coach custom reports · #532 coach-made achievements · #533 Community badges · #857
  SOAP notes · #861 Main coach / Head coach / Coach roles · #863 assign programs to a client, group or everyone · #864
  save a workout to a program, duplicate a program (see [Coach portal](coach-portal.md), [Training](training.md),
  [Nutrition](nutrition.md)).
- **Client and coach UX reviews** #1296 and #1297 (new portal menu; Home opens with Today), then #1434 new Home order
  and the daily quote removed, #1447 Nutrition's + sheet, #1292 edit or remove default habits, #1038 the session timer
  starts itself, #1336 soreness/stress shown 5 = good (his call), #1306 member cards show Community badges only.
- **Site and growth:** #1249 sales demo at metabolichq.app/demo (#1280, #1282, #1400), #1238 stack cost calculator
  (#1289, #1355, #1357, #1332), #1244 newsletter (first issue Tue Dec 8, only if he approves the draft), #1246 topic
  suggestions, #1405/#1407/#1484 feature spotlights and Did you know? tips, #1298 founder voice, #1461 Coach Portal
  link (see [MetabolicHQ content](methq-content.md), [Marketing site](marketing-site.md)).
- **Process:** #1472 the merge queue (PRs merge without a session watching), #1240 full end-to-end run in five
  parallel jobs (~20 min), #1276 one-journey runs, #1197 the nightly review fails without a report, #1163 release
  notes dated the day they merge, rules #1241 (questions one at a time), #1372 (finish follow-on work in the PR),
  #1222/#1341/#1366/#1415 the auto-code skill (see [Engineering rules](../rules/engineering-rules.md)).
- **Bugs:** #1283 Releases views used up his GitHub token · #1427 blog topic adds blocked by main's check · #1464
  Community @ list · #1248 · #1253 · #1185 site captcha · #1217 deal card names the space's coach · #1168 · #1208 ·
  #1230 clearer habit circles · and ~20 small ones. Won't fix / duplicates: #1261, #1265, #1269, #1287, #1290, #1323,
  #1354, #1376, #1379 (one-time end-to-end failures go on the watch list #1365).

**Waiting on him:** delete the old Firebase Admin SDK key (#1229) · save the Instagram app ID as a repo variable
(#1293) · approve the first newsletter draft (Wed Dec 2, #1244) · decisions on #1503 and #1311.

**New and still open:** #1502 Groups page reorganized for desktop (**high**, roadmap, his call Nov 29) · #1503
Community group feeds don't show (medium, bugs, needs a decision) · #1311 one-on-one programming from the client's
page (low, needs a decision) · #1506 integrations on metabolichq.app (low) · #1365 the end-to-end watch list (low, ops).

**High priority:** #805 the 2026 full functional audit (see [Acquisition readiness](acquisition-readiness.md)) ·
#1502 Groups page. (#1197, #1240, #1248, #1283, #1400, #1427, #1464 and #1472 were high and closed.)

**Medium (selection):** roadmap: #699 change a space's main coach (needs decisions) · #602 progress photos (needs a
decision) · #570 free coach marketplace · #174 integrations · #167 import clients from other apps · #162 wearable
sync. Others: #382 client add-ons · #634 import a returning client's history · #355 recipe/meal import · #478
rep-max table · #479 suggested weights · #858 diet presets · #859 testimonial signal · #413 workouts as PDF · #423
tell suggesters when their request ships · #742 MCP skill toolkit · #746 coach-written waivers · #381 HIPAA-ready
(deferred) · #862 custom builds offering (R&D) · #1140 competitor websites (R&D) · ops: #657 end-to-end coverage,
#1005 release watch drill, #1007, #1090 split the portal e2e area, #1153 server error rate, #1173 the site's
secrets in production (needs a decision).

**Low (recent):** #667 test emulators to firebase-tools 15 · #678 `clientAcctOn()` error noise (still no lane) ·
#1164, #1165, #1166, #1170, #1182, #1193 audit findings (ops) · #876 unused data-layer calls · #1131 Resources drip
from a program start (R&D, needs a decision) · #974 round robin scheduling. Earlier: coach add-on marketplace #633,
GLP-1 module #628–#632 (off the roadmap Nov 29), Fasting tracker #640 (off the roadmap), Challenges #639, #642, #643,
#637, #641, #644, #607.

The nightly update refreshes this snapshot; GitHub is always the live list.

## Roadmap shape (public)

- **Members:** remembered/usual swaps, health-app and wearable integrations, deeper nutrition and coaching.
- **Coach partners:** own branding, separate client space, coach dashboard (done); business metrics like
  retention/churn; automation connections (Zapier/Make/webhooks; the portal's Integrations page is their home, #1498); cohort trend analysis with advanced AI
  ("Coming soon"). A "cohort" = a coach's whole client list; cohort reporting is for coaches (#158).
- Future ideas he named: AI-augmented holistic client analytics; client video self-recording with coach feedback
  (#155, off the roadmap since Nov 29); alerts from metric combinations for coaches and clients (good and bad trends).

## Related

[Versions](versions.md) · [Coach portal](coach-portal.md)
