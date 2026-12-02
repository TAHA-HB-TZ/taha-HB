# Proposed Frontend Architecture

**Status:** Proposal. Supports G1; depends on the domain model (G2) for entity shapes.

---

## 1. Two front ends, one design language

| Surface | Optimised for | Rendering | Authentication |
|---|---|---|---|
| **Public platform** | Anonymous discovery, SEO, low bandwidth | Server-rendered with revalidation | None required |
| **Management platform** | Dense forms, tables, workflows, speed of repeated action | Client-rendered inside an authenticated shell | Required |

They share a design system and primitive components, and **nothing else**. A public news card is not reused inside an admin table. This is deliberate: public components optimise for reading, admin components optimise for throughput.

---

## 2. Application structure **[RECOMMENDED]**

Single TypeScript codebase, route-group split:

```
app/
├── (public)/
│   ├── page.tsx                     home
│   ├── news/
│   │   ├── page.tsx                 index, paginated, category filter
│   │   ├── [slug]/page.tsx          article
│   │   └── category/[category]/page.tsx
│   ├── competitions/
│   │   ├── page.tsx                 listing
│   │   └── [competition]/
│   │       ├── page.tsx             hub
│   │       ├── [season]/table/page.tsx
│   │       └── [season]/fixtures/page.tsx
│   ├── clubs/
│   │   ├── page.tsx                 directory with region filter
│   │   └── [slug]/page.tsx          club profile
│   ├── players/[slug]/page.tsx      athlete profile
│   ├── fixtures/page.tsx            global fixture explorer
│   ├── match/[id]/page.tsx          match centre
│   ├── media/…                      videos, galleries
│   ├── search/page.tsx              unified search
│   └── pages/[slug]/page.tsx        policies, about, contact
│
├── (admin)/
│   ├── layout.tsx                   auth gate + nav shell
│   ├── dashboard/page.tsx
│   ├── federation/…                 org tree, regions, affiliations
│   ├── clubs/[id]/…                 club management
│   ├── athletes/…                   registry, registrations, transfers
│   ├── competitions/[id]/…          setup, entries, fixtures, table, finals
│   ├── matches/[id]/…               line-ups, scoring, report
│   ├── officials/…                  registry, appointments
│   ├── governance/…                 incidents, cases, sanctions
│   ├── editorial/…                  articles, pages, media
│   ├── commercial/…                 sponsors, memberships
│   └── settings/…                   users, roles, audit
│
├── api/
│   ├── v1/…                         public read API (versioned)
│   └── internal/…                   authenticated command endpoints
│
└── (auth)/                          sign in, register, verify, reset
```

Route groups give the two surfaces different layouts, caching rules and error boundaries without separate builds.

**Alternatives considered:** separate repositories per surface (rejected: duplicated design system and types at this team size); a static site generator for the public site (rejected: fixture and table freshness would require a rebuild pipeline and a second content model); a single-page app for everything (rejected: SEO and first-paint cost on mobile networks).

---

## 3. Rendering strategy by page type

| Page | Strategy | Revalidation | Notes |
|---|---|---|---|
| Home | Server render | 5 min + on-publish purge | Featured content is editorial order |
| Article | Server render | On publish/edit | Long CDN TTL; purge by article tag |
| Competition hub | Server render | On season/result change | Editorial blocks + data views |
| Fixtures list | Server render | On result/fixture change | Filter state in URL (shareable) |
| Table | Server render | On result confirm | Computed server-side, never in the browser |
| Match centre | Server shell + live fragment | Fragment polled during play | Degrades to static result page |
| Club / player | Server render | On data change | Person page may aggregate many seasons |
| Search | Server render of results | No cache | Query in URL |
| Admin | Client render | n/a | Prefetch on hover/intent |

**Rule:** no table, standing, ranking or statistic is ever computed in the browser. The server is the only place a ladder position exists.

---

## 4. Data access

```
Public pages ──▶ typed read functions ──▶ public read API / domain queries ──▶ cache
Admin pages  ──▶ mutation + query hooks ──▶ /api/internal/* ──▶ command services
```

- **Types** are generated from a single schema (the domain contract), not hand-written twice.
- **Server components** fetch directly server-side; the browser never sees a database credential or an internal API token.
- **Client components** use a query cache with explicit invalidation after mutations; no global mutable store is needed for v1.
- **Optimistic updates** are limited to low-risk interactions (toggling a flag, reordering), never to scoring or results.

---

## 5. Component architecture

```
design-system/          tokens, primitives (Button, Input, Table, Tabs, Badge, Dialog, Toast)
public-components/      NewsCard, PlayerCard, FixtureRow, TableGrid, MatchScore, SponsorWall
admin-components/       DataTable, FilterBar, EntityPicker, FormSection, ConfirmDialog,
                        AuditTrail, StatusPill, ScorePad, LineupBoard
feature-blocks/         composed, page-specific assemblies
```

### 5.1 Design system

- **Tokens** for colour, spacing, typography, radius, elevation and motion; dark mode is *not* in scope for v1.
- **Primitives** are accessible by construction: labelled inputs, visible focus, keyboard-operable menus, live-region announcements for async results.
- **Two density modes** for admin surfaces (comfortable / compact).
- **No page-level bespoke CSS.** New visual needs become tokens or primitives, or they are rejected.

### 5.2 Reusable public components (from reference evidence)

