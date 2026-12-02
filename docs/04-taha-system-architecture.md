# Proposed TAHA System Architecture

**Supports:** Gate G1 (product scope)
**Status:** Proposal for review. No implementation authorised.

---

## 1. Architectural position

TAHA is specified as **one platform with two faces and one core**:

```
┌──────────────────────────────────────────────────────────────────────┐
│                            PUBLIC PLATFORM                           │
│  Home · News · Competitions · Clubs · Players · Fixtures & Results    │
│  Server-rendered, SEO-indexed, CDN-cached, low-JS, bilingual          │
└───────────────────────────────┬──────────────────────────────────────┘
                                │  public read API (versioned, cached)
┌───────────────────────────────▼──────────────────────────────────────┐
│                          MANAGEMENT PLATFORM                          │
│  Federation · Regional · Club · Athlete · Competition · Match Ops     │
│  Authenticated, role-scoped, audit-logged, workflow-driven            │
└───────────────────────────────┬──────────────────────────────────────┘
                                │  domain services (in-process calls)
┌───────────────────────────────▼──────────────────────────────────────┐
│                             CORE DOMAIN                               │
│  Organisations · People · Competitions · Matches · Statistics ·       │
│  Governance                                                           │
└───────────────────────────────┬──────────────────────────────────────┘
                                │
┌───────────────────────────────▼──────────────────────────────────────┐
│                            INFRASTRUCTURE                             │
│  Database · API · Authentication · File Storage · Background Jobs ·   │
│  Monitoring                                                           │
└──────────────────────────────────────────────────────────────────────┘
```

This is the conceptual separation requested in the brief. It is **not** a commitment to four applications.

### 1.1 Deployment reality

**[RECOMMENDED]** A **modular monolith**: one repository, one deployable web application, one PostgreSQL database, one background worker — with strict internal boundaries between the public surface, the management surface, the domain modules and the infrastructure adapters.

| Concern | Separate application? | Rationale |
|---|---|---|
| Public platform | No — separate route group and rendering strategy | Same data, same deploy; SSR/ISR plus CDN cache |
| Management platform | No — separate route group, authenticated | Shares domain services; avoids distributed transactions |
| Core domain | No — code modules with one-way dependencies | Boundaries enforced by convention and lint rules |
| Background worker | **Yes — separate process**, same codebase | Prevent long jobs from affecting request latency |
| Public read API | Same service, separate surface and cache policy | Enables future apps without a second stack |
| Database | **Yes — separate instance per environment** | Isolation between dev/staging/production |
| Object storage | **Yes — external bucket** | Media must outlive any app instance |

**Alternatives considered:**

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Microservices per domain | Independent scaling, team autonomy | Heavy ops burden, distributed debugging, no team need at this size | Rejected for v1 |
| Classic CMS (Drupal/WordPress) + separate app | Fast editorial, familiar | Two sources of truth, integration tax, page-level permissions | Rejected as primary system |
| Buy PlayHQ-class vendor only | Fastest to Level 4 | Loss of authoritative record, licence cost, limited localisation, weak discipline model | Rejected as sole route; remains a fallback |
| Serverless functions per endpoint | Cheap at idle | Cold starts, local dev complexity, weak offline story | Rejected for the core |

The decision and its reversal triggers are recorded in document 13 (ADR-001).

---

## 2. Module map

Module boundaries follow the requested platform tree. Each module owns its data and exposes a service interface; no module reads another module's tables directly.

### 2.1 Public platform modules

| Module | Responsibility | Reads from |
|---|---|---|
| `public.home` | Landing composition, featured content, next fixtures | editorial, competitions, matches |
| `public.news` | Article index, categories, tags, article page, RSS | editorial |
| `public.competitions` | Competition and season hubs, grades, tables | competitions, matches |
| `public.clubs` | Club directory, club profile, venues, contacts | organisations, venues |
| `public.players` | Athlete directory and profile with season statistics | people, statistics |
| `public.fixtures` | Fixture list, results, match centre | competitions, matches |
| `public.media` | Video and gallery galleries | editorial, media |
| `public.search` | Unified search across entities and content | search index |
| `public.pages` | Policy, governance, about, contact | editorial |
| `public.sponsors` | Partner inventory and placements | commercial |

### 2.2 Management platform modules

