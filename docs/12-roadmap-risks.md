# Phased Implementation Roadmap and Risk Register

**Status:** Proposal. **No phase is authorised.** Each phase begins only after its entry criteria are met and the relevant gate is passed.

---

## 1. Phase overview

```
Phase 0  Discovery & architecture approval        no code
Phase 1  Foundation + public platform             Level 2–3
Phase 2  Registration, clubs, athletes            Level 4 (people)
Phase 3  Competition management + fixtures        Level 4 (competition)
Phase 4  Match operations + statistics            Level 4 (results)  ← first "real platform" milestone
Phase 5  Governance, development, commercial      Level 5
Phase 6  Integrations, ecosystem, expansion       Level 6
```

Sequencing logic: **people before competition, competition before results, results before statistics.** Each phase produces a system that is genuinely usable on its own, because TAHA's adoption will be incremental and a half-built registration system is worse than none.

---

## 2. Phase detail

### Phase 0 — Discovery and architecture approval

**Goal:** agree what is being built and on what model.

| Deliverable | Status |
|---|---|
| Reference-site investigation reports | Complete (documents 01, 02) |
| Comparative analysis | Complete (document 03) |
| System, frontend and backend architecture | Complete (04–06) |
| Conceptual domain model | Complete (07) |
| Business rules register | Complete, with open questions (08) |
| Security and permissions model | Complete (09) |
| Infrastructure, CI/CD, roadmap | Complete (10–12) |
| Prototype inventory | **Blocked — file not supplied** |
| TAHA answers to Q-01…Q-15 | Outstanding |

**Exit criteria:** G1, G2 and G3 approved; prototype analysed; hosting/compliance position agreed.

**Duration:** short, and entirely dependent on TAHA review turnaround.

---

### Phase 1 — Foundation and public platform

**Goal:** a real public platform running on real data structures, so the website is never a dead end.

| Includes | Excludes |
|---|---|
| Repository, CI/CD, environments, monitoring | Public registration |
| Design system, public shell, navigation, i18n | Competition management UI |
| Editorial module: articles, pages, media, promotions | Statistics |
| Organisation registry seeded with regions and clubs | Ticketing |
| Club directory and club pages | Payments |
| Competition, season, grade, team, person read models | |
| Fixture and result pages (read-only, admin-entered) | |
| Public read API v1 (subset) | |
| Search over content and entities | |
| Sponsor inventory | |

**Entry:** G1 and G2 approved; prototype inventory complete.
**Exit:** public site live with accurate clubs, competitions and fixtures; editor able to publish without developer help; API documented; performance budgets met.

**Dependency:** the region and club list (Q-02) is a hard blocker for seeding.

---

### Phase 2 — Registration, clubs and athletes

**Goal:** the system of record for people begins.

| Includes | Excludes |
|---|---|
| Accounts, authentication, MFA for admins | Competition entry fees |
| Person registry, duplicate handling, guardianship | Referee accreditation |
| National membership and member numbers | Ticketing |
| Club administration (profile, staff, governance roles) | |
| Team and roster management | |
| Season registration with windows and forms | |
| Transfer/clearance workflow | |
| Eligibility checks (age, sanctions, membership) | |
| Affiliation renewal and compliance | |

**Entry:** G3 approved for registration and transfer rules; legal basis for minors' data confirmed.
**Exit:** a club can register a full squad for a season end-to-end without email; affiliation state is trustworthy.

**Highest risk in the programme:** adoption. If club administrators find the forms harder than paper, the data will be wrong forever. Budget for usability testing with real club secretaries in this phase, not after it.

---

### Phase 3 — Competition management and fixtures

**Goal:** fixtures are generated and published by the platform.

| Includes | Excludes |
|---|---|
| Competition/season/grade setup | In-match scoring |
| Ruleset configuration (points, periods, age groups) | Broadcast integration |
| Entry invitation and acceptance | |
| Fixture generation (round robin, double, groups + knockout) | |
| Venue and slot assignment, rescheduling | |
| Standings computation | |
| Finals setup and seeding | |

**Entry:** Phase 2 in production for at least one regional competition; competition calendar agreed (Q-05); tie-break order agreed (Q-11).
**Exit:** a full regional league season runs on the platform with tables computed automatically.

