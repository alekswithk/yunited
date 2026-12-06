# PLAN.md — YUnited website: status & roadmap

**Purpose.** The live tracker: the repo map, what is still **open**, and what is
**planned**. This file holds *only work not yet done*. Completed work, the shipped-PR
table, and the reasoning behind past decisions live in
**[`PLAN-ARCHIVE.md`](PLAN-ARCHIVE.md)**. When a task here ships, move its entry to
the archive in the same PR — do not let this file grow a history section again.

- **What this is:** the static website for **YUnited**, the Balkan / ex-Yu student
  club at the University of St. Gallen (HSG), served at **yunited.ch**.
- **Stack:** [Astro](https://astro.build) (build-time rendering) → static files →
  **Cloudflare Workers** static assets. No database for content; per-student buddy
  signups live in **Cloudflare D1**, reached only through the Worker.
- **Deeper docs:** architecture & conventions → [`CLAUDE.md`](CLAUDE.md); using the
  admin panel → [`docs/ADMIN.md`](docs/ADMIN.md); maintaining the Worker →
  [`worker/README.md`](worker/README.md); succession → [`docs/HANDOVER.md`](docs/HANDOVER.md).

**Health at last check (2026-09-08):** `npm test` 275/275 · `npm run build` 66
pages · `npm run check` 0/0/0 · `npm run check:dist` clean · browser audit 5/5
pages with no serious/critical axe findings · `npm audit` 0 vulnerabilities.
Four dated upcoming events (*Meet & Greet*
2026-09-23, *Game Night* 2026-10-07, *Karaoke* 2026-11-12, *Christmas Dinner*
2026-12-09), so the empty-calendar warning is not firing; spring 2027 is still
thin.

---

## 1. Repository map

```
content/                 CONTENT LAYER — one JSON file per entry (board's edit surface)
  events/<id>.json          12 events (8 past, 4 upcoming); filename = the event id
  members/<role>.json       6 board members; each has an `order` (1 = lead card)
  partners/<name>.json      0 partners — empty on purpose; the logo strip on
                            /partners appears as soon as there is one
src/
  pages/[...locale]/*.astro  localized routes (index, about, events, members, exchange,
                            partners, join, contact, buddy) — rest param emits both
                            /events and /de/events; 66 pages total
  pages/[...locale]/buddy/   check-email, confirmed, pair, removed (the buddy flow)
  pages/404.astro           not-found page (not localized)
  pages/events.xml.js       RSS feed at /events.xml (build-time, non-localized)
  pages/events/[id].ics.js  one real .ics file per dated event (build-time)
  components/*.astro        EventCard, UpcomingEvent (home disclosure row + OSM
                            mini-map), EmptyUpcoming, MemberLead, MemberRow,
                            Portrait, PageToc, Header (desktop "More" disclosure), Footer
  layouts/BaseLayout.astro  single source of <head> (canonical + hreflang) + chrome + script
  i18n/                     locale registry (config.js), t()/fallback (utils.js), {en,de,
                            hr,bs,sr}.json dictionaries; en.json is the source of truth
  lib/                      build-time logic (framework-free, no Astro imports)
    content.js                loads + validates every content file (the choke point)
    schema.js                 Zod schemas = authoritative shape of the edit surface
    events.js                 upcoming/past split, date/time formatting, eventJsonLd,
                              icsCalendar, eventRssItem
    members.js                display-name / placeholder / initial helpers
    images.js                 resolveImage(): path -> optimized asset
    buddy/                    match.js (planMatches — pure, seeded), schema.js (Zod signup),
                              tokens.js (Web Crypto), emails.js (3 localised mails + Resend)
    translate/                ISOMORPHIC — imported by BOTH the CLIs and the Worker, so no
                              node: imports, no fs, no process (see CLAUDE.md)
      glossary.js               THE translation policy: protected names, pinned terms, variants
      deepl.js                  one request per string + `context`; free/pro endpoint split
      validate.js               the gate — nothing is written until it passes
      content.js                ONE answer to "does this need translating?"
      flat.js                   flat <-> nested dictionary conversion
  images/                   source images (go through sharp -> WebP at build)
  styles/global.css        one stylesheet; all design tokens in :root at the top
worker/                  SERVER LAYER — runs only on /admin/api/* and /buddy/api/*
  index.js                 routing + Access gate; dispatches admin + buddy handlers
  collections.js           THE description of the admin form (fields, slugs, carry)
  github.js                Git Data API: one atomic commit per save; injected-fetch tests
  access.js / board-access.js  Access JWT read + the board's own email allow-list
  translate.js             DeepL key (KV over secret), per-entry state, translateEntry()
  buddy.js                 /buddy/api/* (public, token-authed) + /admin/api/buddy/* (Access)
  buddy-store.js           every D1 query, behind named methods; injected-D1 tests
  migrations/0001_buddy.sql  signups, rounds, pairs
  lib.js                   slugify, coerceField, buildEntry, image paths
  *.test.js                node:test — form↔schema parity, carry, lockout rails,
                           translate-on-save, buddy handlers against a fake store
  README.md                maintainer reference — read before touching worker/
public/                    copied verbatim into dist/
  admin/                   the admin panel (first-party, no framework; form from the API)
  _headers                 CSP + cache rules; scoped /admin CSP; /_astro immutable;
                           text/calendar for /events/*.ics
scripts/check-dist.mjs     npm `check:dist`: CSP, HSTS, links, brand, Serbian-Latin,
                           /admin/media checks, translation/image warnings
scripts/check-links.mjs    weekly, non-blocking external-link report
scripts/browser-audit.mjs  scheduled screenshots, paint metrics and axe smoke test
scripts/mirror-media.mjs   npm `prebuild`: mirrors src/images -> public/images (for /admin)
scripts/translate*.mjs     npm `translate` / `translate:content`: offline DeepL fills (not in build)
.github/workflows/ci.yml   change checks + weekly browser/external-link reports;
                           `workflow_dispatch` enabled
astro.config.mjs           site, build.format:'file', sitemap, and the two settings that
                           keep the CSP inline-free (inlineStylesheets:'never', assetsInlineLimit:0)
wrangler.jsonc             Cloudflare: assets.directory=./dist, run_worker_first, the
                           ADMIN_SETTINGS KV, the BUDDY_DB D1 binding, the nightly cron
```

**Load-bearing rules** (full list in `CLAUDE.md`): pages import content only via
`lib/content.js`; JSON image paths are relative to `src/`; internal links are
extensionless; events are never marked "past" by hand; shared chrome lives once in
`BaseLayout.astro`; `src/lib/translate/` must stay isomorphic; the CSP carries no
`'unsafe-inline'` and `check:dist` enforces it; layout/motion changes need a real
browser pass at the widths their breakpoints name, in a long-label locale.

---

## 2. Open — human actions ⏳

Account / dashboard steps. The code is in place; these need a person.

- [ ] **Finish turning on the buddy system.** The code landed on `main` via
      #75–#77 and the D1 database is created and bound (`wrangler.jsonc` has a
      real `database_id`). Still to do — full recipe in
      [`worker/README.md`](worker/README.md) → "The buddy system":
  1. ~~**Apply the schema to production D1**~~ ✅ done — `npx wrangler d1 migrations apply yunited-buddy --remote` confirmed clean.
  2. ~~**Set the Resend key** and add its SPF/DKIM records for `yunited.ch`~~ ✅ done — `RESEND_API_KEY` set.
  3. **Set the Turnstile secret** to activate the signup-abuse protection: create
     a widget at Cloudflare dashboard → Turnstile → Add site (Managed mode,
     `yunited.ch`), then `npx wrangler secret put TURNSTILE_SECRET_KEY`. The
     public site key is baked into `buddy.astro` as the default (#88), so no
     Workers Build env var is needed unless it changes. Without the secret the
     widget renders but the token is never verified — a known safe fallback.
     Full recipe in `worker/README.md` → "The buddy system" → "One-time setup" step 3.
  4. Once live: decide the **round cadence** (assume term-start + one straggler
     round) and whether the optional **UniClubs member-list cross-check** is
     worth doing (export a CSV each term).

- [ ] **Add the spring-2027 events as dates are set** — 🧑 board, in `/admin`.
      Autumn 2026 now has four dated events (*Meet & Greet*, *Game Night*,
      *Karaoke*, *Christmas Dinner*), but nothing is on the calendar past
      2026-12-09. The build warns whenever no upcoming event has a date, so a
      fully empty calendar cannot go unnoticed again.

- [ ] **A standing "grab a coffee & talk" meetup** — 🧑 board; venue and cadence
      to decide. It can go up **now** as a TBA-dated event (floats to the top of
      Upcoming) so the events page has a recurring low-effort draw while the term
      is still being planned; fill the date in once the cadence is settled. Open
      questions: which café near campus takes a group without a booking, and how
      often (fortnightly/monthly is easier to sustain and promote than weekly).

- [ ] **Brand the Cloudflare Access login screen** — 🧑 human-led, dashboard-only,
      no code and no deploy. Right now a board member opening `/admin` first sees
      a generic Cloudflare sign-in page on a `cloudflareaccess.com` domain, which
      reads as phishing. Zero Trust → Reusable components → Custom pages → Access
      login page → Manage: set organization name, logo, header/footer, background.
      Logo URL: `https://yunited.ch/assets/icon-512.png` (the red "yu" tile —
      carries its own background, so it survives any background colour; `/assets/*`
      is served from `dist/` and is not immutable, so replacing it later
      propagates within a day). Background/text tokens: `--color-paper #f4ecdd`,
      `--color-red #b3202c`. Settings are account-wide (fine — this account fronts
      only YUnited). Docs:
      <https://developers.cloudflare.com/cloudflare-one/reusable-components/custom-pages/access-login-page/>

- [ ] **Turn on GitHub Actions failure notifications** for the repo/org. `main`
      can now be re-checked on demand (`workflow_dispatch` + `gh workflow run
      ci.yml`), but a failed run on `main` — e.g. a hosted-runner outage — still
      notifies nobody. This is a GitHub account setting, not a file here.

- [ ] **Issue the club's keys from a club-owned identity** (`yunited@shsg.ch`),
      not a personal account: `DEEPL_API_KEY`, `GITHUB_TOKEN`, `CF_API_TOKEN`,
      `RESEND_API_KEY` and `TURNSTILE_SECRET_KEY`. Then a handover is a password
      change instead of a re-issue. See [`docs/HANDOVER.md`](docs/HANDOVER.md).

_On demand (not a task): board members add/remove each other in the `Access` tab
at `/admin`; a change takes effect in seconds. Break-glass, if nobody can get in:
Cloudflare Zero Trust → Access → Groups → `yunited-board` (steps in
[`docs/ADMIN.md`](docs/ADMIN.md))._

---

## 3. Roadmap 🗺️

Status: `[ ]` not started · `[~]` in progress. Items tagged **🧑 human-led** carry
a design decision and must NOT be auto-implemented by the weekly agent (§6).

Almost every roadmap item is done (see [`PLAN-ARCHIVE.md`](PLAN-ARCHIVE.md) §4).
What remains:

- [~] **Partners / recruiting funnel** — 🧑 human-led *(content + feature)*.
      **Done:** the `/partners` pitch page (localized, linked from nav + footer),
      an empty `content/partners/` collection, and a logo strip that renders only
      once there is a partner — so the first real partner is an `/admin` save, not
      a code change. **Remaining:** the *recruiting funnel* half — attracting new
      student members. Needs the board to define what it is before any code (a
      join form? a mailing list? an Instagram-driven signup?). The cheapest real
      version adds a "Join / Membership" topic to the existing Formspree contact
      form plus a CTA on `/join` — no new backend, no new dependency. Prefer that
      unless the board wants something the static architecture genuinely can't do.
      The `/partners` copy and nav placement are a first pass, not board-reviewed.

---

## 4. Improvement ideas 💡

Not agreed work — the weekly agent (§6) may propose *into* this section, never
implement *from* it. Roughly ordered by impact ÷ effort.

- **Decide the "casino nights" wording in `events.heroLede`** *(S, board
  decision).* #71/#73 changed "casino nights" → "adventures"/"avanture"/"Abenteuer"
  on `/join` but not `/events`. `events.heroLede` still says "casino
  nights"/"casino večeri"/"Casino-Abende" in all five locales. Pick a word,
  update all five, mirror the #71/#73 edits.

- **Turnstile on the contact form** *(deferred deliberately, 2026-07-29).* The
  form's only spam defence is a honeypot. Left as is — a third-party script on a
  CSP this clean is not worth it until spam actually appears. Revisit if the club
  inbox fills up or Formspree's quota is exhausted. (If the buddy-signup item
  above brings Turnstile in anyway, reconsider adding it here in the same pass.)

