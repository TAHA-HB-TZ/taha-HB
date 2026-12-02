# Investigation Report 1 — Adelaide Thunderbirds

**Target:** https://adelaidethunderbirds.com.au/
**Type:** Single elite club (Suncorp Super Netball), operating under a state Member Organisation (Netball SA)
**Investigated:** 30 November 2026, anonymous public HTTP only

---

## 1. Executive summary

The Thunderbirds site is a **brand-and-news website for one professional club**, not a management platform. Its information architecture is shallow, editorial content dominates, and essentially all transactional capability (membership purchase, seat redemption, merchandise, email capture) is delegated to external providers. Sporting data appears only as a lightweight fixture list and a static squad roster.

Three things are worth stealing, and three are worth avoiding.

**Worth adopting:** the discipline of a small, legible main navigation; player records modelled with real attributes (name, photo, court positions, profile page) rather than a name in a paragraph; and the clear separation of "club content" from "league data".

**Worth avoiding:** delegating core supporter identity to three unrelated vendors; a fixture module with no results, no ladder, no match detail and no statistics; and a roster with no historical or season dimension.

---

## 2. Observed information architecture

### 2.1 Primary navigation **[OBSERVED]**

Reconstructed from the rendered main menu:

```
Main navigation
├── Our Team
│   ├── Adelaide Thunderbirds Team      /team
│   └── Adelaide Thunderbirds Coaching Staff
│   └── Stats                            /stats
├── About
│   ├── History                          /history
│   └── Contact Us                       /contact
├── News                                 /news
├── Corporate
│   ├── Partners                         /partners
│   ├── Corporate Hospitality
│   └── Player Sponsorship
├── Fixture                              /fixture
├── Membership                           → am.ticketmaster.com/adelaidethunderbirds/
├── Events                               /event/*
└── Shop                                 → valoursport.com.au
```

Footer: repeat of the main links, a "Super Netball" logo linking out to the league, membership terms, stadium conditions of entry, and the privacy policy and terms of use — the latter two hosted on **netball.com.au**, not on the club domain **[OBSERVED]**. A partner logo wall (principal partner, principal charity partner, major, apparel, media, corporate, school, high-performance and supply partners, plus individually sponsored players) sits above the acknowledgement-of-country statement.

### 2.2 Published page types **[OBSERVED — from sitemap enumeration]**

The sitemap contains approximately 1,150 URLs. Distribution of top-level path segments:

| Page type | URL pattern | Volume |
|---|---|---|
| News article | `/news/{slug}`, plus legacy root-level `/{slug}` | ~413 + ~200 legacy |
| Match centre | `/matchcentre/{home}-vs-{away}-{dd-mmm-yyyy}` | ~366 |
| Legacy match centre | `/matchcenter/...` (US spelling) | ~204 |
| Player profile | `/player/{slug}` | ~61 |
| Event | `/event/{slug}` | ~55 |
| Static/section pages | `/team`, `/fixture`, `/history`, `/stats`, `/partners`, `/contact` | ~10 |

Two observations matter here:

1. **Two parallel URL generations exist** (`matchcentre`/`matchcenter`, `/news/{slug}`/root `/{slug}`). This is the fingerprint of a content migration that preserved old URLs by adding new ones rather than redirecting. **[INFERRED]** It is a reminder that news and match URLs must be treated as permanent identifiers with a redirect strategy from day one.
2. **Match centre pages exist but are effectively empty in extraction.** They are generated for roughly 570 fixtures across seasons, but the visible page content is minimal. **[OBSERVED]** The home fixture page itself renders the headings "upcoming" and "results" and then, in extracted text, no fixture rows at all — the list is client-side or lazily loaded.

### 2.3 Search and discovery **[OBSERVED / INFERRED]**

- No site search control appears in the extracted navigation or footer. **[OBSERVED absence — not proof of absence; a search field could be present in an unrendered region.]**
- Discovery is by **taxonomy category** and **reverse-chronological pagination**: `/news?page=N`, `/news/category/team-news`, with category terms visible in the cache metadata. **[OBSERVED]**
- There is no player search, no fixture filter beyond an "upcoming/results" tab pair, and no season selector. **[OBSERVED]**

