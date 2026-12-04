---
title: Roadmap and backlog
summary: Where the backlog lives, priority rules, the current shape of open work, and the member/coach roadmap
updated: 2026-12-04
sources: ["#159", "#1757", "#1747", "#1748", "#1753", "#1737", "#1741", "#1755", "#1751", "#152", "#153", "#158", "#1764", "#1745", "#1690", "#1715", "#1721", "#1705", "#1696", "#1729", "#1727", "#1701", "#1713", "#1724", "#1287", "#1711", "#1714", "#1707", "#1623", "#1650", "#1564", "#1560", "#1569", "#1503", "#1667", "#1666", "#1659", "#1660", "#1662", "#1663", "#1679", "#1681", "#1686", "#1595", "#1562", "#570", "#643", "#699", "#602", "#174", "#634", "#1537", "#1564", "#1560", "#1569", "#1521", "#1530", "#1575", "#1579", "#167", "#355", "#267", "#1595", "#1582", "#256", "#332", "#334", "#356", "#358", "#532", "#533", "#857", "#861", "#863", "#864", "#1222", "#1240", "#1244", "#1249", "#1296", "#1297", "#1434", "#1447", "#1472", "#1491", "#1498", "#1502", "#1503", "#1506", "#620", "#1174", "#1197", "#1163", "#1173", "#1185", "#1217", "#1153", "#1140", "#1131", "#1214", "#1215", "#1141", "#1154", "#1157", "#157", "#512", "#983", "#1089", "#1090", "#1095", "#1097", "#1099", "#1100", "#1111", "#1113", "#1119", "#1122", "#410", "#575", "#603", "#681", "#970", "#1005", "#1007", "#1010", "#1016", "#1038", "#1079", "#983", GitHub issues in mac-app, notes]
---

# Roadmap and backlog

- **Source of truth:** GitHub issues in `coachbronson/mac-app` labeled `backlog`. Pick work with the
  `mpt-backlog-picker` skill. Priority rules: [Engineering rules](../rules/engineering-rules.md#backlog-priorities).
- Lanes: `lane: features`, `lane: ops`, `lane: bugs`, `lane: rnd`. Other labels: `roadmap`, `needs-decision`,
  `client-request`, `priority: …`.

## Snapshot (2026-12-04)

83 open `backlog` issues (86 open issues in all): 47 features, 23 ops, 10 R&D, 3 bugs (#162 has two lanes; #678 has
none); 4 on the roadmap; 24 need a decision. 1 critical, 1 high, 25 medium, 55 low; #1100 has no priority yet. 12
issues closed since the Dec 3 update, none of them roadmap items; no open issue's priority or roadmap label changed
(the counts move only by the issues closed and opened). **Roadmap:** #805, #678, #667, #162.

**Closed since 2026-12-03** (each "How this was resolved" read for the larger ones):
- **Features:** #159 in-app client journeys and the Getting started collection ([Client journeys](client-journeys.md))
  · #1757 import for one person, You in the portal, version 10.0 out of beta ([Program import](program-import.md),
  [Coach portal](coach-portal.md), [Versions](versions.md)) · #1747 benchmarks in custom reports · #1748 the
  template's `metcon_title` column · #1753 library weeks 9–55 as Pending review
  ([Program library import](program-library-import.md)).
- **Closed by him as not planned, Dec 3, with no comment:** #152 customizable home tiles, #153 tooltips, #158 cohort
  reports and trends.
- **Ops:** #1737 Actions storage at 100%: end-to-end screenshots kept only for runs that didn't pass
  ([Engineering rules](../rules/engineering-rules.md)) · #1741 Help review Dec 3.
- **Bugs:** #1755 the Get help reply check · #1751 the offline Cohort reports page.

**Waiting on him:** #1711 (critical, open): delete the Dec 2 post on @coach.bronson, reconnect Instagram sharing only
@metabolichq, check the stored Instagram statistics. Also reviewing the 280 pending MPT program days and the 23
exercises not in the library (#1753); the 10.0 announcement draft on the Monitor's Content page (send or skip;
the 9.0 draft too); the first newsletter issue (Tue Dec 8, #1244); the decision on #1311; the Roll back drill
(#1005); and the medium- and high-risk changes waiting 24 hours on staging (client journeys, #1757's three parts)
unless he taps Promote now.

**New and still open:** #1764 the program template's "•" shows as "â€¢" in Excel (bug, medium) · #1745 end-to-end:
the portal stays on Loading… after Stripe Checkout in the main coach handover, seen twice (bug, low). From before:
#1711 Instagram account (bug, critical) · #1714 a coach email add-on (R&D, medium) · #1707 DVIDS video search for the
military app (ops, low) · #1681 pick up a new app version automatically (medium) · client requests #1662, #1663,
#1679 (medium).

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
  [Webhooks and API](webhooks-and-api.md)). A "cohort" = a coach's whole client list; cohort reporting is for coaches
  (Reports → Cohort reports). (Previously "cohort trend analysis with advanced AI, Coming soon": #158, which he
  closed as not planned on Dec 3.)
- Future ideas he named: AI-augmented holistic client analytics; client video self-recording with coach feedback
  (#155, off the roadmap since Nov 29); alerts from metric combinations for coaches and clients (good and bad trends).

## Related

[Versions](versions.md) · [Coach portal](coach-portal.md)
