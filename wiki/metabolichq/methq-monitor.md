---
title: MetHQ Monitor
summary: Phone-friendly ops view at admin.metabolichq.app/monitor — tabs, Claude action menus, security and quality tiles
updated: 2026-12-03
sources: ["#1721", "PR #1731", CHANGELOG 2026-12-03, "#1619", "#1644", "#1562", "#1521", "#1542", "#1553", "#1283", "#1246", "#1244", "#1137", "#1197", "#1079", "#1080", "#1084", "#1103", "#1117", "#1037", "#1043", "#1051", "#1053", "#1058", "#1059", "#1066", "#1069", "#1079", "#977", "#988", notes, admin/monitor/, functions/monitor.js, mac-app CLAUDE.md, "#515", "#673", "#657"]
---

# MetHQ Monitor — admin.metabolichq.app/monitor/

A standalone page, fully usable on a phone, so Bronson can watch performance, security and usage when he's away from a
desktop. Kept separate from the portal so it needn't mix role-based access into the portal's logins.

- **Backlog** in list mode (no swim lanes), sortable by tag or date; open, edit, comment; shows priority.
- **Support**: reply from the phone.
- **Dashboards, not counters**: Money, Costs, Performance, Usage. The Performance tile shows the **Track record**
  (each month's uptime, server errors, response times and incidents; #1137, Nov 27).
- **Security**: where each finding came from and when; every scan (daily and PR-level, not just nightly); charts by
  criticality, by category and a 30-night trend. Also security events, alerts, lockouts and accepted risks, with
  **Accept this risk** in each finding's ⋯ menu; phone alert links open this tab (#515). The portal's Security page
  is the desktop version ([Security](security.md)).
- **Quality** (the nightly tile): end-to-end results (a run with any failed journey or recorded bug now shows red,
  #657) and CodeRabbit questions (questions count as fixed once a PR
  linking the comment merges). Also **Claude jobs (last run)**, **Next reminders** and **Reminders sent**; a failed
  job or a reminder over an hour late shows under Needs attention (#983, #1037, #1058). The tile flags a client whose
  group coaches don't match their groups (#1059).
- **Service status** tile and page: Operational / Degraded / Incident, the words people see, every space or picked
  ones; saving or ending an incident asks first, since it emails coaches (#1043). See
  [Versions](versions.md#after-beta-575-done-nov-25).
- **Releases** (owner only, two-step): what's in each stage on the way to production (PR open, On staging,
  Promoting, Being watched, Live), each card's status, last action and next action as an Eastern clock time; ⋯ menus
  with Promote now (it asks first and lists what it takes along), Promote all on staging, Hold / Release the hold,
  Re-run smoke tests, links and Claude options (#977, #988). It updates by itself, Live lists the last 24 hours, the
  drift check sits under the heading, Being watched has Roll back and It's fine, and Feature switches have their ⋯
  menu and calendar (#1002, #1004, #1066, #1069; see [Versions](versions.md#after-beta-575-done-nov-25)). The live
  refresh no longer resets a half-filled Set a date form (#1079 fixed, #1080). A banner shows each running end-to-end
  run with a timer, expected finish and what started it, or says it can't tell when GitHub doesn't answer (#1084,
  #1103). The Releases views (Monitor and portal) share one GitHub read, refreshed at most every 90 seconds after a
  change, since the owner's token ran out of its 5,000 calls an hour on Nov 28 (#1283, PR #1284). Since Nov 30 the page asks
  every 5 seconds and a run's card changes as soon as Google Cloud's 15-second check (`releaseCheck`) sees it start or
  finish (#1521, PR #1536). A held PR shows why it's held, with **Retry** in its ⋯ menu (back to the merge queue, two new
  tries for the PR fixer) (#1619). A GitHub server error (5xx) is asked once more before it's listed, so a red line
  means it failed twice in a row (#1644).
- Typing in the announcement, Suggest a topic and the service status message keeps its place when the page redraws
  (#1562, PR #1636).
- Pickers keep their choice while the page loads: redraws wait while a picker is open, and the Backlog's Close sheet
  is drawn once, so Close as duplicate can't go out as Completed; a + New tag name survives a redraw (#1542, PR #1548;
  #1553, PR #1563).
- **Content review**: the major version announcement draft (from 9.0; edit, then Send or Skip, #1051), plus MetHQ blog drafts and scheduled posts (Approve on a draft behind main queues it to merge once its tests
  pass, #1117); Review and Revise run against
  `content/blog/DRAFTING.md`. (Previously also coachbronson.com's newsletter and blog drafts, through that site's
  portal; removed in the split, #673. Those are now reviewed in the site's own portal.)
- **Content page tabs** (Dec 3; #1721, PR #1731): **Blog**, **Social** and **Newsletter**, as in the portal's Platform →
  Content, each with its count waiting. Social lists the next two weeks' posts that need a look, with **Looks good**,
  **Pause** and **Resume** (editing stays in the portal, via Open in the portal). Newsletter has its drafts, checks,
  **Edit details** (subject, preview, headline), the major version announcement and Coming up. Each tab has its own
  Suggest a topic: the blog's queue, social's ideas or the newsletter's topic list. The Content tile still counts every
  draft plus a waiting announcement.
- **Content → Suggest a topic** sends a topic to the blog queue, social's ideas, or both (#1246; see
  [MetabolicHQ content](methq-content.md)). The Content page is also where he approves each MetabolicHQ newsletter
  issue before it goes out (#1244).
- Every alert or item has a context menu that starts a Claude session: "Fix this", "Look into this", or "Make this a
  backlog issue" — worded to fit the item's kind (features and O&M items aren't "find out what caused this").
- Uses the app's existing GitHub token, not a new one. Dependabot is on for mac-app.

## Related

[Coach portal](coach-portal.md) · [Engineering rules](../rules/engineering-rules.md) · [Security](security.md)
