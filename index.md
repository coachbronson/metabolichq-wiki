# Index

Start here. One line per page; read the ones that bear on the task. Rules for maintaining the wiki: `CLAUDE.md`.
The wiki is a starting point: memory, conversation and sources still count. Sessions never write here: what the wiki should learn goes in
mac-app's change log, which the nightly update reads; [`inbox.md`](inbox.md) is only for Bronson's own lines.

## MetabolicHQ (the platform and app)

- [Platform and brands](wiki/metabolichq/platform-and-brands.md) — MetabolicHQ vs MPT; mission, positioning, branding
- [Architecture](wiki/metabolichq/architecture.md) — repos, Firebase projects, domains, data model, server code layout, email, services, backups (nightlyBackup into a private bucket), scheduled jobs, Claude jobs and reminders in Google Cloud, one deploy for production and staging, the staging gate
- [Versions](wiki/metabolichq/versions.md) — version scheme, majors 1.0–10.0 (out of beta Dec 4), current version, release notes (What's new, /releases), the staging gate, Releases, drift check, post-deploy watch and Roll back, feature switches, release messaging (digest, What's new card, service status)
- [Spaces and roles](wiki/metabolichq/spaces-and-roles.md) — spaces, Main / Head coach / Coach roles and Remove from team, the new-client checklist, client groups (#410, done), who can change the brand, business name and main-coach changes, client assignment, coach vs client accounts, sign-up, demo spaces
- [Partner program](wiki/metabolichq/partner-program.md) — tiers and pricing, Premium add-on, agreement, client waiver, onboarding, coach payments and packages
- [MPT memberships](wiki/metabolichq/mpt-membership.md) — $47.99/$450 plan, trial, coupons, launch targets, test accounts, Masters Collective shutdown
- [Training](wiki/metabolichq/training.md) — programs and program assignment, Deselect all (no program), a program and a one-on-one kept apart, logging, + Add exercise, session times, swaps and usual swaps, moving workouts, notifications, reports, exercise library
- [Program library import](wiki/metabolichq/program-library-import.md) — importing his 2017–2018 programming; review-before-publish
- [Program import](wiki/metabolichq/program-import.md) — any coach imports a program from the standard spreadsheet template (15 columns, `metcon_title`, `metcon_score`, `#` guide rows) or an AI assistant: review, swap to a new exercise, new draft or one person's one-on-one workouts, videos, Undo in Programs → Your program imports, /bring-your-programs
- [Nutrition](wiki/metabolichq/nutrition.md) — macro rules (fat and carbs as limits), calories opt-in, the + add sheet and food log, electrolytes, whole-food %, macro calculator, recipes
- [Biometrics and signals](wiki/metabolichq/biometrics-and-signals.md) — metrics (incl. phase angle, visceral fat), self check-ins (custom check-in per space, private notes, reminders), signals/patterns (incl. body comp signals), AI-on-device-data rule
- [Client journeys](wiki/metabolichq/client-journeys.md) — in-app milestones, re-engagement nudges and welcome back, the Getting started collection (no more Getting started emails), Space settings → Client journeys, Inbox → Milestones, the `journeys` switch
- [My Daily Focus](wiki/metabolichq/my-daily-focus.md) — the client's daily page of goals, habits and the check-in; his limits; the coach's Goals & habits tab and habit report; habit-streak achievements
- [Wearables](wiki/metabolichq/wearables.md) — sync status; Open Wearables vs managed service; Oura and Samsung decisions
- [AI assistants](wiki/metabolichq/ai-assistants.md) — coaches connect Claude/ChatGPT to MetabolicHQ (MCP server): who can, reads, confirmed and held actions, approvals, logs, limits, clause 8.9, the portal's Integrations page
- [Webhooks and API](wiki/metabolichq/webhooks-and-api.md) — coaches connect Zapier, Make, HubSpot, GoHighLevel: events, keys, limits, clause 8.10, metabolichq.app/developers; health data never leaves
- [Importing client history](wiki/metabolichq/client-history-import.md) — a returning client's signed export (client's Allow, 2-year receipts) and imports from other apps through AI assistants or Client Data Import (spreadsheet; review, swap or keep, undo, Imported tag, /bring-your-clients)
- [MPT Coach](wiki/metabolichq/mpt-coach.md) — the AI coach: access, safety, privacy, limits, model, sources
- [Coaching calls](wiki/metabolichq/coaching-calls.md) — in-app video, recording/transcripts, AI notes, group calls (recorded with consent, coaches-only notes), scheduling and calendar sync
- [Leads and discovery calls](wiki/metabolichq/leads-and-discovery-calls.md) — the portal's Leads page, leads as the coach's email list (consent, Export CSV), discovery calls with guests, the public booking link and Get in touch page
- [Messaging and community](wiki/metabolichq/messaging-and-community.md) — DMs and voice notes, multi-coach chats, community and its badges, @ and / linking, push, Deals
- [Progress photos](wiki/metabolichq/progress-photos.md) — photo sets in the app, only the client and their own assigned coach, compare, comments, reminders
- [Resources and files](wiki/metabolichq/resources-and-files.md) — resource libraries, worksheets, timed release (incl. drip for existing clients), private shared files
- [Coach portal](wiki/metabolichq/coach-portal.md) — menus (Today · Coaching · Your business), Help, Security page, Your brand, Groups, Space settings (achievements, checklist), client page and SOAP notes, the Exercises page (exercise library), You (the main coach's own training), custom reports (benchmarks), Client journeys settings, Integrations, Leads & calls, Backlog roadmap, demo data, Costs, Performance, Releases, Content (Blog, Social, Newsletter)
- [MetHQ Monitor](wiki/metabolichq/methq-monitor.md) — phone ops view: dashboards, Security, Quality (incl. Claude jobs and reminders), Service status, Releases, "Fix this" Claude menus
- [Security](wiki/metabolichq/security.md) — security events and sign-in alerts, Security page, code scanning and reviewed exceptions, Turnstile (App Check and lockout deferred), enforced CSP, Google Cloud accounts (no Editor, the account list), open work
- [Coach directory](wiki/metabolichq/coach-directory.md) — the free public directory at metabolichq.app/coaches: listings on Your brand, MPT featured, the owner's review page
- [Client add-ons](wiki/metabolichq/client-add-ons.md) — client add-on rules and ideas; planned coach add-ons (marketplace, GLP-1 companion)
- [Research and privacy](wiki/metabolichq/research-and-privacy.md) — citizen-science opt-in, privacy, data ownership
- [HIPAA](wiki/metabolichq/hipaa.md) — health-practice integration prospect; HIPAA-ready MetabolicHQ, its plan, cost research and BAA vendors
- [Help and how-to](wiki/metabolichq/help-and-howto.md) — Help page, How-to videos, What's new, status FAQ, support, review after e2e runs
- [metabolichq.app site](wiki/metabolichq/marketing-site.md) — coach landing page, stack cost calculator, sales demo at /demo, branding widget, MPT page, Compare, Privacy/Terms, releases page, prospect demo pages (deleted Dec 4; /demos/ opens /demo), "A whole program in one upload", MetHQ blog
- [MetabolicHQ content](wiki/metabolichq/methq-content.md) — messaging framework (one claim, five pillars), homepage "Replace your stack", social (founder voice, auto-publishing, weekly review), feature spotlights, the MetabolicHQ newsletter, blog rules and topic queue
- [Acquisition readiness](wiki/metabolichq/acquisition-readiness.md) — how mature MetabolicHQ looks to a buyer (#620), accepted risks (incl. Nov 22 calls), status by section, the track record, #620 closed at about 3 of 5, splitting the big files, the 2026 full functional audit (#805) and the inventory refreshed every 30 days
- [System documentation](wiki/metabolichq/system-documentation.md) — where the SSP, config, change, resource and O&M plans the detailed system design, Engineer Onboarding Guide and Incident Response Procedure live (Google Drive); last-reviewed dates
- [Roadmap and backlog](wiki/metabolichq/roadmap-and-backlog.md) — where the backlog lives, snapshot of open work, roadmap shape

## Coaching business

- [coachbronson.com](wiki/business/coachbronson-site.md) — site rebuild, its own Google Cloud project and scheduler (full split from MetabolicHQ), rebuild to-do, audience, hosting situation, forms, blog/newsletter automation
- [Offers](wiki/business/offers.md) — business priorities, offer ladder, lead magnet, 1:1 coaching
- [Content and social](wiki/business/content-and-social.md) — hub: how content runs across both brands, approvals, schedules
- [Video production](wiki/business/video-production.md) — MetHQ demo video, Artlist voices, Riverside clean-up, real app footage, YouTube via Actions
- [Coach Bronson content](wiki/business/coach-bronson-content.md) — positioning, tagline, 8 key messages, pillars, weekly social template, production rules, book breadcrumbs, blog and newsletter rules
- [Coaching methods](wiki/business/coaching-methods.md) — book concepts: fuel and function, adaptive economy, macros over calories
- [The New Essentials of Sports Nutrition](wiki/business/new-essentials-book.md) — his book (v5 draft): chapter-by-chapter summary, key numbers, open edits
- [Books and research](wiki/business/books-and-research.md) — sports nutrition book, S&C PM book, publications, client jobs

## Rules

- [Engineering rules](wiki/rules/engineering-rules.md) — plan first, branches, one area per PR, blast radius, the merge queue, the auto-code skill, follow-on work in the PR, never closing a bug that isn't fixed, testing (a wrong result is never a pass; the yearly full functional audit), type checking, naming work by its issue, opening issues with their labels, release notes, scheduled jobs, outside services, issues, priorities
- [Writing and brand rules](wiki/rules/writing-and-brand-rules.md) — no "practice", no "fuel" for food, no privacy hedges in marketing, captchas, addresses, senders
- [Programming conventions](wiki/rules/programming-conventions.md) — workout-entry conventions and swap standards

## People

- [Coach Bronson](wiki/people/coach-bronson.md) — background, businesses, how he works
- [Casey Ruff](wiki/people/casey-ruff.md) — test coach space (Boundless Body Fitness)
- [David Harper](wiki/people/david-harper.md) — premium demo client account (UFV)
- [Natalie](wiki/people/natalie.md) — MPT client; new website being built

## Other

- [Sources](sources/README.md) — where the raw material lives
- [Log](log.md) — what changed in this wiki, and open questions
