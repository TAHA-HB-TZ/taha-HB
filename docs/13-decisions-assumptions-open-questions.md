# Decision Log, Assumptions and Open Questions

**Purpose:** satisfy the requirement to maintain architectural decisions, alternatives, trade-offs, dependencies and unresolved questions in one reviewable place.

---

## 1. Architecture decision records

Status values: **Proposed** (awaiting gate approval) · **Accepted** · **Superseded** · **Rejected**.

**If you read one thing in this document, read §1.1: it states what each ADR actually rests on — verified requirement, observed reference behaviour, engineering recommendation or unvalidated assumption.**

---

### ADR-001 — Modular monolith rather than microservices or a bought platform

**Status:** Proposed
**Context:** TAHA needs a public site plus a management platform at national scale in a small-team, limited-budget setting.
**Decision:** One codebase, one deployable web app, one worker, one PostgreSQL database, with enforced module boundaries.
**Alternatives:** microservices (independent scaling, heavy ops); classic CMS + separate app (two sources of truth); buy a competition-management vendor (fastest to operations, loss of control and localisation).
**Consequences:** simple deployment, transactional consistency, shared types; requires discipline to keep boundaries (enforced in CI).
**Reversal triggers:** sustained load beyond vertical scaling; independent team ownership of modules; a mandated vendor platform.

---

### ADR-002 — Versioned public read API from day one

**Status:** Proposed
**Context:** The reference federation exposes a public API that its own front end consumes; the club site exposes none and its fixture experience suffers.
**Decision:** Publish `/api/v1` for anonymous reads; the public site consumes the same read models.
**Alternatives:** server-rendered pages reading the database directly (simpler, but couples presentation to schema); GraphQL (flexible, harder to cache and authorise).
**Consequences:** enables future apps and media partners; adds a contract to maintain; forces publication/visibility to be modelled explicitly.
**Reversal triggers:** none foreseen.

---

### ADR-003 — Own registration, competition and results data

**Status:** Proposed — **depends on G1 and on Q-01**
**Context:** Netball Australia delegates these to a commercial platform; TAHA is a national governing body whose authoritative record is its own registration and results.
**Decision:** Build and own registration, competition management, results and statistics. Integrate outward for payments, messaging, ticketing and streaming.
**Alternatives:** full vendor adoption; hybrid (own registration, vendor scoring); own everything including ticketing.
**Consequences:** higher build cost; full control of eligibility, discipline, localisation, offline behaviour, and data.
**Reversal triggers:** licensing constraints discovered; TAHA mandates a vendor; funding insufficient for Phase 3–4.

---

### ADR-004 — Organisation hierarchy as a tree with a closure table

**Status:** Proposed
**Context:** National → region → (district) → club, with an unresolved district layer and possible additional root bodies.
**Decision:** Single `organisation` table with typed rows plus an `organisation_path` closure table.
**Alternatives:** fixed level columns (fast, inflexible); nested sets (fast reads, fragile writes).
**Consequences:** supports reorganisation without schema change; write path maintains closures; slightly more complex queries.
**Reversal triggers:** hierarchy proven to be exactly two levels and frozen for a decade — unlikely.

---

### ADR-005 — Person is separate from registration, roster and account

**Status:** Proposed
**Context:** Athletes change clubs, regions and roles; officials and coaches are people too.
**Decision:** One person record; memberships, roster entries, role assignments and accounts all reference it.
**Alternatives:** a player table per club (destroys history); a single "user" table conflating login and identity (blocks minors without accounts).
**Consequences:** durable history, duplicate-merge tooling required, more joins.
**Reversal triggers:** none.

---

### ADR-006 — Team persists; season entry is the time-bound record

**Status:** Proposed
**Context:** A club fields the same nominal team across seasons but with different players and often different grades.
**Decision:** `team` is permanent per club/age/gender; `season_entry` records participation in a grade for a season.
**Alternatives:** create a new team each season (loses continuity); attach fixtures directly to a team (cannot express regrading).
**Consequences:** clean history, regrading supported, slightly more indirection.
**Reversal triggers:** none.

---

### ADR-007 — Match results derive from events, with auditable manual override

**Status:** Proposed
**Context:** Netball's public model shows only a score; handball needs goals by type, saves and sanctions for statistics and discipline.
**Decision:** Events are the source of truth; scores are computed; manual result entry exists for legacy data and as a correction workflow.
**Alternatives:** manual scores only (no statistics, no discipline trail); events only (no path for historic data).
**Consequences:** requires a robust scoring UI and reconciliation; enables statistics, sanctions and audit.
**Reversal triggers:** if event capture proves impossible in real venues, fall back to score-only with optional stats.

