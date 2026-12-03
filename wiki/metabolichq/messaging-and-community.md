---
title: Messaging, community and notifications
summary: Direct messages, multi-coach chats, photos, community feed, tagging and linking rules, push notifications, Deals
updated: 2026-12-03
sources: ["#1705", "#1729", "v9.1.0", CHANGELOG 2026-12-02, CHANGELOG 2026-12-03, "#1503", "#1608", "#1502", "#1261", "#1585", "#410", "#1086", "#1110", notes, CHANGELOG, mac-app README, "#420", "#334", "#533", "#1306", "#1464", CHANGELOG 2026-11-28]
---

# Messaging, community and notifications

## Direct messages

- Clients message individual coaches by name. No set hours; coaches reply at their discretion. No AI in coach DMs.
- Text and photos; **photos deleted after 72 hours**.
- Coaches start a DM from a client's profile card or New message.
- Group chats are coaches-only additions: any chat can have more coaches added (by the client or any coach in it),
  never other clients. Coaches can be removed or leave; an added coach sees earlier messages.
- **Message the group** (v8.79.0, #410 stage B2, PR #1086): head coaches and a group's coaches write once to a whole
  group; each client gets an ordinary direct message from that coach in their own conversation, so replies come back
  one by one and nobody sees who else got it. No rules or server change.
- **Voice notes** (#334 part 1, PR #1353, Nov 28): a 🎤 in a conversation (hold to record on a phone, click on a
  computer, up to 2 minutes), playback at 1×/1.5×/2× in the app and the portal's Inbox → Messages (the portal plays,
  coaches record in the app). Deleted after 72 hours, like photos ("Voice note expired"). No transcripts (#334).

## Community

- **Finished workouts don't post to Community** (his rule, Dec 2; #1705, v9.1.0): the wrap-up shares nothing, so the
  feed stays for conversation. No automatic posts at all; workout posts already in feeds stay with their kudos and
  comments. Clients share a win themselves with the post box; an empty feed invites a post (nightly fix, Dec 3).
- Home's Community tile has the same heading as Biometrics and Nutrition (#1729, Dec 2).
- Community feed per space; feed topics managed from a **Community** menu in the portal (room for group management
  later). Round 2 ideas (#420): GIFs, media, link previews, scheduled posts, report.
- **A group's own feed** (v8.82.0, #410 stage C1, PR #1110, Nov 26): head coaches turn on **Own feed** on a group
  with a feed name its clients see (never the group's own name). Community shows **Everyone** and the client's group
  feeds as a switcher. Only the group's clients, its coaches (Group Coaches among them; #1502), and head coaches read and post there; the
  group's coaches and head coaches moderate. A client who leaves loses access and their posts stay. Group feeds have
  no workout posts, welcomes, topics or @mentions. The switcher only appears once a group's Own feed is on; Own feed
  is one of the group's settings on the Groups page since #1502, which he confirmed fixed "group feeds don't show"
  (#1503, closed Dec 1). A feed turned on while a client's app is open shows after they go Home or reload (#1503).
- The badge by a member's name no longer goes missing after they visit Achievements: the member list waits for the
  member card's own writes, as Messages does (#1608, PR #1634; same Firestore behaviour as #1261).
- Reactions other than 👏 now make a notice (they were refused by the rules; fixed in #1110).
- **Engagement badges** (#533, PR #1275, Nov 28): Have your say (polls), Expressive (reactions), Well-rounded
  (topics posted in), Welcome committee (first comments on new members' posts), Pinned (posts the coach pinned).
  Each member's top Community badge, or the one they pick on Achievements → Community → Show, sits by their name on
  posts and comments. Head coaches can turn them off in Space settings → Community. Only Community badges show by a
  name or on member cards (his rule, Nov 28; #1306).
- A new client's member card takes their name at first-run setup, so they're listed and @-mentionable at once
  (#1464, done in PR #1501, Nov 29).
- Circle is not integrated.

## Tagging and links

- `@` tagging in Community posts/comments.
- `/` resource linking for coaches in messages, comments, notes, and Community posts/comments (posting a resource in
  Community shares it with everyone who can see the post).
- Web addresses are clickable everywhere text appears.
- Coaches' Share menu in the app: Copy link / Send to client.

## Notifications

Web push for messages, calls, workouts and signals (per-person settings); notifications bell and Help in the header.
An install popup offers to add the app to the home screen (remembered once installed).

## Deals

Each space sets up its own Deals (not MPT-only). His affiliate links and discount codes: coachbronson.com/links.

## Recent changes (Nov 30)

- A conversation's **Add a coach** (app and portal) and the portal's **New message → To** are type-to-complete pickers
  (#1502, PRs #1543, #1547).
- The Messages list waits for the tab's own change to a conversation before reading it, so a coach no longer shows as
  "Start a conversation" right after a reply (#1261, PR #1552; the portal's Inbox gets the same fix).
- On a computer, New message and the privacy line line up with the list (#1585, PR #1587).

## Related

[Resources and files](resources-and-files.md) · [Coaching calls](coaching-calls.md)
