---
title: Roadmap and backlog
summary: Where the backlog lives, priority rules, the current shape of open work, and the member/coach roadmap
updated: 2026-12-02
sources: ["#1623", "#1650", "#1564", "#1560", "#1569", "#1503", "#1667", "#1666", "#1659", "#1660", "#1662", "#1663", "#1679", "#1681", "#1686", "#1595", "#1562", "#570", "#643", "#699", "#602", "#174", "#634", "#1537", "#1564", "#1560", "#1569", "#1521", "#1530", "#1575", "#1579", "#167", "#355", "#267", "#1595", "#1582", "#256", "#332", "#334", "#356", "#358", "#532", "#533", "#857", "#861", "#863", "#864", "#1222", "#1240", "#1244", "#1249", "#1296", "#1297", "#1434", "#1447", "#1472", "#1491", "#1498", "#1502", "#1503", "#1506", "#620", "#1174", "#1197", "#1163", "#1173", "#1185", "#1217", "#1153", "#1140", "#1131", "#1214", "#1215", "#1141", "#1154", "#1157", "#157", "#512", "#983", "#1089", "#1090", "#1095", "#1097", "#1099", "#1100", "#1111", "#1113", "#1119", "#1122", "#410", "#575", "#603", "#681", "#970", "#1005", "#1007", "#1010", "#1016", "#1038", "#1079", "#983", GitHub issues in mac-app, notes]
---

# Roadmap and backlog

- **Source of truth:** GitHub issues in `coachbronson/mac-app` labeled `backlog`. Pick work with the
  `mpt-backlog-picker` skill. Priority rules: [Engineering rules](../rules/engineering-rules.md#backlog-priorities).
- Lanes: `lane: features`, `lane: ops`, `lane: bugs`, `lane: rnd`. Other labels: `roadmap`, `needs-decision`,
  `client-request`, `priority: …`.

## Snapshot (2026-12-02)

88 open `backlog` issues (91 open issues in all): 52 features, 23 ops, 9 R&D, 4 bugs (#162 has two lanes; #678 has
none); 4 on the roadmap; 24 need a decision. No critical, 1 high, 26 medium, 60 low; #1100 has no priority yet. 31
issues closed since the Dec 1 update, none of them roadmap items; no open issue's priority or roadmap label changed.
**Roadmap:** #805, #678, #667, #162.

**Closed since 2026-12-01** (each "How this was resolved" read):
- **Features:** #1650 program import, five parts ([Program import](program-import.md)) · #1564 importing clients'
  history from other apps, AI assistants or a spreadsheet, and #1666 Client Data Import on Your data
  ([Importing client history](client-history-import.md)) · #1623 + Add exercise ([Training](training.md)) · #1667
  Leads & calls, one portal page ([Coach portal](coach-portal.md)) · #1617 the Photos tab on every client, locked ·
  #1677 progress photos compare and camera ([Progress photos](progress-photos.md)) · #1560 MetabolicHQ instead of
  "Metabolic Performance Training" in shared text, last part the two-step name ([Security](security.md)).
- **Ops:** #1659 is still open (the monthly inventory, first run Dec 2 at 10 PM) · #1619 the PR fixer and Retry on
  Releases · #1673 Fetch media · #1657 no privacy hedges in marketing ([Writing and brand rules](../rules/writing-and-brand-rules.md))
  · #1625 Help review Dec 1.
- **Bugs:** #1637, #1638, #1642 Workouts days and Length · #1651, #1653 layout · #1639 barcode scan · #1208, #1323
  late loads drawing over a page · #1614 Side by side photos · #1628 instance alert · #1644 Releases red on one GitHub
  error · #1630 coach app drawn as a client · #1608 Community badge · #1582, #1609, #1611, #1613 end-to-end flakes.
- **Closed with no new code:** #1569 phone-formatted pages on a computer (nothing left after its three PRs) · #1503
  group feeds (his call: fixed by the Groups page, #1502).

**Waiting on him:** medium- and high-risk changes wait 24 hours on staging unless he taps Promote now · approve the
first newsletter draft (#1244) · the decision on #1311 · the Roll back drill (#1005). PRs on hold: the name picker fix
(#1686, PR #1689) and the site's new features and screenshots (#1660, PR #1665).

**New and still open:** #1659 monthly inventory (ops, medium) · #1660 metabolichq.app: new features and more
screenshots (medium) · #1681 pick up a new app version automatically (medium) · client requests #1662 a client-specific
welcome message, #1663 compare up to four photo sets by pose, #1679 food units and measures (medium) · #1686 a package
form's coach picker (bug, low). Older and open: #1595 PR preview deploy error (medium; its fix PR #1596 merged, issue
still open) · #1562 announcement journey flake (low; PR #1688 in the queue).

**High priority:** #805 the 2026 full functional audit (see [Acquisition readiness](acquisition-readiness.md)).

**Medium (selection):** roadmap: #162 wearable sync. Others: #382 client add-ons · #478 rep-max table · #479 suggested
weights · #858 diet presets · #859 testimonial signal · #413 workouts as PDF · #423 tell suggesters when their request
ships · #742 MCP skill toolkit · #746 coach-written waivers · #381 HIPAA-ready (deferred) · #862 custom builds offering
(R&D) · #1140 competitor websites (R&D) · ops: #657 end-to-end coverage, #1005 release watch drill, #1007, #1090 split
the portal e2e area, #1153 server error rate, #1173 the site's secrets in production (needs a decision).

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