---

### ADR-008 — PostgreSQL full-text search before a dedicated search engine

**Status:** Proposed
**Context:** Search is needed across clubs, teams, players, competitions, matches and news.
**Decision:** Denormalised `search_document` table with full-text + trigram; interface abstracted.
**Alternatives:** Elasticsearch/Meilisearch now (better relevance, another datastore); no search (poor discovery, a known reference-site weakness).
**Consequences:** no extra infrastructure; relevance tuning limited; swap later behind the same interface.
**Reversal triggers:** document volume or relevance complaints.

---

### ADR-009 — Outbox table instead of a message broker

**Status:** Proposed
**Context:** Publishing a result must purge caches, recompute tables and notify — reliably.
**Decision:** Transactional outbox drained by the worker.
**Alternatives:** broker (Kafka/RabbitMQ — unnecessary), direct inline side effects (fragile).
**Consequences:** at-least-once delivery with idempotent handlers; no new infrastructure.
**Reversal triggers:** job volume, or cross-service events if ADR-001 is reversed.

---

### ADR-010 — Offline-first PWA only for match scoring

**Status:** Proposed
**Context:** Venues lack reliable power and connectivity; other workflows do not require offline.
**Decision:** An installable PWA with a durable local event queue, sequence-ordered sync, idempotent batches and PIN/explicit confirmation to finalise.
**Alternatives:** online-only (fails in the field); offline everywhere (multiplies complexity).
**Consequences:** conflict handling must be designed; app-shell updates must be managed.
**Reversal triggers:** universal reliable connectivity at venues.

---

### ADR-011 — One application, two route groups with different rendering

**Status:** Proposed
**Context:** Public pages need SSR/SEO/caching; admin pages need interactivity and density.
**Decision:** Single app, `(public)` and `(admin)` route groups; public server-rendered, admin client-rendered in an authenticated shell.
**Alternatives:** separate apps/repos; SPA for everything.
**Consequences:** shared design system and types; careful separation of data-access patterns.
**Reversal triggers:** divergent scaling needs between surfaces.

---

### ADR-012 — No physical database schema before Gate G4

**Status:** Accepted — **process constraint from the brief, not an architectural decision**
**Context:** The brief requires domain-model approval before schema finalisation. The prototype *is* available (doc 14) but is a product concept, not a data model, so it cannot substitute for that approval.
**Decision:** Deliver a conceptual model only; defer tables, keys, indexes, partitioning and migrations.
**Consequences:** prevents premature commitment; keeps review focused on semantics.
**Reversal triggers:** G2/G3 approval.

---

### ADR-013 — Bilingual content and interface (Swahili default, English secondary)

**Status:** Proposed
**Context:** Neither reference site is bilingual; TAHA's audience requires it.
**Decision:** Locale on content and labels; per-locale publication state; explicit fallback labelling; `hreflang`.
**Alternatives:** English only (poor reach); machine translation at render time (unreliable for governance content).
**Consequences:** editorial workload doubles for policy content; must be planned, not retrofitted.
**Reversal triggers:** TAHA decision to operate in one language only.

---

### ADR-014 — Competition rules are configuration (rulesets), not constants

**Status:** Proposed
**Context:** Points, periods, age groups, tie-breaks and finals eligibility vary by competition and age group.
**Decision:** Every variable rule is a versioned ruleset referenced by season/grade.
**Alternatives:** hardcoded rules (fast initially, expensive on every change).
**Consequences:** needs a rules admin UI and validation; makes mid-season change auditable.
**Reversal triggers:** none.

---

### ADR-015 — Append-only audit for all administrative writes

**Status:** Proposed
**Context:** Eligibility overrides, result corrections and sanctions are dispute-prone.
**Decision:** Audit entries with actor, scope, entity, action, diff, request id; queryable; never edited.
**Alternatives:** application logs only (insufficient for disputes).
**Consequences:** storage growth (manageable), strict discipline on write paths.
**Reversal triggers:** none.

---

### 1.1 Evidence basis for each ADR

**Rule adopted at review:** no ADR may be accepted on the strength of this documentation alone. Each is recorded with the four kinds of support it actually has, so that a reader can see immediately where a decision rests on a verified requirement and where it rests on our reasoning.

- **Verified requirement** — TAHA or the brief has stated it, or it is a legal obligation.
- **Observed reference behaviour** — visible in a reference site, vendor documentation or the prototype.
- **Engineering recommendation** — our judgement; reversible.
- **Unvalidated assumption** — currently load-bearing and unproven; if wrong, the ADR changes.

