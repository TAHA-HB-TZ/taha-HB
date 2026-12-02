# TAHA Platform — Architecture Documentation

**Status:** Architecture and system-design phase. **No implementation, repository, schema, migration, deployment or infrastructure provisioning has been performed**, and none should begin before the gates in §4 are passed.
**Date:** 30 November 2026 — **Revision 2** (incorporating the first review)
**Owner:** TAHA (Tanzania Amateur Handball Association) — digital platform programme

---

## 1. What changed in revision 2

The first issue was reviewed and seven matters were raised. Each is answered in a specific place, and each answer changed something:

| Review point | Where it is answered | What changed |
|---|---|---|
| 1. Prototype availability | **doc 14** (rewritten), doc 03 §5, ADR-012, Q-22 | The prototype was supplied and has been fully inventoried. The "unavailable" blocker is withdrawn; the gap analysis is complete; ADR-012 now rests on the brief's gate alone |
| 2. REA evidence validation | **doc 02 §3.4**, doc 01 §12 | The API claim was tested, not inferred. The finding is corrected and narrowed: the API is real, undocumented and same-origin, not a "public API" |
| 3. ADR evidence classification | **doc 13 §1.1** | Every ADR now shows its verified requirement, observed behaviour, engineering recommendation and unvalidated assumption. All remain Proposed |
| 4. Business and operational reality | **doc 15** (new) | Data ownership, registration verification, competition administration, result approval, regional responsibility, safeguarding operations, support tiers, RACI |
| 5. Permissions and data governance | **doc 16** (new) | Derived authority (permission × scope × time), temporal integrity, minors and consent, audit semantics, separation of duties |
| 6. Technical feasibility | **doc 17** and **doc 18** (new) | Offline scoring conflict taxonomy and finalisation protocol; SSR/CSR trade-offs with real frameworks and their operating costs, and **no framework selected** |
| 7. Assumption validation | doc 13 §2 and §3, doc 15 §11 | No assumption is promoted to a requirement. Every open question now names the role that must answer it, the artefact it blocks, and when |

Two statements in the first issue were wrong and are corrected explicitly: the prototype was not missing (doc 14 §1), and the Netball Australia API was described more confidently than the evidence supported (doc 02 §3.4).

---

## 2. Evidence labels

| Label | Meaning |
|---|---|
| **[OBSERVED]** | Directly visible in a public page, HTTP response, sitemap, published policy, vendor documentation or the supplied prototype. Reproducible. |
| **[INFERRED]** | A reasoned conclusion drawn from observed evidence. Could be wrong; must not be treated as fact. |
| **[RECOMMENDED]** | A design proposal from this team. Requires approval. |
| **[ASSUMPTION]** | Something assumed in order to proceed. If wrong, the dependent design changes. |
| **[UNRESOLVED]** | An open question that must be answered by a named TAHA role before the dependent design is finalised. |

Three rules apply throughout:

- An observed front-end feature **never** implies a back-end implementation. Where we describe how a reference system works internally, it is labelled as inference unless documentation states it.
- Reference-site behaviour is evidence of **requirements and failure modes**, never a template to copy.
- **No assumption in this documentation is a requirement.** Assumptions stay labelled until a named role answers the linked question, in writing.

---

## 3. The prototype

`TAHA – Handball Website.html` was supplied on 30 November 2026 and has been analysed in full (doc 14).

It is a **single-file, client-rendered presentation prototype**: 21 routes, a hash router, all content in an inline `DATA` object, no backend, no identity, no persistence beyond `localStorage`. It establishes the public product's tone, navigation, terminology and screen composition. It contains **no operations**, so it cannot be read as a specification — and doc 14 §9.3 lists thirteen internal inconsistencies in its sample data to make that concrete.

**Demo data, not real data.** Every figure, record, club, player, match, score, statistic and aggregate quoted anywhere in this documentation from the prototype (for example "331 goals", "6 clubs", "Arusha Peaks", `ap: 6`) is **demonstration data only**. None of it is TAHA data, none of it has been verified against any real competition, and none of it may be used as a requirement, a seed value, a test fixture or a baseline. Where a number appears in the documents it is quoted as evidence of what the prototype *displays*, never as evidence of what is true.

**Recommendation:** commit a byte-identical copy to `reference/taha-prototype.html` so later claims are checkable against a fixed artefact.

---

## 4. Approval gates

**No gate has been passed.** Work on the far side of a gate is provisional and marked as such.

| Gate | Question it answers | Evidence pack | Status |
|---|---|---|---|
| **G1 — Product scope** | Which users, domains and features are in release 1? | 03, 04, 12, 14 | **Awaiting approval** — pack is now complete |
| **G2 — Domain model** | Are the entities, relationships and hierarchy right for Tanzanian handball? | 07, 15 §6, 16 §2 | **Awaiting approval** — blocked by Q-02, Q-03, Q-04, Q-28 |
| **G3 — Business rules** | Are competition, registration, eligibility and match rules correct and complete? | 08, 14 §6, 15 §3–5, 17 | **Awaiting approval** — blocked by Q-05, Q-07, Q-11, Q-21, Q-26, Q-29, Q-30 |
| **G4 — Database architecture** | Is the physical PostgreSQL design approved against the approved domain model? | 07 §7 (conceptual only) | **Not started — blocked by G2 and G3** |

