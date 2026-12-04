---
title: Engineering and working rules
summary: How Claude works on the app and site repos — plan first, branches, blast radius, testing, merging, issues, priorities
updated: 2026-12-04
sources: ["#1737", "PR #1738", CHANGELOG 2026-12-03, "#1695", "#1713", mac-app CLAUDE.md, "#1619", "#1673", "#1287", "#1613", mac-app CLAUDE.md (Dec 1), "#1528", "#1530", "#1472", "#1222", "#1372", "#1366", "#1341", "#1415", "#1240", "#1276", "#1252", "#1280", "#877", "#1163", "#1197", "#1241", "#1108", "#1128", "#1133", "#1141", "#1154", "#1157", "#805", "#1197", "mac-app #1126", "mac-app #681", "mac-app #979", "mac-app #983", "mac-app #909", "mac-app #913", "mac-app #919", "mac-app #922", "mac-app #924", "mac-app #932", "mac-app #939", "mac-app #945", "mac-app #946", "mac-app #927", "mac-app #928", notes, mac-app CLAUDE.md, coachbronson-site CLAUDE.md, "mac-app #883", "mac-app #702", "mac-app #704", "mac-app #709", "mac-app #715", "mac-app #617", "coachbronson-site #26", "mac-app #657", "mac-app #660", "mac-app #664", "mac-app #550", "mac-app #671", "mac-app #677", #757, #782, #785, #786, #807, #816, #638, #868, #831, #833, #837, #839, #842, #850, #852, #873, "mac-app #881", #876, #893, #894, #896, #897, #899, #904]
---

# Engineering and working rules

The repos' own `CLAUDE.md` files are authoritative; this page summarizes them plus Bronson's standing preferences.

## Before doing anything

- **Tell him the plan first and wait for his go-ahead** before building or changing things.
- **Every session starts by adding mac-app, metabolichq-wiki and coachbronson-site** (his rule, Nov 27; #1141
  comments).
- **Read this wiki's `index.md` first** in every session; both repos' CLAUDE.md say so (mac-app #617,
  coachbronson-site #26). **Sessions never write to the wiki** (no edits, no `inbox.md` lines, no pushes; his call,
  Nov 30): what it should learn goes in the PR's change log entry and the issue's "How this was resolved" note,
  including "System documents updated: … (Last reviewed YYYY-MM-DD)", and the nightly wiki update files it (#1528,
  PR #1529). `inbox.md` is only for his own lines.
- **Check the live code on GitHub (mac-app) first** before mockups or app work; project copies may be stale.
- **Project the blast radius** of any change before making it — he doesn't want a fix that breaks something else.

## Branches and merging

- A separate branch for **every** app change (he runs several sessions at once). Branch names never start with `e2e`.
- Every PR has a **Blast radius** section: touches, depends on it (grep the whole repo), could break, checked by,
  undo, risk. Since the split, mac-app no longer searches coachbronson-site; the site's check still greps mac-app for
  anything that would tie the two together again (both CLAUDE.md, mac-app #677).
- **One area per PR** (his rule, Nov 16): one app area, the coverage index tool, the end-to-end runner/workflows, the
  portal, the site, or docs and rules. Different areas go in separate PRs unless one doesn't work without the other;
  then the PR names the areas and why. Each PR carries its own change-log entry and says which area it touches
  (mac-app CLAUDE.md, #664). Since Nov 22 that entry is its own file, `changelog/YYYY-MM/YYYY-MM-DD-<short-name>.md`,
  never `CHANGELOG.md` (now only an index) or the frozen month files, so two PRs never edit the same file; `node
  tools/changelog.mjs` reads a month back (#939).
- **Where code goes: the code map** (his rule, Nov 21): the app, the portal and the server were split out of three big
  files (#620), and new code must not pile back into one. mac-app's `docs/code-map.md` lists every script and what it
  holds; new code goes in the file for its area (`public/js/page-*.js`, `admin/portal-*.js`, `functions/fn-*.js`), a
  new area gets a new file, and the main files (`app.js`, `portal.js`) keep only the shared shell under size limits
  that only go down. `functions/index.js` only re-exports. **Keeping the map current is part of every PR**: a new,
  renamed or removed file changes its row, moved code updates both files' rows, and a shrunk main file lowers its
  limit. A component test (`test/codemap.test.mjs`) fails the PR when the map and the repo disagree. The map lives
  only in mac-app, so it can't go stale in two places (mac-app CLAUDE.md, #883).
- **MetabolicHQ is self-contained** (his call, Nov 16): nothing in mac-app links to, calls or shares a service,
  secret, key, account or data with Coach Bronson's own site (mac-app CLAUDE.md, #677).
- **Low risk** merges once tests pass, without waiting for his review. **Medium/high** waits for his OK.
- **The merge queue, never by hand** (#1472, Nov 29): `prMergeWork` (Google Cloud, every 5 minutes) merges PRs one at
  a time, strictly oldest first, bringing each up to date with main itself. It finds a PR's test run by commit,
  falling back to the PR's branch when GitHub's lookup by commit lags (#1713, Dec 2). It takes PRs marked "Risk: low", PRs
  labeled `auto-merge` (his OK for medium or high, or the auto-code skill), approved blog and newsletter drafts, and
  the blog-edits PR; `hold`, `needs-decision`, `needs-revision` and `nightly-review` keep a PR out. A stuck PR (failed
  check, conflict, or tests not started within 20 minutes) gets one comment and one owner alert per commit, and the
  Claude job **pr-fixer**, which merges main in, fixes generated files or re-runs an external failure, never changes
  what a PR does or weakens a test. Release-note and other generated-file conflicts are retried without limit; it adds
  `hold` only after two real tries or for a conflict it shouldn't guess at, with a note saying whether a retry will
  help; **Retry** on Releases sends a held PR back with two new tries (#1619, Dec 1; previously `hold` after any 2
  tries). Sessions never call merge or update-branch
  (mac-app CLAUDE.md, #1472). Since Nov 29 the scheduled promote also restarts a cancelled staging deploy, once per
  commit (#1472).
- **The auto-code skill** (`.claude/skills/auto-code/`; his call, Nov 28; #1222, PR #1223): features and enhancements
  built end to end with little of his time: a mockup and one or two rounds of questions, then one pre-flight round
  that settles every permission, new outside resource, access and approval (recorded on the issue under "Approvals
  for this build"). After that its PRs merge at any risk level once checks pass, and it may run workflows and promote
  to production; it still stops for permissions (IAM, service accounts, keys, secrets, rules widening access) and new
  outside resources or connections. It reads a change's release stage fresh before any wait or promote (#1341, #1415),
  re-makes how-to videos right after merge (his call, Nov 29), and a session's check-ins on its own work use the
  session's own scheduler (`send_later`), deleted when done (his call, Nov 28; #1366).
- **Follow-on work: finish it in the PR** (his rule, Nov 28; #1372): anything a PR turns up (a bug it causes or
  reveals, a broken journey, Help, videos or docs that no longer match) is done in that PR. Leftovers and things to
  watch are PR comments and lines in the issue's resolution note, not new issues; a one-off end-to-end failure with no
  known cause gets a dated line on the watch list #1365, and a second occurrence its own bug. A new issue only for
  another area, his decision, or out-of-scope work. (Follow-ups had been opened faster than work closed: 59 opened,
  40 closed on Nov 28.)
- High = saved data/migrations, security rules, sign-in/sign-up, payments/Stripe, permissions/IAM/Google Cloud
  settings, keys, secrets, anything affecting every space, anything hard to undo. Try Cloud changes on staging first.
- Claude may start GitHub Actions workflows on mac-app itself — don't ask him to.
- **Releases go through staging first** (his rule, Nov 24, with the gate on): a merge deploys to staging, the smoke
  tests run there, and the change waits until it's promoted: low risk within 15 minutes of passing, medium and high
  24 hours after, each on its own clock, in merge order, or sooner with Promote now / Hold in Releases. The risk is
  the PR's "Risk:" line; none counts as high. Say "merged; on staging", not "live". Urgent fixes: label `incident`,
  the owner promotes after the smoke tests (mac-app CLAUDE.md, #979, #681). Details:
  [Versions](../metabolichq/versions.md#after-beta-575-done-nov-25).

## Testing levels

| Level | When |
|---|---|
| Component (`npm test`, ~4 min) | Every PR; required to merge. Screen changes also get a quick offline look. |
| Area end-to-end | A change to how a feature works; before merge if it touches saved data or server code |
| Full end-to-end (~30 min, six parallel jobs (signup, training, teams, files, coach, messaging), one combined report; #1240, #1695) | Nightly, before a major version, before cross-cutting changes |
| None | Wording, styling, Help or change-log edits |
| Full functional audit (weeks) | Once a year, or sooner on his ask (e.g. before a sale's due diligence or a major version) |

**The yearly full functional audit** (his rule, Nov 27, 2026; mac-app CLAUDE.md, #1157): the nightly end-to-end run
checks nothing broke; once a year an audit checks what exists and whether it all works as intended, including what
no test touches. **The answer key is the system** (his call, Nov 27): what the code, CLAUDE.md, Help, this wiki and
the system documents say should happen, not a list of known problems. It covers completeness, function and
consistency (the processes applied every time), by #805's method: an inventory from the code, the expected result
written before each test, layered tests (wiring, every server function on staging, rules for every role, live
integrations in test mode, every screen in a browser, real devices, speed and cost, a read-only pass on production),
one issue per finding, and an independent re-check by a separate agent. The Claude job `annual-audit` (Jan 15,
8:17 AM Eastern) opens the year's issue with a snapshot and asks for his go-ahead; it skips a year when a full audit
closed in the last six months (#1157, PRs #1158, #1159, #1161). The 2026 audit is #805 (see
[Acquisition readiness](../metabolichq/acquisition-readiness.md)).

**Writing or fixing a journey** (#1276, PRs #1278 and #1286): run just that one between edits (Run workflow → One
journey, about 8 minutes; it runs the setup, shared journeys and what `NEEDS` in `e2e/areas.mjs` lists), never as a
merge's check: run its area (or the full run) once before merging. Runs of the same branch and area cancel the older
one, the nightly never (#1252); more than 5 area or full runs from one branch in an hour posts a warning.
**Demo in Safari** (`demo-safari.yml`, by hand, #1280) checks metabolichq.app/demo in WebKit on a desktop and an
iPhone 13, next to the Public pages check. **Two-step sign-in on staging** (`staging-twostep.yml`, by hand, #877,
PRs #1479 and #1500) sets up and uses an authenticator app for a test coach in the portal and the app; first full
pass Nov 29.

Every `test/*.test.mjs` must be in an npm test script: four never ran on PRs until Nov 26, and the guard test
`test/testlist.test.mjs` now fails on the next one (#1106). The portal area holds 36 journeys and takes about 25
minutes, as long as a full run; splitting it is #1090 (medium).

**What "end-to-end" means** (notes, Nov 16, 2026): every function, button, field entry and display gets tested —
not just the main journeys. Each step checks there's no error pop-up or console error, and that what changed actually
saved and shows. To make that checkable, the app keeps an index of every function, button, field and display, updated
every time one is added or removed, and a test fails when something in the index has no end-to-end coverage. (Came out
of a card-level **Skip** on the workout screen crashing with "Cannot read properties of null (reading 'original')"
on Nov 16, 2026: no journey ever tapped it.)

- The **coverage index** `ops/ui-index.json` is generated by `node tools/ui-index.mjs`; regenerate and commit it in
  any PR that adds, removes or renames a button, field, link, screen section or server call, or changes a journey.
  **Known gaps** `ops/ui-gaps.json` only shrinks: something new ships with the journey step that tests it. How-to
  video scripts don't count as coverage (mac-app CLAUDE.md, #657).
- Since Nov 19 the index files each element under the function that really holds it; 330 gaps were renamed and the
  list went from 1,499 to 1,503, a one-time addition the owner OK'd (#757, #786).
- Since Nov 21 each **server call** counts as tested only through the control or screen that really triggers it
  (`tools/ui-calls.mjs`; `node tools/ui-index.mjs --why <name>` shows why) (#785, PR #873, with the owner's OK). The
  calls that had only looked tested got journey steps the same day: **305 of 320** server calls are tested (was 140
  of 321 under the old, looser matching). The 15 left: 13 functions nothing calls, kept until a **Dec 19, 2026
  review** with a tripwire (`apiUsage` logs any use; Actions → Function logs → match `unused-api-called`; owner's
  call, #876, #893), plus `accessLog` (#876) and `mfaFinish`, authenticator-app setup, to be tested on staging (#877)
  (#785 comments, CHANGELOG 2026-11-21).
- The index tool now reads templates the way JavaScript does (strings, comments, regular expressions, nested
  templates), checked against a real parser; that took 29 gaps off the list (1,503 → 1,475 with #845's bio step;
  #842, #845, #620).
- **A wrong test result is never a pass** (his rule, Nov 16): any false positive or false negative blocks (not
  treated or reported as passed, not merged on) until it's explained or fixed, written on the issue or PR. The
  end-to-end run now fails when any journey fails or a bug is recorded (it used to show green, #660). "Looks external"
  counts only once you've seen what the outside page did. The coverage index fails on any unsure reading (mac-app
  CLAUDE.md, #657, #660, #664).

- The end-to-end run can't check production hosts that are local test servers there (our other sites, the Firebase
  emulators). Enforcing the Content-Security-Policy showed two such gaps, so a change that depends on outside hosts
  is also checked in code and in a browser (mac-app #702, #704, #550).

- The CI functions emulator keeps one process per function ever called; after each journey the runner logs the count
  and free memory, and over 25 it reloads the functions so idle processes stop. Late-run deletes had been failing
  for lack of memory (#896, #897).
- A run doesn't start across midnight UTC: when 00:00 UTC is less than 55 minutes away (15 for one area), the
  workflow waits until 00:01 UTC, since journeys read "today" all through the run. The nightly run never waits
  (#899, #904). Steps read a confirmation toast only after waiting for it (#894).
- The end-to-end report is on the run's own page (Summary); the report, findings, screenshots and server errors are
  in the run's `e2e-full-results` artifact: a run that fails or is stopped keeps everything (report, findings,
  screenshots, server errors), a passing run only its text report; kept 14 days for the nightly run and 3 days for
  every other run; the per-job `e2e-shard-*` results 1 day (#1737, PR #1738, Dec 3, after Actions storage hit its
  2 GB limit; previously every run kept everything for 30 days), and nothing is pushed to the repo (`contents: read`). The
  nightly email's "Full report" link opens the run page. The 12 old `e2e-results*` branches were deleted Nov 27 by a
  one-time hand-run workflow (#620 "keep the repo lean", #1128, #1133). (Previously the report was pushed to shared
  `e2e-results*` branches, with retries when runs finished together, #782.) After a reload, the runner waits for the app's first page before tapping a menu (#807).
- A portal page in a journey counts as open only once its own content shows, not just its name in the side menu;
  the old wait hid a too-wide table in most runs (#850, #852).
- False negative explained and fixed (Nov 20): Stripe showed a US$600 package in Canadian dollars because the test
  machine was in Canada; the step now accepts a correctly converted price (#837, #839).
- Functions deploys on main go one at a time (only the newest waiting one runs) and retry once after 60 s on Cloud
  Functions' change quota as well as Cloud Run's read quota; staging retries the same way. Twelve merges in an hour on
  Nov 20 had made two deploys fail (#831, #833).

Load tests only at ≥250 regular users or before a big cross-area feature; staging only (#359). The load tests'
**restore** scenario (staging only) backs up all of staging, restores it and checks nothing is missing; pass rules:
backup under 30 minutes, full restore under 60 (#926).

## Type checking

The component tests include a type check (`test/typecheck.test.mjs`, `tools/typecheck.mjs`): TypeScript reads the
plain JavaScript of the server, app, portal, Monitor and site, with no build step. **Since Nov 22 no file has a type
error**, and `ops/type-baseline.json` only goes down, so any new type error fails the tests. Fix the code or add a
JSDoc type, never raise a count. Browser declarations: `tools/types/web.d.ts`; names scripts put on `window` are
declared automatically (mac-app CLAUDE.md, #909, #911–#913). It found one dead line (invite.js) and no other real
bugs (#913).

## Release notes

Every PR with a change a client or coach can see adds a plain one- or two-sentence note at the top of
`public/js/releasenotes.js` (date, who: clients / coaches / internal, kind: New / Improved / Fixed, version when it
bumps `APP_VERSION`), then rebuilds metabolichq.app/releases with `node tools/releases-page.mjs`. Written like Help:
what changed for the reader, no issue numbers or code. No note for changes nobody sees. A version bump without a
note, or an out-of-date page, fails `test/releasenotes.test.mjs` (his rule, Nov 22; mac-app CLAUDE.md, #919, #922).
A note is dated the day its PR merges, in Eastern time, and the test fails any note dated after today (#1163, PR
#1350; 81 notes were re-dated to their real go-live day).

## Never close a bug that isn't fixed (his rule, Dec 1)

An issue or PR that identifies a bug stays open until it's fixed or he has decided how to handle it. Not without his
decision: closing it as not planned, folding it into the watch list #1365 or another issue, or leaving the bug as a
"What's left" note. Allowed: a duplicate of an open issue or of one whose fix merged, a fix PR replaced by another with
the same fix, a bug he decided on (quoted in the note). #1365 is only for one-time failures that were never their own
issue; once one is an issue it stays open (`needs-decision` if the next step is his) (mac-app CLAUDE.md, PR #1646).
"Comments and notes are enough" for leftovers never covers a known bug.

## Scheduled jobs

A new timed job is a **scheduled Cloud Function** (`onSchedule`, `timeZone: 'America/New_York'`, in its area's
`fn-*.js`, logic in its own module). A job that needs a full build machine stays a workflow, started at its time from
Google Cloud, never by a `schedule:` line; `test/schedules.test.mjs` fails on any `schedule:` (his rule, Nov 22,
after GitHub ran them 6–9 hours late, #927; mac-app CLAUDE.md, #928, #932). See
[Architecture](../metabolichq/architecture.md#deploys-backups-and-jobs).

Since Nov 24 the same goes for **Claude's work**: every recurring Claude job and one-time reminder runs from
MetabolicHQ's Google Cloud scheduler (the "Claude job" workflow and `functions/reminders.json`), not Claude scheduled
tasks (his rule, #983). mac-app's jobs leave coachbronson-site out; the site has its own scheduler (#983). A job's
report starts with the Eastern time, then "Needs you: yes" or "Needs you: no"; only yes, a failed run or a report
without the line is emailed (his call, Nov 30, after about 32 reports in 29 hours; #1530).

## Nightly review (CodeRabbit + Claude)

Reviews **once a night** (~12:06 AM ET) everything merged since the last review, in one PR. **Two reviewers** (owner's
call, Nov 20): CodeRabbit, plus Claude's own review of the same diff on the same PR, one report for both, titles
starting `CodeRabbit:` or `Claude:`. Since Nov 24 Google Cloud starts the pass as a "Claude job" run (`nightlyReviewStart`,
#983, #986; previously one ongoing Claude session with its own wake-up). coachbronson-site's review now runs from the site's own scheduler (owner's decision, Nov 24, #983;
previously part of this pass). It checks this wiki without changing it. A quiet night in mac-app skips only mac-app's steps
(mac-app CLAUDE.md, #838, #881). Since Nov 29 the workflow opens the review PR and waits for CodeRabbit (15 minutes,
one nudge, 15 more) before Claude starts, and a run whose report is missing or empty, or whose review PR has no report
comment or an unmoved marker without a reason, fails; the same missing-report check applies to every Claude job
(#1197, PR #1493). Claude fixes easy low-risk findings in one PR; anything risky or unclear becomes a
question in the nightly report.
- Questions the owner OKs are grouped into issues and fixed one PR per fix: confirmed against the code first, a test
  that fails before the fix, a Blast radius section, and a link to the review comment (#751–#757, #816). For #816
  (Nov 20, twelve fixes) each PR also gets a full end-to-end run before merging (#816).

## System documentation: keep it current

Any significant change to security, components, operations, configuration, resources or the change process
updates the matching document in Google Drive › Documentation (see [System documentation](../metabolichq/system-documentation.md))
as part of the same work: SSP (security, roles, data types, outside services, secrets, risks), Configuration
Management Plan (config-controlled items and settings), Change Management Plan (approval, testing, staging, release,
rollback), Resource Management Plan (resources, services, plans, licenses, secrets), O&M Plan (monitoring, alerts,
jobs, backups, incidents, support), Detailed System Design (components, data flows, hosts, ports, interconnections,
diagrams), Engineer Onboarding Guide (code layout, setup, how to run and test, testing levels), Incident Response
Procedure (incident steps, with the O&M Plan) (#907, #924). Each PR's Blast radius has a **Docs to update** line. If the Drive connectors aren't in the session, it
goes under "What's left" on the issue. (Owner's rule, Nov 20; mac-app CLAUDE.md, #638, PR #868.)

## Status updates

Every status update (chat messages while waiting on a run or PR, progress notes on issues and PRs) starts with the
current time in Eastern from the machine (e.g. **8:41 PM Eastern, Tue Nov 17**) and gives the next check as a clock
time, not "in 30 minutes" (his rule, Nov 17; mac-app CLAUDE.md, #715).

## Closing issues

Post a **"How this was resolved"** comment: what changed (PR link), what differed from the plan and why, extras in the
PR, checks run, what's left (link a follow-up issue). Write failures onto the issue as they happen.

**The note is part of the work** (his rule, Nov 27, 2026; notes, mac-app #1126): Claude posts it unasked, as soon as
the fix PR is ready (tests pass, checks done), not as a "what's left" item after the merge. It says the issue closes
when that PR merges and what still waits (his OK, a first real run); a line is added if the merge or a later check
changes anything. (Previously posted when the PR merged; mac-app #679 and #1122 were the first done this way.)

## Asking him questions

When he asks what questions there are (or there are several), ask them **one at a time in the question picker**, one
per prompt with 2–4 options, the recommendation first and marked "(Recommended)"; wait for each answer. Questions
sensible defaults answer aren't asked; say which defaults are used (his rule, Nov 28; mac-app CLAUDE.md, #1241). See
[Coach Bronson](../people/coach-bronson.md).

## Naming work

Work is named by its **backlog issue**, never a bare PR number: issues and PRs share one numbering on GitHub. A pull
request is always written "PR #N", and only next to its issue ("#620, done in PR #1137"). Every PR links an issue
("Part of #N" / "Closes #N"); work with none gets a labeled issue first. The issue's resolution note lists its PRs.
It applies to sessions, Claude jobs' reports, the change log and this wiki (his rule, Nov 27, 2026; mac-app
CLAUDE.md, #1154, PR #1155).

## Opening issues

Every issue a session or Claude job opens gets, when it's created: `backlog`; one type label (`bug`, `feature`,
`enhancement`, `tech`, `documentation`, `security`, `strategy` or `accessibility`, plus area labels that fit); one
lane (`bug`/`accessibility` → bugs; `tech`/`documentation`/`security` → ops; `strategy` → R&D; else features; a
follow-up takes its parent's lane); and exactly one priority, with `needs-decision` when it depends on his call. Never
`roadmap`: only he places items on the Roadmap. An issue with no labels drops out of the portal's Backlog, the
Roadmap and every lane (seven had, Nov 24–27). Backstop: the "Issue labels" workflow, on each new issue still
missing a priority or lane after 20 seconds, adds `backlog`, `priority: low`, a lane from its type and
`needs-triage`; whoever sees `needs-triage` fixes the guesses and removes it (his rule, Nov 27, 2026; mac-app
CLAUDE.md, #1141, PRs #1142, #1144).

## Backlog priorities

Every backlog issue gets exactly one priority label.
- **Critical**: real people hurt now, no workaround — data loss, privacy/security exposure, money wrong, sign-in or app
  down for a whole space, AI coach safety message or coach flag not firing. Tell him in chat right away.
- **High**: main task broken for some users with no good workaround; blocks a launch or partner commitment; legal
  wording; bad errors in client emails/notifications.
- **Medium**: bugs with workarounds, roadmap features, approved client suggestions, performance, portal workflow.
- **Low**: polish, wording, small layout, unroadmapped ideas, internal cleanup.
- Between two levels, pick the lower and say why. Approved Inbox suggestions default to medium. Add `needs-decision`
  when it depends on his call.

## Other standing rules

- Google Cloud steps he must do: give `gcloud` commands for Cloud Shell.
- **Outside services** (Google Cloud, Firestore, Stripe, etc.): reach them through GitHub Actions workflows (repo
  secrets, keyless sign-in on staging) and MCP connectors. gcloud failing with CREDENTIALS_MISSING in a session is
  expected, not a broken key; don't retry it or ask him to look in a console. The same goes for anything GitHub
  refuses the session itself (e.g. creating a release). **When no workflow fits, build it** straight away, without
  handing him manual steps (his rule, Nov 26: "if github actions is the default then you obviously need workflows to
  go with that"; previously: propose a small read-only one). Example: Artlist files a session can't reach come through
  Actions → **Fetch media** (url, name), then `git fetch origin fetched-media`; several runs can go at once (#1673). Run workflow only, the narrowest permissions, inputs
  through `env` and checked first, a failed step fails the run, and a check that the result really happened; its own
  PR with a test of those points, medium risk at least, high when it changes Google Cloud settings, saved data or
  secrets (`site-media.yml` is the example). A brand-new workflow can't run from its branch, so it merges (with his
  OK) before its first run. A credential saved in the session is a last resort, with his OK (mac-app CLAUDE.md, #945,
  #1108; mac-app #550, #671, #943, #1105).
- Auto-updates email him with release notes and wait for approval.
- Don't bring up FatSecret (e.g. for barcode lookups) unless he raises it.
- Test sign-ups use "+" alias emails; remind him when a fresh one is needed.
- Claude Code's built-in privacy plugin is off in both repos (his call, Nov 17): it refused shell commands on files
  holding his email address. Its job was keeping that address out of web requests (mac-app #709,
  coachbronson-site #39).

## Related

[Architecture](../metabolichq/architecture.md) · [Writing and brand rules](writing-and-brand-rules.md)
