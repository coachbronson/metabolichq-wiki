---
title: AI assistants (MCP server) and Integrations
summary: Coaches connect their own AI assistant (Claude, ChatGPT) to MetabolicHQ: who can, what it reads, confirmed vs held actions, approvals, logs, limits, the agreement clause, the portal's Integrations page
updated: 2026-12-03
sources: ["#1715", "PR #1719", "#1650", "#1623", "#1667", "#1564", "#174", "#1506", "PR #1520", "PR #1583", "PR #1594", "#256", "#1491", "#1498", "#1343", "#1309", "#1506", "#742", "v8.110.0", CHANGELOG 2026-11-28, CHANGELOG 2026-11-29, CHANGELOG 2026-11-30, functions/fn-mcp.js, notes]
---

# AI assistants (MCP server)

A coach's own AI assistant (Claude, ChatGPT and others) connects to MetabolicHQ, reads what that coach can already
see, and proposes actions. Built as #256 (closed Nov 29, 11 parts, PR #1262 … PR #1485) and widened by #1491 (more
reads and actions, tools v2 → v6). **Open in production since v8.110.0 (Nov 29)**, but every space stays off until its
head coach turns it on (#256 part 11, CHANGELOG 2026-11-29). This is separate from [MPT Coach](mpt-coach.md), the
AI coach inside the client app.

## Who can use it

- **Per space, off by default.** Only a head coach turns it on, in Space settings → AI assistants, after agreeing to
  clause 8.9 "Your AI assistant" of the Partner Coach Agreement (recorded on the space by the server only). Turning it
  off disconnects every assistant in the space (#256 parts 1, 2, 5).
- **Only coaches with two-step sign-in** can connect; a client is told "Only a coach can connect an AI assistant".
  Every call checks again that the coach may connect, the switch is on and the connection isn't revoked, so removing
  or pausing a coach cuts access at once (#256 parts 2–3).
- A coach disconnects their own assistant; a head coach can see and disconnect the team's (#256 part 5).
- Address: admin.metabolichq.app/mcp (the portal's host, so the Allow page gets two-step sign-in). OAuth sign-in;
  each connection ends 30 days after sign-in (#256 part 2).

## What it reads

- Clients, a client summary, training log, nutrition (calories only when the client has them on), biometrics,
  check-ins (shared notes only), goals and habits as the client sees them (#1309), program days, the exercise library;
  the backlog for the platform owner only (#256 part 2, tools v1).
- `program_days` marks each one-on-one row's `source` (coach, built by the client, added by the client), and
  `training_log` notes when a day's "Added exercises" were the client's own (#1623 part 3, within tools version 7).
- Tools v3 add free times and calls, groups, resources (never file contents), Community and call notes; a transcript
  only when asked for (#1491 part A). Community is read by Eastern day (#1491, CHANGELOG 2026-11-30).
- **Calendar reads use MetabolicHQ's own data only**, no Google Calendar or iCal, and every answer says to confirm the
  time is free there (his call, Nov 29, on PR #1497).
- **Never shown to the assistant:** MPT Coach conversations, favorite foods, recipes, private check-in notes, a
  client's threads with another coach, and the new-client checklist (#256, #356, #332).
- Every client read goes through the same access logic as the security rules, tested role by role (#256).

## What it does: confirmed vs held

- **Confirmed in the chat** (coach-only; the client never sees them): coaching notes, reviewing a check-in (v2), and
  since v6: create a group, draft a resource or an empty collection, draft a workout or a program (up to 14 days), add
  an exercise, a dated follow-up on the coach's checklist, edit draft call notes (never publishes) (#256 part 6,
  #1491 part E).
- **Held for the coach's approval in MetabolicHQ** — anything a client would see (his rule, Nov 28): message a
  client, save a workout (v2); schedule a call, reply to a check-in, set nutrition targets, add a goal or habit (v4);
  Community posts and replies, message a group, assign to a group, share a resource (v5). Held items wait 7 days, at
  most 50 per assistant (#256 part 6, #1491 parts B–C).
- Approval re-checks everything at that moment and cancels the item if anything changed. **Clients see no AI label**
  on messages or posts (his rule) (#256 part 6).
- An AI-booked call gets no Google sign-in or email from the AI side (his call, Nov 29): the usual call reminders send
  the coach's calendar entry and the client's email. Calls are booked one at a time (#1491 part B).
- **Always allow** covers one kind of action from one assistant for all the coach's clients; Ask again or Disconnect
  ends it. Community posts, group messages and group assignments always ask (his rule, Nov 29; #1491 parts C, F).

## Approvals, logs and limits

- The portal's page shows **Waiting for your approval** (Approve once, Always allow, Reject) with a card for every
  kind; Coach Home's Needs your attention shows a line when something waits; MetHQ Monitor's At a glance shows the
  owner's own (#256 part 7, #1491 part F).
- Every call is logged without content (who, tool, client, when, result); each connection keeps its last 25 calls as
  Recent activity (his call, Nov 28: no new index or Google Cloud resource; #1343).
- Each client read appears in the client's **Who has viewed my data** as the coach's AI assistant (#256 part 8).
- 60 calls a minute and 2,000 a day per connection; hitting a limit, or 600+ calls in an hour, is a security event
  that's emailed (#256 part 2).
- **Leads (tools version 9, Dec 2):** a read-only `leads` tool lists the leads that coach can see (head coaches every
  lead in the space, others their own), with email list status and how they agreed, never notes; logged with no
  client, shown in Recent activity as "Read your leads" (#1715, PR #1719).
- Deleting a client deletes their log entries and pending actions (#256 part 1).

## Agreement and privacy

- Partner Coach Agreement clause 8.9 "Your AI assistant". Since Dec 2 it reads "...for what is done with the Client
  Data and lead details it reads..." (owner-approved; clause version 8.9/2026-12-02, agreement version 2026-12-02.1).
  Spaces that already turned assistants on aren't asked again (#1715, PR #1719). (First added in 2026-11-29.1.)
  Existing coaches don't re-sign (his call: "add a line, no re-agree"); the head coach agrees when turning it on (#256 part 10).
- The Privacy Policy's "Your coach" item describes coaches' AI assistants; its version is unchanged, so nobody
  re-agrees (his rule, Nov 28; #256 part 9). See [Research and privacy](research-and-privacy.md).

## Integrations page (#1498)

- The portal menu's "AI assistants" (Your business) is now **Integrations**: AI assistants first (updates need no
  download: ChatGPT refreshes the connector, Claude starts a new chat), then **Other connections**: Google Calendar
  (Leads & calls → Calendar → Calendar sync), wearables (clients connect them in the app), Stripe payments (#1498, PR #1513, CHANGELOG 2026-11-30). Since Nov 30 a **Webhooks and API** section sits between
  AI assistants and Other connections (#174; see [Webhooks and API](webhooks-and-api.md)), and the Wearables card says
  device connections are coming, naming no device (his call; PR #1520). (Previously a line said "Zapier and more are
  coming".)
- **Imports (tools version 7, #1564):** a coach's assistant can bring clients' history in from other apps
  (objective data only), always held for the coach's review page on Integrations, with swap or keep for unmatched
  exercises and Undo for 30 days. See [Importing client history](client-history-import.md).
- **Program imports (tools version 8, #1650, Dec 1):** `program_import_start`, `program_import_add` (300 rows a call),
  `program_import_preview`, `program_import_submit` bring a whole program in from the standard template as a new
  draft program, held for the coach's review like history imports. See [Program import](program-import.md).
- metabolichq.app/integrations lists what connects today (#1506, done Nov 30; see
  [metabolichq.app site](marketing-site.md)). Open: the MCP skill toolkit (#742, needs his decision; see
  [Partner program](partner-program.md)).

## Checks

- **MCP check** (by hand, staging only, keyless sign-in): calls every tool of v1–v6 on a seeded space, including
  propose/reject/approve and the refusals, and cleans up (#256 part 4, #1491 part H).
- **MCP probe** (by hand, read-only, production or staging): discovery works and /mcp refuses calls with no key or a
  made-up key (#256 part 11).
- Coach Help topics: Connect your AI assistant; Turn AI assistants on or off; Approve what your AI assistant drafts;
  What your AI assistant can read and do.

## Related

[Coach portal](coach-portal.md) · [Security](security.md) · [Architecture](architecture.md) ·
[MPT Coach](mpt-coach.md) · [Partner program](partner-program.md)