Deliberately, this phase stops at a **conceptual** data model. No physical schema, table DDL or migration is produced here.

Two additional gates now exist implicitly and should be made explicit at the next review:

| Gate | Question | Evidence needed |
|---|---|---|
| **G0 — Evidence sufficiency** | Is each ADR's evidence column (doc 13 §1.1) strong enough to accept it? | This documentation, plus written answers to the blocking questions |
| **G5 — Delivery feasibility** | Who builds and maintains it, on what budget, on which stack? | Q-18 answered, hosting decision (doc 10), one-day framework spike (doc 18 §7) |

---

## 5. Document map

| # | Document | Purpose |
|---|---|---|
| 01 | [Research — Adelaide Thunderbirds](01-research-adelaide-thunderbirds.md) | Reference site 1, with an evidence re-validation appendix |
| 02 | [Research — Netball Australia](02-research-netball-australia.md) | Reference site 2, including the verified API finding (§3.4) |
| 03 | [Comparative analysis](03-comparative-analysis.md) | Adopt/adapt/reject, domain coverage, completed prototype gap analysis |
| 04 | [TAHA system architecture](04-taha-system-architecture.md) | Overall shape, bounded contexts, module map |
| 05 | [Frontend architecture](05-frontend-architecture.md) | Public and management platforms, components, i18n, budgets |
| 06 | [Backend architecture](06-backend-architecture.md) | Layers, API surface, jobs, outbox, integrations |
| 07 | [Conceptual domain model](07-domain-model.md) | Entities, relationships, ERDs, modelling decisions |
| 08 | [Business logic and workflows](08-business-logic-workflows.md) | Competition, registration, match operations rules |
| 09 | [Security and permissions](09-security-permissions.md) | Roles, matrix, safeguarding, data protection |
| 10 | [Infrastructure and deployment](10-infrastructure-deployment.md) | Environments, hosting, storage, backup, cost |
| 11 | [Development, testing and CI/CD](11-dev-testing-cicd.md) | Branching, quality gates, test strategy |
| 12 | [Phased roadmap and risks](12-roadmap-risks.md) | Phases, dependencies, risks, success measures |
| 13 | [Decision log, assumptions, open questions](13-decisions-assumptions-open-questions.md) | ADRs with evidence classification; 34 open questions with named owners |
| 14 | [Prototype inventory](14-prototype-inventory.md) | Completed analysis of the supplied HTML concept |
| 15 | [Operating model](15-operating-model.md) | **New** — who does what operationally, and what the software must therefore do |
| 16 | [Permissions and data governance](16-permissions-data-governance.md) | **New** — scoped authority, history, minors, consent, audit, accountability |
| 17 | [Offline scoring feasibility](17-offline-scoring-feasibility.md) | **New** — conflicts, multi-device, duplicates, recovery, finalisation |
| 18 | [Rendering architecture trade-offs](18-rendering-architecture-tradeoffs.md) | **New** — SSR/CSR options, operating costs, decision procedure |

**Suggested review order:**

1. `13` §1.1 and §3 — see what rests on evidence and what 34 questions are outstanding.
2. `14` — what the prototype does and does not settle.
3. `15` and `16` — whether the organisation described matches TAHA's reality.
4. `03` and `17`/`18` — scope and feasibility.
5. `07` and `08` — the domain and rules, at G2 and G3.

---

## 6. Investigation method

For each reference site:

1. Fetched the homepage, section hubs, listing pages and detail pages over plain HTTP, recording status codes and response headers.
2. Read the XML sitemap to enumerate published page types and URL patterns — the most reliable public signal of information architecture.
3. Inspected HTTP headers for platform, CDN and caching behaviour.
4. Inspected embedded page configuration and the site's own JavaScript bundles for client-side data sources.
5. Requested one endpoint whose path is constructed in the site's own public JavaScript, to test whether a claim about API consumption held (doc 02 §3.4).
6. Read the operator's published help centre and policy documents to separate *published rules* from *observed UI*.
7. Cross-checked public reporting for the Tanzanian context.

**Not done, deliberately:** no form was submitted, no account was created or accessed, no authentication was attempted, no endpoint was guessed or fuzzed, no destructive action was taken. All requests were anonymous `GET`s of publicly served resources.

**Not done, and stated as a limitation:** no accessibility audit, no performance measurement with real-user data, no legal advice, and no interviews with TAHA. Documents 15–17 describe required operating behaviour; they do not claim to describe TAHA's current practice.

---

## 7. The scope rule adopted for this phase

The platform is a **sports management system with a public front door**, not a brochure site. That single decision drives most of the architecture:

- The public website is a *projection* of competition and organisational data, not a hand-maintained set of pages.
- The management platform is the system of record.
- Editorial content and sporting data are separate concerns with different lifecycles, audiences and permissions.

This mirrors what the reference ecosystem shows — a public site and a competition platform as distinct systems with different owners — while avoiding the fragmentation that comes with a third-party platform TAHA does not control.
