# Development, Testing and CI/CD Proposal

**Status:** Proposal. No repository, pipeline or environment exists yet.

---

## 1. Repository and branching

| Decision | Recommendation |
|---|---|
| Repositories | **One monorepo** containing app, worker, database migrations, docs and infrastructure-as-code |
| Branching | Trunk-based: short-lived feature branches merged into `main` within days |
| Long-lived branches | None; `main` is always deployable |
| Releases | Tagged from `main`; deployable at any commit |
| Environments | `main` → staging automatically; production on approval |

**Why trunk-based:** a small team, one deployable, and a strong need for frequent small changes. Long-lived branches would create merge debt in the domain layer, which is the most expensive place to resolve it.

### 1.1 Branch and commit conventions

```
feat/competition-fixtures        branch
fix/standings-tiebreak           branch
chore/upgrade-postgres-client    branch
```

Commit messages: `type(scope): imperative summary` (e.g. `fix(standings): apply head-to-head before goal difference`). Squash-merge to `main` with the PR title as the commit subject.

---

## 2. Pull request standard

Every PR must satisfy:

1. **Scope** — one concern, described in the template (what, why, risk, rollback).
2. **Tests** — new behaviour covered; bug fixes include the failing case.
3. **Rules traceability** — business-rule changes cite the rule ID from document 08.
4. **Migrations** — reviewed for backward compatibility and data volume.
5. **Screens** — a before/after capture for visible changes.
6. **Permissions** — any new route declares its role and scope, reviewed explicitly.
7. **Docs** — ADR added or amended if a decision changed.

Review requirements: one approval minimum; two for migrations, permissions, authentication or payment code.

---

## 3. Test strategy

The pyramid is weighted toward the domain, because that is where the rules live and where bugs are most costly.

```
        ▲  E2E (few, critical journeys)
       ╱ ╲
      ╱   ╲  Integration (API + database, moderate)
     ╱─────╲
    ╱       ╲ Unit / domain (many, fast)
   ╱─────────╲
  Contract & migration checks
```

### 3.1 Unit / domain tests

- Pure domain functions: fixture generation, standings, tie-breaks, eligibility, sanction serving, transfer state machine.
- Table-driven tests for rule matrices (outcomes × ruleset variations).
- Property-based tests for fixture generation: every team plays the right number of matches, no self-fixtures, home/away balance constraints.
- Seedable randomness for any generated schedule, so failures are reproducible.

### 3.2 Integration tests

- API routes with a real database (containerised), migrations applied, seeded fixtures.
- Permission matrix tests: for every role, assert allowed and denied cases. This is the highest-value integration suite in the system.
- Organisation-scope leakage tests: a regional admin must not read another region's club.
- Job tests: idempotency — run twice, assert one effect.

### 3.3 Contract tests

- Public API schema snapshot tests; a breaking change fails CI and requires a version bump.
- Serializer tests asserting that private fields never appear in public projections (explicit allowlist, not denylist).

### 3.4 End-to-end tests

Kept deliberately small — the journeys where a failure is unacceptable:

1. Supporter browses a competition, opens a fixture, sees a result.
2. Club admin logs in, registers a player, sees the roster.
3. Competition manager accepts an entry and generates a fixture.
4. Scorer records a match, confirms the result, standings update publicly.
5. Transfer request is approved by three parties and the roster closes correctly.

Accessibility checks (automated axe scan) run on key public templates and on the admin shell.

### 3.5 Migration tests

- Run all migrations forward on an empty database.
- Run against an anonymised production-shaped snapshot in staging.
- Assert no destructive change without an explicit approved flag.

### 3.6 What is not automated

- Visual regression across browsers (manual review at each milestone).
- Load testing beyond a baseline simulation of match-day traffic (once before launch).
- Penetration testing (external, annually once real data exists).

---

## 4. CI pipeline

