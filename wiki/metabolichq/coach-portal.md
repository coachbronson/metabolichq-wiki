---
title: Coach portal
summary: The desktop management portal — menus, Platform vs space areas, client management, Backlog/roadmap, Costs, Performance
updated: 2026-12-05
sources: ["#1767", "PR #1769", "PR #1774", "v10.1.0", "#1778", CHANGELOG 2026-12-05, "#159", "#1747", "#1757", "PR #1743", "PR #1759", "PR #1762", CHANGELOG 2026-12-03, CHANGELOG 2026-12-04, "#1721", "PR #1726", "#1667", "#1666", "#1650", "#1623", "#1617", "#1625", "#1323", "#1644", "#1619", CHANGELOG 2026-12-02, "#643", "#570", "#174", "#602", "#634", "#1564", "#1502", "#1537", "#1569", "#1579", "#1560", "#1532", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01, "#1498", "#256", "#1465", "#1297", "#857", "#358", "#532", "#533", "#332", "#863", "#864", "#1238", "#1244", "#1250", CHANGELOG 2026-11-29, "#1130", "#1137", "#1174", "#1177", "#1128", "#157", "#1081", "#1084", "#1086", "#1096", "#1097", "#1098", "#1102", "#1103", "#1107", "#1110", "#1112", "#1115", "#1120", "#410", "#575", "#648", "#710", "#1019", "#1022", "#1033", "#1035", "#1036", "#1065", "#1066", "#1068", "#1069", "#1073", "#1076", "#978", "#988", "#980", "#955", "#959", "#961", "#920", notes, CHANGELOG v2.0, CHANGELOG 2026-11-15, CHANGELOG 2026-11-17, admin/portal.js, "#515", "#623", "#645", "#648", "#652", "#653", "#675", "#683", "#686", "#850", "#851", "#874", "#875", "#878", "#882", "#895", "#898", "#900–#903", "#818", "#697", "#700", "#701", "#710", "#711", #755, #789]
---

# Coach portal (v2.0) — admin.metabolichq.app

- Desktop browser only (≥1024 px; landscape tablets OK), MetabolicHQ-branded. Each coach sees only their space.
- Bronson rebuilt the portal himself (done Nov 11, 2026).
- **Coach Home** shows a **What's new** card with clients' and coaches' new features, once (#1036), and a **Coming
  up** card with features turning on in the next 7 days (#1065). See [Versions](versions.md#after-beta-575-done-nov-25).
- A service status banner shows at the top during a Degraded or Incident status for the coach's space (#1043).

## Menu shape

- **A 16-item menu in three groups, Today · Coaching · Your business, with one Help & support** (#1297, PRs #1315,
  #1324, #1348, #1388, Nov 28). Inbox opens where the work is, with one badge count. Clients has + Invite clients,
  a ⋯ row menu and "No membership yet"; Delete is only on a client's Account tab (#1297; owner's calls recorded on
  #1297). Pages that belong together are tabs on one menu item: Programs (Programs, Program calendar, One-on-one
  workouts), Library (Exercise videos, Exercises, Workout library), Space settings (Space settings, Coaches, Your data) and Help
  & support (Help, Get help, Feedback).
- **Integrations** (Your business; was "AI assistants" until Nov 30, #1498): coaches' AI assistants, then **Webhooks
  and API** (#174, see [Webhooks and API](webhooks-and-api.md)), then Other connections: Google Calendar, a Wearables
  card that says device connections are coming and names no device (his call, Nov 30; #1498, PR #1520), and Stripe;
  see [AI assistants](ai-assistants.md). Imports get their own review page and an **Imports** list here: clients'
  history only (#1564; see [Importing client history](client-history-import.md)), with a link to Programs; program
  imports and their Undo are in **Programs → Import from a spreadsheet → Your program imports** (#1778, Dec 4;
  previously listed here too; see [Program import](program-import.md)). The spreadsheet history import itself is **Client Data Import** on Space
  settings → Your data since Dec 1 (#1666; previously Integrations → Import from a spreadsheet). Things an assistant drafts wait under
  "Waiting for your approval" and show on Coach Home's Needs your attention (#256).
- **Leads & calls** (Your business, since Dec 1, v8.133.0; his rules of Dec 1): one page with tabs **Calendar · Leads**,
  opening on Leads and reopening the tab used last. Calendar is the old Calls page (the month, + New call, Calendar
  sync, Hours); Leads is the Leads page: people who aren't clients yet, discovery calls, the booking link and Get in
  touch page (#643, #1667; see [Leads and discovery calls](leads-and-discovery-calls.md) and
  [Coaching calls](coaching-calls.md)). A space with calls off has just Leads. (Previously Calls under Coaching and
  Leads under Your business.)
- **Your brand → Coach directory**: the coach's public listing; the owner's **Platform → Coach directory** reviews
  them (#570; see [Coach directory](coach-directory.md)). Your brand also has **Taking over as main coach** for a
  coach in a handover (#699).
- **Name pickers:** choosing a client's coaches, New message's To, a conversation's Add a coach, Programs' One client
  and Program for, and a package's Assign a coach are type-to-complete pickers since Nov 30 (`public/js/namepicker.js`;
  #1502). The Clients page's Coach filter stays a dropdown by choice.
- **Space settings** cards sit in two columns on a computer (#1569, PR #1572).
- A paused or archived partner space's portal screen says "paused by MetabolicHQ" (was "by Metabolic Performance
  Training"; #1560, PR #1593).
- Pages that open from a saved copy redraw only after the page's first drawing is done (#1532, PR #1545).
- **Inbox → Add to backlog** uses dropdowns (Priority, Type, Area, Flag) (#1465).
- **Platform** (Bronson only): add-ons configuration, Costs, performance, backlog, and other
  platform services.
- **Staging tools** (staging only, owner only): Platform → Maintenance gets a **Staging inbox** (the emails staging
  kept instead of sending, shown in a sandbox) and a **Staging demo data** card (Reset demo data and Staging sign-in
  link links to the workflows); code in `admin/portal-staging.js` (#955, #959, #961).
- **Programs → Import from a spreadsheet** (and the owner's Platform → Programs for MPT): see
  [Program import](program-import.md) (#1650).
- **Releases** (Platform, owner only, two-step): the stages from PR to production side by side, with Promote now,
  Promote all on staging, Hold and Re-run smoke tests in each card's ⋯ menu; the same cards as the Monitor's Releases
  page (`public/js/releaseskit.js`). It updates by itself; Live lists the last 24 hours; the drift check sits by
  Refresh; Being watched has Roll back and It's fine; a Feature switches section and turn-on calendar. No Help
  walkthrough, like the other owner-only pages (#978, #988, #1002, #1004, #1066, #1069; see
  [Versions](versions.md#after-beta-575-done-nov-25)). A PR the merge queue holds shows why, with **Retry** in its ⋯
  menu, which sends it back to the queue and gives the PR fixer two new tries (#1619). A GitHub server error (5xx) is
  asked once more before it shows red, so red means it failed twice in a row (#1644).
- **Releases** also shows a banner for each running "Whole-system end-to-end test": a timer, the expected finish as an
  Eastern time (amber once past it), and what started it (PR, nightly or by hand). If GitHub can't be read it says
  "Can't tell whether an end-to-end run is going" instead of hiding the banner (#1084, #1103, owner Nov 26).
- **Content** (Platform, owner only, since Dec 2; #1721, PR #1726): one menu item in Blog's old place, with tabs
  **Blog**, **Social** and **Newsletter**. Old links to the Blog and Social pages (and the social emails' links) still
  open their tab. **Newsletter**: each draft with its checks, See the email, **Edit details** (subject under 50,
  preview under 100, headline under 80 characters; an edit takes back an approval), Request changes, Reject and
  Approve; the major version announcement (Send or Skip); Coming up and the newsletter's topic list; Sent; and Who gets
  it. A refused save on the Blog tab keeps what was typed and shows the server's words in the form. Menu tab sets now
  work in the Platform part of the menu too. The MetHQ Monitor's Content page has the same three tabs (#1721,
  PR #1731; see [MetHQ Monitor](methq-monitor.md)).
- **Social** (Platform → Content → Social, owner only, since Nov 26): MetabolicHQ's own Instagram and LinkedIn company page. **Posts**
  (the next two weeks, Looks good / Pause / Resume, New post, Pause all posting, ideas for Claude), **one post**
  (images, captions, Publish now, Reject, Ask Claude to rewrite it), **Connections**, and **Performance** (Instagram
  by funnel stage, the week's plan in plain words, the weekly review's suggestions with Use it / Dismiss) (#1102,
  #1115, #1120; see [MetabolicHQ content](methq-content.md#social-metabolichq-accounts)). Instagram connects through Facebook Login for
  Business ("Unified login"), since Meta stopped offering Instagram login to new apps in late Oct 2026 (CHANGELOG
  2026-11-27). The Blog editor's Social link opens it again
  (#1097 closed).
- **Security** (Platform, owner only, two-step): scan results, security events, alerts, lockouts, accepted risks
  (#515; see [Security](security.md)).
- **Help**: a **?** at the top of every page and **Help** at the end of the menu (v8.67.0, #645). Tabs:
  **Coach portal** (how to use each page, coaching from the phone app) and **Client app** (what clients see in their
  Help, so a coach can walk a client through it). Opens on the topics for the current page; same search, chips and
  how-to videos as the app. A third tab, **What's new**, shows clients' and coaches' release notes; the version line
  under the menu opens it (#920). See [Help and how-to](help-and-howto.md).
- **MPT** stacked under Platform, with exactly the same menu a partner coach gets (Get help stays in MPT). For MPT he
  wants Finances but not the Stripe Connect setup or manual pay-by selector.
- Partner coaches using Stripe have a Memberships page; every space has Payments (tiers, client counter, coupons).
  Switching how clients pay right after turning sign-ups on or off now always shows the option picked (#976, #980).
- A coach who isn't the main coach (head or team coach) opening **Finances** sees a short card: revenue, payments and
  payouts are for the main coach (named), then Memberships (every client's for a head coach, their own clients' for a
  team coach). His calls (Nov 25): keep Finances in their menu, name the main coach, treat head coaches the same
  (#648, #1011). Their empty Memberships card doesn't ask them to set up packages (#1019, #1021).
- Signing out while the app or portal is still opening shows the sign-in screen, not "Can't connect" (#1253, PR
  #1259).
- The portal and Monitor enforce their Content-Security-Policy (#697; see [Security](security.md)).
- The owner's Spaces & coaches table scrolls inside its card, so the page keeps its width at 1366 px (#850, #851).
  #686, the older issue for the same bug, is still open.
- Code: each menu group has its own script (`admin/portal-platform.js`, `-business`, `-content`, `-programming`,
  `-coaching`, `-space`, `-owner`); `admin/portal.js` is only the shell, Coach Home and the Spaces list, and the
  portal starts from `admin/portal-start.js` (#620 phase 2, #874, #878, #882, #895, #898, #900–#903; see
  [Acquisition readiness](acquisition-readiness.md)). The owner's email shown in the portal comes from `config.js`
  (#875).
- The MPT Coach report shows topics and flags, never question or answer text (#818; see [MPT Coach](mpt-coach.md)).

## Your brand

- Your brand is in two parts, with a logo and colours step (#1297, CHANGELOG 2026-11-28).
- **Business name** card (v8.69.0, #700): the main coach renames the space everywhere at once; team coaches see who
  can change it. A note reminds coaches who take payments to rename their Stripe account too. The card shows the
  space's own name (#1032).
- **Name in the app** (#710, PR #1032, Nov 25): editable in the brand editor, separate from the business name; a note
  past 13 characters. Renaming the business still sets it too.
- **Who can edit:** only the main coach and head coaches; other team coaches see the brand read-only with who to ask,
  plus the sign-up link and Get the app cards (#1033, PR #1046).
- **Change the main coach** card (v8.70.0, #701): **Contact support** opens a New request on Get help, filled in
  (Account & setup, subject "Change the main coach", and the questions support needs). Fixed on Nov 18 so the form
  stays filled when Get help redraws from the page cache (#711). The header's **Get help** always starts an empty
  request, even after an unsent "Change the main coach" one (#755, #789). See
  [Spaces and roles](spaces-and-roles.md#business-name-and-main-coach).

## Client groups

**Coaching → Groups** (`admin/portal-groups.js`; rules in [Spaces and roles](spaces-and-roles.md#client-groups-410)):
- Head coaches make, rename and delete groups and pick each group's coaches and **Group Coaches** (called managers
  before Nov 30); Group Coaches add and remove clients (#1035, #1502).
- **Laid out for a computer since Nov 30** (#1502, PR #1533): the list of groups on the left (chips **All groups** and
  **Mine**), the open group's settings on the right in sections (Rename, Message the group, Inbox for this group,
  Clients, Coaches with each one's Group Coach switch, Community feed, which asks for its name before it turns on,
  Program, Delete group). **My groups** and **See in Clients** are gone (previously My groups listed the groups a coach
  coaches or manages, v8.77.0, #1076).
- **Clients** has a Group filter and tick boxes with **Add to group** / **Remove from group**; the Coach column shows
  group coaches as "(via group)"; Clients → Coach still edits only assigned coaches (#1035, #1073).
- **A client's page** shows their groups with **Change**, and "Coached through: <group> (coaches)" (#1035, #1076).
- **Inbox** has a Group filter over Messages, Signals, Workout comments and Help requests (#1076). The coach app's
  Clients has a Group filter too (#1076).
- The coach data export adds `client-data/groups.csv` (#1035).
- Each group card has **Message the group** (#1086) and, for head coaches, **Own feed** with its feed name (#1110).
  **Leads & calls → Calendar → + New call** (previously Calls, #1667) lists groups for a group call (#1107), in a type-to-search box since Nov 27 (#1177). Resources' **Who sees it** lists groups (#1081).
- **Cohort reports** has a **Group** menu: the same report for one group's clients, still only the clients the coach
  works with, and the 5-client minimum hides small pools (v8.83.0, #1112). Coaches only; a sponsor summary is #1099.
- **Space settings → My Daily Focus** (head coaches; previously "Daily check-in"): the space's one custom check-in
  ("How you feel", #157; see [Biometrics and signals](biometrics-and-signals.md#check-ins)) and the space's
  **Default habits** (#1174; other coaches read them). Space settings is head-coach only.
- **Space settings → Achievements** (#532, PRs #1413 and #1419, Nov 29): head coaches add, edit, retire, bring back
  and remove the space's own achievements (up to 30; building blocks such as sessions, weekly streak, lift PRs,
  benchmarks, check-in streak, biometric or nutrition target days; 1–5 levels; icon picker; a "Clients see"
  preview). Clients see them first under "From your coach" on Achievements, never on member cards or in Community.
- **Space settings → Community** can turn off the Community badges (#533).
- **Space settings → Client journeys** (#159, PR #1743): Milestones and Re-engagement, each with an on/off switch
  and its words (the milestone line, the day 7 and day 14 nudges; up to 160 characters, `{first}` for the first
  name, Back to the default wording), a **Clients see** preview, and **Edit in Resources ›** for the Getting started
  collection. Head coaches change it; other coaches read it. **Inbox → Milestones** lists the app's journey notices
  with **Send a note**, **Mark handled** and **Reopen**. See [Client journeys](client-journeys.md).

## Program calendar and one-on-one workouts

- **Programs → Assign**, a client's **Change program**, and **Save to a program** / **Duplicate**: see
  [Training](training.md#programs) (#863, #864).
- Right-click a workout (or its **⋯** on hover) on the **Program calendar** or **One-on-one workouts** for a menu:
  **Approve** (pending review only; it goes live and waits for Send update), **Approve all N pending this week**
  (after a confirm), **Edit** (or **Open**), **Copy**, **Delete** (after a confirm). A plain click still opens the day.
  An open pending workout has **Approve** at the top too (v8.68.0, #653).
- Tapping one Approve disables both until it finishes, and the calendar no longer redraws over another page after an
  approve or delete from the menu (#683, from the nightly CodeRabbit review).
- Pending review workouts come from the [program library import](program-library-import.md) and MPT
  [program imports](program-import.md).
- Exercises a client added to a day (#1623) are marked **Added by the client**, read-only, in the client's log, the
  One-on-one calendar, the day's editor and its preview; see [Training](training.md#logging-and-the-workout-screen).

## Exercise library

- **Exercises** (#1767 parts 1–2, PRs #1769 and #1774, 10.1.0, Dec 4): partner spaces have an Exercises page under
  Coaching → Library, beside Exercise videos and Workout library (MPT's own item points to the Platform page).
  **Add an exercise**: name, category, other names, an optional YouTube link (into the space's own videos); the whole
  library is checked first and close names show as "Did you mean …" with **Add anyway**; a name or other name already
  there is never added twice. **All exercises**: every exercise the space sees, A to Z, with search, category and
  source filters, its video and who added it (Built in, Master list, or the day and coach). The space's main coach and
  head coaches **Edit** (a rename keeps the old name as another name) and **Remove** their space's own exercises;
  other coaches see the list, and the server refuses them (#1767).
- **The owner's Platform → Exercise library & videos** keeps its playlist, transcripts, counts and Match these videos
  cards, plus the same Add an exercise and All exercises over the master list, and **Added by spaces**: what partner
  spaces added (space, who and when, uses, own video), with **Promote** to the master list or **Merge into** a master
  or built-in exercise. A partner's own video stays in their space (#1767).
- Edits go only through the server (`exerciseChange`, `exerciseReview`); the security rules were narrowed so a
  browser can only create a space's exercises, and each change is logged (#1767 part 1). Imports can add a new
  exercise too ([Program import](program-import.md)). Not yet: how-to videos for these pages, and a ▶ link in All
  exercises (#1767 "How this was resolved").

## Client management

- Overview per client across training, biometrics, check-ins and nutrition (see
  [Biometrics and signals](biometrics-and-signals.md)) and Coaching notes.
- **Goals & habits** tab on a client's page: the habit report (7/30/90-day completion, streaks, a 12-week calendar),
  the coaches' up to 3 goals and their habits (v8.86.0; see [My Daily Focus](my-daily-focus.md), #1174).
- **The client page has 8 tabs** (Photos after Focus & check-ins since #1617), with **Needs attention** first and
  **Mark handled** (recorded in the coach's own name); safety and Needs attention signals stay until handled (#1297,
  CHANGELOG 2026-11-28). Tabs have sub-tabs: Focus & check-ins → Check-ins / Goals & habits / Biometrics / Signals;
  Messages → Files; Training → Progress (#1625). A client's page that answers after the coach has moved on no longer
  draws over the new page (#1323, PR #1648).
- **SOAP notes** (#857, PRs #1228 and #1266, Nov 28): coaches write SOAP notes on a client (Subjective, Objective,
  Assessment, Plan; Fill in current data adds weight, body composition and signals). Every AI call-notes draft,
  one-to-one and group, is now a SOAP note; the client summary is unchanged.
- **You in Clients** (9.6.0, #1757 part 2, PR #1759): the space's main coach shows first in Clients as **You**,
  tagged Your own training (not a client, their program, last 30 days' workouts, last check-in). You's page has
  Overview, Training, Nutrition and Focus & check-ins for their own numbers from View as a client, **Change
  program**, and **One-on-one workouts** with Build a workout and Import from a spreadsheet; no admin (status,
  Message, Pause, Archive, Delete, notes, photos, the client-permission box on targets, PR #1762). You is never a
  client: not billed or counted, not in groups, Assign to everyone, the checklist, Signals for clients, reports or
  exports. Team coaches have no You: they train by signing up as a client (tagged Coach).
- **New-client checklist** on the client's Overview and Coach Home's Needs your attention; head coaches edit the
  space's default list in Space settings (#332; see [Spaces and roles](spaces-and-roles.md)).
- **Reports** has **Cohort reports** and **Custom reports** tabs (#358, PR #1420, Nov 29). Custom: up to 8 metrics
  (training, check-ins, biometrics, nutrition in grams; calories only for clients who show them), everyone, a group or
  up to 50 clients, up to a year by day, week or month; table or line chart; save (up to 30 per coach, shared with the
  space's coaches) and CSV. Each coach sees only their own clients. Not in v1: scheduled emails, sharing with clients.
  **Benchmarks under Training** (9.4.0, #1747; his rules, Dec 3): counts of benchmarks and named metcons done and their
  PRs (PRs judged on the whole history), and a Benchmark scores dropdown with Add: each added benchmark is a removable
  chip, counts toward the 8, and gives a column of the client's best result in the period with Rx or Scaled ("3:42
  Rx", the same in the CSV). On the chart faster times sit higher and Scaled points are hollow.
- Cohort reports open from the hourly saved copy again (a key mismatch since Nov 26; fixed in PR #1128, #410
  follow-up).
- **Biometrics tab** tells tape measure readings from scale ones (a Measured by column; tape days as round dots); SOAP
  notes' Fill in current data adds fat mass, waist and waist-to-height (#1537, PR #1549; see
  [Biometrics and signals](biometrics-and-signals.md)).
- **Photos tab** on every client, **locked** unless you're their coach (assign yourself to get access; his call Dec 1,
  #1617; previously hidden from other coaches) and **Import history** tab (only when an unused signed export matches
  the client's email): see [Progress photos](progress-photos.md) and
  [Importing client history](client-history-import.md) (#602, #634).
- Turn calories on/off per client; set macro targets.
- Inbox: app suggestions from every space come to Bronson only, with **Approve** (→ new backlog issue) or **Decline**
  (internal reason, archived).

## Backlog dashboard and roadmap

- Backlog = GitHub issues in mac-app labeled `backlog` (replaced his notepad list).
- Interactive roadmap, all drag and drop: month timeline (previous month + next 6), each month in 4 weeks; due date set
  by position; lanes **Features, Operations & Maintenance, Bugs & Fixes, Research & Development**; tiles show full
  titles; tray sortable by date, filter by user-submitted. It opens on today, with the today line about a quarter of
  the way across; the **Today** button (was "This month") jumps back (#1098). A closed issue comes off the timeline as
  soon as the Backlog refreshes (his call, Nov 30; previously it stayed greyed with a ✓; #1579, PR #1580). Roadmap tag lives in metadata only.
- Dependencies many-to-many; he wants linking to work like Microsoft Project Gantt charts (current version felt
  unintuitive). Change priority from the dashboard.
- Every card shows its type badge (**Feature**, **O&M**, **Bug**, **R&D**, plus **Security** and/or **Enhancement**
  when tagged). **Show** chips filter one type across every lane (they replaced the tray's lane chips). A card's
  **Security** and **Enhancement** switches set the GitHub label without moving its lane (#623, CHANGELOG
  2026-11-15/16).

## Demo data

**Actions → Demo data → seed** fills a partner space so a demo coach sees every portal page working: Deals, Community
topics, a team coach who can't sign in, a program and calendar, one-on-one workouts, workout library, a worksheet,
free memberships, plus messages, calls, signals and Inbox items. It never replaces the space's own content; Payments,
Finances and Your brand stay the coach's own. **remove** takes it all away (#647, #652). See
[Spaces and roles](spaces-and-roles.md#demo-spaces).

## Costs and performance

- **Costs** (Platform): real cost sources in three stages — actuals and trends, Google Cloud billing export, then
  projections and budget alerts. Later: cost by space and per user (#467).
- **Calculator leads** (Platform, owner only; called Leads until Nov 30, renamed so it isn't confused with coaches'
  Leads, #643; #1238, PR #1279): stack cost calculator sign-ups, the unsubscribed list, weekly
  and 30-day counts, and Delete (optionally "Never email this address again"). See
  [metabolichq.app site](marketing-site.md).
- **Email from MetabolicHQ**: coaches can turn off MetabolicHQ's newsletter and announcements (#1244; see
  [MetabolicHQ content](methq-content.md)).
- **Add-ons** editor: adding or removing a trigger no longer turns a typed price of 4.99 into 0.05 (found by the new
  Add-ons journey, #1096).
- **Performance dashboard**: load, performance, utilization, trends; alerts by email only. Unsaved alert changes and the box being typed in survive a redraw (#1250, PRs #1251
  and #1263). **Track record** (Nov 27):
  each month's uptime per site, server error rate, response times and incidents, kept from launch on (#620 §1,
  #1137; see [Acquisition readiness](acquisition-readiness.md#status-by-section-nov-23-updated-nov-27)).

## Related

[MetHQ Monitor](methq-monitor.md) · [Spaces and roles](spaces-and-roles.md) · [Roadmap and backlog](roadmap-and-backlog.md)