- [ ] **Preconnect to the three cross-origin hosts the CSP allows** *(S,
  performance).* `formspree.io` (contact form), `challenges.cloudflare.com`
  (buddy Turnstile) and the Cloudflare analytics beacon are the only external
  origins any page ever calls, yet `BaseLayout.astro`'s `<head>` has no
  `rel="preconnect"` for any of them — the DNS + TLS handshake happens cold on
  first use instead of overlapping with page load. A same-origin site has
  nothing else to preconnect to, so this is the entire opportunity.

- [ ] **Surface the weekly `check:links` and `audit:browser` reports somewhere
  a board member will actually see** *(M, maintainability).* Both run only on
  the weekly schedule / `workflow_dispatch` and are report-only: a dead RSVP
  link or a new axe finding lands in the Actions tab and an artifact zip, a
  surface no board member has an account for — the exact blind spot that let
  the old translate-content GitHub Action fail silently for months (see
  CLAUDE.md's translate section). Options: open/update one pinned tracking
  issue from CI when either report finds something, or have the Worker's
  nightly cron (which already emails on translation/buddy issues) carry a
  summary. Needs a decision on where "somewhere board members look" actually
  is before implementing.

- [ ] **Serve AVIF alongside WebP for content photos** *(M, performance).*
  `resolveImage()` / the `<Image>` calls in `EventCard`, `MemberLead`,
  `MemberRow` and `Portrait` currently emit one format per source photo.
  Astro's `<Picture>` component can emit `formats={["avif", "webp"]}` from the
  same source with no JSON/schema change, and AVIF typically shaves another
  20–30% off a photo already through the WebP pipeline, with WebP staying as
  the automatic fallback for anything that doesn't support AVIF. Needs a
  browser pass (CLAUDE.md's own bar for anything touching how photos render)
  to confirm no regression in the `card-image`/`photo-settle` scroll-driven
  animation, which the four load-bearing motion rules in `global.css` warn is
  easy to break silently.

- [ ] **Dark mode via `prefers-color-scheme`** *(L, UX — needs a board/design
  decision, not just code).* The site has no dark palette at all — every color
  in `global.css`'s `:root` token block is the single cream/red identity.
  Worth proposing, not committing to: it touches every design token, every
  photo overlay and the motion rules' interaction with color, and needs the
  same hr/bs browser pass CLAUDE.md requires for any layout change — sized L
  because it's a parallel palette plus a full re-audit, not a toggle.

- [ ] **Test the populated `content/partners/` case** *(S, maintainability).*
  `src/lib/content.js` and the logo strip on `/partners` were written for an
  empty collection ("costs nothing until the board adds its first partner" —
  `content.js`), but there is no fixture partner anywhere and no test
  (`src/lib/*.test.js`) exercising the collection with one entry in it. The
  first real `/admin` save of a partner would be the first time that path
  actually renders — the same kind of gap that let the Sveltia image-path bug
  reach four real events before anyone noticed (`worker/README.md`). A single
  in-memory fixture module would catch a regression before it ships.

- [ ] **Bump `zod` past `GHSA-mrhx-c7xc-m3w5`** *(S, security — worth a human
  looking at sooner than next Monday).* `npm audit --omit=dev` currently
  reports `zod <4.6.6`,
  [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5)
  (memory exhaustion validating oversized constrained collections, high
  severity) and `fast-xml-parser <=5.12.0` (two moderate ReDoS-class
  advisories) — both new since the 2026-09-08 "0 vulnerabilities" health
  check at the top of this file, reconfirmed by this run on 2026-12-06.
  `zod` is what `src/lib/schema.js` validates every `/admin` save and every
  `content/**` build against, so an oversized submission is a realistic
  trigger, not a theoretical one. The weekly agent cannot pick this up
  itself even once eligible — `package.json`/`package-lock.json` and
  `src/lib/schema.js` are all on the never-auto-merge list — so it needs a
  human to run `npm audit fix`, `npm test`, `npm run build` and open the PR.

- [ ] **Automate dependency update & vulnerability scanning** *(S,
  maintainability/security).* There is no `.github/dependabot.yml` anywhere
  in the repo and CI never runs `npm audit` — the advisories above were only
  caught by running it by hand. Add a Dependabot config for the `npm` and
  `github-actions` ecosystems (weekly, grouped minor/patch) and an
  `npm audit --audit-level=high` step in `ci.yml`, failing the build on a new
  high/critical advisory. Both are config-only, no application code, but
  `ci.yml` and the dependency files are protected paths (§6), so this can
  never self-merge regardless of who picks it up.

- [ ] **Give the sitemap a real `lastmod` per page** *(S, SEO).* `astro.config.mjs`
  passes `sitemap({ filter: isIndexable })` with no `serialize` callback, so
  every one of the 66 URLs in `sitemap-index.xml` gets whatever timestamp
  `@astrojs/sitemap` defaults to (effectively "now", identical for all of
  them) instead of a date tied to the content that actually changed. Event
  pages have a real `date`; `/events` and the homepage can derive one from the
  nearest upcoming event; static pages (`/about`, `/join`, …) can reasonably
  omit it rather than lie. A `serialize` function in the sitemap integration
  config, fed from `src/lib/content.js`, would let crawlers tell a page that
  changed from one that didn't.

- [ ] **Mark untranslated member content with an explicit `lang` attribute**
  *(S/M, accessibility).* `content/members/` has no `i18n` block at all by
  design (CLAUDE.md: a bio is "a person describing themselves in their own
  words" and machine translation once mangled one) — so a board member's name,
  role and bio render verbatim on `/hr/about`, `/de/about`, etc. (confirmed:
  neither `MemberLead.astro` nor `MemberRow.astro` sets a `lang` override),
  inside a page whose `<html lang>` is `hr` or `de`. A screen reader then
  reads English (or whatever language the bio happens to be in) in that
  locale's voice. Wrapping each rendered bio/role in a `<span lang="…">`
  matching its actual written language (a per-member field, or a one-time
  audit if it's uniform) would fix the announcement without touching
  translation policy or the schema's `.strict()` shape. Needs a short audit
  of the 6 existing bios first to see whether one `lang` value covers all of
  them.

- [ ] **Add a reminder (`VALARM`) to generated `.ics` files** *(S, UX).*
  `icsCalendar()` in `src/lib/events.js` emits `VEVENT` with no `VALARM`
  sub-component, so a visitor who taps "add to calendar" on an `EventCard`
  gets an entry with no reminder — most calendar apps default dated events to
  "no alert". A single `BEGIN:VALARM` / `TRIGGER:-PT1H` (one hour before)
  block is a few lines in the same function and has a `src/lib/events.test.js`
  to extend; no schema or content change needed.

- [ ] **Cache the Playwright/Chromium install in the weekly CI job** *(S,
  maintainability / CI cost).* `ci.yml`'s scheduled run does
  `npx playwright-core install --with-deps chromium` from scratch every Monday
  (confirmed: no `actions/cache` step covers it — only `setup-node`'s own
  `cache: npm`). An `actions/cache` step keyed on the installed
  `playwright-core` version would skip that download+install most weeks and
  only pay for it again when the pinned version bumps.

- [ ] **Give `/events.xml` an image per event** *(S, polish).* `eventRssItem()`
  (`src/lib/events.js`) emits `title`/`pubDate`/`description`/`link` but never
  the event's photo, even though every dated event has one (`src/lib/images.js`
  resolves it for the page already). `@astrojs/rss` supports a per-item
  `enclosure` (`{ url, length, type }`); wiring the event's own image through
  would let anything consuming the feed — a Discord/Slack RSS bridge, an
  auto-poster — show a thumbnail instead of bare text. Needs the image's
  public byte length for `enclosure.length`, which `resolveImage()` doesn't
  currently expose, so check what Astro's asset pipeline makes available
  before committing to the approach.

- [ ] **The mobile nav toggle has no no-script fallback, unlike its sibling
  disclosures** *(S/M, accessibility/resilience).* `Header.astro`'s own
  comments explain why the "More" menu and the language switcher are native
  `<details>` elements rather than script-driven: it opens, closes and takes
  keyboard focus with no script and no CSP cost. The primary hamburger menu
  (`.nav-toggle` + `#main-nav`) doesn't follow that pattern — `global.css`'s
  narrow-viewport block hides `.main-nav` unconditionally below the nav
  breakpoint, and only `BaseLayout`'s client script adds `.is-open` to undo
  it on a click. If that script fails to load — a flaky connection, a CDN
  hiccup, a CSP misconfiguration caught too late — a visitor on any phone
  sees the logo and a button that does nothing, with no way to reach
  Home/About/Events/Members/Buddy. Confirmed: no `<noscript>` block and no
  CSS-only fallback anywhere in `Header.astro` or `global.css` for this one
  control. Worth a decision, not just a reflex: switching it to the same
  `<details>` primitive changes its animation and layout (it's currently an
  absolutely-positioned overlay panel, not an inline disclosure), so this
  needs a real look before coding, not a drop-in swap.

- [ ] **`audit:browser` never opens a disclosure before screenshotting or
  running axe** *(S/M, accessibility/maintainability).* `scripts/browser-audit.mjs`
  loads each target cold (`page.goto`, then `axe.run` and a full-page
  screenshot) and never clicks anything (confirmed: no `.click(` anywhere in
  the script). Three interactive disclosures ship on these very pages — the
  mobile nav, the language switcher / "More" menu, and an `UpcomingEvent`
  card's expand toggle, which reveals the OpenStreetMap `<iframe>` — and none
  of their *open* states has ever been captured by a screenshot or scanned by
  axe in CI. A contrast or focus-order bug that only exists once a card is
  expanded would pass every run clean. Add one more target per interactive
  page that clicks the toggle before capturing, reusing the existing
  axe/screenshot code path — no new dependency.

- [ ] **`audit:browser`'s axe scan discards every "moderate" finding before
  it is ever written down** *(S, accessibility).* `scripts/browser-audit.mjs`
  filters `result.violations` to `["serious", "critical"]` before pushing
  into `report.json`, so a moderate-impact finding (a borderline contrast
  ratio, a redundant or missing landmark) isn't just non-blocking — it is
  discarded in the same step that decides pass/fail and never appears in the
  artifact a human reviews afterward either. Keep the pass/fail gate exactly
  as it is (serious/critical only, per CLAUDE.md's own description of this
  script), but also record moderate findings as a separate field in
  `report.json` so a maintainer skimming the PNGs after a scheduled run has
  the fuller picture instead of nothing.

- [ ] **HTML pages have no explicit `Cache-Control` in `public/_headers`**
  *(S/M, performance).* The global `/*` block sets every security header
  (`X-Content-Type-Options`, `Strict-Transport-Security`, `Referrer-Policy`,
  `Permissions-Policy`, the CSP) but no `Cache-Control` at all (confirmed by
  reading the file), while every other path in it (`/_astro/*`, `/assets/*`,
  `/assets/fonts/*`, `/events/*.ics`, `/images/*`, `/admin/*`) states its
  caching intent explicitly, immutable or not, with a comment explaining why.
  HTML is the one response type left to whatever Cloudflare's own default
  heuristic happens to be for a static-assets Worker, which is an accident,
  not a decision. A short, explicit rule — `Cache-Control: public,
  max-age=300, must-revalidate` (five minutes: long enough to help a repeat
  visit inside one browsing session, short enough that an `/admin` save
  reaches a visitor well within one Cloudflare rebuild) — would make it a
  documented choice like everything else in this file, rather than leaving
  the one path every visitor actually requests as the one case nobody
  decided on.

- [ ] **CSP violation reporting** *(S, security/maintainability).*
  `public/_headers` sets a strict `'self'`-only CSP for both the public site
  and `/admin` but has no `report-to`/reporting endpoint (confirmed: no
  `report-to`/`report-uri` token in the file), so if a future change (or a
  misconfigured intermediary) silently breaks it in production — the exact
  failure mode CLAUDE.md warns about, "the page just silently stops working
  in a browser that enforces the header" — nobody finds out except from a
  visitor bug report. Cloudflare offers a built-in CSP-reporting endpoint;
  wiring it up would surface a real-world violation immediately instead of
  relying on someone noticing and complaining.

- [ ] **`schema.org` `Person` markup for the board on `/members`** *(S/M, SEO).*
  `src/lib/events.js`'s `eventJsonLd` and the homepage's `Organization` block
  (`src/pages/[...locale]/index.astro`) are the only structured data the site
  emits; `/members` — name, role, photo, bio per board member — has none.
  Nesting a `Person` entry per member (name, role, image) under the existing
  `Organization`'s `member` property, following the same build-time JSON-LD
  pattern already used for events, would let the board show up correctly in
  a Google knowledge panel for the club. `content/members/` stays untouched;
  this only adds a render-time mapping, same shape as `eventJsonLd`.

- [ ] **A real performance budget in CI, not just a manual report** *(M,
  performance/maintainability).* `npm run audit:browser` captures paint
  timings for five pages, but it's a scheduled/manual report with no
  pass/fail threshold — nothing stops a future change (e.g. the AVIF or
  dark-mode ideas above) from regressing LCP or CLS unnoticed, the same
  blind-spot pattern CLAUDE.md calls out for the old translate Action. A
  lightweight Lighthouse CI budgets file over the same already-audited
  pages, run in the existing CI workflow, would turn "look at the
  screenshots" into an automatic gate.

- [ ] **Run `check:links` on PRs that touch `content/**`, not only weekly**
  *(S, maintainability).* `check:links` is a non-blocking external-link
  report that currently only runs on the weekly schedule (confirmed in
  `ci.yml`), so a board member's `/admin` save that introduces a broken
  RSVP/registration URL (a typo'd Eventbrite link, a dead UniClubs page)
  isn't caught for up to a week. Triggering the same non-blocking report in
  CI whenever a PR changes `content/**` — still report-only, not a merge
  gate — would shorten that feedback loop to the PR that introduced the link
  instead of the next Monday's scheduled run.

---

## 5. Everyday commands

```bash
npm install        # once
npm run dev        # local preview at http://localhost:4321
npm test           # unit tests for src/lib + worker/ (node:test, no framework)
npm run build      # writes dist/ (runs prebuild: mirrors src/images)
npm run check      # astro check — must be 0 errors AND 0 hints
npm run check:dist # post-build: CSP-inline-free + brand spelling + Serbian-Latin
npm run check:links # external-link report (non-blocking; scheduled in CI)
npm run audit:browser # screenshots, paint metrics and axe report under artifacts/
npm run preview    # serve built dist/
npm run admin:dev  # wrangler dev — /admin + its Worker on :8787
```

"Verified" = all four of `test`, `build`, `check`, `check:dist` pass — exactly
what CI runs — and, for content/render changes, the expected text appears in the
built HTML (e.g. `grep "Meet & Greet" dist/events.html`). For layout/CSS changes,
also run `npm run audit:browser` and review its screenshots. See `CLAUDE.md`.

---

## 6. Automation 🤖

A **weekly cloud agent** ("YUnited weekly roadmap agent") runs every **Monday
09:00 Europe/Zurich** (`0 7 * * 1` UTC). Manage/disable it at
<https://claude.ai/code/routines>.

Each run it takes the **first unchecked, non-🧑 item** — from §2's human actions
it skips, so effectively from §3, then §4 — implements it on a branch, moves the
entry to [`PLAN-ARCHIVE.md`](PLAN-ARCHIVE.md), opens a PR, verifies with
`npm ci` + `test` + `build` + `check` + `check:dist`, reviews its own diff, and
**auto-merges only if CI passes and nothing is contentious**. If §3 and §4 are
both clear it switches to proposing ideas into §4 (and does not merge that PR).

**It will never auto-merge a change touching** `public/_headers`,
`public/admin/**`, `worker/**`, `.github/workflows/**`, `wrangler.jsonc`,
`astro.config.mjs`, `src/lib/schema.js`, dependency files, or any deletion/rename
under `content/` — those it leaves open for a human. It never pushes to `main`,
never weakens CI, a test, `check:dist` or the schema to go green (the fix for a
red build is the code that made it red, never the assertion), and does one item
per run.

> **Keep this file accurate.** The agent decides what to do from §3/§4, so a
> stale entry means it redoes finished work or skips real work. Completed items
> move to the archive — they do not get a `[x]` and stay here.