---

## 3. Reusable components and design system **[INFERRED from rendered markup]**

| Component | Evidence | Notes |
|---|---|---|
| Hero / promotional carousel | Homepage opens with a rotating promotion ("2027 memberships on sale", award story, fixture reveal) | Message, image, CTA label, CTA URL |
| News card | Date, headline, category | Used in homepage grid, category listing, archive |
| Player card | "Photo of {name}", name, positions (`WD, C`, `GA, GS`, `GK, GD`) | Links to a profile page |
| Partner logo tile | Tier group → logos, each with outbound URL and `alt` text | Tier is a first-class attribute |
| Fixture tab set | `upcoming` / `results` | No round filter |
| External CTA tile | "Become a Member", "Subscribe Now", "Buy Now" | Every one points off-domain |
| Contact form | Name, email, message (required) | Enquiry routing is by email address, not by system |
| Cookie/consent notice | Present | — |

The visual system is a custom Drupal theme (`netball_theme`) with SVG sprite icons (`svgxuse.min.js`), a small number of aggregated JavaScript bundles and a Google Tag Manager container **[OBSERVED]**. The theme is shared across the club and the national body — the same theme machine name and the same SVG sprite appear on netball.com.au **[OBSERVED]**. This is a **multi-site theme distribution model**, not two independent builds.

---

## 4. Data model implied by the interfaces

These are the records the public UI *requires*. They are not a claim about the backend schema.

```
Club            1 ─── * Team (season)           e.g. 2027 squad, Futures squad
Team            1 ─── * PlayerRegistration      contracted 10, training partners, 11th player
Player          1 ─── * PlayerProfile           name, photo, positions[], height, date of birth, bio
                1 ─── * PlayerSeason           (implied by "Adelaide Thunderbirds 2027 Team")
Match           1 ─── 1 MatchResult            home/away score, outcome
Match           * ─── 1 Round ─── 1 Season ─── 1 Competition (Super Netball)
Match           * ─── 1 Venue                  e.g. Adelaide Entertainment Centre
NewsArticle     * ─── 1 Category, * ─── Tag, 1 ─── HeroImage, 1 ─── Author
Partner         * ─── 1 PartnerTier,        optional * ─── Player (player sponsorship)
Event           1 ─── 1 DateRange, 1 ─── Venue (events are separate from matches)
```

Evidence for the squad-composition model is unusually good: news reporting describes a "contracted 10", "training partners", an "11th player" elevation and a "replacement player" **[OBSERVED in club news headlines]**. That is a league rule about roster composition expressed in editorial copy rather than in structured data — a gap TAHA must not reproduce. Roster status belongs in the database as an enumerated attribute, not in a headline.

---

## 5. Front-end behaviour and responsiveness

- **Rendering:** server-rendered HTML, ~62 KB for the homepage, with Drupal's internal page cache reporting `HIT` and a public cache TTL of 900 seconds **[OBSERVED]**. Content is delivered by CDN (CloudFront for the club domain; Fastly in front of the national domain), with Drupal's dynamic cache miss on first render **[OBSERVED]**.
- **Responsiveness:** a hamburger "Main Menu / Close" control and separate mobile menu markup are present, so the theme is responsive by design **[OBSERVED]**. Breakpoint behaviour has not been visually verified — no browser rendering was performed in this investigation.
- **Interactivity:** light. Tabs, carousels and accordions; no authenticated experience on the public domain **[OBSERVED]**.
- **Explicit browser-support notice:** the site opens with a banner stating it is not compatible with Internet Explorer and recommending current Chrome, Firefox, Edge or Safari **[OBSERVED]**. For TAHA this is relevant: a hard browser floor is a support decision, and should be documented rather than delivered as an apology banner.

---

## 6. Supporter journeys and their owners **[OBSERVED]**

