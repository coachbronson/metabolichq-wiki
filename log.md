# Log

Newest at the top. Each entry: date, what changed, pages touched.

## Open questions for Bronson

- **This wiki repo is public on GitHub** (repo settings; the rulebook said private and now says public). It links the
  system documents in Drive and describes security controls, scan exceptions and open risks. Keep it public, or make
  it private?

- **The wiki can't see coachbronson.com's changes** (#983, Nov 24): the site repo is private and mac-app's jobs may not
  hold a token for it, so this nightly update skips the site's commits. Options in #983: the site's own Claude job adds
  a line to this wiki's inbox.md (its token would also need this repo), or the site repo becomes public. Which?

- **A group call's transcript stays when one participant deletes their account** (#1095, Nov 27): it's kept as the
  coaches' record of a shared call. The session asked whether you want that changed. Keep it, or remove that
  person's parts?

- **A client record with no status counts as "waiting to be let in"** (#1049, not urgent): real sign-ups always get
  a status from the server, so it likely only affects test data, but a record that lost its status would show the
  coach a waiting client who never asked to join. Keep it, or count only `pending`?

- **Friday social slot**: the content strategy's fifth pillar (Fridays) was the Masters Collective. coachbronson-site
  PR #62 (Nov 29) now calls Friday's posts MPT-trial offer posts. Is that the Friday plan (an MPT offer pillar), so
  the wiki can record it?

- **Function count in the system documents** (lint, Nov 30; updated Dec 5): the code has 196 Cloud Functions
  (`ops/function-names.json`, `exerciseChange` and `exerciseReview` added Dec 4); the CMP's newest count is 193, the Detailed System
  Design's 186 (it also still quotes 148, 160, 164 and 167 in places), and the SSP still says 120 once. Same drift as
  #1166 (open, low). Have the next documents pass bring them to one current count?

- **End-to-end artifact retention in the Configuration plan** (lint, Dec 4): #1737 (PR #1738, Dec 3) changed how long
  `e2e-full.yml` keeps results (screenshots only for runs that didn't pass; 14 days nightly, 3 days otherwise) and
  deleted about 18 GB of old artifacts with your OK; its change log says "System documents updated: none", and the
  CMP's Dec 3 review line covers only client journeys. Should the next documents pass add the retention to the CMP
  (and the O&M plan)?

- **coachbronson.com's MPT page now that the coach directory exists** (Dec 1): the site's rebuild to-do left "what
  the /mpt page says" until the coach marketplace existed. It's live on metabolichq.app/coaches since Nov 30 (#570,
  MPT featured first). Should coachbronson.com's /mpt page point people there, or stay as it is?

- **Names left as they are after #1560** (closed Dec 1): the partner agreement's legal text and PDF header still say
  "Metabolic Performance Training (MPT) · BD Solutions LLC", MPT's own default look is used on a device with no space
  yet, and Help's two-step FAQ tells people who lose both codes to contact Coach Bronson. Change any of them, or keep?

- **Undo of "Keep the name" in an import** (#1767, Dec 4): Undo leaves a new exercise added by a swap in the library
  (your rule), but still removes an exercise kept by Keep the name when nothing uses it. The session asked whether
  Keep should stay too (a one-line change in each undo). Keep it as it is, or make kept names stay after Undo?

- **The military app project** (Dec 2, #1707): the DVIDS video search finds exercise videos "for the military app
  project", but the wiki has no page on that project. What is it, and should it get a page (once it's in a source the
  nightly update reads)?

- **DVIDS in the Resource and Configuration plans** (lint, Dec 3): both documents' "Last reviewed" lines (Dec 2) still
  say the DVIDS video search is "awaiting the owner's OK", though its workflow merged Dec 2 and ran (#1707). Have the
  next documents pass mark it approved?

- **Book draft fixes** (v5): duplicate Sport Specific chapters, three different fat targets, and other edits listed
  on [the book page](wiki/business/new-essentials-book.md). Which fat target is the one he wants?

## 2026-12-05 — Nightly update

Covered mac-app from `fe649b5` to `d4379b7` (16 commits; 16 new change-log entries of Dec 3–5, read from the files;
version 10.2.0 on main, was 10.0.0), the 11 issues closed since Dec 4 ("How this was resolved" read for #1767, #1784,
#1783, #1778, #1776, #1772, #1787, and #1711's status; he closed #1711 Dec 5), the 1 opened and still open (#1780,
its two PRs merged), his Dec 4 label changes on 12 open issues, and mac-app CLAUDE.md and README.md (unchanged).
**coachbronson-site's commits skipped** (not in this job yet, #983). inbox.md was empty. The system documents'
"Last reviewed" lines and the diagram names were read from Drive.

- coach-portal: a new **Exercise library** section (the Exercises page, Add an exercise, All exercises, Added by
  spaces with Promote and Merge, #1767), Library's Exercises tab, Integrations' Imports list now clients' history
  only (#1778). program-import: `metcon_score` (#1772), the `#` guide rows and plain-ASCII template (#1764), Swap for a
  new exercise and Undo leaving it (#1767), Your program imports in Programs (#1778), the retitled public guide
  (#1776). client-history-import: the new-exercise swap, Integrations' list (#1767, #1778). training: Deselect all
  (#1784), a program's workout and a one-on-one kept apart with Skip skipping only the program's (#1783), the
  library's portal page. versions: 10.2.0 current, 10.1.0 and 10.2.0 and the Dec 4–5 timeline.
- marketing-site: the prospect demo pages deleted, `/demos/` redirects to /demo (#1780); "A whole program in one
  upload" (#1776). help-and-howto: the demo sync covers only /demo (#1780), Help review Dec 4 (80 MPT Coach test
  questions), new Help. partner-program, platform-and-brands, business/coachbronson-site: the demo pages' removal.
  methq-content: Instagram is **@metabolichq.app** (#1787), #1711 closed.
- architecture: 196 functions (`exerciseChange`, `exerciseReview`, #1767), help-review's demo sync. system-
  documentation: SSP, CMP, O&M 2026-12-04 (DSD, Onboarding Guide, Change plan already Dec 4). roadmap-and-backlog:
  snapshot 2026-12-05 (82 open backlog issues, **15 on the roadmap** after his Dec 4 changes, 7 high, none critical,
  24 need a decision). index: training, program import, coach portal, site lines.
- Lint: one broken anchor fixed (coach-portal → methq-content's Social section); the coachbronson-site page's anchor
  to the renamed demo section fixed; no pages missing from the index. Open questions: the sales demo pages question
  retired (pages deleted, #1780); the function count updated (196 in code); new one on Undo of Keep the name
  (#1767). The end-to-end retention (CMP still says 30 days) and DVIDS "awaiting OK" questions stand.

## 2026-12-04 — Nightly update

Covered mac-app from `ca5d86f` to `fe649b5` (16 commits; 16 new change-log entries of Dec 3–4, read from the files;
version 10.0.0 on main, was 9.2.0), the 12 issues closed since Dec 3 ("How this was resolved" read for #159, #1757,
#1753; #152, #153 and #158 closed by him as not planned with no comment), the 2 opened and still open (#1764, #1745),
label changes (none on older open issues), and mac-app CLAUDE.md and README.md (unchanged). **coachbronson-site's
commits skipped** (not in this job yet, #983). inbox.md was empty. The system documents' "Last reviewed" lines and
the newest diagram were read from Drive.

- New page: **client-journeys** (#159: milestones, re-engagement and welcome back in the app, the Getting started
  collection in place of the Getting started emails, Space settings → Client journeys, Inbox → Milestones, the
  `journeys` switch), with its line in index.
- versions: **10.0 out of beta** in the majors table, no BETA label, 9.2.1–10.0.0 in the timeline, `journeys` as the
  first feature switch (#1757, #159). help-and-howto: the version line without BETA, Help review Dec 3 (#1741), new
  Help topics. coach-portal: You in Clients (#1757 part 2), benchmarks in custom reports (#1747), Client journeys
  settings and Inbox → Milestones (#159). program-import: 15 columns with `metcon_title` (#1748) and import for one
  person (#1757 part 1). program-library-import: weeks 9–55 (280 days through Nov 27, 2027) as Pending review and the
  solo rules (#1753). resources-and-files, spaces-and-roles: the Getting started collection and You.
- architecture: 194 functions (`clientJourneys` 10:23 AM; `clientStartEmails` sends no emails, #159).
  engineering-rules, acquisition-readiness: end-to-end screenshots kept only for runs that didn't pass, 14 or 3 days
  (#1737). system-documentation: SSP, CMP, O&M, Incident Response Procedure 2026-12-03; Change plan, DSD, Onboarding
  Guide 2026-12-04; newest data flow diagram "(2026-12-03, client journeys)". roadmap-and-backlog: snapshot
  2026-12-04 (83 open backlog issues, 4 on the roadmap, 24 need a decision, #1711 critical), #158's "cohort trend
  analysis, Coming soon" line marked not planned. index: versions, program import, coach portal, client journeys.
- Lint: no broken links (the only hit is the rulebook's example link), no pages missing from the index; stale "BETA"
  lines and the 30-day end-to-end artifact fixed. Open questions: the function count updated (194 in code); new one on
  the end-to-end retention in the CMP; the DVIDS "awaiting OK" lines still stand in the RMP and CMP.

## 2026-12-03 — Nightly update

Covered mac-app from `d9a8b55` to `ca5d86f` (33 commits; 32 new change-log entries of Dec 1–3, read with
`tools/changelog.mjs` and the files; version 9.2.0 on main, was 8.135.1), the 17 issues closed since Dec 2 (the larger
ones' "How this was resolved" read: #1690, #1595, #1287, #1705, and #1711's status), the 14 opened (3 still open:
#1711, #1714, #1707), label changes (none on older open issues), and mac-app CLAUDE.md (six end-to-end jobs, about 30
minutes, #1695). **coachbronson-site's commits skipped** (not in this job yet, #983). inbox.md was empty. The system
documents' "Last reviewed" dates and the newest diagram were read from Drive.

- versions: **9.0 Integrations** in the majors table, 8.136.0–9.2.0 and the Dec 2–3 timeline (#1690). leads-and-
  discovery-calls: leads as the coach's email list, the consent box, the Email list block and Export CSV (#1715).
  webhooks-and-api: `lead.updated` (eight events), `GET /v1/leads`. ai-assistants: tools version 9's `leads` tool,
  clause 8.9's new words. partner-program: agreement 2026-12-02.1. coach-portal, methq-monitor: the Content page with
  Blog, Social and Newsletter tabs (#1721). methq-content: posts only to @metabolichq (#1711), Edit details on the
  newsletter, the first issue's draft. messaging-and-community, my-daily-focus, research-and-privacy: finished
  workouts no longer post to Community (#1705), Home's Community heading (#1729). training: the screen stays on
  (#1696). marketing-site: /switch, the new screenshots and copy rules (#1660), the consent box, About's 30 years.
  people/coach-bronson: 30 years in IT (#1724). help-and-howto: Help review Dec 2 (76 MPT Coach questions) and new
  Help topics. acquisition-readiness: the audit record on Dec 2, the coach pass, the monthly inventory's first run,
  real-device testing carried to 2027 (#805, #1659).
- architecture: 75 workflows (DVIDS video search, #1707), DVIDS as a research-only service, leads' new fields;
  193 functions (unchanged). engineering-rules: six end-to-end jobs (#1695), the merge queue's branch fallback
  (#1713). system-documentation: SSP, CMP, Change plan, RMP 2026-12-02; DSD and Onboarding Guide 2026-12-03; newest
  data flow diagram "2026-12-03". roadmap-and-backlog: snapshot 2026-12-03 (85 open backlog issues, 4 on the roadmap,
  24 need a decision, #1711 critical). index: versions (majors to 9.0), leads, coach portal lines.
- Lint: no broken links (the only hit is the rulebook's example link), no pages missing from the index; stale "Platform
  → Social", five end-to-end jobs, "25 years" and workout posts in Community fixed. Open questions: new ones on the
  military app project and the DVIDS "awaiting OK" lines; the function count question stands (193 in code, 186 in the
  DSD, SSP and Onboarding Guide).

## 2026-12-02 — Nightly update

Covered mac-app from `d3ae520` to `d9a8b55` (49 commits; 48 new change-log entries of Nov 30 – Dec 2, read with
`tools/changelog.mjs` and the files; version 8.135.1 on main, was 8.128.0), the 31 issues closed since Dec 1 (each
"How this was resolved" read for the larger ones: #1560, #1564, #1569, #1503, #1650, #1323, #1608, #1613), the 10
opened (7 still open), label changes (none on older open issues), and mac-app CLAUDE.md (never close a bug that isn't
fixed, Dec 1). **coachbronson-site's commits skipped** (not in this job yet, #983). inbox.md was empty. The system
documents' "Last reviewed" dates and diagram names were read from Drive.

- New page: **program-import** (#1650), with its line in index.
- training: + Add exercise (#1623), every day from ‹ › and Pick a day (#1638, #1642), Length in hours (#1637),
  tappable links in notes (#1650), coming back to a saving day (#1208). client-history-import: Client Data Import on
  Your data, the Imported tag, /bring-your-clients, #1564 closed (#1666). coach-portal: Leads & calls (#1667), the
  Photos tab locked (#1617), 8 client tabs and sub-tabs (#1625), added exercises, program import, Releases Retry and
  5xx (#1619, #1644), #1323. coaching-calls, leads-and-discovery-calls: the Leads & calls page. progress-photos:
  compare, pinch, camera crop, locked tab (#1677, #1614, #1617). nutrition: barcode 1080p (#1639), Carbs (t).
  ai-assistants: tools version 8 program import, `source` on program days. security, platform-and-brands: two-step
  entries named MetabolicHQ, #1560 closed. marketing-site: /bring-your-clients, /bring-your-programs, the demo sync.
  messaging-and-community: #1503 closed, the badge fix (#1608). help-and-howto: Settings groups (#1625).
  spaces-and-roles: the checklist's "Set their program" (#1623). program-library-import: links to program import.
  acquisition-readiness: the inventory every 30 days (#1659). methq-monitor: Releases Retry, 5xx, typing (#1562).
- architecture: 193 functions (`importUpload`, `monthlyInventoryStart`), the `monthly-inventory` job, 74 workflows
  (Fetch media, #1673), the instance alert (#1628). versions: 8.135.1 and Dec 1's releases. engineering-rules: never
  close a bug that isn't fixed (PR #1646), the PR fixer (#1619), Fetch media. writing-and-brand-rules: no security or
  privacy hedges in marketing (#1657). system-documentation: Change plan 2026-12-01, DSD and Onboarding Guide
  2026-12-02, newest data flow diagram "(2026-12-01, program import videos)". roadmap-and-backlog: snapshot 2026-12-02
  (88 open, 4 on the roadmap, 24 need a decision).
- Lint: no broken links (the only hit is the rulebook's example link), no pages missing from the index; stale "Calls"
  page names, "#1564 open", the two-step PR on hold and the 7-tab client page fixed. Open questions: function count
  updated (193 in code); new: the sales demo pages' lines, and the names #1560 left alone.

## 2026-12-01 — Nightly update

Covered mac-app from `29ab20d` to `d3ae520` (70 commits; 69 new change-log entries of Nov 30 – Dec 1, read with
`tools/changelog.mjs`, plus one entry amended; version 8.128.0 on main, was 8.110.0), the 26 issues closed since Nov
30 (each "How this was resolved" read; #167, #355 and #267 folded into #1564), the 24 opened (9 still open), label
changes on open backlog issues (6 roadmap items left by closing), and mac-app CLAUDE.md (sessions never write to the
wiki, #1528). **coachbronson-site's commits skipped** (not in this job yet, #983). Filed the four inbox lines (Nov
30; all also in the change log) and rewrote inbox.md's header: only Bronson adds lines now. The system documents'
"Last reviewed" dates and the newest diagrams were read from Drive.

- New pages: **leads-and-discovery-calls** (#643), **coach-directory** (#570, #1573, #1575), **progress-photos**
  (#602), **webhooks-and-api** (#174), **client-history-import** (#634, #1564), each with its line in index.
- spaces-and-roles: the main coach handover (#699), Group Coach (#1502). coach-portal: Leads, Coach directory,
  Webhooks and API, Imports, the Groups page, name pickers, the Biometrics, Photos and Import history tabs, Calculator
  leads, roadmap closed items, two-column Space settings, "paused by MetabolicHQ". biometrics-and-signals: tape measure
  body fat on the Navy BCA, neck and hips gone, Male or Female only, device wording (#1537, #1523).
  research-and-privacy: photos, the Dec 1 Privacy Policy lines, signed exports. marketing-site: /coaches,
  /integrations, /developers, lead pages, device wording. ai-assistants: tools version 7 imports, the Integrations
  page. partner-program: agreement 2026-11-30.1 with clause 8.10, emails say MetabolicHQ. platform-and-brands,
  mpt-coach, coaching-calls: MetabolicHQ instead of MPT's name in shared text (#1560, #1517), discovery calls.
  messaging-and-community: pickers, the list fix (#1261). wearables: no device can connect yet. security: new public
  endpoints, photo access, signed exports, releaseSignal removed. methq-monitor: Releases every 5 seconds, picker
  fixes.
- architecture: 191 functions, new scheduled jobs, new data, `EXPORT_SIGNING_KEY`, 73 workflows, `releaseCheck`
  instead of the release signal workflow (#1521), Claude job emails only when "Needs you: yes" (#1530). versions:
  8.128.0 and the Nov 30 – Dec 1 timeline, how Releases updates now. engineering-rules: sessions never write to the
  wiki (#1528), job report emails (#1530). system-documentation: dates (every document 2026-12-01 except the Change
  plan, 2026-11-30), newest diagrams "(2026-12-01, API on metabolichq.app)" and "(2026-12-01, MCP import review)".
  roadmap-and-backlog: snapshot 2026-12-01 (88 open, 4 on the roadmap, 25 need a decision). business/coachbronson-site:
  the marketplace now exists.
- Lint: no broken links (the only hit is the rulebook's example link) and no pages missing from the index; stale lines
  fixed (planned progress photos, directory, integrations and import; "Zapier is coming"; managers; the release signal
  workflow; agreement version). Open questions: function count updated (191 in code, 186 in the DSD); new question on
  coachbronson.com's MPT page now that the directory exists.

## 2026-11-30 — Nightly update

Covered mac-app from `6743453` to `29ab20d` (190 commits; 207 change-log entries of Nov 28–30, read with
`tools/changelog.mjs`; version 8.110.0 on main, was 8.87.0), the 118 issues closed since Nov 28 (each "How this was
resolved" read, by a helper agent), the 98 opened (5 still open: #1311, #1365, #1502, #1503, #1506), label changes on
open backlog issues (roadmap off #630, #640, #155; #1502 raised to high and onto the roadmap, Nov 29), and mac-app
CLAUDE.md (auto-code exception, follow-on work, questions one at a time, release-note dates, session check-ins, the
merge queue, the nightly review's report check, five-job and one-journey end-to-end runs) and README (the sales
demo). **coachbronson-site's commits skipped** (not in this job yet, #983). Filed every inbox line (Nov 28–30).
The system documents' "Last reviewed" dates and the newest diagrams were read from Drive.

- New page **ai-assistants** (#256, #1491, #1498: the MCP server, live from 8.110.0, and the portal's Integrations
  page) and its line in index; mpt-coach links it.
- nutrition: the + sheet and food log, Electrolytes, fat and carbs as limits, recipes (#1447, #1296, #356).
  my-daily-focus: Home order, 5 = good end, voice notes, default habits, achievements privacy (#1434, #1296, #334,
  #1292, #1306, #1215, #1214). training: program assignment, Save to a program, tab bar, session times, readiness
  direction, audit fixes (#863, #864, #1296, #1038, #1336, #1208, #1212, #1220). biometrics-and-signals: the check-in's
  direction (#1336).
- spaces-and-roles: Main / Head coach / Coach and Remove from team (#861), the new-client checklist (#332).
  coach-portal: the new menu and client page (#1297), SOAP notes, custom reports, achievements editor, Integrations,
  Leads, Email from MetabolicHQ (#857, #358, #532, #1498, #1238, #1244). coaching-calls: SOAP notes (#857).
  messaging-and-community: voice notes, Community badges, member card fix (#334, #533, #1464). resources-and-files:
  Who sees it search (#1344, #1370). methq-monitor: Releases shared view, Suggest a topic, newsletter approval.
- marketing-site: stack cost calculator, /demo, Coach Portal link, competitor prices, #1185 fixed (#1238, #1249,
  #1332, #1355, #1445). methq-content: feature spotlights, the MetabolicHQ newsletter, founder voice, LinkedIn API,
  Suggest a topic (#1405, #1244, #1298, #1246). help-and-howto: videos, Did you know? how-tos, demo sync, #1168 fixed
  (#1214, #1407, #1484, #1452). research-and-privacy: AI assistants, achievements privacy, recipes, PAR-Q fix.
  partner-program: agreement clause 8.9, version 2026-11-29.1 (#256). business/coach-bronson-content and
  content-and-social: MPT spotlights, the newsletter, auto-publishing (coachbronson-site PR #62, #1405).
- engineering-rules: the merge queue and pr-fixer (#1472), the auto-code skill (#1222), follow-on work (#1372),
  questions one at a time (#1241), one-journey runs, Demo in Safari, two-step on staging, release-note dates, the
  nightly review's report check (#1276, #1280, #877, #1163, #1197). architecture: 169 functions, new scheduled and
  Claude jobs, 72 workflows, new data, IDs as variables, blog edits PR. security: AI assistants, Nov 28–29 rules,
  scan exceptions (#1229). versions: 8.110.0 and the Nov 28–30 timeline, drift check wording (#1421).
  acquisition-readiness: the audit's Nov 28–29 progress, findings closed. system-documentation: dates (SSP, CMP,
  Change plan, DSD, Onboarding 2026-11-30; RMP, O&M 2026-11-29; IRP 2026-11-28), newest diagrams "(2026-11-29,
  newsletter)". roadmap-and-backlog: snapshot 2026-11-30 (90 open, 11 on the roadmap, 31 need a decision).
- Lint: no broken links or pages missing from the index; stale lines fixed (planned voice notes, recipes, roles,
  SOAP notes, program assignment; the #1197 open line; the #1185 open line; the quote on demo pages). New open
  question: function counts in the documents. Friday social slot question narrowed.

## 2026-11-28 — Owner's rule: questions one at a time

At his request: questions for him are asked one at a time in the question picker, with options (mac-app #1241).
Pages: people/coach-bronson.md.

## 2026-11-28 — Nightly update

Covered mac-app from `7535ca8` to `6743453` (65 commits; CHANGELOG 2026-11-27 and 2026-11-28, read with
`tools/changelog.mjs`; version 8.87.0 on main), the issues closed since then (each "How this was resolved" read:
#620, #1174, #491, #1135, #1095, #1016, #1010, #1177, #1157, #679, #1122, #1125, #1141, #1154, #1156, #1119, #927,
#928; #1146 a test issue), the new issues (#1131, #1140, #1153, #1163–#1166, #1168, #1170, #1173, #1182, #1185,
#1193, #1197, #1208, #1211, #1212, #1214, #1215, #1217, #1218, #1220), label changes on open backlog issues (13
roadmap items he added Nov 27, #256 to features, #1099 to R&D, #1005 labeled), and mac-app CLAUDE.md (Opening
issues, Naming work, the resolution note posted unasked, the yearly full functional audit). README unchanged.
**coachbronson-site's commits skipped** (not in this job yet, #983). Filed all 14 inbox lines. The system
documents' "Last reviewed" dates and diagram names were read from Drive.

- New page **my-daily-focus** (#1174) and its line in index.
- biometrics-and-signals: My Daily Focus's check-in, body comp signals (#1016), client view signals (#1135).
  training: #1010 fixed, audit findings #1208, #1212, #1220. coaching-calls: group calls recorded with consent and
  coaches-only notes (#1095), New call search (#1177). resources-and-files: drip for existing clients (#491), client
  view (#1135). spaces-and-roles: client view, keep sign-in deletes, #1095 and #1099 lines.
- coach-portal: Goals & habits tab, My Daily Focus settings, Instagram Unified login, Track record, Cohort cache fix.
  methq-monitor: Track record. methq-content: blog go-live from production's commit (#679, #1122), Instagram login,
  social keys and sign-in (#1125), the Add-On Tax post approved. marketing-site: audit findings #1182, #1185, #1193.
- acquisition-readiness: #620 closed (scores, follow-ups), track record, repo lean done, #928 done, the 2026 audit's
  progress and findings. security: Nov 27–28 rules, the role test, #1173, #1170. architecture: 150 functions, new
  scheduled job and Claude job, Run a scheduled job now, new data paths, #1197.
- versions: 8.87.0 current; Nov 27–28 timeline; #1005 watch notes; #1163. help-and-howto: Help review Nov 27,
  My Daily Focus Help, #1168, #1214. engineering-rules: the yearly audit, naming work, opening issues, the end-to-end
  report off the branches, every session adds the three repos. system-documentation: dates (SSP, CMP, DSD,
  Onboarding 2026-11-28; the rest 2026-11-27), newest diagrams, #1166, #1170. roadmap-and-backlog: snapshot (110
  open, 2 high, 24 on the roadmap, 33 need a decision).
- Lint: removed the stray empty `inbox.md.new`. Open questions: the #1122 blog go-live question removed (fixed by
  PR #1121 with his OK, Nov 27); new: a group call transcript when a participant deletes their account (#1095).

Last update covered: 2026-11-28.

## 2026-11-27 — Nightly update

Covered mac-app from `a7b4aaf` to `7535ca8` (33 commits; CHANGELOG 2026-11-26, read with `tools/changelog.mjs`;
version 8.83.1 on main), the issues closed since then (each "How this was resolved" read: #157, #410, #512, #983,
#1079, #1089, #1097), new issues #1090, #1095, #1099, #1100, #1111, #1113, #1119, #1122, and mac-app CLAUDE.md
(#1108: build the workflow when none fits). README unchanged. No priority changes on open backlog issues beyond the
new ones and the closures. **coachbronson-site's commits skipped** (not in this job yet, #983). Filed all 13 inbox
lines. First run with Drive: the system documents' "Last reviewed" dates and the diagram names were read from Drive.

- spaces-and-roles: #410 closed; B1, B2, B4, C1, C2 done, B3 dropped, B5 skipped (his calls). biometrics-and-signals:
  one custom check-in per space (#157). resources-and-files: Resources shared with a group. messaging-and-community:
  Message the group, group feeds, reaction notices. coaching-calls: group calls (not recorded, #1095).
- coach-portal: group tools, Cohort reports by group, Daily check-in editor, Releases' end-to-end banner, Platform →
  Social, roadmap opens on today, Add-ons price fix. methq-monitor: #1079 fixed, the end-to-end banner, blog Approve.
- methq-content: MetabolicHQ social media (auto-publishing Mon/Wed/Fri, the daily and Monday Claude jobs, the
  Performance tab and the week's plan); blog Approve behind main, low-risk draft PRs, #1092 waiting, #1121/#1122.
- security: #512 closed, lockout (#1111) and App Check (#1113) deferred, App Check never on; new rules for group
  feeds and check-in forms; socialJob's OIDC sign-in. acquisition-readiness: #512 line, the demo video out of the repo.
- architecture: 148 functions (76 callable, 28 HTTPS, 44 scheduled), new scheduled jobs and Claude jobs, Drive for
  Claude jobs, site media, social data and secrets' names; Turnstile line corrected. marketing-site: demo video source.
- versions: 8.83.1 current; Nov 26 timeline. help-and-howto: Help review Nov 26 (#1085).
- engineering-rules: outside services, build the workflow (#1108); the test-list guard (#1106) and #1090.
- system-documentation: CMP, Change plan, RMP and O&M last reviewed 2026-11-26 (Drive); diagrams "(2026-11-26, blog
  merges)". roadmap-and-backlog: snapshot refreshed (89 open, 2 high, 13 on the roadmap, 26 need a decision).
  index: descriptions updated. inbox emptied.
- Open questions: the #983 Detailed System Design question removed (its Last reviewed line covers the Claude jobs);
  new: #1122, the blog go-live skipping the staging gate.

Last update covered: 2026-11-27.

## 2026-11-26 — Nightly update

Covered mac-app from `0a8ebe2` to `a7b4aaf` (68 commits; CHANGELOG 2026-11-25 and 2026-11-26, read with
`tools/changelog.mjs`; version 8.77.0 on main), the 20 issues closed since then (each "How this was resolved" read:
#575, #603, #648, #660, #681, #686, #710, #856, #860, #970, #1017, #1019, #1022, #1024, #1033, #1039, #1045, #1049,
#1053, #1060; #666, #960 and #976 were covered last night), new issues #1005, #1007, #1010, #1016, #1038, #1079,
the roadmap labels added Nov 25, and mac-app CLAUDE.md (#1034: Claude jobs and reminders, the nightly pass as a
Claude job). README unchanged. **coachbronson-site's commits skipped** (not in this job yet, #983). Filed all 22
inbox lines. Drive not reachable from this job: document dates come from the inbox lines and issue comments.

- versions: current 8.77.0 on main (8.75–8.77 on staging); Nov 25–26 timeline; #575 and #681 done; Releases (live
  updates, last 24 hours, drift check, Being watched and Roll back), feature switches, release messaging.
- spaces-and-roles: client groups A1–A4 (#410) and who a client's coaches are; only main and head coaches change the
  brand (#1033); Name in the app (#710); "Shared program".
- coach-portal: Groups page and filters, Your brand, Finances for non-main coaches (#648, #1019), Coach Home cards,
  Releases. methq-monitor: Quality's Claude jobs and reminders, Service status, the major version draft, Releases.
- biometrics-and-signals: self check-ins, private notes, Skip, reminders (#603); reflection notes stay shared
  (#1017); phase angle and visceral fat (#856); the When was this taken? dropdown (#1054).
- training: every day opens, Skip this workout (#970). resources-and-files: drip sections (#860), Files back
  buttons (#1060, #1045).
- architecture: 139 functions (74 callable, 26 HTTPS, 39 scheduled), the new scheduled jobs, the Nov 27 backfill
  reminder, release signals. security: Nov 25–26 rule changes, `releaseSignal`'s OIDC sign-in.
- marketing-site: Trust page status banner; /releases leaves out switched features. help-and-howto: What's new
  card, digest, Help review Nov 25 (#998). acquisition-readiness: §4's release process done.
- system-documentation: SSP, DSD and Onboarding Guide last reviewed 2026-11-26; CMP, Change plan, RMP, O&M and the
  Incident Response Procedure 2026-11-25; the current diagram PNG names.
- roadmap-and-backlog: snapshot refreshed (89 open backlog, no critical, 5 high, 16 on the roadmap, 25 need a
  decision). index: descriptions updated. inbox emptied.
- Open questions: the CLAUDE.md part of the #983 question answered (the DSD part stays); new: #1049's "no status
  counts as waiting".

Last update covered: 2026-11-26.

## 2026-11-25 — Nightly update

First run started by Google Cloud as a "Claude job" (#983, #986). Covered mac-app from `5496a55` to `0a8ebe2`
(CHANGELOG 2026-11-24 and 2026-11-25, read with `tools/changelog.mjs`; version still 8.71.1), issues #666, #960 and
#976 closed (each "How this was resolved" read), new issues #970, #974 and #983, the #681 and #983 progress comments
and mac-app CLAUDE.md (new "Releases: every merge goes through staging first" section, #979). README unchanged. No
priority changes on open backlog issues. **coachbronson-site's commits skipped** (not in this job yet, #983). Inbox
was empty. Drive not reachable from this job: document dates come from the issues' comments.

- versions: the staging gate is on (Nov 24, #681 step 4 done): smoke tests, Promote, `releasePromote`, the Releases
  page; Nov 24 timeline; #960 and the Staging inbox done; left on #681: step 5.
- architecture: 128 functions (34 scheduled); staging gate; Claude jobs and reminders from Google Cloud (#983);
  staging's billing demo clients in Stripe test mode (#960); Staging inbox fix (#967).
- engineering-rules: releases through staging first; Claude jobs and reminders on the Google Cloud scheduler;
  nightly review now a Claude job, the site's review on its own scheduler.
- coach-portal and methq-monitor: the Releases page (#977, #978, #988); Payments page fix (#980).
- nutrition: ‹ Back keeps the day (#666 fixed); known bugs emptied. help-and-howto: Help review Nov 24 (#972).
- methq-content: two blog posts approved (#441, #949); drafts started by Google Cloud. security: the Nov 29 key
  clean-up reminder now in `functions/reminders.json` (#989). coachbronson-site: its own scheduler (site #41).
- system-documentation: SSP, CMP, Change plan, RMP, O&M, DSD and Onboarding Guide last reviewed 2026-11-24.
- roadmap-and-backlog: snapshot refreshed (97 open backlog, 1 critical (#970), 9 high, 13 on the roadmap, 26 need a
  decision). index: descriptions for the staging gate, Releases and the Claude jobs.
- New open questions: the site's commits and this wiki; mac-app CLAUDE.md's nightly pass and the DSD for #983.

Last update covered: 2026-11-25.

## 2026-11-24 — Nightly update

Covered mac-app from `87adc42` to `5496a55` (CHANGELOG 2026-11-23 and 2026-11-24, read with `tools/changelog.mjs`;
version 8.71.1), issues #940 and #964 closed (each "How this was resolved" read), new issue #960, the #681 progress
comments, PR #967 (open) and the six system documents' Drive edit dates. mac-app CLAUDE.md and README unchanged.
coachbronson-site: no commits since dc12429; no CLAUDE.md or README changes. Inbox was empty.

- architecture: 121 functions (28 scheduled, `stagingDemoStart` Mondays 4:17 AM); new lines on staging as a
  production mirror (email copies and the Staging inbox, real AI, USDA and Open Food Facts outside load tests,
  authenticator-only two-step, Staging sign-in link, Staging demo data) and a staging preview of each PR (#962).
- versions: current 8.71.1 (#951); Nov 23 timeline; #681 build steps 1–3 done, owner's staging checks, what's left
  (step 4 gate, step 5 drift check, #960, #967).
- security: #940 closed (first production builds under the new roles passed; deletions wait for Nov 29); the owner's
  two-step set-up screen (#964, #966); staging two-step without text codes.
- coach-portal: staging tools on Maintenance (#955, #959, #961). help-and-howto: Help review Nov 23 (#951); the
  portal Help video doesn't show the What's new tab (replaces the Nov 22 note that it did).
- system-documentation: SSP, CMP, Change plan, RMP, O&M and DSD last reviewed 2026-11-23 (Drive edit dates, the
  #681 PRs' Docs to update lines).
- roadmap-and-backlog: snapshot refreshed (96 open backlog, 8 high, 14 on the roadmap, 26 need a decision).

Last update covered: 2026-11-24.

## 2026-11-23 — Nightly update

Covered mac-app from `4ba0530` to `87adc42` (CHANGELOG 2026-11-22 and 2026-11-23, read with `tools/changelog.mjs`;
version 8.71.0), issues #320, #321 and #558 closed (each "How this was resolved" read), new issues #921, #927, #928,
#940, the #620, #681, #928 and #940 progress comments, mac-app CLAUDE.md (release notes, scheduled jobs, outside
services, change-log files, type checking, the documents table) and the 17 inbox lines. coachbronson-site: no
commits since dc12429; no CLAUDE.md or README changes.

- acquisition-readiness: owner's Nov 22 calls (ownership and accounts accepted, SOC 2 and HIPAA deferred, one
  region, browser error reporting deferred to #921); "Still open (Nov 18)" replaced by status by section: §2, §4 and
  §5 done or accepted except #575; #512 left in §3.
- architecture: 120 functions (27 scheduled); timed jobs in Google Cloud (#928) with the starter functions and
  `WORKFLOW_START_TOKEN`; nightlyBackup into the private backups bucket (#937) and faster restore (#926); one deploy
  workflow for production and staging (#946); Live config report (#943); package names (#915); Better Stack.
- security: new "Google Cloud accounts" section (#558 closed, #940 follow-ups, `ops/cloud-accounts.json` checked
  nightly, #942); open work updated. hipaa: deferred.
- engineering-rules: new sections Type checking, Release notes, Scheduled jobs; change-log entry files (#939);
  outside-services rule now in mac-app CLAUDE.md (#945); the documents table's two new documents; restore load test.
- system-documentation: Engineer Onboarding Guide and Incident Response Procedure added; all six plans reviewed
  2026-11-22; #946 updates on Nov 23; component diagram also lacks Better Stack.
- versions: current 8.71.0; release notes; Nov 22–23 timeline; #681's staging decisions and build step 1 part 1.
- help-and-howto (status FAQ, What's new, Nov 22 review #910), coach-portal (What's new tab), marketing-site (CoachRx
  on Compare #908, Privacy and Terms on the site #925, /releases #922, Trust links), research-and-privacy (policy and
  research question worded for MetabolicHQ, #925, #929), training (7:03 AM digest, #930).
- roadmap-and-backlog: snapshot refreshed (95 open backlog, 8 high, 14 on the roadmap, 25 need a decision).
- sources/README and this repo's CLAUDE.md (nightly step 2): change log location and `tools/changelog.mjs` (from the
  inbox, #939). Inbox emptied.
- Noticed: #678 and #686 are still open on GitHub though fixed (#740, #851).

Last update covered: 2026-11-23.

## 2026-11-22 — Nightly update

Covered mac-app from `614f3eb` to `4ba0530` (CHANGELOG 2026-11-21 later entries; version still 8.70.1), issues
#785, #888, #896 and #899 closed (each "How this was resolved" read), the #620 and #876 progress comments, mac-app
CLAUDE.md (the code-map rule, already filed Nov 21; rule 8 now points to the portal's `admin/portal*.js` scripts) and
the 2 inbox lines. No new backlog issues; the snapshot's counts are unchanged. coachbronson-site: no commits since
dc12429; no CLAUDE.md or README changes.

- acquisition-readiness: phase 2 (the coach portal) finished Nov 21: seven `admin/portal-*.js` files (#882, #895,
  #898, #900–#903), `portal.js` 5,450 → 746 lines, tidy-up #905, what was left in place on purpose.
- architecture: 110 functions (`apiUsage`, #893); portal split done; code map (#883). coach-portal: code line.
- engineering-rules: server calls matched to their triggers (#785, #873), 305 of 320 tested, the Dec 19 review of
  the 13 unused functions with its tripwire (#876, #893); e2e runner emulator reloads (#896, #897), waits across
  midnight UTC (#899, #904), toast waits (#894).
- system-documentation: SSP, configuration, resource and O&M plans and the Detailed System Design reviewed
  2026-11-21 (110 functions); component diagram PNG still says 109 (from the inbox).
- versions: current 8.70.1 on Nov 22; Nov 21 timeline line (incl. the Clients list fix, #891).
- help-and-howto: Help review Nov 21 (#885). roadmap-and-backlog: snapshot refreshed.
- Inbox emptied.
- Noticed: #686 is still open on GitHub though #851 fixed it (like #678).

Last update covered: 2026-11-22.

## 2026-11-21 — Where code goes: the code map (mac-app #883)

His rule (Nov 21): new code must not pile back into one big file now that the app, portal and server are split
(#620). mac-app's docs/code-map.md lists every script and what it holds, with the process for keeping it current; a
component test fails a PR when the map and the repo disagree. Pages: engineering-rules (new bullet under Branches and
merging), system-documentation (Change management plan reviewed 2026-11-21: step 3 of the flow now covers it).

## 2026-11-21 — Nightly update

Covered mac-app from `218e79d` to `614f3eb` (CHANGELOG 2026-11-20 late entries and 2026-11-21, version still 8.70.1),
issues #319, #638, #816, #831, #847, #850, #853 and #866 closed (each "How this was resolved" read), 13 new backlog
issues (#856–#864, #866, #876, #877), 6 issues added to the roadmap, the #620 progress comments, mac-app CLAUDE.md
(two nightly reviewers, the system-documents rule, a quiet night skips only mac-app's steps), and the 4 inbox lines.
coachbronson-site: no commits since dc12429; no CLAUDE.md or README changes. Checked the O&M plan and Detailed System
Design in Drive against the new jobs and hosts (`mailStuckWatch`, Turnstile, USDA, Open Food Facts): they already list
them, so no document is behind.

- acquisition-readiness: phase 3 (client app) finished Nov 20, 3.3–3.13 (#815–#846), `start.js` (#849), app.js
  7,073 → 2,505 lines; phase 2 (portal) started Nov 21 (#874, #875, #878); #805 on the roadmap.
- architecture: 109 functions (`mailStuckWatch`, #829); the app split done and portal split begun; email: the Zapier
  route as it is in code (`functions/mail.js`) and the stuck-mail alert; deploys one at a time with the change-quota
  retry (#833); backup time 07:17 UTC and Storage not backed up (from the inbox); nightly review line.
- security: Nov 20 review fixes in rules (#819, #830), team invites (#825), CSP collector (#826); scan exceptions
  listing (#853–#855) and data.js scannable again (#867, #870); SSP open risks (from the inbox); owner handles legal
  review of public wording (#866).
- engineering-rules: "CodeRabbit" section is now "Nightly review (CodeRabbit + Claude)" (#838, #881, from the inbox);
  coverage index template fix (#842), #873/#876/#877, portal page wait (#852), Stripe-currency false negative (#839),
  deploy concurrency (#833).
- marketing-site: new Trust page section (#319, #865, #871, #866). research-and-privacy: wearables deletion (#817),
  owner report without conversation text (#818), privacy policy Settings paths and new providers (#869), Trust page.
  help-and-howto: Trust and policy links (#872), Nov 20 review (#834). mpt-coach: owner report (#818, #834).
- coach-portal: Spaces table fixed (#851), Platform pages file, owner email from config. training: late-load fix
  (#848), planned #863/#864. wearables: disconnect always works (#821), server-only link (#819). biometrics-and-signals:
  safety check slots (#820), planned #856/#859. partner-program: go-live retries (#828), refund and expiry fixes (#822,
  #823), MPT Programming keys (#824), custom builds idea (#862). spaces-and-roles: invites (#825), delegated admins
  (#861). nutrition (#858), resources-and-files (#860), coaching-calls (#857).
- versions: current 8.70.1 on Nov 21; Nov 20–21 timeline. roadmap-and-backlog: snapshot refreshed (97 open backlog,
  8 high, 14 on the roadmap).
- CLAUDE.md: says the repo is public (it is; from the inbox). Inbox emptied.
- Noticed: #686 is still open on GitHub though #851 fixed it (like #678 and #740).
- New open question: whether this repo should stay public.

Last update covered: 2026-11-21.

## 2026-11-20 — SSP replaced; link updated (mac-app #867)

The owner had the System Security Plan replaced with an updated copy (new link): §5 "Secure development" now says
every scanned file must be fully parsed (public/js/data.js was unscanned until mac-app #867; #870) and that the nightly
scan lists the lines each reviewed exception covers (#854). The old document is in Drive's trash. Last reviewed stays
2026-11-20. Pages: system-documentation (SSP link).

## 2026-11-20 — Rule: keep the system documents current

Owner's rule: significant changes to security, components, operations, configuration or resources update the
matching Drive document in the same work. Pages: engineering-rules (new section), system-documentation, CLAUDE.md
(nightly lint flags documents older than the change).

## 2026-11-20 — System documentation pointer (#638)

The #638 documents (SSP, configuration, change and resource management, O&M plan, detailed system design, diagrams)
went into Google Drive › Documentation, not the wiki (owner's call). Added a pointer page.

- New: system-documentation (links, what each covers, last-reviewed dates); index line added.
- security: #638 moved from Open to a pointer to the SSP.
- sources/README: Documentation folder added.

## 2026-11-20 — Nightly update

Covered mac-app from `ea7def7` to `218e79d` (CHANGELOG 2026-11-19 late entries and 2026-11-20, version still
8.70.1), issues #751–#757, #806 and #808 closed (each "How this was resolved" read), 3 new issues (#785, #805,
#816), #805 labeled backlog and high, the #620 progress comments, and the 1 inbox line. coachbronson-site: only the
automated newsletter send log (Nov 19); no CLAUDE.md or README changes in either repo.

- acquisition-readiness: phase 1 (server) finished Nov 19 (#762–#779), the endpoint check (#758), exceptions move
  with code (#768); phase 3 (client app) next by owner's direction, 3.1 and 3.2 done (#780, #809); the full
  functional audit after the split (#805).
- architecture: Server code rewritten (108 functions, `index.js` only re-exports, app split started); daily retry
  jobs `coachPayWork` and `wearablesForgetWork` (#791, #794, #795).
- security: Semgrep `--verbose` and 30 s per rule (#756, #759, #760), icon `nosniff` (#761), reviewed exceptions
  (#760, #783, #768); the Nov 20 review's twelve OK'd fixes under Open (#816).
- research-and-privacy: account deletion and the wearables server (#754, #790, #791). coaching-calls: recordings never
  lost or transcribed twice (#787). partner-program: go-live fixes (#752, #797–#800) and coach payment edge cases
  (#751, #792–#796). mpt-membership: resend, checkout flow, welcome post (#753). spaces-and-roles: client-account flag
  in one transaction (#803, #808), Getting started card (#788). coach-portal: Get help starts empty (#789).
- marketing-site: demo pages must match the app; CCI and Ovadia corrected (#781, from the inbox).
- engineering-rules: coverage index refiling (1,499 → 1,503, owner's OK, #786) and #785; e2e report push retry
  (#782) and `menuGo` wait (#807); how OK'd nightly questions are fixed (#751–#757, #816).
- versions: current 8.70.1 on Nov 20; Nov 19 timeline. roadmap-and-backlog: snapshot refreshed (88 open, 8 high).
  index: acquisition-readiness line. Inbox emptied.
- No new open questions.

Last update covered: 2026-11-20.

## 2026-11-19 — Nightly update

Covered mac-app from `0cc98d3` to `ea7def7` (CHANGELOG 2026-11-18 late entries and 2026-11-19, version 8.70.1),
issue #716 closed, 2 new issues (#742, #746), #570 taken off the roadmap, the #620 and #381 comments, and the 7 new
inbox lines. No coachbronson-site commits since #39; no mac-app CLAUDE.md or README changes.

- acquisition-readiness (**new**): #620's assessment, the owner's Nov 18 decisions (accepted risks, Stripe account
  and Google Cloud project stay, both QR-code copies kept), what's open, and the file split (phase 0 checks, phase 1
  server split #718–#741).
- architecture: fixed a stale Repositories row (the site deploys into its own project); project keeps its name
  (#620); Firebase default addresses (mac-app `.firebaserc`); new Server code section.
- security: #716 done (scan flags a weakened CSP); new Code scanning section (#720, #729, #730, #736, #737, #741);
  the `clientAcctOn()` rules fix (#740) replaces the #678 Open line.
- hipaa: #381's plan, cost research and BAA email options (nothing decided). wearables: vendors' BAA terms.
- marketing-site: CCI demo page (#743–#745, #747). partner-program: CCI prospect, the client waiver as it is in code,
  coach-written waivers (#746), MCP skill toolkit (#742).
- versions: current 8.70.1 (#722); Nov 18 timeline. help-and-howto: Nov 18 Help review.
- roadmap-and-backlog: snapshot refreshed (87 open, 7 high). index updated; inbox emptied.
- Noticed: the inbox held 9 lines from Nov 17 that the Nov 18 update had already filed (a session wrote back an old
  copy); they were checked against the pages and removed. #678 is still open on GitHub though #740 fixed it.
- No new open questions.

Last update covered: 2026-11-19.

## 2026-11-18 — Nightly update

Covered mac-app from `16b37c2` to `0cc98d3` (CHANGELOG 2026-11-17 late entries and 2026-11-18, version 8.70.0),
issues #550 and #711 closed, 5 new issues (#686, #699, #710, #711, #716), #410 raised to high, mac-app CLAUDE.md
(status updates say when), coachbronson-site #35–#39 and the #30 progress note, and the 11 inbox lines.

- security: new Content-Security-Policy section (enforced on all three sites, styles-only inline, #693/#697/#708,
  fixes #702/#704, follow-up #716); MetabolicHQ's own Turnstile widget (#684); the scan and removal-script line
  rewritten now that #676 ran and the old address is deleted (#695, #696); stale coachbronson-site App Check line
  replaced.
- coachbronson-site: removal script run, old address deleted Nov 17, Resend still shared (own Resend on hold until
  July 2027, draft #35), rebuild to-do progress (own Turnstile, new form snippets), `invoker: 'public'` (#36),
  `X-Site-Auth` (#37), Kiltz page removed (#38), privacy plugin off (#39).
- architecture: the site's leftovers removed, the one shared key, own Turnstile.
- marketing-site: CSP enforced; new Sales demo pages section (Kiltz, Ovadia; visual only, #694, #698, #703); brand
  widget "on MetabolicHQ" and SVG logo fix.
- spaces-and-roles (new Business name and main coach section) and coach-portal (new Your brand section): business
  name change (8.69.0, #700), Change the main coach via support (8.70.0, #701, #711), app name separate (#710),
  Platform tool (#699); portal CSP and #686.
- platform-and-brands: partners run their spaces "on MetabolicHQ" (#703, #705–#707). partner-program: Ovadia
  prospect and demo page; invites say on MetabolicHQ.
- versions: current 8.70.0; Nov 17 timeline. mpt-membership: test-mode trial is card only (#688). help-and-howto: Nov
  17 review, Your brand Help. engineering-rules: status-update rule (#715), e2e can't see local-only hosts, privacy
  plugin off. roadmap-and-backlog: snapshot refreshed (86 open, 7 high). index updated; inbox emptied.
- No new open questions.

Last update covered: 2026-11-18.

## 2026-11-17 — Nightly update

Covered mac-app from `f57f5d7` to `16b37c2` (CHANGELOG 2026-11-16 late entries and 2026-11-17, version 8.68.2),
issues #567, #655, #668 closed and #646 closed for the full split, 9 new issues (#657, #660, #666, #667, #678, #679,
#681; #655 and #668 already closed), mac-app CLAUDE.md (self-contained, one area per PR, coverage index, a wrong test
result is never a pass), coachbronson-site #29 and #32–#34 (README, CLAUDE.md, `scripts/split/README.md`, to-do #30),
and the 5 inbox lines.

- coachbronson-site: rewritten for the full split: own project `coachbronson-site`, coachbronson-site.web.app,
  coachbronson.web.app deleted (not redirected), no `mptDeals`, rebuild to-do, cut-over in the site's own project.
- architecture: domains row, the site's project, removal PR #676, deploy CLI 15 vs emulators 14.23.0, Cloud Run quota
  retry (#668).
- marketing-site: MPT links stay on metabolichq.app/mpt (#672); the old "moves to coachbronson.com/mpt" line removed.
- security: scan/authorized-domains line now notes open #676; #678 under Open.
- methq-monitor: Content review is the MetHQ blog only (#673); Quality shows red on any failed journey.
- engineering-rules: one area per PR, self-contained MetabolicHQ, coverage index, a wrong test result is never a pass,
  outside services through workflows and MCP; blast-radius search no longer spans both repos.
- versions: current 8.68.2; Nov 16 timeline; #681 proposal under After beta.
- roadmap-and-backlog: snapshot refreshed (83 open, 5 high).
- coach-portal: Program calendar workout menu (#653, #683). program-library-import: approving from the menu.
- training: card Skip/Undo fix (#655). nutrition: #666 known bug; #355 corrected to medium. mpt-membership: trial
  cancel returns to metabolichq.app (#674). methq-content: Monday wording (#675), go-live log failure (#679).
  help-and-howto: Nov 16 Help review, skip video to re-make. coach-bronson-content: newsletter deals from the site's own
  list. natalie: mock-up address. index updated; inbox emptied.
- Removed the open question on coachbronson.com and sign-in: the site README's step 7 now refers to the site's own
  project, so it no longer contradicts #613.
- Noticed: the site's `content/NEWSLETTER.md` still says the deal comes from the MPT app's Deals, while its README says
  the built-in list; the wiki follows the README.

Last update covered: 2026-11-17.

## 2026-11-16 (in-session)

- Added the definition of end-to-end testing (every function, button, field and display; index of all of them kept
  current) to [Engineering rules](wiki/rules/engineering-rules.md). Source: notes.

## 2026-11-16 — Nightly update

Covered mac-app from `1fdafdb` to `f57f5d7` (CHANGELOG 2026-11-15 late entries and 2026-11-16, version 8.67.1),
issues #514, #515, #623, #626 closed and #548 moved into #512, 17 new issues, mac-app CLAUDE.md (read the wiki first;
Help review covers the portal), coachbronson-site #26–#28, and the 12 inbox lines.

- versions: current 8.67.1; 8.66.2–8.67.1 in the timeline.
- security: rewritten around what's live: security events and sign-in/Google Cloud alerts (alert-only), the Security
  page, staging's own deploy account (#626); open work now in #512 (lockout around Nov 29, App Check).
- coach-portal: Help ? on every page, Security page, Roadmap type badges and Show chips, demo data, #648.
- help-and-howto: "Provided by MetabolicHQ"; portal Help, its video and the review rule.
- methq-monitor, architecture: Security tab; staging account, security jobs, site functions account.
- platform-and-brands, partner-program, marketing-site: "Provided by" badge and agreement 7.5 (#618); logo files;
  homepage demo video (#636); coach add-on marketplace and GLP-1 companion plans (#633, #628).
- client-add-ons: new coach add-ons section; #382 header fixed to medium. biometrics-and-signals: planned signals.
- spaces-and-roles (new Demo spaces section), casey-ruff: demo data seeding (#647, #652) and Smitty Fitness.
- coachbronson-site: decided split into its own Google Cloud project (PRs open, awaiting his OK); #27, #28.
- New page: wiki/business/video-production.md (demo video, Artlist voice, Riverside, real footage, YouTube route).
- engineering-rules: read the wiki first. roadmap-and-backlog: snapshot refreshed (77 open). index, sources, content
  hub updated; inbox emptied.

Last update covered: 2026-11-16.

## 2026-11-15 — Wiki is a starting point; inbox added

- CLAUDE.md: new section saying the wiki is a starting point (memory, conversation and sources still count) and that
  anything found outside it goes in `inbox.md`; the nightly update now processes the inbox (step 3).
- New `inbox.md`, seeded with the logo files in Drive and the MetHQ demo video decisions.
- index.md: pointer to the inbox. (notes, chat 2026-11-15)

## 2026-11-15 — Nightly update

Covered mac-app from `a58bf06` to `1fdafdb` (CHANGELOG 2026-11-14 late entries and 2026-11-15, version 8.66.1),
issues #404, #595 and #322 closed, #548 progress, roadmap labels on #570 and #575, and coachbronson-site #24/#25.

- versions: current 8.66.1.
- security: App Check stage 1 reverted and the next plan (#548); API key restricted (#595 done); security.txt and
  /security page (#322); coachbronson.com counted as ours (#613).
- roadmap-and-backlog: snapshot refreshed (63 open).
- marketing-site, architecture: Coach Bronson links go to coachbronson.web.app via `COACHBRONSON_URL` (#611).
- coachbronson-site: domain contract ends July 2027; cut-over steps for MetabolicHQ (site #25, #613).
- spaces-and-roles: client view belongs to one account (#404).
- New open question: site README step 7 vs #613.

Last update covered: 2026-11-15.

## 2026-11-15 — Masters Collective wiped

Cleanup ran (mac-app #615): 3 memberships ended, 14 codes off, 18 records deleted; the unused coupon stays. Pages:
mpt-membership, platform-and-brands, offers, coachbronson-site.

## 2026-11-15 — Book

Ingested the book draft *The New Essentials of Sports Nutrition* v5 (Oct 12 2026). New page:
wiki/business/new-essentials-book.md. Changed: coaching-methods, books-and-research, sources, index.

## 2026-11-15 — Content and artifacts

Added the Content Strategy & 13-Week Calendar doc, the MetHQ homepage messaging preview, both blog drafting guides and
topic queues, and an index of all claude.ai artifacts. New pages: wiki/business/coach-bronson-content.md,
wiki/metabolichq/methq-content.md. Changed: content-and-social (now a hub), writing-and-brand-rules, sources, index.

## 2026-11-14 (evening) — Bronson's answers

- #156 closed with a resolution note; stage 3 moved to #607. Page: resources-and-files.
- Masters Collective is being shut down and wiped. Pages: platform-and-brands, mpt-membership, offers,
  content-and-social, coachbronson-site, coach-portal, messaging-and-community, index.
- Wearables: still undecided between Terra and Junction. Page: wearables.

Last update covered: 2026-11-14.

## 2026-11-14 — Wiki created

Built from Claude's memory notes (Workout App, social/website and S&C book projects), mac-app at commit `a58bf06`
(CHANGELOG through 2026-11-14, README, CLAUDE.md, version 8.65.0), coachbronson-site at `d1d1af7`, and the 68 open
backlog issues. Pages: everything in `index.md`.

Last update covered: 2026-11-14.
