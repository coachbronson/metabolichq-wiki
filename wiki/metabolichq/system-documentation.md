---
title: System documentation
summary: Where the enterprise system documents live (SSP, config, change, resource, O&M, detailed design) and what each covers
updated: 2026-12-05
sources: [Drive › Documentation (each document's "Last reviewed" line, read Dec 5), CHANGELOG 2026-12-05, "#1767", "#1787", "#1780", CHANGELOG 2026-12-04, "#159", "#1747", "#1757", CHANGELOG 2026-12-03, "#1715", "#1707", "#1695", "#1705", "#1696", "#1721", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01, CHANGELOG 2026-12-02, "#1650", "#1623", "#1666", "#1659", "#1619", "#1673", "#174", "#570", "#602", "#634", "#643", "#699", "#1502", "#1521", "#1537", "#1564", "#332", "#1491", "#256", "#1244", "#1238", "#1197", "#1452", "#877", "#861", "#1038", "#358", "#532", "#356", "#334", "#863", "#1276", "#1283", "#1229", "#1249", "#1174", "#1157", "#805", "#1137", "#1095", "#491", "#1141", "#1166", "#1170", "#410", "#575", "#603", "#1022", "#1024", "#1033", "#681", "#960", "#983", "#975", "#985", "#950", "#952", "#955", "#956", "#958", "#962", "#638", "#620", "#868", "#876", "#893", "#907", "#909", "#321", "#924", "#926", "#928", "#558", "#940", "#946", mac-app CLAUDE.md, notes]
---

# System documentation

The full documents live in **Google Drive › Documentation** (folder `12gDgMAQDVP8vYBttR0YmZtInsewirAEP`), not in
this wiki. The wiki only points to them (owner's call, Nov 20, #638). They are written for an enterprise buyer,
auditor or new engineer, and support [Acquisition readiness](acquisition-readiness.md) (#620).

| Document | Covers | Last reviewed |
|---|---|---|
| [System Security Plan (SSP)](https://docs.google.com/document/d/11Abg3dJ8m-4QIg2aODJgqDUM-k6K6zne81bPWv6iTn8/edit) | System boundary, data types (incl. health data), roles and access, controls in place, open risks R1–R11 and planned controls | 2026-12-04 |
| [Configuration management plan](https://docs.google.com/document/d/1WzqvXqVJLVnC-whtHIc--gdAC4A7-U-4Va4esy3RmR8/edit) | What's under config control (in the repo and outside it), baselines, how config changes are made and recorded, drift detection (incl. the Live config report, #943) | 2026-12-04 |
| [Change management plan](https://docs.google.com/document/d/1MleX6QdFwW8xEamny3fBqo6RUiC6vHS1OeIqmkGvVpw/edit) | Branch-per-change, blast radius, risk levels and approval, testing levels, staging gate, rollback, release notes | 2026-12-04 |
| [Resource management plan](https://docs.google.com/document/d/1VkLBUxfWAS74H-Tx2WidTGa6DH9dc_eZcOxDugwZDds/edit) | Google Cloud/Firebase resources, GitHub, third-party services and license inventory, secret names, capacity | 2026-12-02 |
| [O&M plan](https://docs.google.com/document/d/1-2ESI-k1sJ5RJNdUI09OGitxvIzKxUE2r3mt1tkLLmA/edit) | Monitoring and alerts, scheduled jobs, backup and restore, maintenance, incident procedure, support | 2026-12-04 |
| [Detailed System Design](https://docs.google.com/document/d/1vo86_tCDzbLNYM0QKQHw83O2UjKKd5eKNC39IV0eYbM/edit) | Components, data flows, ports and protocols, interconnections; Mermaid source of the diagrams in its appendix | 2026-12-04 |
| [Engineer Onboarding Guide](https://docs.google.com/document/d/1ol4vmKjGY6vXOsT53uxVDttHOjrYc1kDsz5fGo8H6hQ/edit) | What the system is, where the code lives (the code map), setup, running and testing, making a change, releasing and undoing, day-to-day operations, a first week | 2026-12-04 |
| [Incident Response Procedure](https://docs.google.com/document/d/1QV6o_kHS-Q5uoEu_t8KbAMZbFCFbztmzL5H5i3T6txs/edit) | Roles and contacts, severity levels and response times, status-page and coach email templates, personal-data incident steps, write-up, incident log (mac-app issues labeled `incident`), quarterly practice | 2026-12-03 |
| Component diagram · Data flow diagram | Rendered PNGs in [Drive › Documentation](https://drive.google.com/drive/folders/12gDgMAQDVP8vYBttR0YmZtInsewirAEP): "MetabolicHQ component diagram (2026-12-01, API on metabolichq.app)" and "MetabolicHQ data flow diagram (2026-12-03, client journeys)" are the newest; the earlier "data flow diagram 2026-12-03" (Content page), the Dec 1 data flow renders (MCP import, MCP import review, import from a spreadsheet, program import, program import videos), the other Dec 1 component render (coach's tools), the Nov 30 "release signal removed" pair, the Nov 29 "newsletter" pair and older PNGs are superseded (Drive › Documentation, read Dec 3). Re-render from the Mermaid source in the Detailed System Design at the next diagram change | 2026-12-03 |

## Keeping them current

- **Owner's rule (Nov 20):** any significant change to security, components, operations, configuration, resources or
  the change process updates the matching document in the same work; see
  [Engineering rules](../rules/engineering-rules.md#system-documentation-keep-it-current) for which change goes
  where (mac-app CLAUDE.md, PR #868).
- Each document has a "Last reviewed" date. Review when a new outside service, function area, data type or role is
  added, and at least every quarter (#638).
- The nightly update flags drift: a function, secret or outside host in the code that these documents don't list
  (#638).
- Update this table's dates when a document is reviewed.
- Nov 21 review: the SSP, configuration, resource and O&M plans and the Detailed System Design now count 110
  functions (69 callable), with the new `apiUsage` tripwire; the O&M plan has a Maintenance line for the Dec 19
  unused-function review (#876, #893).
- Nov 22 review: type checking (#909; CMP pinned tools and type baseline, Change plan, Resource plan), the status page
  (#321; SSP, RMP, DSD, O&M, CMP), the Cohort cache limit and package names (#915, #916; O&M), the incident procedure
  (#924), backup timing at 10× data (#926; O&M section 3), scheduled jobs moved to Google Cloud and the backups
  bucket (#928; SSP, CMP, RMP, O&M, DSD: 118 functions then), Editor removed (#558; SSP R3 closed, CMP IAM baseline),
  the service-account list (#940, #942; SSP, CMP). SSP risks R7, R8, R10 and R11 match the owner's Nov 22 calls
  (#321, #620).
- Nov 23: the one shared deploy workflow (#946) updated the CMP's CI/CD row and the Change plan's staging section,
  with the #681 decisions (#681 comment).
- Nov 23: the staging work (#681) updated the SSP (staging's AI questions and email copies, who reads them,
  authenticator-only two-step, the `USDA_STAGING_API_KEY` secret), CMP (staging's sign-in settings from the deploy,
  the new workflows, the function count), Change plan (demo data and its reset, PR previews), RMP (staging AI cost,
  the new secret and scheduler job), O&M (`stagingDemoStart`) and DSD (staging's AI flow, the inbox, preview
  channels), as the PRs' Docs to update lines list (#950, #952, #955, #956, #958, #962); each document was edited
  on Nov 23 (Drive). #966 needed none.
- Nov 24: the staging gate (#681 step 4; Change plan: the gate on, the first gated merge, how to undo it; CMP:
  `RELEASE_GATE` on; earlier in the step SSP, O&M, DSD, RMP and Onboarding Guide), the billing demo clients (#960;
  O&M, RMP, Onboarding Guide, CMP, SSP) and the Claude jobs and reminders (#983; SSP, CMP, RMP, O&M), per those
  issues' comments. Dates are from those comments; Drive wasn't reachable from the nightly job to confirm them. The
  Incident Response Procedure wasn't changed.
- Nov 25: the release status signals (#575, PRs #1000–#1002; DSD data flow F12, ports, interconnections, both
  diagrams; SSP; CMP); release messaging (#1024; O&M, Incident Response Procedure, SSP, DSD); check-ins (#603; SSP,
  DSD, CMP, O&M, RMP, with the backups corrected to the `nightlyBackup` function writing to the private bucket);
  feature switches (#1022; O&M, Change plan, SSP, CMP, DSD, Onboarding Guide, RMP); groups A1 and A2 (#410; SSP,
  DSD, CMP, O&M, RMP, Onboarding Guide); the brand permission (#1033; SSP roles). Counts across them after these:
  139 functions (74 callable, 26 HTTPS, 39 scheduled; RMP, #1022) and 55 workflows (#410). Dates from the wiki
  inbox lines written by those sessions.
- Nov 26: groups A3 (#410, PR #1073; SSP roles and §5, DSD data model and F14, Onboarding Guide; O&M's Group coaches
  repair now treats a mismatch as urgent, since it can mean wrong access). A4 (#1076) needed none.
- Nov 27: the track record (#1137; O&M, Incident Response Procedure §8 automated, DSD data flow F17, CMP, RMP,
  Onboarding Guide), Resources drip (#491; SSP, DSD, O&M, Onboarding Guide), group call recording (#1095; SSP, CMP,
  DSD data flow F18), the end-to-end report off the branches (#1128; CMP), issue labels (#1141; CMP, SSP), Run a
  scheduled job now (#1143; CMP, O&M) and the yearly audit (#1157; Change plan, O&M, CMP, RMP), per those issues'
  comments and the wiki inbox.
- Nov 28: the audit's hand-run checks (#805; CMP, SSP: 67 workflows on main) and My Daily Focus (#1174; SSP, DSD,
  Onboarding Guide), per the documents' own "Last reviewed" lines (Drive, read Nov 28). Open, found by the audit:
  the documents give four different function counts, 139–150; the code has 150 (#1166); the SSP roles table is
  stale (#1170).
- Nov 28 (later): SOAP notes (#857; DSD), the five-job end-to-end run and one-journey runs (#1240, #1276; Change
  plan, CMP, Onboarding Guide, O&M), the Releases shared view (#1283; DSD, O&M), security scan exceptions (#1229;
  SSP, O&M), program assignment (#863; DSD, SSP, Onboarding Guide), Community badges (#533; SSP, DSD), default
  habits (#1292; SSP, DSD), voice notes (#334; SSP, DSD, O&M, Onboarding Guide), the stack cost calculator and its
  Leads list and series (#1238; SSP, DSD, O&M, CMP, RMP, Onboarding Guide), the sales demo (#1249; DSD, CMP,
  Onboarding Guide), competitor prices (#1332; CMP), the auto-code skill (#1222; Change plan), the MCP server
  (#256; Incident Response Procedure, its last review), per the wiki inbox lines and Drive.
- Nov 29: recipes (#356), coach achievements (#532), custom reports (#358), session times (#1038), coach roles and
  Remove from team (#861) (SSP, DSD, Onboarding Guide); the MetabolicHQ newsletter (#1244; every document but the
  Incident Response Procedure, new "newsletter" diagrams); Claude job report check (#1197; O&M, CMP); the demo sync
  in the Help review (#1452; O&M); two-step sign-in on staging (#877; CMP); AI assistants (#256, #1491; RMP, O&M).
- Nov 30: the new-client checklist (#332; SSP, DSD data flow F1, Onboarding Guide) and the MCP check covering every
  read and action (#1491 part H; CMP, Change plan), per the documents' "Last reviewed" lines (Drive, read Nov 30).
- Nov 30 – Dec 1, from the change log's "System documents updated" lines and the issues' resolution notes: the coach
  directory (#570; SSP, DSD, Onboarding Guide, CMP, RMP, O&M; no public Report a listing, #1575), leads and
  discovery calls (#643; SSP, DSD, Onboarding Guide, CMP, RMP, O&M), main coach handover (#699; SSP, DSD, Onboarding
  Guide, O&M), Group Coach and the name pickers (#1502; SSP, Onboarding Guide), tape measure body fat (#1537; SSP,
  DSD), the Releases check and the release signal removed (#1521; SSP, CMP, RMP, O&M, DSD, new diagrams), AI-assistant
  imports (#1564; SSP, DSD, O&M, Onboarding Guide), Integrations page and site (#1498, #1506; DSD, Onboarding Guide),
  progress photos (#602; SSP, DSD, Onboarding Guide, CMP, RMP, O&M; Nov 30 or Dec 1), history import and
  `EXPORT_SIGNING_KEY` (#634; SSP, DSD, Onboarding Guide, CMP, RMP, O&M, Dec 1), webhooks and API (#174; SSP, DSD,
  O&M, Incident Response Procedure, Onboarding Guide, CMP, Dec 1, and the Partner Coach Agreement, clause 8.10). The
  Change plan's date stays Nov 30 (#1528 changed no approval, test or release step). Every date matches the documents'
  own "Last reviewed" lines (Drive, read Dec 1).
- Dec 1–2, from the change log's "System documents updated" lines and the issues' resolution notes, matching each
  document's own "Last reviewed" line (Drive, read Dec 2): add an exercise (#1623; DSD, Onboarding Guide, and SSP for
  the server part), Client Data Import and the spreadsheet import (#1564, #1666; SSP, DSD, Onboarding Guide), program
  import (#1650; SSP, DSD, CMP, Onboarding Guide, new data flow diagrams; the public guide's DSD and Onboarding Guide
  lines dated Dec 2), the monthly inventory (#1659; O&M, CMP), the PR fixer and Retry on Releases (#1619; Change plan,
  O&M), and Fetch media (#1673; CMP). The newest counts in the documents: 186 functions (DSD, SSP, Onboarding Guide;
  the CMP also says 193) against 193 in the code (`ops/function-names.json`).
- Dec 2–3, from the change log's "System documents updated" lines, matching each document's own "Last reviewed" line
  (Drive, read Dec 3): leads as the coach's email list (#1715; SSP, DSD), the DVIDS video search (#1707; SSP, CMP,
  RMP; the RMP and CMP lines say "awaiting the owner's OK", though the workflow merged Dec 2), the six end-to-end
  jobs (#1695; Change plan, Onboarding Guide), the staging coach pass (#805; CMP), Community without workout posts
  (#1705; DSD), the screen kept on (#1696; Onboarding Guide), and the Content page (#1721; DSD, Onboarding Guide, Dec 3,
  with a new data flow diagram). The O&M plan (Dec 1) and Incident Response Procedure (Dec 1) were unchanged.
- Dec 3–4, from the change log's "System documents updated" lines and each document's own "Last reviewed" line
  (Drive, read Dec 4): client journeys (#159; SSP, DSD, O&M, CMP, Onboarding Guide, Incident Response Procedure's
  Turn off now step, a new data flow diagram "(2026-12-03, client journeys)"), benchmarks in custom reports (#1747;
  SSP, DSD), program import for one person (#1757 part 1; SSP, DSD), You in the portal (#1757 part 2; DSD and
  Onboarding Guide, Dec 4) and version 10.0 (#1757 part 3; Change plan, Dec 4). The Resource plan is unchanged (Dec 2;
  still "awaiting the owner's OK" for DVIDS). The newest function counts in the documents: 193 (CMP) and 186 (DSD)
  against 194 in the code (`clientJourneys` added, `ops/function-names.json`).
- Dec 4–5, from the change log's "System documents updated" lines and each document's own "Last reviewed" line
  (Drive, read Dec 5): the exercise library (#1767; SSP: who can edit exercises and the narrowed rules; CMP: the two
  new functions; DSD: data flows, the portal pages and the import's add, diagrams unchanged; Onboarding Guide:
  `fn-exercises.js`, `exerciselib.js`, `portal-exlib.js`), Instagram renamed @metabolichq.app (#1787; SSP, DSD) and
  help-review's demo sync covering only /demo after the prospect pages were deleted (#1780; O&M), all 2026-12-04.
  The Change plan (Dec 4), Resource plan (Dec 2; still "awaiting the owner's OK" for DVIDS) and Incident Response
  Procedure (Dec 3) are unchanged. Function counts in the documents: 193 (CMP) and 186 (DSD) against 196 in the code
  (`exerciseChange`, `exerciseReview` added; the CMP's review line names both). The CMP still says the full
  end-to-end results are kept 30 days.
- Since Nov 30 sessions write these dates in their change log entries; the nightly update copies them here (#1528).
- The documents table in mac-app CLAUDE.md now also names the Engineer Onboarding Guide (code layout, setup, how to
  run and test) and the Incident Response Procedure (incident steps, with the O&M plan) (#907, #924).

## Related

[Architecture](architecture.md) · [Security](security.md) · [Engineering rules](../rules/engineering-rules.md) ·
[Acquisition readiness](acquisition-readiness.md)
