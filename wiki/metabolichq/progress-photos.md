---
title: Progress photos
summary: Clients take front, side and back photo sets in the app; only they and their own assigned coach see them; compare, comments, reminders
updated: 2026-12-01
sources: ["#602", "PR #1558", "PR #1566", "PR #1568", "PR #1581", "PR #1588", "PR #1597", "PR #1598", "v8.121.0", "v8.122.0", "v8.124.0", "v8.125.0", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01]
---

# Progress photos

Built Nov 30 – Dec 1, 2026 (#602, closed Dec 1): the server (#602, done in PR #1558 and PR #1566), the app (PR #1568,
v8.121.0), the portal (PR #1581, v8.122.0), then more than one set a day (PR #1588, PR #1597 v8.124.0, PR #1598
v8.125.0).

## Who sees them (his rule, Nov 30)

- **Only the client and a coach assigned to them** (directly or as a coach of one of their groups). While a client
  has no assigned coach, **nobody but the client** sees them. Head coaches and the main coach never see photos of a
  client they don't coach; nor does the platform owner (#602, PR #1566).
- This is stricter than shared files, where head coaches stand in for a client with no coach (#602).
- Reassigning a client moves access at once; a link the old coach had stops working (#602).
- Never in research data, a coach's space export, or anything AI reads; no AI and no coach download (#602).

## In the app (My progress → Progress photos)

- A set is front, side and back, each with an outline and a faint copy of the last photo at that pose; camera with a
  10-second timer, or choose a photo (#602, PR #1568).
- The phone re-saves each photo as a JPEG (at most 2048 px), dropping location and other photo data; the server
  does it again (#602).
- Any number of sets a day ("Take another set"), each shown with its time when a day has more than one (his scope
  change, Dec 1; PR #1597).
- **Compare** any two sets, two from the same day too, one pose at a time: side by side, a slider, or overlaid, with
  Line up; save a comparison with a title (#602).
- A comment thread per set and per saved comparison; hide my photos from me; download as .zip (#602).
- Each set shows that day's weight and body composition from Biometrics as they are now, so a reading logged after
  the photos still shows (bug he found, PR #1588).

## In the portal (a client's Photos tab)

Shown only to the client's own coaches. Timeline, compare three ways with Line them up (saved on the photo), change in
weight, body fat and waist, comments, Save comparison (the client is notified), photos on or off for that client, and
a photo reminder every 2 or 4 weeks that comes with the check-in reminder. The header shows "Last photos: X days ago"
(#602, PR #1581; sets by id, PR #1598).

## Limits

JPG, PNG or WebP, 15 MB a photo, 30 uploads a day, 500 MB a client (apart from shared files' 1 GB). Every view is a
single-use 5-minute link. Deleted with the account and the space (#602).

## Related

[Biometrics and signals](biometrics-and-signals.md) · [Research and privacy](research-and-privacy.md) ·
[Coach portal](coach-portal.md)
