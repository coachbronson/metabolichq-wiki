---
title: Leads and discovery calls
summary: The Leads tab of the portal's Leads & calls page for people who aren't clients yet, leads as the coach's email list (consent, Export CSV), discovery calls with guests, the public booking link and Get in touch page
updated: 2026-12-03
sources: ["#1715", "#1714", "PR #1717", "PR #1718", "PR #1719", "PR #1723", "v9.2.0", CHANGELOG 2026-12-02, "#1667", "#643", "PR #1541", "PR #1546", "PR #1551", "PR #1557", "PR #1570", "PR #1602", "v8.119.0", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01]
---

# Leads and discovery calls

Built in three parts on Nov 30, 2026 (#643, closed Nov 30): the server (#643, done in PR #1541), the public pages
(#643, done in PR #1546) and the portal Leads page (#643, done in PR #1551, v8.119.0). High risk, so each went live 24
hours after its staging pass unless he tapped Promote now.

## His decisions (Nov 30, on #643)

- **Every partner plan** gets it, the free plan included, and the MPT space.
- **The lead chooses recording** on the join screen: "Join and allow recording" or "Join without recording". A
  recorded discovery call gets a transcript and AI notes like a client call.
- **Built in now, synced out later:** sending leads to HubSpot, GoHighLevel or Zapier comes through
  [Webhooks and API](webhooks-and-api.md) (#174; the `lead.created` event).
- **The booking link is off** until the coach turns it on: 15, 20 or 30 minutes, inside their call hours.
- Each space gets a hosted **Get in touch** page (name, email, phone, message, spam check).

## The Leads tab (portal → Your business → Leads & calls)

- Since Dec 1 Leads and the calls calendar are one page, **Leads & calls**, with tabs Calendar · Leads; it opens on
  Leads. A space with calls turned off has just Leads, with no Book discovery call (#1667, v8.133.0).

- Head coaches and the main coach see every lead in the space; other coaches see the leads assigned to them. Head
  coaches assign (#643).
- Stages **New → Contacted → Call booked → Client**, or **Not now**, as tabs with counts, plus **Follow-up due**. Due
  follow-ups show on Coach Home's Needs your attention (#643).
- A lead's panel: details, where they came from, follow-up date, their coach, notes, discovery calls and a recorded
  call's AI notes. Actions: **Book discovery call** (15–60 minutes; a clash asks first), Mark contacted, **Invite as
  client** (the normal access link; not in MPT, where clients join with a membership), Not now, Delete (#643).
- When an invited lead signs up, their message, notes and call notes move to their Coaching notes ("From lead
  notes"), their calls become theirs, the lead's coach becomes one of their coaches, and the lead is marked Client
  (#643).
- Deleting a lead (also for someone asking to be removed) deletes its notes, call notes and transcripts; upcoming
  calls are cancelled without an email; past calls keep no name, email or link (#643).
- The app's bell has a Leads section ("New enquiry from …"); the Your data zip has `leads.csv` and `leads.json`
  (#643).
- The Your data zip's `leads.csv` also has `email_list`, `consent_how` and `consent_at` (#1715).
- The owner's Platform page for stack cost calculator sign-ups is now called **Calculator leads**, so the two aren't
  confused (#643, PR #1551).

## Leads are the coach's email list (#1715, Dec 2)

His view (Dec 2, 2026): leads are collected to build a mailing list, so a coach's leads and their email list are the
same thing. MetabolicHQ keeps and exports the list; **it never emails it**. Coaches take it to their own CRM or email
service by Export CSV, [webhooks, the API](webhooks-and-api.md) or their [AI assistant](ai-assistants.md) (#1715,
done in PR #1717, PR #1718, PR #1719 and PR #1723). Importing a list and emailing leads from the portal, as a paid
add-on, is an open R&D question (#1714).

- Every lead is **Subscribed** unless marked **Unsubscribed**. Leads from before Dec 2 and leads added in the portal
  or by the API start Subscribed (his call: the default is Subscribed); no migration (#1715).
- Each lead keeps how and when they agreed (or unsubscribed), in plain words (#1715).
- **Leads tab:** a Subscribed or Unsubscribed pill on each row; a lead's panel has an **Email list** block. Marking
  Subscribed needs a line on how they agreed ("Asked in person at the open day"); Unsubscribed saves at once, with
  the coach and date. Any coach who can open the lead can change it (#1715, PR #1723, v9.2.0).
- **Export CSV** in the toolbar: Everyone on your list, Subscribed only, or This tab only, as `leads.csv` (name,
  email, phone, stage, came_from, email_list, consent_how, consent_at, coach, added). Head coaches get every lead in
  the space, other coaches their own; never notes, call notes, messages or invite links. A cell can't run as a
  spreadsheet formula (#1715, PR #1723).

## Public pages (metabolichq.app)

All in the coach's colours and logo, phone first, kept out of search (noindex, not in the sitemap) (#643, PR #1546).

- **Get in touch** at `/contact/{space}`: lands in the main coach's Leads as New, with a bell notice, push and email.
  A repeat enquiry from the same email adds a note instead of a duplicate; its email shows what was just sent
  (nightly review fix, Dec 1, PR #1602).
- **Booking link** at `/book/{name}`: open times from the coach's hours, in the visitor's time zone; booking makes the
  lead and the call and puts it on the coach's Google Calendar.
- **The lead's call** at `/call/{key}`: a private link in their emails, no account; it opens 15 minutes before.
- The forms check the origin, a hidden spam trap, the captcha (Turnstile) and 5 an hour per address (#643).
- Emails to a lead are only the call's invite, moved, cancelled and the 24-hour and 1-hour reminders, with replies
  going to the coach (#643).
- Both pages ask for email consent with an **unticked** box above Send / Book the call, in his approved words: "Send
  me emails from {the business}. I can unsubscribe any time." Ticked → Subscribed, unticked → Unsubscribed, each
  recorded with how and when; a repeat enquiry that changes the answer changes the status and adds a note (#1715,
  PR #1717, PR #1718).
- On a computer the booking and Get in touch pages have a two-column layout (#1569, PR #1570).

## With the coach directory

A coach can make their booking link the button on their [coach directory](coach-directory.md) listing. If they turn
the link off or rename it, the listing switches back to their sign-up link at once (or is hidden if they have none),
the hourly directory check does the same, and Leads says which happened (#643 follow-on, PR #1557).

## Related

[Coaching calls](coaching-calls.md) · [Coach portal](coach-portal.md) · [Coach directory](coach-directory.md) ·
[Webhooks and API](webhooks-and-api.md)
