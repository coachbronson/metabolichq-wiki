---
title: metabolichq.app site and MPT page
summary: The coach landing page, MPT page for individuals, branding demo widget, sales demo pages, blog, research and trust pages
updated: 2026-12-03
sources: ["#1660", "PR #1665", "#1724", "#1715", CHANGELOG 2026-12-02, "#1650", "#1666", "#1564", "PR #1627", "PR #1687", "#570", "#643", "#174", "#1506", "#1523", "#1569", "#1575", "PR #1516", "PR #1522", "PR #1599", CHANGELOG 2026-11-30, CHANGELOG 2026-12-01, "#1140", "#1238", "#1249", "#1289", "#1332", "#1355", "#1445", "#1236", "#1280", "#1282", "#1400", "#1452", CHANGELOG 2026-11-29, "#1121", "#1182", "#1185", "#1193", "#1105", "#1109", "#1043", "#1064", "#908", "#917", "#922", "#925", "#320", "#321", notes, site/ in mac-app, CHANGELOG, "#322", "#611", "#618", "#636", "#672", "#692", "#693", "#694", "#698", "#703", "#704", "#743", "#744", "#745", "#747", #781, "#319", "#865", "#866", "#871", site/trust.html]
---

# metabolichq.app site

- Built by Claude on Firebase (in mac-app `site/`), replacing his web team's Squarespace plans.
- Audience: coaches and coaching businesses. Main button: **"Apply to become a partner"**. The app is live and coaches
  can sign up free now (it's not "prelaunch").
- Sells Basic and Premium (see [Partner program](partner-program.md)); shows real screens and what's coming.
- Pages: home, about, compare, research (citizen science, footer menu), security, trust, privacy, terms, releases,
  `/mpt`, blog, `/coaches`, `/integrations`, `/developers` (Nov 30 – Dec 1), `/bring-your-clients` and
  `/bring-your-programs` (Dec 1), `/switch` (Dec 2). `llms.txt` for AI search. The About page says 30 years in IT (his
  correction, #1724; see [Coach Bronson](../people/coach-bronson.md)).
- **Compare** (metabolichq.app/compare) has five products since Nov 22: CoachRx (OPEX Fitness) joined after
  TrueCoach, from coachrx.app and its help centre; "Not advertised" where no public mention was found (#908). The
  home page's compare call-out, FAQ and `llms.txt` name it too.
- **Privacy Policy and Terms** moved from the app host to **metabolichq.app/privacy** and **/terms** on Nov 22, with
  the site's header, menu and footer; the app's old addresses redirect (301), so app links, emails and bookmarks keep
  working. Same PR: both now describe MetabolicHQ, owned and run by BD Solutions LLC, with MPT as one coach's space
  (#925; see [Research and privacy](research-and-privacy.md#privacy)).
- **metabolichq.app/releases** (What's new): the release notes for clients and coaches, plain HTML built from the
  app's notes by `node tools/releases-page.mjs`; linked from the Trust page, sitemap and `llms.txt` (#320, #922). A
  feature behind a feature switch is left out while its switch exists (#1064).
- **metabolichq.app/security** says how to report a security problem; `/.well-known/security.txt` points to it
  (#322). A Security link is in every page's footer (CHANGELOG 2026-11-14).
- The site **enforces** its Content-Security-Policy (the first of the three sites, #693); its inline scripts are now
  files under `site/js/` (#692). See [Security](security.md#content-security-policy-550-done).
- The header's "Client sign in" is now **Coach Portal**, going to admin.metabolichq.app on every page (owner's
  request, Nov 29; CHANGELOG 2026-11-29).
- `llms.txt` has a Blog section listing every live MetHQ blog post, built at deploy like the sitemap (#1236, PR #1237).
- Competitor review (#1140, R&D, medium): HubFit's and other coaching apps' websites for content, tone and areas to
  replicate; a first HubFit pricing and feature comparison was made Nov 27.
- Competitor figures on Compare and the calculator were rebuilt from each vendor's own pricing page at monthly
  billing, read Nov 28 through the hand-run **Competitor prices** workflow, which reads Everfit, Trainerize, TrueCoach
  and CoachRx's pricing pages and reports match / differs / couldn't read (#1332, PR #1349; #1355). Compare has a
  callout to the stack cost calculator under the price table (#1445, PR #1446); owner's ask: calculator callouts
  follow the homepage teaser's wording and style.
- **For individuals** in every menu and footer goes to the coach directory, **metabolichq.app/coaches** (MPT featured
  first; no public Report a listing since Nov 30, #1575); the home page's "Not a coach?" strip is about the coach
  directory only, not MPT (his call, Dec 1: it's for the marketplace; #1660);
  a new FAQ "Can clients find me through MetabolicHQ?" (#570, PR #1522). See [Coach directory](coach-directory.md).
- **metabolichq.app/integrations** (#1506, PR #1516; his rules Nov 30: its own page plus a short Trust link, coaches
  only, only what works today): AI assistants, Google Calendar, Stripe, and since Dec 1 **Webhooks and API** (Zapier,
  Make, HubSpot, GoHighLevel). Trust has an "Apps a coach connects" section; an Integrations link is in every footer.
  Wearables (Oura) are left off (#1506).
- **metabolichq.app/developers**: the public API docs, with the OpenAPI spec at /openapi.json and the API at
  /api/v1; a Developers link in every footer. Compare's Zapier row is Included ("Webhooks and API") and its MCP server
  row Included (#174, PR #1599; #1506). See [Webhooks and API](webhooks-and-api.md). Its footer has Contact like every
  page (#174, PR #1687).
- **Switching guides** (Dec 1), linked from /integrations and the portal Help: **metabolichq.app/bring-your-clients**
  (bring clients' history over with an AI assistant or Client Data Import; #1564, #1666; see
  [Importing client history](client-history-import.md)) and **metabolichq.app/bring-your-programs** (the program
  template column by column, a static download at /program-template.csv, and a ready-made AI prompt with Copy;
  #1650; see [Program import](program-import.md)). Neither names a competitor.
- **Switching to MetabolicHQ** at **metabolichq.app/switch** (his ask, Dec 1–2: coaches' biggest pain is being unable
  to leave a platform; #1660, PR #1665): the five tools (AI-assisted client import, manual history import, program
  import, MCP, API and webhooks), a move in five steps, and as the closing point "we'll never hold your data hostage".
  His claim: "the only coaching platform we know of that gives you all of it, and lets you do it yourself". No Stripe,
  Calendar or custom reports on it (his Dec 2 correction). Linked from Home's one "Switching apps?" section, Compare,
  every Resources menu and footer, and the coach directory page.
- **Screenshots** (#1660, PR #1665, Dec 2): 19 new ones from the sales demo's build in four made-up brands he picked
  (Sunset Wellness, Evergreen Health, Kindred Coaching, Northline Performance), and MPT's own look on the MPT page,
  retaken with `tools/site-shots.mjs`. Progress-photo shots use generated photos of a made-up woman (his ask, Dec 1).
  Home shows 6 phones and a portal gallery, more feature cards (goals and achievements, "Connect your tools"), a new
  FAQ on bringing clients over, and Group programs is off "Where MetabolicHQ is going" (it's live). Compare's
  Resources row is Included.
- **Marketing copy** (his rules, Dec 1): benefits only; no permission, approval or "what leaves MetabolicHQ" lines
  (those belong in agreements and documents). /integrations shows "What coaches ask it" and "What coaches automate"
  instead; /bring-your-clients lost its "Your clients' data" section (his Dec 1 call replaced his Nov 30 rule) (#1660).
- **Lead pages** (#643): each coach's Get in touch page (/contact/{space}), booking link (/book/{name}) and a lead's
  call (/call/{key}), in the coach's colours, out of search; two columns on a computer (#1569). Get in touch and
  booking ask for email consent with an unticked box (#1715). See
  [Leads and discovery calls](leads-and-discovery-calls.md).
- The home page's "What's next" card is "Device connections" (Coming soon), naming no device, and says clients add
  readings by hand until then (his call, Nov 30; #1523). (Previously "Wearable and health app sync", naming Oura.)
- Website messaging comes first in the messaging plan: a "Replace your stack" home section (see
  [Content and social](../business/content-and-social.md)).

## Stack cost calculator (#1238, done Nov 28)

- **metabolichq.app/stack-cost**: a public calculator of what a coach's apps, payment fees and hours cost each month
  next to MetabolicHQ at their client count (hours big, dollars small; Connected / Patchwork / Scattered rating;
  where client data lives), with an optional emailed breakdown (first name, email, captcha loaded only when the form
  comes near). Homepage teaser: "Your client data lives in 6 places. See it in one." (#1238, PR #1271).
- Sign-ups get a 5-email series he approved (days 2, 5, 9, 13, 17; one pillar each, ending "Start free"), sent
  hourly from the MetabolicHQ sender with one-click unsubscribe and the postal footer; then the MetabolicHQ newsletter
  (#1238, PR #1285; #1244). Unsubscribe deletes name and answers and keeps the address on a do-not-email list; the
  link is metabolichq.app/unsubscribe (#1289, PR #1330).
- The owner sees sign-ups on the portal's Platform → Calculator leads (called Leads until Nov 30, #643); the Monday social review reports the week's uses and
  sign-ups (#1238, PR #1279). Privacy Policy and Trust carry the calculator and newsletter wording (dated Nov 29).

## Sales demo at metabolichq.app/demo (#1249)

- The real client app and coach portal side by side in the visitor's browser, on made-up data: the partner space
  Summit Strength Coaching, coach Jordan Reyes, 10 clients with 12 weeks of history (his calls, Nov 28, on #1249;
  live Nov 28 by his call, PR #1258). No back end: every server call has a demo answer; video calls and barcode
  scanning are simulated (no camera or microphone); MPT Coach answers are canned and checkout is a mock (no Stripe).
  A visitor's changes stay in their own browser for 7 days, with Reset demo. Noindex, not in the sitemap.
- **Guided tours ▾** (PR #1273): a coaching day, nutrition and barcode scanning, training, calls, messaging and
  community, biometrics and signals, files and resources, programming a group, onboarding a new client (Do it for me).
- The demo data downloads once for both frames (8.1 MB, #1282); it works at /demo without the slash (#1400). A
  by-hand **Demo in Safari** workflow checks it in WebKit on a desktop and an iPhone 13; its first runs found and
  fixed the barcode scan in Safari (#1280, PRs #1371 and #1380). A physical iPhone is still untested.

## Demo video on the homepage (#636)

- **See it in 2½ minutes** section right under the hero plays "A coaching day on MetabolicHQ" (2:36). Bronson narrates
  a coaching day over the real app and portal, filmed from the how-to demo spaces (no real client data). Subtitles
  are burned in, so it works muted. Hero button **▶ Watch the demo (2½ min)** scrolls down and starts it.
- Self-hosted at `/video/methq-demo.mp4` (no YouTube); nothing plays until clicked. Since Nov 26 the file isn't in
  the repo: it's on mac-app's private `site-media` GitHub Release and the deploy fetches and checks it; the address is
  unchanged (#1105, #1109; see [Architecture](architecture.md)). Structured data has a VideoObject;
  `llms.txt` links it (CHANGELOG 2026-11-15). How it was made: [Video production](../business/video-production.md).

## Branding demo widget

Potential partners enter their website; it pulls logo and colors; they approve or enter their own. Sample screens are
built on the site (not the real app). The approved brand carries into partner sign-up/space setup. Has a captcha.
The sample screen shows the brand "on MetabolicHQ" (#707). SVG logos found on a coach's site load again under the
enforced policy (#704).

## Sales demo pages

- One-prospect concept pages live under `site/demos/<name>/` on metabolichq.app. They're a visual, content-only sales
  tool: their buttons and forms don't need to work (owner, Nov 17), so the coverage index leaves them out.
- **Every screen must show the app as it works today**; anything planned is marked "Coming" (owner, Nov 19; #781).
  So the pages show no coach tip (Home's daily quote was removed from the app Nov 29, #1434), no lesson progress or worksheet due dates (items open "on day
  15" and so on, as timed release works), and call notes the AI drafts and the coach publishes (#781). A site test
  keeps each one noindex, out of the sitemap and free of links to Coach Bronson's sites (#694, CHANGELOG 2026-11-17).
- **metabolichq.app/demos/kiltz/**: Kiltz Health (moved from coachbronson-site's `/kiltz-preview`, #694,
  coachbronson-site #38).
- **metabolichq.app/demos/ovadia/**: Ovadia Heart Health, built on the Kiltz layout: the member app in their
  branding, a care-team view with clinic, I Fix Hearts wellness and employer groups in one space, and a mock sign-up
  page. Colors and the "OH" mark are placeholders (#698). Since #781: no group breathwork session (group calls aren't
  in the app); the care-team view, employer groups and per-group feeds are marked Coming (client groups, #410).
- **metabolichq.app/demos/cci/**: Carnivore Coach International. Each CCI graduate runs their own branded coaching
  business on MetabolicHQ with a CCI starter kit inside: the graduate's client app (carnivore food diary, transition
  lessons opening week by week, biometrics, waiver and readiness questions, packages and payments, calls and notes),
  their getting-started checklist and the pricing ladder from free. The "CCI Certified" coach directory, sales pages
  and referral share are marked Coming (#743, CHANGELOG 2026-11-18). In CCI's black (#2D2B2A, owner's call) and white
  with CCI's logo, supplied by the owner (#744, #745). No lab-tracking claims: lab results only reach a coach as a
  shared file, so the screen shows Biometrics (#744). It shows the real standard waiver and says coach-written
  waivers are coming (#746, #747). Since #781: no coach card or CCI Certified badge on Home (neither exists yet); the
  packages screen is the real **Choose a package** (What's included, **Continue to payment** to Stripe's checkout);
  the getting-started checklist is marked as example steps.
- Dec 1 sync: the pages show the client tab bar, the Nutrition screen and the My Daily Focus card; Ovadia's groups and
  CCI's coach directory now show as live (#1452, PR #1627). Waiting on him: Ovadia's "reports for their HR team come
  next", CCI's "Your sales page — Coming" (Leads now gives coaches a Get in touch page and booking link), and whether
  a CCI badge is planned (see the log's Open questions).
- The daily help-review Claude job keeps these pages in step with the app (#1452; see
  [Help and how-to](help-and-howto.md)).
- Partners show "on MetabolicHQ" / "Provided by MetabolicHQ", not on MPT (#703). Prospects:
  [Partner program](partner-program.md#ideas-parked-or-later).

## MPT page (for individuals)

- MPT is promoted as an all-in-one training, nutrition and lifestyle tracker for individuals, with call-outs on the HQ
  site. Membership only (no one-on-one coaching offered there).
- MPT's page is **metabolichq.app/mpt**. The "For individuals", "MPT for individuals", "Explore MPT →" and "Join MPT
  as an individual →" links on the home, About, Compare, Research and Security pages and in the blog open it in the
  same tab; nothing on metabolichq.app links to Coach Bronson's own site (#672, CHANGELOG 2026-11-17). (Previously the
  links went to coachbronson.web.app/mpt/ through the repo variable `COACHBRONSON_URL`, #611; that swap step is gone.)
- MPT is one coach space like any other, ahead of the coach marketplace (mac-app CLAUDE.md, Nov 16); the marketplace
  is the coach directory at metabolichq.app/coaches since Nov 30 (#570).
- The site end-to-end journey checks these links and that none points at coachbronson.web.app (#672).
- Footer carries the "Provided by MetabolicHQ" badge (previously "Hosted by", #618; coachbronson-site #28).

## Trust page (metabolichq.app/trust, #319, done Nov 20)

- Plain-words page on how MetabolicHQ handles data: what's collected and who sees it, where AI is used (MPT Coach on
  Gemini through Vertex AI, private to the client; AI-drafted call notes the coach checks; device readings never fed
  raw to AI), the service providers that receive personal data (the privacy policy's list, plus Cloudflare Turnstile,
  USDA FoodData Central and Open Food Facts), how long things are kept, data export, backups, the research choice and
  the partner agreement in brief (#865, #871, `site/trust.html`).
- The site's Trust, Research and MPT pages and `llms.txt` point to **Settings → Privacy & documents** for the research
  choice (previously Profile → Documents; #871).
- Linked from the app's Help (see [Help and how-to](help-and-howto.md)) (#872).
- Shows the owner's service status banner when it's set for every space, and keeps the Better Stack status link (his
  decision, Nov 25; #1024, #1043).
- What's left (#866, closed Nov 20 at the owner's request): the owner handles the legal review himself; the HIPAA line
  waits for #381 (the site test blocks any HIPAA wording on the page until then). An accessibility statement and a
  link from sign-up weren't carried anywhere (#866).
- Linked from it since Nov 22: the status page (an "Is everything working?" line and a Better Stack row in the
  providers table, #321, #917) and the release notes ("What changed lately", #922).

## MetHQ blog (metabolichq.app/blog)

Prepopulated with launch posts, each reviewed and approved before posting; a different cover photo for each article
whenever possible. Drive photos are coaching-oriented, so combine them with text/graphics for a tech web-app feel.

## Open (found by the audit, #805)

- (Fixed: the home page's captcha now loads only when the form comes near; the page is 0.5 MB instead of 3.2 MB,
  #1185, PR #1331.)
- No page-speed targets are written down, so nothing can be judged slow or fine (#1182, needs his decision).
- metabolichq.app still links to coachbronson.com (About page, structured data): does the self-contained rule cover
  it? (#1193, needs his decision).

## Later

Search Console/Bing verification (#265). (Release notes and the status page shipped Nov 22, #320, #321.)

## Related

[Content and social](../business/content-and-social.md) · [Platform and brands](platform-and-brands.md)