| ADR | Verified requirement | Observed reference behaviour | Engineering recommendation | Unvalidated assumption |
|---|---|---|---|---|
| 001 Modular monolith | None. TAHA has not specified architecture | Both reference sites are a single Drupal 11 application each, on the same Platform.sh cluster — a single deployable suffices at federation and club scale | **This is the recommendation** | A-11 team of 2–4; Q-18 budget; Q-25 volume |
| 002 Versioned public read API | None stated by TAHA | `netball.com.au` front end calls `api.netball.com.au/v1` (doc 02 §3.4); PlayHQ publishes a documented public API with API keys | Yes | That any third party (media, data partner, app) will consume it |
| 003 Own registration/results | The brief's ambition of a "serious national platform", not just a website | Netball Australia delegates the authoritative record to a vendor; the consequence is visible in fragmented fixture experience | Yes | Q-01 build/buy; Q-18 funding; licensing constraints |
| 004 Tree + closure table | Federal structure national → region → club is visible in public sources | Netball Australia has a fixed set of eight member organisations; TAHA's regions register separately with the National Sports Council | Yes | Q-02 count; Q-03 district layer; Q-04 Zanzibar |
| 005 Person separate from registration | None | Persistent player URLs survive club changes (564 player pages) | Yes | That duplicate-merge effort is acceptable — untested |
| 006 Team persists, season entry is time-bound | None | PlayHQ models seasons and grades explicitly (documented API) | Yes | TAHA's regrading practice |
| 007 Results derive from events | Prototype commits to event-level line-ups, events and statistics (doc 14 PR-05/06) | PlayHQ game summary returns participant line-ups and statistics | Yes | That event capture is feasible at Tanzanian venues (doc 17) |
| 008 PostgreSQL FTS first | None | Neither reference site offers cross-entity search — a defect, not a pattern | Yes | Corpus size; that relevance will be adequate |
| 009 Outbox over broker | None | Not observable (internal implementation) | Yes | None material |
| 010 Offline-first PWA for scoring | None from TAHA | PlayHQ documents offline e-scoring and a live-scoreboard integration | **Conditional** — see doc 17 §9 | **A-08 venue connectivity: unvalidated and decisive** |
| 011 One app, two rendering profiles | Mobile data cost sensitivity is inferred, not stated | Both sites server-render the page body; netball.com.au adds React widgets and a 2.06 MB footer JS aggregate | **Hypothesis only** — doc 18 declines to select a framework | Framework, hosting and team skills (Q-18) |
| 012 No physical schema before G4 | **Yes — explicit brief requirement** | n/a | No — this is a process constraint, not an architectural claim | None |
| 013 Bilingual content model | The brief and Tanzanian operating context; a national association serving Swahili speakers | Neither reference site is bilingual; the prototype has an EN/SW toggle covering 11 strings (doc 14 §7) | Yes | Q-17 whether Swahili is the public default |
| 014 Rulesets as configuration | None | PlayHQ documents configurable ladders (points, tie-breaks, start round) | Yes | Q-05 calendar; Q-11 points and tie-breaks; Q-07 age groups |
| 015 Append-only audit | None explicit, but governance and dispute handling imply it | None observable in either site or in the prototype (which has no writes) | Yes | Q-33 legal retention periods |

**Status consequence.** Every ADR in this document remains **Proposed**. None is accepted. Gaps in the "verified requirement" column are the honest state of the project, not an omission: they are what the gates exist to fill.

---

### Rejected options (recorded so they are not re-litigated)

| Option | Why rejected |
|---|---|
| Drupal/WordPress as the primary platform | Two sources of truth; page-shaped permissions; weak domain modelling for matches and eligibility |
| GraphQL for v1 | Caching and authorisation complexity without a demonstrated need |
| Separate repositories per surface | Duplicated design system and types for a small team |
| Kubernetes at launch | Operational burden disproportionate to the scale |
| Redis at launch | No measured need; database + HTTP caching suffices |
| Native app before PWA | Double delivery cost before validating the workflow |
| Event sourcing as the core pattern | Powerful, but the audit requirement is met far more cheaply by an append-only log |
| Multi-tenant database-per-club | Thousands of small schemas; migrations become untenable |

---

## 2. Assumptions register

Every assumption below, if wrong, changes a downstream design. **None of them is a confirmed requirement**, and none has been promoted to one: they remain assumptions precisely because no TAHA representative has answered the linked question. A-10 is the only one now confirmed by observation.

