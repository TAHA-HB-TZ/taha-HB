# Proposed Backend Architecture

**Status:** Proposal. Depends on G2 (domain model) and G3 (business rules) for entity and rule detail.

---

## 1. Shape

**[RECOMMENDED]** A modular monolith exposing two API surfaces from one codebase:

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Presentation layer                         │
│  Public read routes (SSR)   ·   Internal command routes   ·   /api/v1 │
└───────────────────────────────┬─────────────────────────────────────┘
┌───────────────────────────────▼─────────────────────────────────────┐
│                        Application layer                            │
│  Command handlers · Query handlers · Authorisation · Validation      │
│  Transaction boundaries · Idempotency · Audit emission               │
└───────────────────────────────┬─────────────────────────────────────┘
┌───────────────────────────────▼─────────────────────────────────────┐
│                           Domain layer                              │
│  Entities · Value objects · Aggregates · Domain services · Rules     │
│  (no I/O, no framework, fully unit-testable)                        │
└───────────────────────────────┬─────────────────────────────────────┘
┌───────────────────────────────▼─────────────────────────────────────┐
│                       Infrastructure layer                          │
│  PostgreSQL · Object storage · Queue · Mail/SMS · Payments · Cache   │
│  Auth provider · Search · Observability                              │
└─────────────────────────────────────────────────────────────────────┘
```

Dependencies point inward only. The domain layer has no knowledge of HTTP, SQL, or any vendor.

---

## 2. API surfaces

### 2.1 Public read API — `/api/v1`

Anonymous, versioned, cacheable, read-only.

| Resource | Endpoints (shape, not yet final) | Notes |
|---|---|---|
| Organisation tree | `/organisations`, `/organisations/{slug}` | National, region, club |
| Clubs | `/clubs`, `/clubs/{slug}`, `/clubs/{slug}/teams` | Filter by region |
| People | `/players`, `/players/{slug}`, `/players/{slug}/seasons` | Only published profiles |
| Competitions | `/competitions`, `/competitions/{slug}`, `/seasons/{id}` | Competition → season |
| Grades | `/seasons/{id}/grades` | Divisions within a season |
| Fixtures | `/seasons/{id}/fixtures`, `/grades/{id}/fixtures` | Round, date, venue, status |
| Tables | `/grades/{id}/standings` | Computed and cached |
| Matches | `/matches/{id}`, `/matches/{id}/statistics` | Result, line-ups, events |
| News | `/articles`, `/articles/{slug}`, `/categories` | Locale-aware |
| Search | `/search?q=` | Cross-entity |
| Reference data | `/reference/{positions,age-groups,regions,venues}` | For clients and widgets |

Design rules:

- **Versioned path** (`/v1`); additive changes only within a version.
- **Cursor pagination**, page size capped, with `has_more` and `next_cursor`.
- **ETag and `Cache-Control`** on every cacheable response; immutable URLs where content is historical.
- **Visibility enforced in the query**, not in the serializer: hidden organisations and unpublished records never leave the database.
- **No enumeration of private data** — endpoints return published projections only; there is no "private" variant of this API.
- **Stable identifiers** in responses; slugs are convenience, never the key.

### 2.2 Internal API — `/api/internal/*`

Authenticated, session-bound, non-cacheable.

- Mutations are **commands**, not generic CRUD: `POST /matches/{id}/confirm-result`, not `PATCH /matches/{id}` with an arbitrary body.
- Every command carries an **expected version** (optimistic concurrency) and an **idempotency key** for retryable operations.
- Responses return the resulting resource projection plus a `version`.
- Errors are structured: `code`, `message`, `field_errors`, `rule_reference`, `trace_id`.

### 2.3 Why not GraphQL

Considered and rejected for v1: caching at the CDN and permission reasoning are simpler with resource endpoints; the team gains little from query flexibility when every screen is known; introspection and complexity limits would consume review effort better spent on business rules. The typed-contract approach keeps the option open later.

---

## 3. Domain modules and their responsibilities

| Module | Key commands | Key invariants |
|---|---|---|
| `organisations` | create org, affiliate club, appoint role, archive org | A club has exactly one parent region; an org cannot be its own ancestor; affiliation has a validity period |
| `people` | register person, create athlete profile, record guardianship, merge duplicates | A person is never deleted if they have registration history; a minor must have a guardian before competition entry |
| `memberships` | issue membership, renew, suspend | Membership number uniqueness; validity windows do not overlap for the same type |
| `competitions` | create competition/season/grade, invite entries, accept entry, generate fixture | Season dates bound all its fixtures; a grade cannot be fixtured before team entries are accepted |
| `matches` | schedule, reschedule, assign officials, submit lineup, record event, confirm result, abandon | Scores derive from events; a finalised match is immutable except via an explicit correction workflow |
| `statistics` | recompute standings, recompute player aggregates | Standings are derived, never edited by hand; recomputation is idempotent |
| `officials` | register referee, grade, appoint to match, submit report | An official cannot be appointed to a match involving a club they are affiliated with |
| `governance` | log incident, open case, apply sanction, record acknowledgement | Sanctions have effective dates and block eligibility while active |
| `commercial` | create sponsor, place sponsor, create product, record entitlement | Sponsor placements have date windows; entitlements reference external ticketing only |
| `editorial` | create article, schedule publication, manage media, localise | Publication requires all mandatory fields and a locale; unpublished content never appears publicly |
| `reporting` | run report, export dataset | Exports are audited and scoped to the requester's organisation |

---

## 4. Data access and persistence

- **One PostgreSQL database.** Relational integrity is the point; the domain is highly relational.
- **Migrations** are versioned, forward-only in production, reviewable, and tested against a restored snapshot.
- **Transactions** wrap a single command. Cross-aggregate consistency is achieved by domain events processed after commit, not by distributed transactions.
- **Read models** (standings, aggregates, search documents) are derived tables refreshed by jobs; they are never the source of truth.
- **Soft delete** is used only where history matters (people, registrations, matches); editorial content may be hard-deleted after a retention period.
- **Row-level scoping:** every organisation-owned table carries an `organisation_id`, and the query layer enforces scope from the authenticated session — never from a client-supplied parameter.
- **Indexing** follows query patterns: fixture lookups by `(season_id, round, kickoff_at)`, standings by `(grade_id, position)`, person lookups by trigram on name.

A physical schema is intentionally **not** produced in this phase (see G4).

---

## 5. Consistency and background work

### 5.1 Outbox pattern

Every command that must trigger side effects writes an `outbox_event` in the same transaction. A worker drains the outbox. This guarantees "result confirmed → public cache purged → notifications sent" without a message broker.

### 5.2 Job inventory

| Job | Trigger | Idempotent |
|---|---|---|
| Recompute standings for a grade | Match confirmed/corrected | yes |
| Recompute player/team season aggregates | Match confirmed/corrected | yes |
| Purge CDN tags | Entity published/changed | yes |
| Send notification batch | Outbox drain | yes, keyed on event id |
| Generate fixture for a grade | Command | yes, keyed on `(grade_id, version)` |
| Import/export dataset | Manual | yes, keyed on job id |
| Media derivative generation | Upload | yes |
| Search document refresh | Entity change | yes |
| Eligibility sweep (expiring sanctions, expired affiliations) | Nightly | yes |
| Deadline reminders (registration close, fixture confirmation) | Nightly | yes |

### 5.3 What is deliberately not asynchronous

Scoring submission, result confirmation and registration submission are synchronous. A user must know immediately whether it worked.

---

## 6. Authentication and authorisation

- **Authentication:** email/phone + password with optional OTP; session cookies (httpOnly, secure, sameSite) for web; short-lived tokens only if a native app appears. Consider a managed identity provider, but the role model stays ours.
- **Authorisation:** a policy layer evaluates `(actor, action, resource)` where `resource` carries its organisation scope. Deny by default.
- **Scope propagation:** a regional administrator's queries are automatically narrowed to their region and its clubs; this is enforced in the data-access layer, not repeatedly in controllers.
- **Elevation:** actions with high impact (finalise match, apply sanction, delete registration) require an explicit confirmation and are always audited.
- **Session rules:** idle timeout on admin surfaces, forced re-authentication for sensitive changes, immediate revocation on role removal.

Full matrix in document 09.

---

## 7. Integrations

| Integration | Direction | Pattern | v1? |
|---|---|---|---|
| Payment (mobile money, cards) | Outbound + webhook | Adapter interface; provider-agnostic; webhook verified and idempotent | Yes (fees only) |
| SMS | Outbound | Queue + templated message; delivery status recorded | Yes |
| Email | Outbound | Transactional provider; bounce handling | Yes |
| Ticketing | Reference only | Store external event/seat references; no ticket issuing | Phase 5 |
| Social/analytics | Outbound | Server-side events; consent-aware | Yes |
| Video/streaming | Reference only | Embed identifiers per match | Phase 5 |
| IHF/CAHB results exchange | Outbound export | Manual CSV/JSON export initially; no assumed API | Phase 6 |
| Mapping/venue | Inbound reference | Static venue coordinates | Phase 2 |

**Rule:** every integration sits behind an interface with a fake implementation for tests. No vendor type leaks into the domain.

---

## 8. Observability

| Signal | Implementation |
|---|---|
| Structured logs | JSON, request id, actor id, org scope, command name, duration, outcome |
| Traces | Distributed tracing across request → query → job |
| Metrics | Request rate/latency/error, job failures, queue depth, cache hit ratio, scoring sync conflicts |
| Health | `/health/live` and `/health/ready` with database and queue checks |
| Audit | Separate from logs; queryable per entity and per actor |
| Alerting | Error rate, job failure streaks, certificate expiry, disk/storage growth, failed payment webhooks |
| Error tracking | Grouped exceptions with release tagging |

---

## 9. Backend standards

1. **No business rule in a controller.** Rules live in the domain and are unit-tested without a database.
2. **No raw SQL in presentation code.** Queries belong to repositories/read models.
3. **Every mutation is auditable and attributable.**
4. **Every external call has a timeout, a retry policy and a circuit breaker.**
5. **Every list endpoint is paginated.** No unbounded queries.
6. **Every date is stored UTC with an explicit type**; date-only fields are typed as dates.
7. **Every state transition is explicit** (draft → submitted → approved → published → archived), never implied by a boolean.
8. **No enum in the database that the business can change.** Configurable values (competition formats, age groups, positions) are reference tables.
