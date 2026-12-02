# Comparative Analysis — Reference Sites vs TAHA

**Purpose:** convert two site investigations into decisions for TAHA. This document supports **Gate G1 (product scope)**.

---

## 1. The four models on the table

| Model | Who operates it | What it is good at | Where it breaks |
|---|---|---|---|
| **A. Club brand site** (Adelaide Thunderbirds) | One professional club | Identity, news velocity, sponsorship inventory, squad presentation | No data depth; everything transactional is outsourced; no competition truth |
| **B. Federation hub** (netball.com.au) | National governing body | Governance publishing, competition storytelling, athlete profiles at scale, policy as content | Editorial site bolted onto a vendor platform; no unified search; thin fixture experience |
| **C. Competition platform** (NetballConnect / PlayHQ) | Commercial vendor, branded per sport | Registration, fixtures, ladders, eligibility, scoring, roles | Not a public brand; per-sport tenant model; data ownership and exit are commercial questions |
| **D. TAHA prototype** (`TAHA – Handball Website.html`) | TAHA concept | **Analysed (doc 14):** 21 public routes covering news, competitions, clubs, players, matches, video and pathway pages; match detail with line-ups, events and statistics; two inbound forms; an EN/SW toggle over 11 strings | A single-file static concept with demonstration data. No identity, no operations, no persistence beyond `localStorage`. The *specification* is what documents 04–08 add |

TAHA needs **B + C**, delivered as one coherent product, with the presentation quality of A. The prototype supplies the visual and content starting point for B.

---

## 2. Dimension-by-dimension comparison

| Dimension | Thunderbirds | Netball Australia | TAHA target |
|---|---|---|---|
| Primary audience | Supporters, members, sponsors | Supporters, participants, clubs, media, member organisations | Supporters, clubs, regions, athletes, officials, media, sponsors |
| Information architecture depth | 2 levels | 3 levels (hub → competition → entity) | 3–4 levels (national → region → club → team) |
| Content management | Drupal nodes/paragraphs/taxonomy | Drupal nodes/paragraphs/taxonomy + video | Headless-capable CMS module inside the platform |
| Sporting data | Fixture list; roster; match pages exist but are thin | Fixtures, match centres, ladders (via platform), player pages | Fixtures, results, tables, match detail, event-level statistics |
| Registration | None | Delegated to PlayHQ | **Owned** (core domain) |
| Competition management | None | Delegated to PlayHQ | **Owned** |
| Scoring | None | Delegated; offline-capable e-scoring | **Owned**, offline-first |
| Identity | Three vendor accounts (ticketing, email, shop) | Ticketing (Intix) + platform (PlayHQ) + site (Drupal) | **One TAHA identity**, roles scoped by organisation |
| Public API | None observed | `api.netball.com.au/v1` + PlayHQ public API | Versioned public read API |
| Governance publishing | Minimal (policies hosted on the national site) | Extensive: constitution, policies, member organisations, integrity | Extensive, bilingual, and linked to compliance records |
| Ticketing | Ticketmaster + Ticketek | Intix + Ticketek | Integrate initially; do not build ticket issuing in v1 |
| Mobile posture | Responsive web | Responsive web + native app (Netball Live) | Responsive PWA first; native shell later if justified |
| Language | English only | English only | **Swahili + English** — a requirement neither reference has |
| Connectivity assumption | Reliable broadband | Reliable broadband; offline scoring at venues | **Intermittent**, including venues with no power or signal |
| Payments | Vendor | Vendor | Mobile money is the dominant channel in Tanzania **[ASSUMPTION — confirm]** |
| Hosting | Drupal on Platform.sh + CloudFront | Drupal on Platform.sh + Cloudflare/Fastly | Modular monolith on managed Postgres + object storage + CDN |

---

## 3. What to adopt, adapt, and reject

### 3.1 Adopt (proven patterns)

| Pattern | Source | Why it fits TAHA |
|---|---|---|
| Person-centric athlete records with permanent URLs | Netball Australia (564 player pages) | Players transfer between clubs and regions; history must survive |
| Visibility/publication as a data attribute | PlayHQ public API | Clubs will have incomplete data; publishing must be selective and safe |
| Competition → season → grade → fixture → match hierarchy | PlayHQ documentation | Exactly maps to Tanzanian league and championship structures |
| Three-party transfer approval with timeout | PlayHQ / NetballConnect | Matches real clearance practice and prevents deadlocks |
| Configurable ladder (points, tie-breaks, start round) | PlayHQ documentation | Different TAHA competitions will use different rules |
| Finals eligibility by minimum games | PlayHQ documentation | A recurring source of disputes; must be auditable |
| Offline-capable scoring sessions with PIN finalisation | PlayHQ e-scoring | Directly relevant to Tanzanian venues |
| Affiliation gated on named governance roles | Netball Victoria affiliation policy | Makes child safety and complaints handling enforceable |
| Server rendering + CDN + small JS payload | Both sites | Essential for mobile data costs |
| Sponsor inventory as structured records with tiers | Adelaide Thunderbirds | Cheap to build, directly monetisable |