```
PR opened/updated
├── install (lockfile-enforced)
├── lint + format check
├── typecheck
├── architecture boundary check (dependency rules)
├── unit tests
├── integration tests (containerised DB)
│     └── migrations applied from scratch
├── build (production image)
├── bundle size + performance budget check
├── dependency vulnerability scan
├── secret scan
└── docs link check (optional)

merge to main
├── build image, tag with commit SHA
├── push to registry
├── deploy to staging
├── run migrations (staging)
├── smoke tests (home, fixture, login, API health)
└── publish preview URL for review

production release (approved)
├── database backup marker
├── deploy new image (rolling)
├── run migrations
├── smoke tests
├── monitor error rate + latency 30 min
└── tag release notes
```

Hard gates: typecheck, unit, integration, boundary check, vulnerability scan. A performance-budget breach warns on PRs and blocks release.

### 4.1 Seeding and fixtures

- A deterministic seeder builds a realistic competition: 12 clubs across 4 regions, 3 grades, 18 rounds, officials, sponsors, articles.
- Two seed profiles: `minimal` (fast CI) and `demo` (training environment).
- Demo data is clearly labelled synthetic in the UI footer of the demo environment.

---

## 5. Quality standards

| Area | Standard |
|---|---|
| Type safety | Strict mode; no implicit `any`; no unchecked index access |
| Database access | Parameterised only; query layer owns SQL; no string concatenation |
| Dates | UTC in storage, explicit timezone at the boundary; no naive date arithmetic |
| Money | Integer minor units; no floating point anywhere |
| Errors | Typed result objects in the domain; exceptions only for genuinely exceptional conditions |
| Logging | Structured JSON; no personal data in logs (names, phone numbers, emails redacted) |
| Comments | Explain *why*, not *what*; rule IDs referenced where they aid traceability |
| Accessibility | Every new interactive component has a keyboard test |
| Public API | Additive changes only within a version |

---

## 6. Documentation as part of delivery

| Artefact | Where | When updated |
|---|---|---|
| Architecture decisions | `docs/adr/` | When a decision is made or reversed |
| Domain glossary | `docs/glossary.md` | When terminology changes |
| API reference | Generated from the contract | On every release |
| Runbooks | `docs/runbooks/` | Before the feature goes live |
| Rule register | This document set | On G3 approval and on any rule change |

**Glossary discipline matters more than usual here.** Terms like *region*, *club*, *team*, *grade*, *fixture*, *clearance* and *transfer* are used inconsistently across sports organisations. One agreed definition per term, bilingual, avoids a class of modelling bugs that no test will catch.

---

## 7. Release and change management

| Change type | Approval | Notes |
|---|---|---|
| Routine feature | Tech lead | Behind feature flag if user-visible during a live competition |
| Database migration | Tech lead + second reviewer | Backward-compatible for one release |
| Permission model change | Tech lead + TAHA administrator | Documented in the audit trail |
| Rule change during a live season | TAHA competition authority | New ruleset version; existing results unchanged |
| Emergency fix | On-call + tech lead | Post-incident review within 5 working days |
| Season freeze | Policy | No schema changes during the final two rounds and finals of a national competition |

That last rule is a domain-specific operational constraint worth stating explicitly: **do not ship structural change in the middle of a competition.**

---

## 8. Team shape and cadence (assumption)

**[ASSUMPTION]** A team of roughly 2–4 engineers plus design, with TAHA providing domain expertise and an acceptance decision-maker.

| Practice | Cadence |
|---|---|
| Demo to TAHA | Fortnightly |
| Rule clarification workshop | Weekly during phases 1–3 |
| Release to staging | Continuous |
| Release to production | Weekly, or on demand |
| Retrospective | Fortnightly |

If the team is smaller, the roadmap in document 12 extends; the architecture does not change.

---

## 9. Definition of done

A feature is done when:

1. It is implemented against an approved rule (BR-xx) or an approved UX decision.
2. Domain logic is unit-tested; the route is integration-tested.
3. Permissions are declared and tested for allow *and* deny.
4. Audit entries are written for administrative writes.
5. It is accessible by keyboard and passes the automated scan.
6. Its public surface is server-rendered and within the performance budget.
7. Error, empty and loading states exist.
8. It is documented for administrators in the operations guide.
9. It runs in staging with realistic data.
10. It has a rollback path (flag off, or backward-compatible migration).
