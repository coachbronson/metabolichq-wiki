---
title: Roadmap and backlog
summary: Where the backlog lives, priority rules, the current shape of open work, and the member/coach roadmap
updated: 2026-12-05
sources: ["#1767", "#1784", "#1776", "#1711", "#1783", "#1778", "#1772", "#1765", "#1787", "#1770", "#1780", "#413", "#420", "#478", "#637", "#641", "#859", "#974", "#159", "#1757", "#1747", "#1748", "#1753", "#1737", "#1741", "#1755", "#1751", "#152", "#153", "#158", "#1764", "#1745", "#1690", "#1715", "#1721", "#1705", "#1696", "#1729", "#1727", "#1701", "#1713", "#1724", "#1287", "#1711", "#1714", "#1707", "#1623", "#1650", "#1564", "#1560", "#1569", "#1503", "#1667", "#1666", "#1659", "#1660", "#1662", "#1663", "#1679", "#1681", "#1686", "#1595", "#1562", "#570", "#643", "#699", "#602", "#174", "#634", "#1537", "#1564", "#1560", "#1569", "#1521", "#1530", "#1575", "#1579", "#167", "#355", "#267", "#1595", "#1582", "#256", "#332", "#334", "#356", "#358", "#532", "#533", "#857", "#861", "#863", "#864", "#1222", "#1240", "#1244", "#1249", "#1296", "#1297", "#1434", "#1447", "#1472", "#1491", "#1498", "#1502", "#1503", "#1506", "#620", "#1174", "#1197", "#1163", "#1173", "#1185", "#1217", "#1153", "#1140", "#1131", "#1214", "#1215", "#1141", "#1154", "#1157", "#157", "#512", "#983", "#1089", "#1090", "#1095", "#1097", "#1099", "#1100", "#1111", "#1113", "#1119", "#1122", "#410", "#575", "#603", "#681", "#970", "#1005", "#1007", "#1010", "#1016", "#1038", "#1079", "#983", GitHub issues in mac-app, notes]
---

# Roadmap and backlog

- **Source of truth:** GitHub issues in `coachbronson/mac-app` labeled `backlog`. Pick work with the
  `mpt-backlog-picker` skill. Priority rules: [Engineering rules](../rules/engineering-rules.md#backlog-priorities).
- Lanes: `lane: features`, `lane: ops`, `lane: bugs`, `lane: rnd`. Other labels: `roadmap`, `needs-decision`,
  `client-request`, `priority: …`.

## Snapshot (2026-12-05)

82 open `backlog` issues (85 open issues in all): 47 features, 23 ops, 10 R&D, 2 bugs (#162 has two lanes; #678 has
none); **15 on the roadmap**; 24 need a decision. 0 critical, 7 high, 21 medium, 53 low; #1100 has no priority yet. 11
issues closed since the Dec 4 update.

**He re-prioritized on Dec 4** (labels changed by him, 2:34–5:21 PM and 11:42 PM Eastern): to **high** and onto the
roadmap: #413 workouts as PDF, #420 Community feed round 2, #478 rep-max table, #637 call prep brief, #641 your own
equipment at a training location, #859 testimonial signal. Onto the roadmap at their priority: #1681 pick up a new
app version automatically (lane features → ops), #1153 server error rate, #1090 split the portal end-to-end area,
#1005 release watch drill (medium), #974 round robin scheduling (low). #1173 (the site's secrets in production) moved
from `lane: ops` to `lane: bugs`. **Roadmap:** #805, #413, #420, #478, #637, #641, #859 (high) · #162, #1681, #1153,
#1090, #1005 (medium) · #974, #678, #667 (low).

**Closed since 2026-12-04** (each "How this was resolved" read):
- **Features:** #1767 the exercise library: Add an exercise, the Exercises page, swap an import to a new exercise
  (10.1.0, 10.2.0; [Coach portal](coach-portal.md#exercise-library), [Program import](program-import.md)) · #1784
  My program → Deselect all ([Training](training.md)) · #1776 the site's "A whole program in one upload"
  ([metabolichq.app site](marketing-site.md)).
- **Bugs:** #1711 Instagram posting only to MetabolicHQ's account (closed by him Dec 5) · #1783 a program's workout and
  a one-on-one kept apart, Skip skips only the program's · #1778 program imports' Undo in Programs · #1772 sets rows
  never come in as scored boxes (`metcon_score`) · #1764 the template's "•" in Excel · #1765 the swap picker faded.
- **Ops:** #1787 Instagram renamed @metabolichq.app ([MetabolicHQ content](methq-content.md)) · #1770 Help review
  Dec 4.

**Waiting on him:** whether Undo of a **Keep the name** should also leave the kept exercise in the library, as Undo
already does for a new one (#1767, a one-line change); reviewing the 280 pending MPT program days and the 23
exercises not in the library (#1753); the 10.0 announcement draft on the Monitor's Content page (send or skip; the
9.0 draft too); the first newsletter issue (Tue Dec 8, #1244); the decision on #1311; the Roll back drill (#1005);
re-importing his strength block imported as scored boxes (Undo, then import again, #1772); and the medium- and
high-risk changes waiting 24 hours on staging (#1767's three parts, #1772, #1778, #1783, #1784) unless he taps
Promote now.

**New and still open:** #1780 delete the prospect demo pages (both PRs merged; closes when checked, enhancement,
low). From before: #1745 end-to-end: the portal stays on Loading… after Stripe Checkout in the main coach handover,
seen twice (bug, low) · #1714 a coach email add-on (R&D, medium) · #1707 DVIDS video search for the military app
(ops, low) · client requests #1662, #1663, #1679 (medium).

**Medium (selection):** roadmap: #162 wearable sync, #1681, #1153, #1090, #1005. Others: #382 client add-ons · #479
suggested weights · #858 diet presets · #423 tell suggesters when their request ships · #742 MCP skill toolkit · #746
coach-written waivers · #381 HIPAA-ready (deferred) · #862 custom builds offering (R&D) · #1140 competitor websites
(R&D) · ops: #657 end-to-end coverage, #1007, #1173 the site's secrets in production (now lane bugs, needs a
decision).

**Low (recent):** #667 test emulators to firebase-tools 15 · #678 `clientAcctOn()` error noise (still no lane) ·
#1311 one-on-one programming from the client's page (needs a decision) · #1365 the end-to-end watch list · #1164,
#1165, #1166, #1170, #1182, #1193 audit findings (ops) · #876 unused data-layer calls · #1131 Resources drip from a
program start (R&D, needs a decision) · #974 round robin scheduling (roadmap). Earlier: coach add-on marketplace #633,
GLP-1 module #628–#632, Fasting tracker #640, Challenges #639, #642, #644, #607.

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