| Journey | Where it actually happens | Consequence |
|---|---|---|
| Buy a membership | `am.ticketmaster.com/adelaidethunderbirds/` | Club does not own identity, entitlements or renewal data |
| Redeem a member seat | Ticketek, using per-membership codes | Club cannot resolve entitlement without the ticketing provider |
| Join the waitlist | `$25` deposit per membership, credited at checkout | Commercial workflow exists only in vendor tooling |
| Subscribe to email | `adelaidethunderbirds.tbits.me/tb_app/540552` | Marketing list is a separate vendor |
| Buy merchandise | `valoursport.com.au` | Fulfilment and catalogue entirely external |
| Read news / view squad | Club site (Drupal) | The only content the club truly owns |
| View fixture | Club site, minimal | No results, ladder or match detail |

This is the single most important lesson in the report. A club can outsource ticketing and still function. A **national federation cannot outsource registration, eligibility, competition management and results** without losing the authoritative record of its own sport. For TAHA the correct boundary is: own the sporting and membership core; integrate outward for payment, messaging and broadcast.

---

## 7. Accessibility and performance observations

**Observed:**
- Semantic headings are present on listing pages; news items are marked up with heading levels.
- Partner logos carry `alt` text and the tier is expressed as a heading group, not only as visual position.
- Images are served from a managed file path with responsive derivatives implied by Drupal's image styles **[INFERRED]**.
- Above-the-fold JS is small; the page works without heavy client-side frameworks.
- `x-content-type-options: nosniff` and `x-frame-options: SAMEORIGIN` are set; `access-control-allow-origin: *` is also set, which is broad for an editorial site **[OBSERVED]**.

**Not verified:** colour contrast, keyboard traversal, focus management, screen-reader announcement of the carousel, formal WCAG 2.2 conformance, Lighthouse or Core Web Vitals figures. No audit was run, and none of the above should be reported as compliance.

**Performance pattern worth adopting:** server-rendered pages, CDN caching in the 15-minute range, a small JS payload and aggregated CSS/JS. For a Tanzanian audience on mobile data this is far more relevant than the reference site's media weight.

---

## 8. Business logic evidenced by the club's own published material

1. **League membership with a private operator.** The club competes in Super Netball; the league brand is a separate logo and links out to netball.com.au. **[OBSERVED]** The club is not the competition authority — a distinction TAHA must preserve between *organiser* and *participant*.
2. **Membership products are tiered by game count and household composition** (1-game, 3-game, family; per-person deposits). **[OBSERVED via membership FAQ]**
3. **Seat allocation is delegated to the venue ticketing system** with member-specific unlock codes, and the club publishes step-by-step instructions for it. **[OBSERVED]**
4. **Roster composition is rule-bound** (contracted squad, training partners, 11th player, replacement player), governed by the league, not the club. **[OBSERVED in editorial]**
5. **Player sponsorship is sold per player**, and sponsors are published by name. **[OBSERVED]**
6. **Governance contact routing** runs through the state association (`@netballsa.asn.au` addresses, Netball SA stadium conditions). The elite club is administratively a unit of the state body. **[OBSERVED]**

---

## 9. What is *not* observable

Stated explicitly so that no one later mistakes silence for absence:

- No public API, JSON endpoint or feed was visible on the club domain.
- No registration, eligibility, transfer or disciplinary functionality exists on the public site.
- No ticketing inventory, pricing or availability data is exposed except through the vendor.
- No statistics beyond a `/stats` page whose content did not render as structured data in extraction.
- Backend topology, database, hosting region and internal service boundaries are **not** observable. The header `x-platform-*` fields and the Drupal generator identify the platform family, nothing more.

---

## 10. Recommendations carried forward to TAHA

