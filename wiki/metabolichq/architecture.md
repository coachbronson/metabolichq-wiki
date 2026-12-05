---
title: Architecture and infrastructure
summary: Repos, Firebase/Google Cloud projects, domains, data model, email, services, backups and deploys
updated: 2026-12-05
sources: ["#1767", "PR #1769", "#1780", "#159", "#1757", CHANGELOG 2026-12-03, "#1707", "#1715", "#805", "#1659", "#1673", "#1650", "#1628", CHANGELOG 2026-12-02, "#570", "#602", "#634", "#643", "#699", "#174", "#1521", "#1530", "#1564", ops/function-names.json, CHANGELOG 2026-11-30, CHANGELOG 2026-12-01, "#256", "#1491", "#1238", "#1244", "#1472", "#1229", "#1427", "#1293", "#1197", ops/function-names.json, "#1137", "#1143", "#1157", "#1159", "#1125", "#1132", "#1174", "#805", "#983", "#1082", "#1093", "#1101", "#1104", "#1105", "#1109", "#1114", "#1116", "#1117", CHANGELOG 2026-11-26, "#410", "#575", "#603", "#681", "#1022", "#1024", "#996", "#999", "#1000", "#1026", "#1040", "#1042", "#1051", "#1059", "#1064", "#1072", "#960", "#967", "#971", "#975", "#983", "#984", "#986", "#989", "#992", ops/function-endpoints.json, functions/reminders.json, "#950", "#952", "#953", "#955", "#956", "#958", "#962", "#965", "#967", "#915", "#921", "#926", "#928", "#930–#938", "#939", "#943", "#946", "#321", mac-app README, mac-app CLAUDE.md, coachbronson-site CLAUDE.md, CHANGELOG, notes, "#611", "#626", "#514", "coachbronson-site #27", "#567", "#667", "#668", "#672", "#676", "#684", "#695", "#696", "#620", "#724–#739", mac-app .firebaserc, #758, #762–#779, #780, #791, #794, #795, #809, "#815–#849", #829, #831, #833, #874, #878, #882, #893, #895, #898, #900–#903, functions/mail.js, .github/workflows/backup.yml, "#638"]
---

# Architecture and infrastructure

## Repositories

| Repo | What |
|---|---|
| `coachbronson/mac-app` | The app (`public/`), coach portal (`admin/`), MetHQ Monitor (`admin/monitor/`), metabolichq.app site (`site/`), Cloud Functions (`functions/`), scripts, tests, end-to-end journeys (`e2e/`), load tests (`load/`). |
| `coachbronson/coachbronson-site` | coachbronson.com: site, blog, newsletter, form embeds, site admin. Deploys into its **own** Google Cloud project, `coachbronson-site` (coachbronson-site #29). (Previously into MetabolicHQ's project.) |
| `coachbronson/metabolichq-wiki` | This wiki. |

Bronson keeps no local copy of the repos; work happens in cloud Claude sessions.

## Google Cloud / Firebase

- Production project: **`masters-collective-app`** (Blaze plan). It keeps this name and ID: no move or rename
  (owner, Nov 18, #620; see [Acquisition readiness](acquisition-readiness.md)). Staging: **`metabolichq-staging`** (testing, load
  tests; try Google Cloud setting changes there first). Staging workflows sign in as their own staging-only account
  through GitHub keyless sign-in; the production deploy key no longer reaches staging (#626).
- **Staging as a production mirror** (#681 build steps 1–3, done Nov 23): staging never sends email but keeps a full
  copy of each one (`stagingMail`), shown in the portal's **Staging inbox** (#950, #955; emails that take the Zapier route, which is
  every staging email, are read back from their `mailOutbox` document since #967, Nov 24); MPT Coach asks the real AI (staging's own bill), food search uses real
  USDA (its own key, `USDA_STAGING_API_KEY`) and barcodes the real Open Food Facts, except while load-test data is
  seeded (`ops/staging.loadTest`) (#950, #952, #965). Daily calls, Resend, Zapier, GitHub and Turnstile stay stand-ins.
  The deploy's sign-in settings steps now run for staging too, with authenticator-app two-step only, no text codes
  (#952). Workflows **Staging sign-in link** (a one-time link on the run page; #953, #954) and **Staging demo data**
  (seed, reset, status, add-client: fictional spaces Smitty Fitness and Peak Kettlebell, a year of history, plus MPT,
  10 demo clients each; #956, #957, #963), reset every Monday at 4:17 AM Eastern by `stagingDemoStart` (#958); the
  portal's staging tools live in `admin/portal-staging.js` (#959, #961). Each seed or reset also makes five clients
  with **real Stripe test-mode billing** (owner's choice, #960): MPT clients mid-trial, lapsed (past due, through a
  Stripe test clock) and canceled, and in Smitty Fitness a client on a paid package and one who used a coach-made
  coupon. They are their own kind of test client (`bill-…`, `billingDemo`), every Stripe object is tagged
  `metadata.demo = 'staging'`, and a run fails if a client's stored state doesn't match Stripe. Staging's deploy makes
  a second test-mode webhook for coaches' connected accounts (`stripeConnectWebhook`). MPT's Finances still leaves
  test-mode subscriptions out (#982, #985).
- **A preview of each PR** (#962): a PR that changes the app, portal or site gets a Firebase Hosting preview channel
  on staging, `pr-<number>`, built by `deploy.yml` target `preview` (screens only; server and rules changes aren't in
  it), with one PR comment holding the three links; expires after 7 days, deleted on close; not for forks or
  Dependabot. Sign in with Staging sign-in link → preview.
- coachbronson-site has its own project, `coachbronson-site` (coachbronson-site #29). Its leftovers in
  `masters-collective-app` (functions, secrets, data, sign-in and API-key domains) were removed by
  `scripts/remove-coachbronson-site.sh` (#676), and the old coachbronson.web.app Hosting site by the one-time
  workflow **Delete old site address** on Nov 17 (#695, #696). The one thing still shared: the site sends email
  through MetabolicHQ's Resend key until July 2027 (see [coachbronson.com](../business/coachbronson-site.md)).
  MetabolicHQ has its own Turnstile widget since the shared one was deleted (#684).
- Firebase Hosting, Authentication, Cloud Firestore, Cloud Functions, Storage.
- History: started as a Google Apps Script + "Workout App" Google Sheet; moved to Firebase **2026-10-30**. The sheet is
  no longer used.
- For steps Bronson must do himself in Google Cloud, give him `gcloud` commands for Cloud Shell, not console clicks.

## Domains

| Address | What |
|---|---|
| `metabolichq.app` | Landing page for coaches (+ `/mpt`, `/blog`, research and trust pages) |
| `app.metabolichq.app` | The app (clients and light coach tools) |
| `admin.metabolichq.app` | Coach portal (desktop, ≥1024 px) |
| `admin.metabolichq.app/monitor/` | MetHQ Monitor (phone-friendly ops view) |
| `masters-collective-app.web.app`, `masters-collective-admin.web.app`, `metabolichq-home.web.app` | Firebase default addresses of the app, coach portal and landing site; staging's are `metabolichq-staging`, `metabolichq-staging-admin`, `metabolichq-staging-home` (.web.app) (mac-app `.firebaserc`) |
| `masterscollective.app` | Owned (Squarespace); DNS forwarding; was the original app domain |
| `coachbronson-site.web.app` | Coach Bronson's own site, in its **own** Google Cloud project `coachbronson-site`; MetabolicHQ doesn't link to, call or share anything with it (mac-app CLAUDE.md, #672–#677; see [coachbronson.com](../business/coachbronson-site.md)). (Previously coachbronson.web.app in MetabolicHQ's project, linked through `COACHBRONSON_URL`, #611; that variable and its deploy step are gone, #672) |

## Data model (short)

Spaces: one per coach business; MPT is `mpt`. `accounts/{uid}` says which space a person is in.
Shared platform data (group program `programDays/{date}_all`, exercises, videos, search cache) sits at the top level;
everything else lives under `spaces/{sid}/…` (users, logs, check-ins, biometrics, threads, signals, feed…).
Added Nov 27–28: a client's goals and habits (`focus/client`, `focus/coach`, `habitDays/{date}`) and the space's
default habits (`config/habits`) (#1174); server-only `spaces/{sid}/resEnroll`, the day each client was added to a
Resources collection (#491); `users/{uid}/recordAcks`, group-call recording agreements, and `groupCallNotes` (#1095);
server-only `ops/health/months/<YYYY-MM>`, the track record (#1137).
Full layout: mac-app `README.md`. Security rules: `firestore.rules`, `storage.rules` (tested in `test/rules.test.mjs`).

## Server code

- **196 Cloud Functions** (`ops/function-names.json`, Dec 5). Added Dec 4: `exerciseChange` (edit and remove an
  exercise, with role checks) and `exerciseReview` (the owner's review of what spaces added: Promote, Merge), in
  `functions/fn-exercises.js` with logic in `functions/exerciselib.js`; changes are logged as "exercise library" in
  Cloud Logging, and the rules no longer let a browser change or delete a space's own exercises (#1767 part 1, PR
  #1769). (Previously 194 on Dec 4.) Added Dec 3: `clientJourneys`, daily at 10:23 AM, the
  client journeys job (#159; see [Client journeys](client-journeys.md)); `clientStartEmails` keeps its name and 9:13 AM
  schedule but sends no emails any more and no longer has the `RESEND_API_KEY` secret (#159, PR #1744); program import
  for one person adds the module `functions/programperson.js`, not a function (#1757). (Previously 193 on Dec 2.)
  Added Dec 1: `importUpload` (spreadsheet uploads for
  history and program imports, #1564, #1650) and `monthlyInventoryStart` (#1659); program imports reuse `importReview`,
  `importDecide` and `importUndo` (#1650). (Previously 191 on Dec 1.) Added Nov 30 – Dec 1: the coach directory's
  `coachDirectory`, `coachDirectoryOwner`, `coachDirectoryWork` (hourly at :23) and the public `coachesPage` and
  `coachesPhoto` (#570); leads' `leads`, and the public `leadForms` and `callGuest` (#643); `mainCoachHandover` (#699);
  progress photos' `progressPhotos` and the ticket-only public `progressPhotoUpload` and `progressPhotoGet` (#602);
  history import's `importHistory` and `importCleanup` (daily 4:29 AM) (#634); the AI-assistant import's
  `importReview`, `importDecide`, `importUndo` (#1564); integrations' `integrations`, the public `api`, and the
  scheduled `integrationsDeliver` (every minute), `integrationsPickup` (every 5 minutes) and `integrationsCleanup`
  (3:53 AM) (#174); and `releaseCheck` (every minute, #1521). `releaseSignal` was removed (#1521, PR #1561). The
  Detailed System Design's newest count is 186 and the CMP's 193 (Drive, read Dec 4). (Previously 169 on Nov 30: 86 callable, 32 HTTPS,
  51 scheduled.) Added Nov 28–29:
  AI assistants' `mcp` (HTTPS), `mcpAllow`, `mcpDeny`, `mcpApprove`, `mcpReject`, `mcpAskAgain`, `mcpSpaceSwitch`,
  `mcpDisconnect` and the scheduled `mcpCleanup` (#256; see [AI assistants](ai-assistants.md)); the stack cost
  calculator's `stackCostUse`, `stackCostLead`, `stackCostLeads`, `stackCostUnsubscribe`, `stackCostSeries` (#1238);
  the newsletter's `hqNewsletterSend`, `hqNewsletterPref`, `hqNewsletterDraftsStart` (#1244); `clientChecklistFacts`
  (#332) and the merge queue's `prMergeWork` (#1472). The Detailed System Design's newest count is 167 (Drive, read
  Nov 30). (Previously 150 on Nov 28.) Added Nov 27:
  `healthMonthly` (the track record, #1137) and `annualAuditStart` (#1157, PR #1159). (Previously 148 on Nov 27; the
  system documents give four different counts, 139–150, #1166.) Added Nov 26:
  `checkinForm` (#1093); MetabolicHQ social media's `social`, `socialJob`, `socialCallback`, `socialPublish`,
  `socialStats`, `hqSocialDraftsStart` and `hqSocialReviewStart` (#1101, #1104, #1114, #1116); `hqBlogMergeWork`
  (#1117). (Previously 139 on Nov 26.) Added Nov 25:
  `driftCheckStart` (#996), `releaseWatch` (#999), `releaseSignal` (#1000), `checkinReminders` (#1026), `coachDigest`
  (#1040), `serviceStatus` and `siteStatus` (#1042), `majorAnnounce` (#1051), `groups` (#1059), `features` and
  `featureWork` (#1064). (Previously 128 and 34 on Nov 25; 121 and 28 on Nov 23.) Each defined in an area file under `functions/` (`fn-<area>.js`, plus `base.js` for
  shared setup and `members.js` for the membership core). `functions/index.js` only re-exports them, so names and
  addresses are unchanged (split Nov 18–19, #718, #724–#739, #762–#779; CHANGELOG 2026-11-18, 2026-11-19). The 108th
  is `wearablesForgetWork` (#791); the 109th, `mailStuckWatch` (#829); the 110th, `apiUsage`, the tripwire that
  logs any use of 13 app functions nothing calls, until a Dec 19 review (#876, #893). Nov 22 added the 10 scheduled
  functions that took over GitHub's timed jobs (#928, see below).
- `ops/function-names.json` and `ops/function-endpoints.json` record every function; each PR loads the server the way
  the deploy does and checks name, trigger, account, region, secrets, limits and schedule (#718, #758).
- The client app is split the same way (done Nov 20): 13 `public/js/page-*.js` files load in order after `app.js`,
  which keeps the app shell, and `public/js/start.js`, loaded last, starts the app (#815–#849). The coach portal's
  split finished Nov 21: seven `admin/portal-*.js` files, one per menu group, with `admin/portal.js` kept as the
  shell (746 lines) and `admin/portal-start.js` loaded last (#874, #878, #882, #895, #898, #900–#903). mac-app's
  `docs/code-map.md` lists every script (#883). See
  [Acquisition readiness](acquisition-readiness.md#splitting-the-big-files-5).

## Email

- App email sends through **Resend** from `metabolichq.app` (verified Nov 2026). Each space sends as its program
  abbreviation (MPT → `mpt@metabolichq.app`). Resend stays on the Free plan for now.
- The other route is his Zapier + Gmail workflow "mpt-send-email": the app queues each message in `mailOutbox` and
  the workflow picks it up and reports it sent. MPT's own emails go that way until switched to Resend in the portal
  (Maintenance → Email sending); sign-in links and platform emails always go by Resend once it's set up
  (`functions/mail.js`).
- Only a picked-up message can be marked sent (#827). An hourly check, `mailStuckWatch`, emails him once (through
  Resend) about any message picked up over an hour ago and never reported sent; the app never re-sends it on its own
  (owner's choice, #816, #829).
- Demo/test account emails he sends himself go from his coachbronson.com Google account.
- Keep his mailing address out of email footers and anything public unless legally required (then city and state).

## Third-party services (Nov 2026 plan)

Zapier Pro, Resend Free, FatSecret Premier, USDA API, Daily (video, pay-as-you-go, with Daily transcription), Stripe
(standard rates; Connect Standard for coaches), Google Workspace Business Standard (1 seat), Gemini on Vertex AI
(MPT Coach), Cloudflare Turnstile (bot protection on the public forms; App Check with Turnstile is deferred, #1113), CodeRabbit, Dependabot.
DVIDS's free public API, for research only, from a by-hand workflow (#1707, Dec 2).
Circle is **not** part of the app. Status page: **Better Stack** (free plan, owner's account) at
`status.metabolichq.app`, checking the app, portal and site every 3 minutes (#321).

## Deploys, backups and jobs

- **Staging gate on since Nov 24** (`RELEASE_GATE` = `on`): a push to `main` runs the tests, then deploys to
  staging and its smoke tests; production gets only a commit that **Promote** passes in. See
  [Versions](versions.md#after-beta-575-done-nov-25) (#681, #971, #975, #979).
- Push to `main` → tests → deploy (`.github/workflows/deploy.yml`). Since Nov 23 "Deploy to staging" runs the same
  `deploy.yml` with `target: staging` (only the project, sign-in and secrets differ; a test fails if they drift).
  Production now also deploys the Firestore indexes and Storage rules, without `--force`; staging also deploys
  metabolichq.app's site (metabolichq-staging-home.web.app) (#681 build step 1, #946). (Previously staging had its
  own copy of the steps, which fell behind and failed for about 5 days, #931.)
- **Live config report** (Run workflow only, read-only): compares production's Firestore indexes and overrides and
  live Firestore and Storage rules with the repo; on Nov 22–23 they matched (#943, #944, #681).
- Package names: `metabolichq` and `metabolichq-functions` (previously masters-collective-app and mpt-functions);
  the Google Cloud project keeps its name (#915).
- Deploy CLI `tools/firebase-cli` is on firebase-tools ^15; the test emulators (root `package.json`) stay pinned at
  14.23.0 until a 15.x release fixes their slowdown (#567 closed, #592, #667).
- A functions deploy that hits Cloud Run's per-minute read quota or Cloud Functions' per-minute change quota
  (HTTP 429) waits 60 s and retries once, on production and staging; any other failure fails at once (#668, #831,
  #833). Functions deploys on main run one at a time; if several wait, only the newest runs (#833).
- Backups: Firebase daily Firestore backups (14 weeks) + the nightly JSON backup, the scheduled function
  **`nightlyBackup`** (2:17 AM Eastern), which streams `mac-backup-YYYY-MM-DD.json.gz` into the private bucket
  `masters-collective-app-backups` (us-central1, public access prevented, files deleted after 30 days; staging:
  `metabolichq-staging-backups`; setup and undo in `docs/backup-bucket.md`) (#928 step 5, #937). (Previously a
  GitHub workflow at 07:17 UTC with the file kept as a 30-day download.) Restore takes a date and reads the bucket;
  it now reads and writes in parallel (`RESTORE_PARALLEL` 16) and a dry run lists documents that differ (#926). Cloud Storage files aren't in either backup layer (an open risk in the SSP, #638).
  Restore workflow can restore everything, one person or a path; dry run first.
- **Timed jobs run in Google Cloud** (owner's rule, Nov 22): GitHub started scheduled workflows 6–9 hours late from
  Nov 15 (#927), so every one moved (#928, steps 1–6 done Nov 22). Scheduled functions (Eastern time):
  `nightlyBackup` 2:17, `transcriptPull` 3:20, `purgeArchived` 3:41, `partnerBilling` 4:17, `morningDigest` 7:03.
  Jobs that need a full build machine stay GitHub workflows, started on time by starter functions with the
  fine-grained token `WORKFLOW_START_TOKEN` (mac-app only, Actions): `nightlyE2EStart` 2:13, `securityScanStart`
  2:47, `securitySettingsStart` 4:23, `hqBlogStart` 6:33, `wearablesStart` every hour at :23, `stagingDemoStart` Mondays 4:17 (#958), `releasePromote` every 15 minutes (#975), `driftCheckStart` 3:07 (#996). Added
  Nov 25 as scheduled functions: `releaseWatch` every 5 minutes (#999), `checkinReminders` every 15 minutes (#1026),
  `coachDigest` Mondays 8:17 (#1040), `featureWork` 8:23 (#1064). Added Nov 28–29: `prMergeWork` every 5 minutes
  (the merge queue, #1472), `mcpCleanup` 3:47 AM (#256), `stackCostSeries` hourly at :41 (#1238), `hqNewsletterSend`
  Tuesdays 7:03 AM (sends only on issue Tuesdays, every other week from Dec 8) and `hqNewsletterDraftsStart` 6:14 AM
  (#1244). `securitySettingsStart` moved to 2:31 AM (was 4:23), before the 2:47 AM scan (#1229). `checkinReminders`
  and `messageWork` also delete voice notes after 72 hours (#334); `releasePromote` also restarts a cancelled staging
  deploy (#1472). Added Nov 26: `socialPublish` and
  `hqBlogMergeWork` every 10 minutes, `socialStats` 6:21 AM (CHANGELOG 2026-11-26). Added Nov 27: `healthMonthly` 3:23 AM (#1137). Added Nov 30 – Dec 1: `coachDirectoryWork` hourly at :23 (#570),
  `importCleanup` 4:29 AM (#634), `integrationsDeliver` every minute, `integrationsPickup` every 5 minutes,
  `integrationsCleanup` 3:53 AM (#174), `releaseCheck` every minute (#1521). Added Dec 1: `monthlyInventoryStart`
  (#1659, below). Added Dec 3: `clientJourneys` 10:23 AM (#159). The Performance watch's "Instances near the ceiling" alert counts only busy (active) instances, so
  single-instance jobs like `integrationsPickup` no longer set it off; don't raise their maxInstances on it (#1628).
  The hand-run
  workflow **Run a scheduled job now** forces any scheduled function through Cloud Scheduler on production or
  staging, since sessions have no Google Cloud access of their own (#1143). #927 and #928 closed Nov 27 (no
  workflow has a `schedule:` line). A start or job that
  fails saves a security alert for the owner; starters give up after 15 seconds (nightly review Nov 23, #948). Each
  moved workflow keeps "Run workflow"; `test/schedules.test.mjs` fails on any new `schedule:` (#930–#938).
- **Claude jobs and reminders run from Google Cloud too** (owner's rule, Nov 24, #983): no Claude scheduled tasks.
  The workflow **Claude job** (`claude-run.yml`, Run workflow only) runs Claude Code headless on one job's
  instructions in `ops/claude-jobs/<job>.md`, signed in with the owner's Claude subscription token and a fine-grained
  GitHub token (mac-app and this wiki), and emails the job's report to the owner (#984). Starts (Eastern):
  `nightlyReviewStart` 12:06 AM, `wikiUpdateStart` 4:41 AM, `hqSocialDraftsStart` 5:52 AM, `hqBlogDraftsStart`
  7:10 AM, `helpReviewStart` 7:45 AM (#986, #1104), `hqSocialReviewStart` Mondays 6:53 AM (#1116), and `annualAuditStart`
  each Jan 15 at 8:17 AM (job `annual-audit`, #1157), and `monthlyInventoryStart` (10 PM nightly; it starts the job
  `monthly-inventory` only every 30th day from Dec 2, 2026, since the scheduler can now start a job every N days from a
  date; that job's report is always emailed; #1659). The two social jobs sign in with the GitHub OIDC values that
  `claude-run.yml` now hands them (`SOCIAL_OIDC_URL` / `SOCIAL_OIDC_BEARER`; #1125, PR #1149). A job whose report is missing or empty now fails; the nightly review's workflow opens the review PR and waits for
  CodeRabbit before Claude starts (#1197, done in PR #1493; it had stopped after opening its PR while showing green,
  Nov 26–27). A by-hand job,
  `drive-check`, checks Drive access (#1082). Added Nov 28–29: `pr-fixer` (started by the merge queue when a PR is
  stuck, #1472), `hq-newsletter-drafts` (daily 6:14 AM, #1244) and the one-time `focus-videos` (#1214). `help-review`
  also keeps /demo's guided tours and page text in sync (#1452; only /demo since Dec 4, when the one-prospect pages
  were deleted, #1780). Jobs now: annual-audit, drive-check,
  focus-videos, help-review, hq-blog-drafts, hq-newsletter-drafts, hq-social-drafts, hq-social-review, key-cleanup,
  monthly-inventory, nightly-review, pr-fixer, unused-functions-review, wiki-update (`ops/claude-jobs/`). **#983 closed Nov 26**: no Claude scheduled tasks are left.
  **Google Drive** for Claude jobs: a keyless service account in metabolichq-staging (`claude-drive`, no project roles), shared
  only the cover-photo folder (read) and Documentation (edit); `scripts/drive.mjs` refuses anything outside them and
  its token goes only to the Claude step (#1082). Each job's report is also printed in its run log (#1082). Since Nov 30 a report's second line is "Needs you: yes" or
  "Needs you: no", and a passed run whose report says no isn't emailed (it stays on the run's page, linked from MetHQ
  Monitor); failed runs are always emailed (his call, #1530, PR #1531). One-time reminders are `functions/reminders.json` (add one with a PR); `reminderWork` checks every 15
  minutes, emails each due one once, can start a Claude job (started only once, even if the email is retried), and
  records it in `ops/reminders` (#989, #992). On the list: the Dec 2 9:41 AM release watch one-week check (#1005, PR #1152), the Nov 27 9:37 AM Group coaches backfill on production
  (#410, #1072), the Nov 29 key clean-up check (job `key-cleanup`, which
  deletes nothing), the Dec 19 unused-function review (job `unused-functions-review`), the Jan 29 Riverside booking,
  and the Jul 1, 2027 move of coachbronson.com's email off MetabolicHQ's Resend. coachbronson.com's jobs run from its
  own scheduler in its own project (owner's decision, Nov 24, #983; coachbronson-site #41).
- Nightly: review pass, CodeRabbit + Claude, started by `nightlyReviewStart` (~12:06 AM ET; see
  [Engineering rules](../rules/engineering-rules.md#nightly-review-coderabbit--claude)), full end-to-end run (2:13 AM ET, emails only when something needs
  action), 7:03 AM workout digest.
- **Large site files live outside the repo** (#620, Nov 26): the private `site-media` GitHub Release holds the homepage
  demo video (hand-run workflow Site media, #1105); `deploy.yml` downloads and checks each file listed in
  `ops/site-media.json` before deploying, and stops on a missing or changed one (#1109). **75 workflows** on Dec 3
  (`.github/workflows/`; previously 74 on Dec 2, 73 on Dec 1). New Dec 2, by hand only: **DVIDS video search**
  (`dvids-search.yml`, #1707): searches DVIDS (api.dvidshub.net, the U.S. military's public media library) for
  exercise videos for the military app project, read only, with the owner's key in the GitHub secret
  `DVIDS_APP_VIDS`; research only, nothing saved to the app. "Two-step sign-in on staging" has a second choice,
  **coach**: the audit's coach pass through every portal page (#805). New Dec 1, by hand only: **Fetch media** (`fetch-media.yml`,
  downloads Artlist files a session can't reach to the `fetched-media` branch, #1673). New Nov 30 – Dec 1, by hand only: **Export signing key**
  (`export-key.yml`, makes `EXPORT_SIGNING_KEY` without printing it, #634) and **Webhooks and API check**
  (`integrations-check.yml`, #174); **Release status signal** (`release-signal.yml`) was removed (#1521). Earlier by-hand ones: MCP check and MCP probe (#256), Competitor prices (#1332), Demo in Safari
  (#1280), Two-step sign-in on staging (#877).
- **AI assistants data** (#256, #1491): server-only `mcpClients`, `mcpCodes`, `mcpTokens`; per space `mcpGrants`
  (with the last 25 calls), `mcpLog`, `mcpPending`, and `spaces/{sid}.aiAssistants`. Hosting rewrites on the admin
  host send `/mcp`, `/.well-known/oauth-*` and `/oauth/**` to `mcp`; metabolichq.app/unsubscribe goes to
  `stackCostUnsubscribe` (#1289).
- **Other new data (Nov 28–29):** owner-only `hqLeads`, `hqDoNotEmail`, `hqCalcStats`, `ops/hqNewsletter` (#1238,
  #1244); `ops/releasesView` (#1283); per client the coach checklist (`coachChecklist`), recipes (#356) and check-in
  voice notes (`users/{uid}/checkinVoice`, #334); per space `config/achievements` (#532), `config/clientChecklist`
  (#332), `coachReports` (#358); message voice notes under the thread (#334); `groups/{gid}.program` (#863); session
  start and end on a day's log (#1038).
- **IDs as repository variables** (his call, Nov 28): `SOCIAL_INSTAGRAM_APP_ID`, `SOCIAL_LINKEDIN_CLIENT_ID` and
  `YOUTUBE_CLIENT_ID` are variables (IDs aren't secret; the app secrets stay secrets), and `MAILING_ADDRESS` is a
  variable written into the functions' settings (CHANGELOG 2026-11-28; #1293: he still has to save the Instagram ID).
- **MetHQ blog edits from the Monitor go through a PR** (#1427): branch protection refuses direct writes to main, so
  topic and post edits stack on one `hq-blog-edits` PR that the merge queue merges.
- **MetabolicHQ social media data** (server only, no rule allows them): `socialPosts`, `socialIdeas`, `socialAuth`,
  `socialOAuth`, `socialStats`, `socialDays`, `socialWeeks`, `socialPlans`, `ops/social`; images under `social/` in
  Storage, given to platforms as 2-hour signed links. Four new secrets stored "unset" until their GitHub secrets exist:
  the Instagram app ID and secret and the LinkedIn client ID and secret (CHANGELOG 2026-11-26).
- **Releases signals:** the scheduled function `releaseCheck` (production only, every minute; 4 checks a minute,
  15 seconds apart, while a Releases page is open) reads GitHub with conditional requests using `BACKLOG_GITHUB_TOKEN`
  and moves `ops/releaseSignal` when something changed (#1521, PRs #1534, #1536, #1561). It replaced the
  `release-signal.yml` workflow and the public `releaseSignal` endpoint, which ran about 2,500 times a day and helped
  use up the Actions budget on Nov 30 (#1521, critical, closed Nov 30). See [Versions](versions.md#after-beta-575-done-nov-25).
- **New data and secrets (Nov 30 – Dec 1)**, all server only: `directoryListings`, `directoryPhotos`,
  `publicListings`, `directoryReports` (#570); `spaces/{sid}/leads`, `leadSettings`, `bookingLinks`, `leadFormRate`
  (#643); `handovers/{sid}` (#699); `spaces/{sid}/photoSets/…` and photos under `photos/` in Storage, processed with the
  `sharp` image library (#602); `exportReceipts`, `spaces/{sid}/importRequests`, Storage `imports/` and the secret
  **`EXPORT_SIGNING_KEY`** (readable only by the functions' runtime account; #634); `spaces/{sid}/mcpImports` (#1564);
  API keys, webhooks, their outbox and the integration log (#174). Dec 2: a lead's `emailList` and `consent` (a
  missing status means Subscribed, so no migration; #1715). Site Hosting rewrites: `/coaches`, `/contact/**`,
  `/book/**`, `/call/**` and `/api/v1/**` go to functions (#570, #643, #174).
- Security jobs: **securityWatch** (every 5 min), **securityLogWatch** (every minute), **geoDbRefresh** (weekly
  country file) (#514; see [Security](security.md)).
- Daily retry jobs: **coachPayWork** also retries refused coach-site refunds and renewals (#794, #795);
  **wearablesForgetWork** (5:37 AM ET) finishes wearables deletions (#791). Both email a security alert after three
  failed tries.
- Any auto-update to servers/software must email him with release notes and wait for approval. OS security patches
  can install automatically.

## Related

[Engineering rules](../rules/engineering-rules.md) · [Coach portal](coach-portal.md) · [MetHQ Monitor](methq-monitor.md)
