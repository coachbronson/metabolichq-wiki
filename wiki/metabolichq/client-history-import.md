---
title: Importing client history
summary: Bringing a returning client's history back from a signed MetabolicHQ export (#634), and clients' history from other apps through AI assistants (#1564)
updated: 2026-12-01
sources: ["#634", "#1564", "#167", "#355", "#267", "PR #1591", "PR #1592", "PR #1603", "PR #1604", "PR #1605", "PR #1583", "PR #1594", "v8.126.0", "v8.128.0", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01]
---

# Importing client history

Two separate imports (his call, Nov 30): a **returning client's own MetabolicHQ export** (#634), and **history from any
other app or tracking method through a coach's AI assistant** (#1564). #167, #355 and #267 were folded into #1564 on
Nov 30 (closed not planned).

## A returning client's MetabolicHQ export (#634, closed Dec 1)

His rules (Nov 30): only exports **signed by MetabolicHQ** can be imported (older, unsigned ones are refused); the
**client always approves** in the app; a request ends after **7 days**; a No means that file can't be used for them
without a new request; receipts are kept **2 years** (#634).

- **Signed exports:** each client's file in a coach's data export is signed with the new secret `EXPORT_SIGNING_KEY`
  (Secret Manager, readable only by the functions; made by the hand-run "Export signing key" workflow). An edited file
  fails the check (#634, PR #1591, PR #1592).
- **Export receipts:** a small record kept 2 years even after the account is deleted: the space, date, a code for the
  file and a keyed hash of the email (never the email, no health data). Each export can be imported **once** (#634).
- **Coach side** (portal, v8.128.0): the client's **Import history** tab shows only when their email matches an unused
  signed export from any space; or Your data → **Import a client's history** when the email changed. Check the file
  (dry run), ask the client, see the answer (#634, PR #1605).
- **Client side** (app, v8.126.0): Home's card "Your coach wants to add your history" and the Your history page, with
  **Allow** or **No**. Nothing is written until Allow; an import adds and never overwrites (#634, PR #1603).
- Not imported: sign-in, billing, devices, MPT Coach chats, messages, call recordings, goals and habits (#634).
- The Privacy Policy (Dec 1) describes the receipts; no re-consent (#634, PR #1604).
- `importCleanup` runs daily at 4:29 AM Eastern (ends old requests, deletes leftover files and expired receipts) (#634).

## From other apps through AI assistants (#1564, open)

- **Objective data only** (his call, Nov 30): exercise results and PRs, biometric readings, check-in ratings and sleep
  hours, reported daily macro totals. Not targets, programs, notes, goals, habits, foods, messages, payments or photos
  (#1564, PR #1583).
- AI assistant tools version 7 adds `import_start`, `import_add`, `import_preview`, `import_submit`; existing clients
  only. An import is **always held for the coach's review** (never Always allow) (#1564).
- The coach's **review page** on Integrations: counts per client, exercises with no exact library match to **Swap for**
  one in the library or **Keep the name** (added to the space's own exercises, not the shared list), Reject or Import,
  then **Undo for 30 days** (#1564, PR #1594).
- Adds and never overwrites. Imported history counts toward **trends, PRs and averages, never streaks or
  achievements**, and shows "Imported · <source>" on the client's page (#1564).
- The import tools were switched on for production in PR #1594 (merged Nov 30; live once promoted from staging). #1564
  stays open.

## Related

[AI assistants](ai-assistants.md) · [Research and privacy](research-and-privacy.md) · [Coach portal](coach-portal.md)