**Dependency:** the format engine scope is driven by the real calendar. Do not build beach handball formats in this phase unless a beach competition is in the calendar.

---

### Phase 4 — Match operations and statistics

**Goal:** the platform becomes the authority on results.

| Includes | Excludes |
|---|---|
| Line-ups and eligibility enforcement at selection | Video analysis |
| Scoring console (online) | Wearable/telemetry data |
| Offline scoring PWA and sync reconciliation | |
| Match events, sanctions, incidents | |
| Result confirmation and correction workflow | |
| Referee/delegate reports | |
| Official appointments and confirmation | |
| Player and team statistics, leaderboards | |
| Live score publishing | |

**Entry:** Phase 3 complete; officials' workflow validated in workshops (Q-13).
**Exit:** a national championship is scored live on the platform, results published within minutes, statistics trustworthy.

**This is the phase that makes it a sports platform rather than a website.** If the programme must be cut short, this is the phase to protect.

---

### Phase 5 — Governance, development and commercial

**Includes:** discipline cases and hearings; safeguarding case handling with restricted access; course catalogue, enrolments and accreditations; supporter membership products; sponsor campaigns with placements; reporting and exports for TAHA and regions.

**Entry:** Phase 4 stable for a full competition cycle; safeguarding access policy agreed with TAHA.
**Exit:** disciplinary and safeguarding processes are handled in-system with an audit trail acceptable to TAHA's governance requirements.

---

### Phase 6 — Integrations and expansion

**Includes:** payment integration for fees and memberships; SMS notification campaigns; ticketing references; streaming embeds; media/accreditation workflow for press; IHF/CAHB result exports; additional sports or variants; public widgets for club websites; a native mobile shell if justified.

**Entry:** sustained production usage; measured demand for each integration.
**Exit:** integrations are live and monitored; the public API is consumed by at least one external party.

---

## 3. Dependency graph

```
Phase 0 ──▶ Phase 1 ──▶ Phase 2 ──▶ Phase 3 ──▶ Phase 4 ──▶ Phase 5 ──▶ Phase 6
              │            │            │            │
              │            │            │            └── needs officials' workflow (workshops)
              │            │            └── needs competition calendar + tie-break rules
              │            └── needs registration rules + minors' data basis
              └── needs region/club list + prototype analysis

Parallelisable:
  · editorial content production from Phase 1
  · design system evolution across all phases
  · reporting surface from Phase 3 onwards
  · security hardening continuously
```

---

## 4. Risk register

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | **Prototype never supplied**, so the visual product intent is guessed | High (already occurring) | High | Treat as blocker for Phase 1 UX; request the file explicitly; proceed only on architecture |
| R2 | **Domain rules unclear** (age cut-offs, tie-breaks, transfer semantics) | High | High | Q-register with named owners; rules workshops; configurable rulesets so a wrong constant does not require a rewrite |
| R3 | **Low administrator adoption**; clubs continue with paper | High | Critical | Pilot with 2–3 real clubs per phase; offline-friendly forms; SMS/WhatsApp support; measure completion rates |
| R4 | **Connectivity and power** at venues | High | High | Offline scoring with queued sync; printable scoresheets as fallback; phone-first design |
| R5 | **Scope inflation** — ticketing, streaming, apps demanded in v1 | High | High | Written phase boundaries; every addition displaces something; G1 sign-off |
| R6 | **Data quality collapse** — duplicates, wrong dates of birth | Medium | High | Duplicate detection, registrar review, guardian attestation, bulk import with validation |
| R7 | **Compliance exposure** under the PDPA (registration, DPO, transfers, minors) | Medium | High | Legal review before Phase 2; documented transfer basis; minimisation by design |
| R8 | **Vendor lock-in** (hosting, payments, SMS) | Medium | Medium | Adapter interfaces; data export; no proprietary data formats |
| R9 | **Payment integration delays** mobile-money onboarding | Medium | Medium | Registration works without payment in Phase 2; fees settle via recorded reference |
| R10 | **Single-region outage during a live national final** | Low | High | Status page, communication plan, printable fallback, read-only degradation |
| R11 | **Disciplinary model wrong**, causing disputes | Medium | High | Design with TAHA's technical committee; never auto-apply sanctions beyond the recorded rule |
| R12 | **Key-person dependency** in a small team | Medium | Medium | Documentation-as-delivery; ADRs; no undocumented tribal knowledge |
| R13 | **Season freeze conflicts** with delivery cadence | Medium | Medium | Publish a competition calendar and freeze windows in advance |
| R14 | **Public expectations of live stats** beyond data captured | Medium | Medium | Show only what is captured; label provisional results clearly |
| R15 | **Cost overrun from media egress** | Low | Medium | Image budgets, edge resizing, no full-resolution originals on public pages |

