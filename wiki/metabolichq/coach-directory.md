---
title: Coach directory
summary: The free public coach directory at metabolichq.app/coaches — listings set up on Your brand, the owner's review page, MPT featured first
updated: 2026-12-01
sources: ["#570", "PR #1518", "PR #1522", "#1573", "PR #1574", "#1575", "PR #1576", "PR #1557", "v8.111.0", "v8.115.0", CHANGELOG 2026-11-30]
---

# Coach directory

The free coach marketplace (#570, closed Nov 30, 2026): where people who aren't coaches find a coach. "For
individuals" in every site menu and footer goes to **metabolichq.app/coaches** (#570, PR #1522). This is the coach
marketplace MPT was positioned ahead of (mac-app CLAUDE.md).

## His rules (Nov 30, on #570)

- Any partner coach can list. A listing **publishes as soon as it's saved**; MetabolicHQ can ask for changes or take it
  down at any time.
- Up to **2 specialties** (from a starter list in six groups, or one of their own).
- Set up in **Your brand → Coach directory**, with the directory guidelines ticked on the card (no Agreement change).
- The button: Stripe gives an automatic sign-up link; a coach on Shopify, PayPal or another processor puts in their own
  link (#570, #1573).

## The listing (Your brand → Coach directory)

- Switch, guidelines with "I agree", profile photo (cropped in the browser; the server re-checks it and strips photo
  data), description (20–300 characters, no links, emails or phone numbers), specialties, and **Where your button
  goes**: My MetabolicHQ sign-up page, My booking link (when on, see
  [Leads](leads-and-discovery-calls.md)) or My own link (#570, PR #1518; #1573, PR #1574).
- MPT's automatic button opens the MPT page's plans (`metabolichq.app/mpt#pricing`), not the app's sign-in (#1573).
- Main coach and head coaches edit; other coaches see it read only. Coach Home shows a change request, take-down or
  hidden listing (#570).
- `coachDirectoryWork` (hourly at :23 Eastern) re-checks every listing: a paused or closed space, or a dead button,
  takes it off; once a day from 7 AM the owner gets an email when listings changed (#570).

## The public page (metabolichq.app/coaches)

- Built by a Cloud Function (`coachesPage`, photos via `coachesPhoto`) so search engines see every listing. MPT is
  pinned first as **Featured**, then A to Z; a specialty filter works with or without JavaScript (#570, PR #1522).
- **No public "Report a listing"** since Nov 30 (his ask, #1575, PR #1576): the button, form and endpoint are gone.
  Reports sent before then stay on his page with Close and Reopen.

## The owner's page (Platform → Coach directory)

Every listing, newest change first: Ask for changes, Take down (with a reason the coach sees and gets by email), Put
back, and the old reports (#570).

## Privacy

Listings are removed with the space, are in the head coaches' programming export, and are never reachable by AI
assistants (#570).

## Related

[metabolichq.app site](marketing-site.md) · [Partner program](partner-program.md) · [Coach portal](coach-portal.md)