| Module | Responsibility | Primary roles |
|---|---|---|
| `admin.federation` | National org profile, regions, affiliations, policy register, users | National Admin |
| `admin.regional` | Regional org, clubs beneath it, regional competitions | Regional Admin |
| `admin.club` | Club profile, teams, staff, venue, finances owed | Club Admin |
| `admin.athletes` | Person registry, athlete profiles, registrations, transfers, eligibility | Club Admin, National Registrar |
| `admin.competitions` | Competition/season/grade setup, entries, fixtures, tables, finals | Competition Manager |
| `admin.matchops` | Appointments, line-ups, scoring console, match reports, incidents | Match Manager, Scorer |
| `admin.officials` | Referee registry, grading, appointments, assessments | Referee Coordinator |
| `admin.development` | Courses, enrolments, accreditation, coach/referee pathways | Development Officer |
| `admin.commercial` | Sponsors, memberships, campaigns, ticketing references | Commercial Manager |
| `admin.governance` | Incidents, discipline cases, sanctions, hearings | Integrity Officer |
| `admin.editorial` | Articles, pages, media, promotion scheduling, locales | Editor |
| `admin.reporting` | Operational and participation reporting, exports | National/Regional Admin |
| `admin.platform` | Users, roles, audit log, settings, feature flags | Platform Admin |

### 2.3 Core domain modules

| Module | Owns |
|---|---|
| `domain.organisations` | Organisation tree, affiliations, governance roles, contacts, venues |
| `domain.people` | Persons, identities, athlete/coach/official profiles, guardianship |
| `domain.competitions` | Competitions, seasons, grades, entries, rules, fixture generation |
| `domain.matches` | Matches, rounds, line-ups, events, results, sanctions, official appointments |
| `domain.statistics` | Event aggregation, player/team season stats, standings, rankings |
| `domain.governance` | Policies, acknowledgements, incidents, cases, sanctions, eligibility holds |
| `domain.commercial` | Memberships, products, sponsor agreements, entitlement references |
| `domain.editorial` | Articles, pages, media assets, taxonomy, localisation |

### 2.4 Dependency rules **[RECOMMENDED]**

1. `public.*` and `admin.*` depend on `domain.*`. Never the reverse.
2. `domain.*` never imports from `public.*`, `admin.*`, or from infrastructure adapters directly — adapters are injected.
3. Cross-domain reads go through a published service interface or a read model, never a join across ownership boundaries inside application code.
4. Shared primitives (money, dates, organisation scope, identifiers, result types) live in a `kernel` module with no domain knowledge.
5. Any dependency that crosses a boundary must be listed in an architecture decision record.

These rules are enforceable with path-restricted imports and a dependency-graph check in CI (document 11).

---

## 3. Runtime shape

### 3.1 Request paths

```
Supporter (browser)
   │ HTTPS
   ▼
CDN  ── cache HIT ──▶ response (public pages, fixture fragments, images)
   │ cache MISS / bypass
   ▼
App instance (web)
   ├── public router  ──▶ public read services ──▶ cache layer ──▶ PostgreSQL (read)
   ├── admin router   ──▶ auth → authorisation → command services ──▶ PostgreSQL (write)
   └── api router     ──▶ versioned public API ──▶ read models ──▶ PostgreSQL (read replica)
                                    │
                                    └── enqueue jobs ──▶ Worker ──▶ notifications, media, exports, standings
```

### 3.2 Rendering and caching strategy

| Surface | Strategy | Cache |
|---|---|---|
| Homepage | Server-rendered, revalidated on content publish | CDN 5–15 min, purge on publish |
| News article | Server-rendered, static-ish | CDN long TTL, purge on edit |
| Competition hub, fixtures | Server-rendered; fixture fragments revalidated on result change | CDN short TTL + tag purge |
| Match centre (live) | Server-rendered shell + client polling of a lightweight endpoint | No CDN cache for the score fragment |
| Club/player pages | Server-rendered, revalidated on data change | CDN medium TTL |
| Admin screens | Client-side rendered within an authenticated shell | No shared cache |
| Public API | JSON, versioned, ETag + `Cache-Control` | CDN where anonymous |

**Invalidation:** tag-based purge keyed on entity (competition, season, match, club, person, article) so publishing a result clears exactly the pages that show it.

### 3.3 Search

**[RECOMMENDED]** Start with PostgreSQL native full-text search plus trigram matching over a denormalised `search_document` table (entity type, id, locale, title, body, facets, visibility). Add a dedicated search engine only when result quality or volume demonstrably requires it. This avoids a second datastore in year one while keeping the interface swappable.

### 3.4 Files and media

