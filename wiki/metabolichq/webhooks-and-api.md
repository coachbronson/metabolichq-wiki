---
title: Webhooks and API
summary: Coaches connect Zapier, Make, HubSpot or GoHighLevel through webhooks and API keys; health data never leaves; docs at metabolichq.app/developers
updated: 2026-12-03
sources: ["#1715", "PR #1717", "PR #1719", CHANGELOG 2026-12-02, "#174", "PR #1577", "PR #1590", "PR #1599", "PR #1607", "PR #1610", "v8.123.0", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01]
---

# Webhooks and API

Integrations for coach spaces (#174, closed Dec 1, 2026): the server (#174, done in PR #1577), the portal (PR #1590,
v8.123.0), the docs and public address (PR #1599) and the staging check (PR #1607, PR #1610).

## His rules (Nov 30)

- **Health data never leaves.** Events and the API carry names, emails, dates and what happened, never weights,
  readings, check-in answers or notes. One allow-list builds every payload, and a test fails if a health field gets in
  (#174).
- Every plan, MPT too. Managed by the **main coach or a head coach**.
- No MetabolicHQ Zapier app: Zapier, Make, HubSpot and GoHighLevel connect through their own built-in webhook steps
  (#174 "How this was resolved").

## What it does

- **Events:** client.joined, client.paused, client.checkin_submitted (the day only), client.workout_logged (the day and
  workout name), payment.succeeded, call.booked, lead.created, and since Dec 2 **lead.updated** (sent only when a lead's email list
  status changes; eight events). Lead events carry the lead's email list status and how they agreed, never who
  recorded it (#1715, PR #1717). Check-ins, workouts and joins are picked up by a job
  every 5 minutes, so they can arrive up to 5 minutes late (#174).
- **Webhooks:** https only, never private or internal addresses; each delivery signed (HMAC-SHA256); retried for about
  24 hours; **20 failures in a row pause it**, with a line on Coach Home and one email to the main coach (#174).
- **API keys** (`mhq_sk_…`): shown once, stored only as a fingerprint; a key stops working when its maker is no longer
  the main coach or a head coach. 10 keys and 10 webhooks a space (#174).
- **The API** (`metabolichq.app/api/v1`): me, find a client by email, invite, add a lead, add a coaching note (tagged
  "API: <key name>"), send a message (3 per client and 200 per space a day). 60 calls a minute, 5,000 a day (#174).
- **`GET /v1/leads`** (Dec 2): every lead in the space, oldest first, up to 200 a page, with `subscribed` and `since`
  filters; each lead's stage, source, email list status and how/when they agreed. Never notes, call notes, what they
  sent, who recorded the consent or invite links (#1715, PR #1719). See
  [Leads and discovery calls](leads-and-discovery-calls.md#leads-are-the-coachs-email-list-1715-dec-2).
- **Records:** every key use and delivery in the space's integration log (never what was sent), kept 30 days; the space
  export has `integrations.json` for head coaches (#174).

## Where

- Portal → Integrations → **Webhooks and API** (between AI assistants and Other connections) (#174, PR #1590).
- Public docs at **metabolichq.app/developers**, with the OpenAPI 3.1 spec at metabolichq.app/openapi.json and recipes
  for Zapier, Make, HubSpot and GoHighLevel; a Developers link in every site footer (#174, PR #1599).
- **Agreement:** clause **8.10 "Your integrations"**, added in agreement version 2026-11-30.1 (now 2026-12-02.1, #1715); agreed once the first time a key or
  webhook is made; nobody re-signs (#174, PR #1577).
- **Privacy Policy** (Dec 1): "Your coach can also connect their own tools, such as a CRM or Zapier, which receive your
  name, email address and when things happen … but never your health readings, check-in answers or notes." Version
  unchanged, no re-agree (#174, PR #1599).
- **Checked by** Actions → **Webhooks and API check** (staging end to end, or a read-only production probe of
  metabolichq.app/api/v1). "Integrations check" is the audit's separate check of outside services (#174, PR #1610).

## Related

[AI assistants](ai-assistants.md) · [Coach portal](coach-portal.md) · [Partner program](partner-program.md) ·
[Leads and discovery calls](leads-and-discovery-calls.md)
