---
title: Roadmap and backlog
summary: Where the backlog lives, priority rules, the current shape of open work, and the member/coach roadmap
updated: 2026-12-01
sources: ["#570", "#643", "#699", "#602", "#174", "#634", "#1537", "#1564", "#1560", "#1569", "#1521", "#1530", "#1575", "#1579", "#167", "#355", "#267", "#1595", "#1582", "#256", "#332", "#334", "#356", "#358", "#532", "#533", "#857", "#861", "#863", "#864", "#1222", "#1240", "#1244", "#1249", "#1296", "#1297", "#1434", "#1447", "#1472", "#1491", "#1498", "#1502", "#1503", "#1506", "#620", "#1174", "#1197", "#1163", "#1173", "#1185", "#1217", "#1153", "#1140", "#1131", "#1214", "#1215", "#1141", "#1154", "#1157", "#157", "#512", "#983", "#1089", "#1090", "#1095", "#1097", "#1099", "#1100", "#1111", "#1113", "#1119", "#1122", "#410", "#575", "#603", "#681", "#970", "#1005", "#1007", "#1010", "#1016", "#1038", "#1079", "#983", GitHub issues in mac-app, notes]
---

# Roadmap and backlog

- **Source of truth:** GitHub issues in `coachbronson/mac-app` labeled `backlog`. Pick work with the
  `mpt-backlog-picker` skill. Priority rules: [Engineering rules](../rules/engineering-rules.md#backlog-priorities).
- Lanes: `lane: features`, `lane: ops`, `lane: bugs`, `lane: rnd`. Other labels: `roadmap`, `needs-decision`,
  `client-request`, `priority: …`.

## Snapshot (2026-12-01)

88 open `backlog` issues (91 open issues in all): 48 features, 22 ops, 9 R&D, 9 bugs (#162 has two lanes; #678 has
none); 4 on the roadmap; 25 need a decision. No critical, 1 high, 24 medium, 62 low; #1100 has no priority yet. 26
issues closed since Nov 30 (much of it built with the auto-code skill, #1222), including 6 roadmap items.
**Roadmap:** #805, #678, #667, #162. (#1502, #699, #643, #602, #570 and #174 left it by closing; #167 by being folded
into #1564.)

**Closed since 2026-11-30** (each "How this was resolved" read):
- **Roadmap features:** #570 the coach directory, metabolichq.app/coaches ([Coach directory](coach-directory.md)) ·
  #643 Leads and discovery calls ([Leads and discovery calls](leads-and-discovery-calls.md)) · #699 changing a space's
  main coach ([Spaces and roles](spaces-and-roles.md#business-name-and-main-coach)) · #602 progress photos
  ([Progress photos](progress-photos.md)) · #174 webhooks and API ([Webhooks and API](webhooks-and-api.md)) · #1502
  the Groups page for a computer and type-to-complete pickers ([Coach portal](coach-portal.md#client-groups)).
- **Other features:** #634 importing a returning client's history ([Importing client history](client-history-import.md))
  · #1537 body fat from a tape measure, the Navy method ([Biometrics and signals](biometrics-and-signals.md)) · #1506
  metabolichq.app/integrations · #1575 no public Report a listing · #1579 closed issues come off the roadmap.
- **Folded into #1564** (AI-assistant import, his call Nov 30; closed not planned): #167 import clients from other
  coaching apps, #355 recipe and history import, #267 workout-sheet template.
- **Ops:** #1521 the Actions budget used up (critical; the release signal workflow replaced by `releaseCheck`) · #1530
  Claude job reports emailed only when they need him · #1528 sessions never write to the wiki.
- **Bugs:** #1573 MPT's directory button opened sign-in · #1523 wearables wording · #1517 calendar events named MPT
  in every space · #1261 Messages list (again) · #1532, #1542, #1553 end-to-end flakes fixed · #1584, #1585 desktop
  layout.

**Waiting on him:** the high- and medium-risk changes above wait 24 hours on staging unless he taps Promote now ·
approve the first newsletter draft (Wed Dec 2, #1244) · decisions on #1503 and #1311 · the Roll back drill (#1005).
PRs on hold: two-step authenticator entries named MetabolicHQ (#1560, PR #1606, high, full end-to-end run before
merging), the Privacy Policy's progress photos line (#602, PR #1567) and the client app's Imported tag (#1564, PR
#1612).

**New and still open:** #1564 AI-assistant import (medium; parts 1–2 merged) · #1560 "Metabolic Performance
Training" in shared text (low; five of six parts merged) · #1569 phone-formatted pages on a computer (medium; all
three PRs merged, check on staging) · #1595 PR preview deploy fails with no error shown (medium) · #1582 Leads bell
step flake (medium) · #1562, #1608, #1609, #1611 end-to-end flakes (low).

**High priority:** #805 the 2026 full functional audit (see [Acquisition readiness](acquisition-readiness.md)).
(#1502 and #1573 were high and closed.)

**Medium (selection):** roadmap: #162 wearable sync. Others: #1564 AI-assistant import · #1503 Community group feeds
(needs a decision) · #382 client add-ons · #478 rep-max table · #479 suggested weights · #858 diet presets · #859
testimonial signal · #413 workouts as PDF · #423 tell suggesters when their request ships · #742 MCP skill toolkit ·
#746 coach-written waivers · #381 HIPAA-ready (deferred) · #862 custom builds offering (R&D) · #1140 competitor
websites (R&D) · ops: #657 end-to-end coverage, #1005 release watch drill, #1007, #1090 split the portal e2e area,
#1153 server error rate, #1173 the site's secrets in production (needs a decision).

**Low (recent):** #667 test emulators to firebase-tools 15 · #678 `clientAcctOn()` error noise (still no lane) ·
#1311 one-on-one programming from the client's page (needs a decision) · #1365 the end-to-end watch list · #1164,
#1165, #1166, #1170, #1182, #1193 audit findings (ops) · #876 unused data-layer calls · #1131 Resources drip from a
program start (R&D, needs a decision) · #974 round robin scheduling. Earlier: coach add-on marketplace #633, GLP-1
module #628–#632, Fasting tracker #640, Challenges #639, #642, #637, #641, #644, #607.

The nightly update refreshes this snapshot; GitHub is always the live list.

## Roadmap shape (public)

- **Members:** remembered/usual swaps, health-app and wearable integrations, deeper nutrition and coaching.
- **Coach partners:** own branding, separate client space, coach dashboard (done); business metrics like
  retention/churn; automation connections (Zapier, Make, HubSpot, GoHighLevel through webhooks and the API, done Dec 1, #174; see
  [Webhooks and API](webhooks-and-api.md)); cohort trend analysis with advanced AI
  ("Coming soon"). A "cohort" = a coach's whole client list; cohort reporting is for coaches (#158).
- Future ideas he named: AI-augmented holistic client analytics; client video self-recording with coach feedback
  (#155, off the roadmap since Nov 29); alerts from metric combinations for coaches and clients (good and bad trends).

## Related

[Versions](versions.md) · [Coach portal](coach-portal.md)