---

## 5. Success measures

Proposed, to be confirmed with TAHA:

| Measure | Target direction |
|---|---|
| Clubs with a complete affiliation record | Up and sustained |
| Players registered digitally per season | Majority of active players by end of Phase 3 |
| Matches with results published within 24 hours | > 90% by end of Phase 4 |
| Public fixture pages viewed per competition round | Baseline then growth |
| Administrator completion time for squad registration | Below the paper equivalent |
| Data quality: duplicate person rate | Below an agreed threshold, trending down |
| Support requests per club per season | Trending down after each phase |
| Public page performance on 3G | Within budget |

---

## 6. What would make us change the plan

| Signal | Response |
|---|---|
| TAHA cannot supply rule decisions within Phase 0 | Freeze at Phase 1 (public platform) and run it as a standalone product |
| A commercial platform is mandated | Pivot Phases 3–4 into integration contracts; keep Phases 1–2 and the domain model |
| Clubs reject digital registration in the pilot | Add assisted registration (regional officer enters on behalf of clubs) before expanding |
| National championship runs on the platform successfully | Accelerate Phase 5 governance and Phase 6 integrations |
| Security review finds a blocking issue | Halt feature work; remediate before any further data collection |

---

## Appendix — Additions after the first review

### A.1 Two gates added

| Gate | Question | Evidence |
|---|---|---|
| **G0 — Evidence sufficiency** | Is each ADR's evidence column (doc 13 §1.1) strong enough to accept it? | The documentation, plus written answers to the blocking questions |
| **G5 — Delivery feasibility** | Who builds and maintains it, on what budget, on which stack? | **Q-18** answered, hosting decision (doc 10), one-day framework spike (doc 18 §7) |

### A.2 Phase 0 additions (no code)

1. Confirm venue connectivity with a structured survey of ten clubs — this decides whether offline scoring is required at all (doc 17 §8).
2. Inventory the actual competition calendar, age groups and points system with the Technical Committee (Q-05, Q-07, Q-11).
3. Obtain written answers to the seven Critical questions blocking G2 and G3 (Q-02, Q-03, Q-21, Q-26, Q-28, Q-31, Q-18).

### A.3 New risks

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-16 | Operational capacity is assumed but not resourced; the platform launches with no one to verify registrations or approve results | High | High | Doc 15 §8–9; Q-27 answered before Phase 2; name the officers in the pilot |
| R-17 | Support demand at season start exceeds volunteer capacity | High | Medium | Tier 0 self-service, worklists instead of menus, one named champion per club |
| R-18 | Maintenance funding ends after launch; the platform decays | Medium | High | Q-18 must cover **maintenance**, not only build; prefer the cheapest-to-run architecture (doc 18 §6) |
| R-19 | Offline scoring consumes a disproportionate share of effort for few users | Medium | Medium | Field pilot before commitment; withdrawal trigger in doc 17 §9 |
| R-20 | Legal retention and minors' publication rules are discovered late and force rework of historic data | Medium | High | Q-21, Q-33 answered before G3/G4; consent modelled as scoped purposes from the start (doc 16 §4) |
| R-21 | A framework choice is made on enthusiasm rather than on team capacity, and becomes unmaintainable | Medium | High | Doc 18 §7 decision procedure; no ADR until Q-18 is answered |

### A.4 Post-review sequencing note

The review correctly observed that the architecture should emerge from verified requirements rather than from assumptions becoming commitments. The practical consequence for this roadmap is that **Phase 1 (public platform) is not gated on the framework decision, but Phase 2 (registration) is gated on the operational answers**. Building the public site first is defensible; building registration before Q-02, Q-07 and Q-29 are answered is not, because registration is the process those questions define.
