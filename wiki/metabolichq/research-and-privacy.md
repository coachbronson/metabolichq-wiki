---
title: Research opt-in, privacy and data ownership
summary: Citizen-science research opt-in, privacy policy versioning, data export and ownership, retention rules
updated: 2026-12-03
sources: ["#1705", "#602", "#634", "#174", "#1564", "PR #1599", "PR #1604", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01, "#256", "#1306", "#356", "#334", "#1243", "#1238", "#1244", "#925", "#929", notes, public/js/config.js, "#319", #754, #790, #791, "#816", "#817", "#818", "#869", "#865"]
---

# Research opt-in, privacy and data ownership

## Research opt-in (citizen science)

- Goal: support research on nutrition, fitness and their effects on biometrics, health and performance.
- A separate yes/no choice with **nothing preselected** (everyone must pick), for all users including partner spaces
  (partner agreements cover it). An IRB will be used.
- MetabolicHQ doesn't do the research; it partners with researchers who do. No studies running yet (Nov 2026). The
  question itself now names MetabolicHQ (it's asked in every coach's space), not MPT; what's shared and the choice
  are unchanged, so `RESEARCH_VERSION` stays (#929).
- Worksheet answers are excluded from research releases. Doesn't apply to the [HIPAA practice integration](hipaa.md).
- The metabolichq.app citizen-science page lives in the footer menu, not the main menu.

## Privacy

- Privacy policy version is tracked (`PRIVACY_VERSION` in config.js); a meaningful change makes everyone agree again.
- Each person's log, settings and session times are private; their coach can see them.
- AI coach conversations private to the client. DM photos deleted after 72 hours. Call video deleted after
  transcription.
- **Account deletion** (Delete my account, or a coach deleting a client) also deletes the person's data on the
  wearables server. If that server doesn't answer, the deletion is kept as pending and a daily job retries it; the
  app and portal say the device data "is still being removed and will be gone within a few days" (#754, #791). A
  coach's deletion removes the client's sign-in first, so a failed try can simply be retried (#790); a client's own
  deletion keeps records-first, since they need their sign-in to retry (#754).
- Only a real "not found" from the wearables server counts as already deleted (an outage or "API key not found" no
  longer does); deleting the same person again keeps the retry count and doesn't re-send the alert (#816 item 1, #817).
- The owner's MPT Coach report in the portal shows only when, the topic, the exercise and the pain/swap/note flags,
  never what clients asked or were told (#816 item 2, #818; see [MPT Coach](mpt-coach.md)).
- The Privacy Policy and Terms live at **metabolichq.app/privacy** and **/terms** since Nov 22 (old app addresses
  redirect) and describe **MetabolicHQ**, the platform owned and run by BD Solutions LLC, where each coach runs their
  own space; MPT is named as Coach Bronson's space, and "partner coaches" became "another coach on MetabolicHQ".
  What's collected, who sees it, retention, research, payments and liability are unchanged, so `PRIVACY_VERSION`
  stays; "Last updated" is Nov 22 (#925). (Previously they described "the MPT app, run by BD Solutions LLC doing
  business as Coach Bronson".)
- The privacy policy (wording only, so `PRIVACY_VERSION` is unchanged) points to
  **Settings → Your data** (Download my data, Delete my account, Who has viewed my data) and **Settings → Privacy &
  documents**, and lists Cloudflare Turnstile (sees IP address and browser details), USDA FoodData Central and Open
  Food Facts (only the search term or barcode is sent, from the server) as service providers (#869).
- **Coaches' AI assistants** (#256): the Privacy Policy's "Your coach" item describes them, wording only, so
  `PRIVACY_VERSION` stays and nobody re-agrees (his rule, Nov 28); each read appears in the client's **Who has viewed
  my data** as the coach's AI assistant. See [AI assistants](ai-assistants.md). The policy also carries the stack cost
  calculator and newsletter wording (dated Nov 29; #1238, #1244).
- **Achievements stay private** (his rules, Nov 28; #1306): member cards (and the older workout posts in
  Community; finished workouts no longer post there since Dec 2, #1705) carry Community badges only; biometrics, nutrition, training and habit badges "stay between the client and their coach".
  Cards saved before are filtered when read (no migration).
- **Recipes and favorite foods** are the client's own: left out of the coach's data export and never shown to an AI
  assistant (#356). Voice notes (messages and check-ins) are deleted after 72 hours (#334).
- **Progress photos** (#602): only the client and their own assigned coach; never in research, exports or AI. The
  research choice's "never shared" list names them; nobody was asked to agree again (his call, Nov 30). See
  [Progress photos](progress-photos.md).
- **Privacy Policy, Dec 1** (wording only, `PRIVACY_VERSION` unchanged, no re-agree): coaches can connect their own
  tools (a CRM or Zapier), which get a client's name, email and when things happen, never health readings, check-in
  answers or notes (#174, PR #1599); and the 2-year **export receipts** (space, date, a code for the file and a keyed
  hash of the email) kept so a returning client's history can be brought back, only if they tap Allow (#634, PR
  #1604). See [Webhooks and API](webhooks-and-api.md) and [Importing client history](client-history-import.md).
- Saving a research choice in Settings › Privacy & documents no longer adds a stray PAR-Q row (#1243).
- **Trust page** at metabolichq.app/trust: privacy in brief, AI use, service providers, retention, export, backups
  (#319, #865; see [metabolichq.app site](marketing-site.md#trust-page-metabolichqapptrust-319-done-nov-20)).

## Data ownership

Coaches own their program and client data; export of client data and/or programming is always available. Each
client's file in the export is signed since Nov 30, so a returning client's history can be imported once, with their
Allow (#634). History from other apps comes in through a coach's AI assistant, held for the coach's review (#1564;
#167 folded into it). See [Importing client history](client-history-import.md). (Previously no import tool.)

## Related

[Security](security.md) · [Biometrics and signals](biometrics-and-signals.md)