| # | Recommendation | Why |
|---|---|---|
| T1 | Model **players with attributes** (positions, physical data, profile media) and a **season-scoped roster record**, not a page of paragraphs | The reference site proves the demand but stores the rule in prose |
| T2 | Give every news article and every match a **stable, permanent URL** with redirects on change | The dual `matchcentre`/`matchcenter` and root-vs-`/news` duplication is technical debt created by migration |
| T3 | Treat **club ≠ competition** and **participant ≠ organiser** as hard boundaries in the domain model | Prevents a club admin from editing league results |
| T4 | Keep the public site **server-rendered and light**; make fixtures and match pages data-driven | The reference's fixture page is the weakest part of an otherwise competent site |
| T5 | Publish **partner inventory as structured data** (tier, logo, URL) so sponsorship is manageable | The reference does this well and it is cheap to copy conceptually |
| T6 | Decide **one identity for supporters** rather than three vendor silos | Membership, email and shop are three unrelated accounts today |
| T7 | Do **not** treat delegated ticketing as a model for registration | A federation that outsources eligibility loses its own record |

---

## Appendix A — Evidence re-validation (30 November 2026)

The review asked that reference-site claims be validated rather than restated. The claims in this report were re-tested against live responses. Results:

| Claim | Test | Result |
|---|---|---|
| The site runs Drupal 11 | Response headers and meta generator | Confirmed: `x-generator: Drupal 11`, `<meta name="Generator" content="Drupal 11">` |
| It is hosted on Platform.sh | Response headers | Confirmed: `x-platform-cache`, `x-platform-cluster`, `x-platform-processor`, `x-platform-router` |
| It is served through CloudFront | Response headers | Confirmed: `via: 1.1 …cloudfront.net (CloudFront)`, `x-cache: Miss from cloudfront` |
| It runs the same platform as the national site | Compare `x-platform-cluster` with `netball.com.au` | **Confirmed and stronger than previously stated:** both return the identical cluster id `mcqtciebyvd6m-master-7rqtwti` and the same `x-platform-processor`/`x-platform-router` values, i.e. one Platform.sh project serving both brands. The national site sits behind Cloudflare, the club site behind CloudFront. |
| Membership is handled by Ticketmaster | Outbound links on the homepage | Confirmed: six links to `am.ticketmaster.com` |
| Merchandise is handled by an external store | Outbound links | Confirmed: `www.valoursport.com.au` |
| Email marketing runs on a separate vendor | Outbound links | Confirmed: `adelaidethunderbirds.tbits.me` |
| The site consumes a national data API | Markup inspection | **Confirmed:** the homepage carries `data-api-endpoint="https://api.netball.com.au/v1/"` — the same value as `netball.com.au` (doc 02 §3.4) |

### A.1 The consequential new finding

The club site does **not** own its fixture or statistic data. Its widgets point at the national API, the same one the federation site uses, on the same Platform.sh cluster.

Three readings follow, and only the first is observation:

1. **[OBSERVED]** One API and one Drupal distribution serve multiple branded front ends — a federation site and a club site — from a single platform project.
2. **[INFERRED]** The club site therefore cannot publish a fixture the national system does not know about. Editorial independence and data ownership are different things, and the club has only the first.
3. **[RECOMMENDED for TAHA]** This is the strongest available argument for ADR-002 and ADR-003 together: a versioned public read API is what allows a club or regional site to exist at all without a second source of truth. TAHA should expect clubs to ask for exactly this, and the answer should be "point at the national API", not "here is a CMS".

### A.2 What this appendix does not claim

Presenting headers does not reveal service boundaries, language, framework internals or database design. Nothing here should be read as evidence that the reference platform is or is not a monolith internally; only that it is **one deployment target behind two CDNs**, which is an operational fact, not an architectural blueprint.

### A.3 Navigation observed (for completeness)

Primary navigation at capture: Our Team, Team, Stats, About, History, Contact Us, News, Corporate, Partners, Corporate Hospitality, Player Sponsorship, Fixture, Membership, Events, Shop. Note that "Stats", "Fixture" and "Membership" are the three items that require live data — and all three are the items served by the national API or a vendor. That pattern is consistent with everything above.

### A.4 Corrections to this report

No claim in sections 1–11 was contradicted by re-validation. The hosting statement is now more precise (one project, two CDNs) and the API statement is now evidenced rather than inferred.