| ID | Assumption | Affects | How to validate |
|---|---|---|---|
| A-01 | TAHA's structure is national → region → club, with a possible district layer | Organisation model | Q-02, Q-03 |
| A-02 | Clubs are affiliated to a region and to TAHA | Affiliation rules | Q-02 |
| A-03 | Competition calendar mixes leagues and short tournaments | Format engine | Q-05 |
| A-04 | National membership is annual | Membership model | Q-06 |
| A-05 | Registration will be free at national level; fees, if any, are per competition | Payments scope | Q-14 |
| A-06 | Mobile money is the primary payment channel | Payment adapter | Q-14 |
| A-07 | Many administrators use a shared phone rather than a personal device | Auth, session design | Q-16 |
| A-08 | Venues frequently lack reliable connectivity and power | Offline scoring | Workshop with officials |
| A-09 | Swahili is the primary public language | i18n | Q-17 |
| A-10 | The prototype is a static HTML concept with demonstration data | Scope | **Prototype file** |
| A-11 | A small engineering team (2–4) builds the first release | Roadmap duration | Q-18 |
| A-12 | Data-protection compliance is handled by TAHA with our technical support | Security scope | Q-19 |
| A-13 | Ticketing remains with an external provider in the first release | Commercial scope | Q-20 |
| A-14 | Public statistics are opt-in for minors | Privacy design | Q-21 |

---

## 3. Open questions register

| ID | Question | Must be answered by | Written answer needed by | Blocks | Priority |
|---|---|---|---|---|---|
| Q-01 | Build or buy the competition platform? | TAHA President and Board (with funding partner) | Phase 2 exit | ADR-003, Phases 3-4 | Critical |
| Q-02 | How many regional associations exist, and which are registered with the National Sports Council? | TAHA Secretary General | Before G2 | Seed data, affiliation rules | Critical |
| Q-03 | Is there a district or council layer between region and club? | TAHA Secretary General + Technical Committee | Before G2 | Hierarchy depth, permission scopes | Critical |
| Q-04 | Is Zanzibar administered within the same structure? | TAHA Board | Before G2 | Organisation roots | High |
| Q-05 | What is the official competition calendar, and which competitions are leagues versus tournaments? | TAHA Technical Committee chair | Before G3 | Format engine scope | Critical |
| Q-06 | Can a player register for multiple teams or competitions in one season? | TAHA Technical Committee | Before G3 | Registration constraints | High |
| Q-07 | What are the age groups and the age cut-off date? | TAHA Technical Committee | Before G3 | Eligibility engine, safeguarding | Critical |
| Q-08 | How is regional eligibility for national selection determined? | TAHA Technical Committee | Phase 3 | Selection rules | Medium |
| Q-09 | Are "transfer" and "clearance" the same process for TAHA? | TAHA Technical Committee + Disciplinary Committee | Before G3 | Workflow design, terminology | Medium |
| Q-10 | Which match formats will be used (2x30, 2x25, beach)? | TAHA Technical Committee | Before G3 | Ruleset defaults | High |
| Q-11 | What are the default points system and tie-break order? | TAHA Technical Committee | Before G3 | Standings (doc 14 PR-01, PR-02) | High |
| Q-12 | How do match bans carry across competitions and seasons? | TAHA Disciplinary Committee | Before G3 | Sanction model | Medium |
| Q-13 | Who appoints referees: nation, region, or both? | TAHA Referee Coordinator | Before G3 | Officials model, permissions | Medium |
| Q-14 | Are fees charged, and through which payment channels? | TAHA Treasurer | Before Phase 2 | Payments integration | High |
| Q-15 | Which hosting region satisfies the PDPA cross-border transfer position? | TAHA legal counsel (external) | Phase 1 exit | Infrastructure (doc 10) | Critical |
| Q-16 | Do administrators use personal or shared devices? | TAHA Secretary General | Before Phase 2 | Authentication design | Medium |
| Q-17 | Is Swahili the default public language, with English secondary? | TAHA Board (communications) | Before G1 | i18n, editorial workload | High |
| Q-18 | What is the confirmed delivery team, budget and maintenance arrangement? | TAHA Board / funding partner | **Phase 1 exit** | Roadmap, framework, hosting (doc 18) | Critical |
| Q-19 | Who is TAHA's Data Protection Officer, and is PDPC registration complete? | TAHA management | Before Phase 2 | Compliance, DPIA | High |
| Q-20 | Is ticketing to remain external in the first release? | TAHA commercial lead | Before G1 | Scope | Medium |
| Q-21 | Are minors' profiles published at all, and in what form? | TAHA Board + legal counsel | **Before G3** | Privacy design (doc 16 section 4) | Critical |
| Q-22 | **Closed: prototype supplied 30 Nov 2026, inventoried in doc 14.** Replacement question: which prototype elements are product commitments for release 1? | TAHA Board (product owner) | Before G1 sign-off | Phase 1 UX scope | Critical |
| Q-23 | Is there an existing TAHA domain name, brand or logo to use? | TAHA communications | Before Phase 1 | Public platform | Medium |
| Q-24 | Which competition should pilot the platform first? | TAHA Technical Committee | Before Phase 2 | Rollout, field pilot (doc 17) | High |
| Q-25 | How many clubs, teams and registrations are expected in the first season? | TAHA Secretary General | Before Phase 2 | Capacity, support, pricing | High |
| Q-26 | Who signs a match score sheet, and is a delegate appointed to every match? | TAHA Technical Committee | Before G3 | Result workflow (doc 15 section 5) | Critical |
| Q-27 | Who staffs support tiers 1-3, in which languages and hours? | TAHA management | Before Phase 2 | Operations, launch readiness | High |
| Q-28 | Which regions are operational, and what may a region decide without national approval? | TAHA Board + regional representatives | Before G2 | Permission scopes (doc 16) | Critical |
| Q-29 | Does TAHA require identification evidence at registration, and in what form? | TAHA Technical Committee + counsel | Before G3 | Verification workflow (doc 15 section 3) | High |
| Q-30 | What is the dispute window and process after a result is published? | TAHA Technical Committee | Before G3 | Finalisation and corrections (doc 17 section 7) | High |
| Q-31 | Who, by name, may read a safeguarding record besides the safeguarding officer? | TAHA Safeguarding Officer | Before Phase 2 | Access control (doc 09 section 6.3) | Critical |
| Q-32 | What is the annual affiliation and competition-entry fee structure? | TAHA Treasurer | Before Phase 2 | Payments, reporting | Medium |
| Q-33 | What are the legal retention periods for registration, disciplinary, safeguarding and financial records? | TAHA legal counsel | Before G4 | Retention and deletion design (doc 16 section 3.3) | High |
| Q-34 | How many scoring devices per match does TAHA intend to use? | TAHA Technical Committee | Before Phase 3 | Offline scoring scope (doc 17 section 4) | High |