### 3.2 Adapt (right idea, different shape)

| Reference idea | TAHA adaptation |
|---|---|
| Separate public site and competition platform | Separate **modules and deployables within one codebase**, not two vendors. Public read API between them. |
| Member organisations as a fixed set of eight | **Arbitrary hierarchy depth** — national → region → (district) → club — configured, not hardcoded |
| Paid per-participant registration as default | Free national registration + optional per-competition fees, paid via mobile money |
| Netball stat model (goals by shooter) | Handball event model: goals by type, saves, 7 m, sanctions, turnovers, fast breaks |
| Native app for scores | Installable PWA with offline cache; native wrapper only if store presence becomes a requirement |
| English-only public content | Bilingual content model with per-locale publication status |

### 3.3 Reject (do not carry these defects forward)

1. **Two generations of match URLs.** Publish canonical URLs with redirects from day one.
2. **Delegating the federation's authoritative record to a vendor.** Integrate ticketing and payments; do not outsource registration or results.
3. **Curated competition hubs with no machine-readable source.** Hubs should be *views* over competition data plus optional editorial blocks.
4. **No cross-entity search.** Provide unified search over clubs, teams, players, competitions, matches and news.
5. **Apology banners for browser support.** Define a supported-baseline matrix and test against it.
6. **Fixture pages that cannot render results.** A fixture page without results, table or match links is a dead end.
7. **Roster rules expressed only in news copy.** Encode roster status and composition rules in data.

---

## 4. TAHA domain coverage assessment

The brief lists nine business-logic domains. Scored against reference evidence and handball reality.

| Domain | Reference evidence available | TAHA is likely to need | Maturity of our current understanding |
|---|---|---|---|
| Club and athlete management | Strong (roster, player profiles, club affiliation) | Club registry, team registration, athlete profiles, roster status, transfers | **Medium** — core entities clear, rules unresolved |
| Federation and organisational hierarchy | Strong (constitution, member organisations, affiliation policy) | National → region → club, with governance roles per unit | **Medium** — depth of Tanzanian hierarchy unconfirmed |
| Competition and season management | Very strong (PlayHQ docs) | Competitions, seasons, grades/divisions, formats, invitations | **High** — but TAHA's actual competition calendar unresolved |
| Match scheduling, results, statistics | Very strong (fixture generation, e-scoring, ladders, finals) | Fixtures, venues, appointments, scoring, results, tables, stats | **High** for league; **Low** for multi-venue championships |
| Player registration and eligibility | Strong (forms, transfers, finals eligibility, pathway policy) | National registration, per-competition entry, age eligibility, clearances | **Medium** — Tanzania's registration basis unresolved |
| Coaching, refereeing, development pathways | Medium (courses, umpiring/coaching hubs, accreditation implied) | Course catalogue, enrolments, accreditation records, referee grading | **Low** — no reference implementation observed |
| Membership, ticketing, supporter engagement | Strong (membership products, seat redemption, email, shop) | Fan membership, newsletters, sponsor inventory; ticketing integrated | **Medium** — commercial model unresolved |
| Governance, safeguarding, administration | Strong (policies, mandatory roles, integrity framework) | Policy publishing, role compliance, incidents, disciplinary records | **Medium** — legal obligations need local confirmation |
| **Discipline and match reports** | **Weak — netball barely models it** | Suspensions, cards, hearings, carry-over bans | **Low — must be researched with TAHA officials** |
| **Officials' appointments and assessments** | Weak (umpire accreditation only) | Referee pairs, delegate reports, assessor scoring | **Low — must be designed with TAHA** |
| **Beach / variant handball** | Absent | Separate competition formats, court/venue types, roster rules | **Low — needs a rules workshop** |

**Conclusion for G1:** the reference sites validate roughly two-thirds of TAHA's domain. The remaining third — discipline, official appointments, variant formats, and local registration practice — cannot be answered by benchmarking and must come from TAHA's own technical committee. That is the honest boundary of this research.

---

## 5. Gap analysis against the prototype

**Completed** against the supplied prototype on 30 November 2026. Evidence and field-level detail are in document 14; this table is the reconciliation.

### 5.1 Prototype → platform