Images and documents are stored in **object storage** (S3-compatible), never in the database and never on the app instance's disk. The database stores metadata: key, MIME type, dimensions, checksum, owner, visibility, derivatives. Public reads are served via CDN from a public bucket prefix; private documents (safeguarding records, identity documents) are served only through an authenticated, audited streaming endpoint.

---

## 4. Cross-cutting capabilities

| Capability | Approach |
|---|---|
| **Identity** | Single account model for all users, with organisation-scoped role assignments. One person may hold roles at several organisations. |
| **Authorisation** | Role + scope + resource check, evaluated server-side on every request. Never trusted from the client. |
| **Audit** | Append-only audit entries for all administrative writes: actor, org scope, entity, action, before/after diff, IP, timestamp, request id. |
| **Localisation** | Content and labels carry a locale; Swahili is the default public locale, English is secondary. Data values (club names) are not translated. |
| **Time** | Store UTC; render in Africa/Dar_es_Salaam (EAT). Season and fixture dates are date-only where time is irrelevant. |
| **Money** | Integer minor units plus currency; never floats. Fees are per-competition configuration, not hardcoded. |
| **Identifiers** | Internal UUIDs; public URLs use human-readable slugs that can change with redirect history preserved. |
| **Notifications** | Queued, templated, channel-abstracted (email, SMS, in-app). Never sent inline in a request. |
| **Feature flags** | Per-environment flags for phased rollout and for regional piloting. |
| **Idempotency** | Payment and registration submissions carry an idempotency key to survive retries on poor networks. |

---

## 5. Critical end-to-end flows

### 5.1 A supporter finds a fixture and a result

```
Public /fixtures?competition=..&season=..
  → read model: fixtures joined to teams, venue, result
  → CDN cached by tags [competition:{id}, season:{id}]
  → result published → purge tags → next request re-renders
```

No authenticated call, no per-request database write, no coupling to the admin UI.

### 5.2 A club registers a team into a season

```
Club Admin → select competition & season
  → eligibility check (affiliation current, fees settled, required roles filled)
  → create TeamSeasonEntry (status: submitted)
  → Competition Manager reviews → accepted | rejected with reason
  → acceptance generates roster slots and unlocks fixture generation for that grade
  → audit entry + notification to club
```

### 5.3 A match is played and published

```
Scorer opens Match Ops (online or pre-synced offline session)
  → records events (goal type, save, 2-min suspension, disqualification)
  → confirms line-ups and officials
  → submits → events stored, score derived, sanctions derived
  → standings recomputed by job → match status = result_confirmed
  → public cache tags purged → match centre and table update
  → delegate/referee report attached → governance follow-up if incidents flagged
```

### 5.4 A player transfers between clubs

```
Player or Club Admin initiates transfer
  → checks: same competition? transfers enabled? outstanding discipline/fees?
  → approvals: current club → regional/competition authority → new club
  → auto-approve timeout configurable per competition
  → on completion: previous roster entry closed (end date, reason), new entry created
  → person record and history untouched
```

The last line is the most important architectural constraint in the whole model: **history is closed, never overwritten**.

---

## 6. Extensibility without premature complexity

| Future need | How the architecture accommodates it without v1 work |
|---|---|
| Native mobile app | Public read API already exists; no new backend |
| Live streaming / media partners | Media module + public API; embed by reference |
| Ticketing integration | Commercial module stores external references only |
| Additional sports under TAHA | `Sport` attribute on competition and rule sets; no hardcoded handball constants |
| Zanzibar / additional national bodies | Organisation tree already generic; add a root node |
| School and youth programmes | Reuse competition + registration with a programme type |
| Statistical partners / scouting | Public API plus event-level fact table |
| Federation elections and governance workflow | Governance module; add motions/votes later |
| Payment provider change | Payment adapter interface; no domain change |

Deliberately deferred: message bus, event sourcing, CQRS read stores, graph database, micro-frontends, multi-region deployment.

---

## 7. Why this shape

| Requirement from brief | How it is met |
|---|---|
| "Management platform with a public-facing website" | Public platform is a projection; management is the system of record |
| "Conceptual separation, not separate applications" | Module boundaries + one deployable |
| "Accommodate future expansion without unnecessary complexity" | Documented seams (§6) rather than pre-built components |
| "Domain relationships between association, regions, clubs, teams, athletes, competitions, seasons, matches, officials, statistics" | Organisation tree, person-centric identities, competition hierarchy, explicit officials and statistics modules |
| "Architecture suitable for a serious national platform" | Public API, audit, permissions, offline scoring, configurable rules |