**Process:** each question needs a named owner, a written answer and a date. Until then the dependent design stays provisional and no implementation begins. An answer given verbally is not an answer; it is a meeting note.

  and a date. Until then the dependent design stays provisional and no implementation begins. An answer given verbally is not an answer; it is a meeting note.

---

## 4. Glossary

Terminology is a genuine source of defects in sports platforms, because different organisations use the same words differently. One term, one meaning.

| Term | Definition used in this documentation |
|---|---|
| **Organisation** | Any governed body in the tree: national association, region, district, club. |
| **Region** | A regional handball association affiliated to TAHA. |
| **Club** | An affiliated organisation that fields teams. |
| **Team** | A competitive unit of a club for a gender/age group; persists across seasons. |
| **Season entry** | A team's accepted participation in a specific grade of a specific season. |
| **Competition** | A recurring contest (league, championship, cup, tournament) containing seasons. |
| **Season** | One running of a competition with defined dates. |
| **Grade** | A division within a season defined by gender, age group and division. |
| **Round** | A scheduling unit within a grade containing one or more matches. |
| **Fixture** | A scheduled match (the scheduled occurrence). |
| **Match** | The played or playable game, with line-ups, events and a result. |
| **Result** | The confirmed outcome of a match, derived from events. |
| **Roster entry** | A person's role within a team for a season, with a start and end. |
| **Registration** | The act of a person joining a club/competition for a season. |
| **Membership** | A person's annual affiliation to the association, carrying a member number. |
| **Transfer** | A move between clubs within the same competition, requiring approvals. |
| **Clearance** | The permission to move, where TAHA distinguishes it from a transfer. |
| **Eligibility** | The set of conditions that permit selection or participation. |
| **Sanction** | A disciplinary penalty with duration and effect on eligibility. |
| **Ruleset** | A versioned configuration of competitive rules used by a season/grade. |
| **Official** | A referee, delegate, timekeeper or scorekeeper appointed to a match. |
| **Publication status** | Whether a record is visible publicly, independently of whether it exists. |
| **Projection** | The public-safe view of a record returned by the public API. |