| Capability | In prototype? | Data required | TAHA target phase | Verdict |
|---|---|---|---|---|
| Public home page composed of live data and editorial | Yes | Article, media, promotion, fixture | 1 | Supported |
| News index, article, category filter | Yes | Article, category, author, media | 1 | Supported |
| Article linked to a match | Yes | Nullable article→match relation | 1 | Supported |
| Competition listing and hub | Yes (4 competitions) | Competition, season, grade | 1 | Supported with change — season is a hardcoded string |
| Competition summary tiles (clubs, rounds, goals) | Yes | Derived aggregates that cannot be authored | 1–2 | Supported with change |
| Fixtures with competition + club filters | Yes | Fixture, round, venue, status | 1–2 | Supported |
| Results list | Yes | Match status = completed | 1–2 | Supported |
| League table (P/W/D/L/GD/Pts) | Yes | Ruleset-driven points and tie-breaks | 2 | Supported with change — prototype hardcodes 2/1/0 |
| Match detail with line-ups, events, statistics | Yes | Match, lineup slot, event, statistic | 3 | Supported |
| Court diagram with positional line-up | Yes | Position per lineup slot | 2 | Supported (presentation) |
| Club directory and club page | Yes (6 clubs) | Organisation, venue, team | 1 | Supported |
| Squad list on the club page | Yes | Roster entry, person | 1 | Supported |
| Player profile with role-dependent stats | Yes | Person, athlete profile, match statistics | 1 | Supported with change — no date of birth; totals not event-linked |
| Player leaderboards | Yes (5 boards) | Derived statistics | 2 | Supported |
| National team pages | Yes (3, mostly empty) | Team, selection record | 1 | Supported with change — prototype reuses club players |
| Pathway pages (play, coach, referee, rules) | Yes | Page content | 1 | Supported |
| Governance/policy document list | Yes (6 document types) | Document library, version | 1 | Supported |
| Partner inventory with typed roles | Yes (6 roles) | Partner, tier | 1 | Supported |
| Club registration form | Yes (6 fields) | Registration request, status, verifier | 2 | Supported with change — prototype writes to `localStorage` |
| Enquiry form with topic routing | Yes (4 topics) | Enquiry, topic, assignment | 2 | Supported |
| Bilingual interface | Partly — 11 strings | Per-locale content and labels | 1 | Not implemented; intent only |
| Video library with transcript | Yes, with a simulated player | Media asset, transcript segment, external host | Deferred | Out of scope for v1 |
| Sponsor placement on match pages | No | Partner, placement | 3 | Missing |
| Live scoring | No | Event capture, offline queue | 3 | Missing |

### 5.2 Platform → prototype (required, absent from the concept)

These are the eighteen capabilities listed in document 14 §9.2: authentication and role-scoped navigation; any administrative surface; record states and transitions; registration verification; transfers and clearances; sanctions beyond 2-minute suspensions; officials as people; scheduling; season and grade management; regions as entities; person identity (date of birth, membership number, guardian); consent and minor publication controls; audit and correction workflow; notifications and worklists; offline scoring and finalisation; financial records; reporting; and payment, ticketing and streaming integrations.

**This list, not the prototype's contents, is the real Gate G1 scope question.** The prototype confirms the public product; it says nothing about the platform, and it should not be read as having ruled anything out.

### 5.3 Demonstration-data defects found (not requirements)

Thirteen internal inconsistencies and modelling shortcuts are recorded in document 14 §9.3. The four that matter for scope are: age stored as an integer instead of a date of birth; statistics stored as season totals rather than derived from match events; referees stored as one free-text string; and no season entity at all. Each is corrected in document 07 and none is a defect in the concept — they are exactly what a concept omits.

---

## 6. Strategic position: what makes this a national platform rather than a website

The references reveal a clear maturity ladder. TAHA should be explicit about which rung it is buying.

```
Level 1  Brochure            Static pages, news, contact form
Level 2  Brand site          + squad, fixtures, sponsors, editorial workflow        ← Thunderbirds
Level 3  Federation hub      + athlete profiles, competition hubs, policy library    ← netball.com.au
Level 4  Operations platform + registration, eligibility, fixtures, scoring, tables
Level 5  Data platform       + public API, statistics, rankings, media feeds, apps
Level 6  Ecosystem           + ticketing, payments, streaming, scouting, schools
```

TAHA's stated ambition — "a serious national handball platform, not merely a visually impressive website" — places the target at **Level 4 for the first release, with Level 5 foundations built in**. Level 6 items are integrations, not core.

That has a concrete architectural consequence: the first release cannot be a static site with a form endpoint. It must have a real domain model, a real database and real permissions, or Level 4 is unreachable later without a rewrite.

### 6.1 The four decisions that matter most

| # | Decision | Options | Recommendation |
|---|---|---|---|
| D1 | Build or buy the competition platform | (a) Buy PlayHQ-class vendor, (b) build in-house, (c) hybrid: own registration/results, integrate scoring | **(b) with (c) as fallback** — cost and control both favour ownership at TAHA's scale; validate licensing constraints first |
| D2 | One application or several | (a) monolith, (b) modular monolith, (c) microservices | **(b)** — modules with enforced boundaries, one deployable |
| D3 | Public site technology | (a) classic CMS, (b) headless CMS + separate front end, (c) server-rendered app on the platform's own API | **(c)** — one model of truth, SSR/ISR for speed, no second content store |
| D4 | Offline strategy | (a) ignore, (b) tolerant retries, (c) offline-first scoring PWA | **(c) for scoring only** — the one workflow where connectivity is genuinely absent |

These feed document 04 and the ADR log in document 13.
