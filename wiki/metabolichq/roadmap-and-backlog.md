---
title: Roadmap and backlog
summary: Where the backlog lives, priority rules, the current shape of open work, and the member/coach roadmap
updated: 2026-12-03
sources: ["#1690", "#1715", "#1721", "#1705", "#1696", "#1729", "#1727", "#1701", "#1713", "#1724", "#1287", "#1711", "#1714", "#1707", "#1623", "#1650", "#1564", "#1560", "#1569", "#1503", "#1667", "#1666", "#1659", "#1660", "#1662", "#1663", "#1679", "#1681", "#1686", "#1595", "#1562", "#570", "#643", "#699", "#602", "#174", "#634", "#1537", "#1564", "#1560", "#1569", "#1521", "#1530", "#1575", "#1579", "#167", "#355", "#267", "#1595", "#1582", "#256", "#332", "#334", "#356", "#358", "#532", "#533", "#857", "#861", "#863", "#864", "#1222", "#1240", "#1244", "#1249", "#1296", "#1297", "#1434", "#1447", "#1472", "#1491", "#1498", "#1502", "#1503", "#1506", "#620", "#1174", "#1197", "#1163", "#1173", "#1185", "#1217", "#1153", "#1140", "#1131", "#1214", "#1215", "#1141", "#1154", "#1157", "#157", "#512", "#983", "#1089", "#1090", "#1095", "#1097", "#1099", "#1100", "#1111", "#1113", "#1119", "#1122", "#410", "#575", "#603", "#681", "#970", "#1005", "#1007", "#1010", "#1016", "#1038", "#1079", "#983", GitHub issues in mac-app, notes]
---

# Roadmap and backlog

- **Source of truth:** GitHub issues in `coachbronson/mac-app` labeled `backlog`. Pick work with the
  `mpt-backlog-picker` skill. Priority rules: [Engineering rules](../rules/engineering-rules.md#backlog-priorities).
- Lanes: `lane: features`, `lane: ops`, `lane: bugs`, `lane: rnd`. Other labels: `roadmap`, `needs-decision`,
  `client-request`, `priority: …`.

## Snapshot (2026-12-03)

85 open `backlog` issues (88 open issues in all): 51 features, 23 ops, 10 R&D, 1 bug (#162 has two lanes; #678 has
none); 4 on the roadmap; 24 need a decision. 1 critical, 1 high, 24 medium, 58 low; #1100 has no priority yet. 17
issues closed since the Dec 2 update, none of them roadmap items; no open issue's priority or roadmap label changed.
**Roadmap:** #805, #678, #667, #162.

**Closed since 2026-12-02** (each "How this was resolved" read for the larger ones):
- **Features:** #1690 MetabolicHQ 9.0: Integrations ([Versions](versions.md)) · #1715 leads as the coach's email list
  ([Leads and discovery calls](leads-and-discovery-calls.md)) · #1721 the Content page in the portal and the Monitor
  ([Coach portal](coach-portal.md), [MetHQ Monitor](methq-monitor.md)) · #1705 no workout posts in Community
  ([Messaging and community](messaging-and-community.md)) · #1696 the screen stays on during a workout
  ([Training](training.md)) · #1660 the site's new features, screenshots and /switch
  ([metabolichq.app site](marketing-site.md)) · #1729 Home's Community heading.
- **Ops:** #1659 the monthly inventory (first run Dec 2 worked; [Acquisition readiness](acquisition-readiness.md)) ·
  #1695 six end-to-end jobs ([Engineering rules](../rules/engineering-rules.md)) · #1727 a test's fixed date · #1701
  Help review Dec 2.
- **Bugs:** #1713 the merge queue's lagging run lookup · #1686 the name picker after a redraw · #1724 the About page's
  years in IT · #1562 the announcement journey flake · #1595 PR preview deploy errors and #1287 a page load in the
  Community journey (both closed by his call, Dec 2: the symptom is handled; a recurrence gets a new bug with its
  error).

**Waiting on him:** #1711 (critical, open): MetabolicHQ's Instagram posted to @coach.bronson on Dec 2. The fix is in
production (PR #1712); left for him: delete that post, reconnect Instagram sharing only @metabolichq (Platform →
Content → Social → Connections) so posts go out again, and check the stored Instagram statistics. Also the 9.0
announcement draft (send or skip, on the Content page), the first newsletter issue (Tue Dec 8, #1244), the decision
on #1311, the Roll back drill (#1005), and medium- and high-risk changes waiting 24 hours on staging unless he taps
Promote now.

**New and still open:** #1711 Instagram account (bug, critical) · #1714 a coach email add-on: import a list into Leads
and email leads from the portal (R&D, medium) · #1707 DVIDS video search for the military app (ops, low; first results
Dec 2). From before: #1681 pick up a new app version automatically (medium) · client requests #1662 a client-specific
welcome message, #1663 compare up to four photo sets by pose, #1679 food units and measures (medium).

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