| Component | Fields | Source of truth |
|---|---|---|
| `NewsCard` | date, headline, category, image, url | article |
| `PlayerCard` | photo, name, positions, team | person + roster entry |
| `FixtureRow` | round, date, home, away, score, venue, status | match |
| `TableGrid` | position, team, played, won, drawn, lost, for, against, difference, points | computed standings |
| `MatchScore` | home/away, score, status, period | match |
| `SponsorWall` | tier, logos | sponsor record |
| `ClubCard` | crest, name, region, teams count | organisation |

### 5.3 Admin components worth designing early

| Component | Why it is hard |
|---|---|
| `DataTable` | Server-side pagination, sorting, filters in URL, column visibility, bulk actions, CSV export |
| `ScorePad` | Fast, thumb-friendly, offline-tolerant, one-tap event entry, undo |
| `LineupBoard` | Seven-plus-substitutes, positions, captain, goalkeeper designation, eligibility warnings |
| `EntityPicker` | Search-as-you-type across people, clubs, teams, venues with scope filtering |
| `EligibilityPanel` | Explains *why* a player is ineligible, with rule references |

---

## 6. Offline-first scoring (the one true offline requirement)

**[RECOMMENDED]** An installable PWA limited to match operations:

1. Match manager prepares a session online before the match; the app caches fixture, line-ups and rosters.
2. Events are written to a local durable queue (IndexedDB) with monotonic sequence numbers.
3. Submission syncs in order; the server accepts idempotent batches keyed on `(matchId, clientSessionId, sequence)`.
4. Conflicts resolve server-side: the server is authoritative on match state, the client is authoritative on nothing but its own event log.
5. A match cannot be finalised without a confirmation step (PIN or explicit second confirmation) to prevent accidental close.

This is the only place where offline behaviour is justified. Attempting to make registration or admin workflows offline would multiply complexity for little gain.

---

## 7. Internationalisation

- **Public:** Swahili default, English available; per-page locale switching; `hreflang` for indexed pages.
- **Content:** each article/page carries per-locale publication state; a missing translation falls back with an explicit "available in English only" marker rather than silently mixing languages.
- **Data:** proper nouns (club, person, venue) are single-valued and not translated; labels, statuses and error messages are translated.
- **Dates and numbers:** rendered in EAT with locale-appropriate formatting; match times always shown with the timezone label on cross-border pages.
- **Admin:** labels translated; operational vocabulary (e.g. "grade", "fixture") kept consistent via a terminology glossary to avoid drift between English and Swahili.

---

## 8. Accessibility

Target **WCAG 2.2 AA** for public surfaces; the same baseline for admin, with one addition: every data table must be operable by keyboard and announced with row/column context.

| Concern | Requirement |
|---|---|
| Colour | 4.5:1 body text, 3:1 large text and UI boundaries; status never conveyed by colour alone |
| Keyboard | All interactive elements reachable; visible focus; no keyboard traps in dialogs |
| Forms | Programmatic labels, inline error text tied to the field, error summary at the top |
| Media | Meaningful alt text for content images; decorative images empty-alt; captions for video where supplied |
| Motion | Respect `prefers-reduced-motion`; no autoplaying carousels |
| Live data | Score updates announced politely, not assertively |
| Language | `lang` attribute set per locale; language switch is a real link |

Not verified at this stage: any conformance claim would be premature — no audit has been run.

---

## 9. Performance budgets

Set as hard budgets enforced in CI, because the audience is mobile-first on metered data **[ASSUMPTION: median 3G-class connection]**.

| Budget | Public page | Admin page |
|---|---|---|
| JS shipped (compressed) | ≤ 120 KB | ≤ 350 KB |
| CSS (compressed) | ≤ 40 KB | ≤ 80 KB |
| Largest Contentful Paint (3G, mid-tier device) | ≤ 2.5 s | ≤ 3.5 s |
| Total image weight above the fold | ≤ 300 KB | n/a |
| Third-party scripts | ≤ 1 (analytics only) | ≤ 1 |
| Fonts | System stack or ≤ 2 weights, self-hosted | same |

Techniques: server rendering, image resizing and modern formats at the edge, no client-side UI framework on the public site beyond what interactivity requires, route-level code splitting, and deferring analytics.

---

## 10. SEO and sharing

- Canonical URLs for every entity, with slug history and 301 redirects.
- Structured data: `SportsOrganization`, `SportsTeam`, `Person`, `SportsEvent`, `NewsArticle`, `BreadcrumbList`.
- Open Graph images generated per entity (match, club, player, article).
- Sitemaps generated per content type plus a fixtures sitemap.
- `noindex` on admin, search results and thin fixture pages with no result.
- Share links that survive slug changes.

---

## 11. Error and empty states

Design these explicitly; they are not a polish task.

| State | Public | Admin |
|---|---|---|
| Empty | Explanation + next best action ("No fixtures published for this season yet") | Cause + permission-aware call to action |
| Not found | Branded 404 with search and popular links | 404 with breadcrumb back to list |
| Forbidden | n/a | Explain the required role and who can grant it |
| Server error | Branded 500, retained navigation | Error id shown for support reference |
| Offline | Cached shell + last known data with timestamp | Scoring console enters offline mode explicitly |
| Stale | "Last updated" timestamp on tables and results | Warning banner when acting on stale draft data |

---

## 12. Frontend anti-patterns explicitly rejected

1. Rendering a table from client-fetched match rows.
2. A single global store holding the entire admin session state.
3. Reusing public marketing components inside admin tables.
4. Hardcoding competition names, age groups or positions in components.
5. Silently translating missing Swahili content into English without marking it.
6. Carousels as the primary navigation for fixtures or results.
7. Client-side authorisation checks treated as security.
8. Building a native app before the PWA is proven.
