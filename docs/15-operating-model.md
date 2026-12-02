# Operating Model — Who Does What, and Why the Software Must Match It

**Purpose:** answer the review question *"what does it actually take to run a national handball platform?"* — data ownership, registration verification, competition administration, result approval, regional responsibility, safeguarding and technical support — **before** the architecture hardens around an imagined organisation.

**Gate:** supports **G1 (product scope)** and **G3 (business rules)**.
**Binding constraint:** this document describes operational *requirements*. It does not assert what TAHA does today. Every organisational statement below is labelled, and the unknowns are listed as questions rather than filled in.

| Label | Meaning |
|---|---|
| **[OBSERVED]** | Visible in the prototype, in a reference site, or in a published policy. |
| **[INFERRED]** | A conclusion drawn from evidence, which could be wrong. |
| **[RECOMMENDED]** | A proposal requiring TAHA approval. |
| **[ASSUMPTION]** | Needed to proceed; if wrong the design changes. |
| **[UNRESOLVED]** | Cannot be answered by research; requires a named TAHA decision. |

---

## 1. The uncomfortable premise

A federation platform is not a website with a login. It is **the association's register of who is eligible to play**, and its outputs decide who wins. That has three consequences which the reference sites demonstrate and which TAHA must accept explicitly:

1. **Someone is accountable for every record.** A club's affiliation, a player's age, a match score, a suspension. If the platform cannot name that person, disputes become unanswerable.
2. **The work is continuous, not seasonal.** Registration opens, transfers arrive mid-season, results need approving weekly, disputes arrive after those, and safeguarding obligations never pause.
3. **Most of it is done by volunteers on phones.** **[ASSUMPTION A-07]** The interface, permissions and support model must assume a club administrator on a mid-range Android device, on intermittent mobile data, who does this on Tuesday evenings.

The architecture in documents 04–07 is only credible if it survives those three facts. This document is where they are tested.

---

## 2. Data ownership and custody

### 2.1 Who owns what **[RECOMMENDED — requires TAHA and legal confirmation]**

| Data | Owner (accountable) | Custodian (operational) | Public? | Notes |
|---|---|---|---|---|
| Association register: member clubs, affiliation status, officials | TAHA | TAHA Secretary General | Partly | Affiliation status is publishable; internal notes are not |
| Regional association register | TAHA | TAHA SG with each region | Partly | Feeds Q-02 |
| Club rosters and player registrations | Club, verified by region, ratified by TAHA | Club administrator | Names and shirt numbers public; personal data not | The club asserts, the region verifies, TAHA is the system of record |
| Person identity and contact details | The person (data subject) | TAHA as controller | No | PDPA rights attach here; see doc 16 |
| Competition structure, fixtures, results | TAHA | Competitions officer | Yes once approved | The authoritative record |
| Match events and statistics | TAHA | Scorer, then referee/delegate verification | Yes once approved | Derived, not separately owned |
| Disciplinary records | TAHA | Disciplinary committee | Outcome public, reasoning restricted | Never in a public API projection |
| Safeguarding records | TAHA | Safeguarding officer | **No — never** | Separate store, separate access list (doc 09 §6.3) |
| Editorial content | TAHA | Communications | Yes | Includes news, pages, media |
| Partner and sponsor records | TAHA commercial | Communications | Yes | Contract values restricted |
| Payment records | TAHA finance | TAHA finance | No | Financial retention differs from sporting retention |
| Support tickets and enquiries | TAHA | Support desk | No | Contains personal data by nature |

**Design consequence.** "Owner" and "custodian" must be separate concepts in the permission model, or the platform will conflate *who may assert a fact* with *who may change it*. Document 16 formalises this.

### 2.2 What this means for exit and continuity **[RECOMMENDED]**

- TAHA must be able to export its full register, competition history and audit trail in an open format, at any time, without vendor assistance. This is a **hard requirement**, and it is the reason ADR-003 (own the data) matters more than build-versus-buy.
- A club leaving the platform must be able to take *its* roster data and must not be able to take *another club's*.
- If the platform is ever replaced, historical results and disciplinary records must remain readable. That argues for stable identifiers and documented export, not for any particular technology.

---

## 3. Registration verification — the hardest routine process

Registration is where fraud, ineligibility and safeguarding failure enter a federation. It is also where most platforms are weakest: they accept a form and call it a registration.

### 3.1 What actually has to be verified **[RECOMMENDED]**

| # | Check | Who verifies | Evidence retained | Failure handling |
|---|---|---|---|---|
| V-1 | The club is affiliated and in good standing | TAHA (national) | Affiliation record with validity dates | Registration blocked for the club's teams |
| V-2 | The person exists once, not twice | System + club | Match on name, date of birth, guardian contact, prior membership number | Possible-duplicate queue, human decision, merge with audit |
| V-3 | Age is correct for the age group | Region | Date of birth; identification document reference where TAHA requires it | Rejection with reason; appeal path |
| V-4 | Guardian consent exists for a minor | Club, audited by region | Consent record with date, method, guardian identity | Registration held in `pending_consent`; not publishable |
| V-5 | The person is not under an active sanction | System | Sanction record with dates and scope | Blocked with the sanction reference shown to the club |
| V-6 | Prior club obligations are cleared (where TAHA requires clearance) | TAHA / region | Transfer record | Pending transfer, not silently allowed |
| V-7 | The club's safeguarding roles are filled | TAHA | Named safeguarding officer and complaints manager, with training dates | Club affiliation lapses; its registrations warn |
| V-8 | Payment (if any) is settled | Finance / system | Payment reference | Registration `awaiting_payment`, not active |

**Evidence from the reference ecosystem [OBSERVED — published affiliation policy]:** Netball Victoria's affiliation requirements make named child-safety and complaints roles, with training evidence, a precondition of affiliation. That is the strongest single operational lesson in the research: *the platform should gate affiliation on governance roles being filled*, because otherwise the requirement is unenforceable.

### 3.2 States a registration must be able to be in **[RECOMMENDED]**

```
draft → submitted → pending_consent → pending_payment → under_verification
      → active | rejected(reason) | withdrawn | expired | suspended
```

The prototype has none of these; it has a form and a thank-you panel (§4 doc 14). This is the largest single scope difference between the concept and the platform.

### 3.3 Volume reality **[INFERRED]**

With roughly 6–20 affiliated clubs and squads of 12–16 across two genders and several age groups, a national association's annual registration volume is plausibly in the **low thousands of person-seasons**, not hundreds of thousands. That has two design consequences:

- Batch operations matter more than throughput. An administrator should be able to verify 60 registrations in one sitting, with a keyboard, on a laptop.
- Duplicate detection matters more than scale. Two records for the same child across two clubs is the common failure, and it is a *data quality* problem, not a load problem.

**[UNRESOLVED Q-25]** Actual club count, squad sizes and registration volume. Without these, capacity planning is guesswork; the architecture is deliberately sized so that being wrong by a factor of five changes nothing.

---

## 4. Competition administration

### 4.1 The annual operating cycle **[RECOMMENDED]**

| Phase | Window | Activities | Who |
|---|---|---|---|
| Planning | 2–3 months pre-season | Confirm calendar, formats, age groups, fees; open club entry; publish regulations | Technical committee, competitions officer |
| Entry | 4–6 weeks | Clubs enter teams into grades; eligibility checks; entry fees | Clubs, region verification, TAHA |
| Draw | 1–2 weeks | Generate fixtures, allocate venues and dates, appoint referees | Competitions officer, referee coordinator |
| In-season | Weekly | Confirm results, approve statistics, process transfers, manage postponements, publish tables | Competitions officer, delegates, media |
| Finals | 2–3 weeks | Confirm qualification, appoint neutral officials, publish outcomes | Technical committee |
| Review | 1 month | Disciplinary carry-over, annual report extracts, retrospective corrections | TAHA |

The prototype compresses all of this into four competition cards and a hardcoded 2026 season. **[OBSERVED]**

### 4.2 What "competition administration" actually costs **[INFERRED]**

For a single national league of six clubs in two genders, a season is roughly 18 + 6 = 24 matches if played home-and-away (the prototype's own numbers imply 18 men's matches and 6 women's, doc 14 §6). At 15–30 minutes of administrative work per match — confirming the result, checking the score sheet, correcting a scorer's typo, publishing — that is **6–12 hours of officer time per season**, plus the draw, plus disputes. Add a cup, youth competitions and regional leagues and the figure multiplies.

**This is the argument for the platform.** Not the public website: the weekly clerical load on a volunteer officer, and the disputes that arise when that load is handled in a spreadsheet and a WhatsApp group.

### 4.3 Capabilities that follow from the cycle **[RECOMMENDED]**

1. Season creation from a template (format, points, periods, eligibility, finals rule).
2. Entry management with accept/reject and a reason.
3. Fixture generation for round-robin, single/double, cup knockout and group-then-knockout, with venue and date constraints.
4. Postponement and forfeit as first-class outcomes, with standings consequences defined by ruleset.
5. A weekly worklist: "results awaiting approval", "statistics awaiting verification", "transfers awaiting clearance".
6. Bulk publication, and bulk unpublish for a corrected round.
7. A published regulations document that the ruleset references, so the software and the by-law cannot silently diverge.

---

## 5. Match-result approval

The single most dispute-prone transaction in the system. Handball compounds it because the score is not the whole record: goals, saves, 7 m, sanctions and suspensions all derive from it.

### 5.1 Proposed state machine **[RECOMMENDED]**

```
scheduled → in_progress → score_submitted → verified → approved → published
                                   ↓            ↓
                              disputed      returned_for_correction
scheduled → postponed | cancelled | forfeited | abandoned
```

| Transition | Actor | Evidence required | Effect |
|---|---|---|---|
| `scheduled → in_progress` | Scorer / delegate | Clock started | Live view optional |
| `in_progress → score_submitted` | Scorer | Both line-ups, all events, final confirmation | Table not yet recomputed |
| `score_submitted → verified` | Referee pair or delegate | Confirmation that the sheet matches | Statistics become provisional-visible |
| `verified → approved` | Competitions officer | Check against any paper sheet or report | Standings recomputed; audit entry |
| `approved → published` | Competitions officer / automatic | — | Public API exposes it; caches purge |
| any → `disputed` | Club (within a window) | Reason | Publication held or annotated |
| `approved → corrected` | Competitions officer with reason | Reason code + free text | Previous version retained; audit entry; notification |

**[UNRESOLVED Q-26]** Who signs a score sheet in TAHA competition regulations, and whether a delegate is appointed to every match or only finals. This determines whether `verified` is a distinct role or collapses into `approved`.

### 5.2 The safeguard that matters **[RECOMMENDED]**

Publication must be **revocable and versioned**, never destructive. A wrongly published result that is silently edited is worse than one that is visibly corrected, because clubs screenshot everything. The audit trail in ADR-015 exists for this process specifically.

---

## 6. Regional responsibilities

The hierarchy question (Q-02, Q-03) is not academic: it decides who is allowed to verify, approve and publish. Three plausible models, with different software consequences:

| Model | Region role | Software consequence | Risk |
|---|---|---|---|
| **A. Region as verifier** | Verifies clubs and registrations in its area; runs regional competition; national approves and publishes | Region-scoped permissions on organisation subtree; regional competition module | Needs functioning regional bodies; a dormant region blocks its clubs **[RISK]** |
| **B. Region as reporting unit** | A label on the club; all verification is national | Simplest build; central bottleneck; regions disengage | Contradicts the federal structure TAHA describes |
| **C. Region as delegated operator** | Runs its own competitions end-to-end on the platform, with national oversight | Full multi-tenant scoping; per-region configuration; more support surface | Fragmentation of rules and data quality |

**[RECOMMENDED]** Build for **A** with the ability to escalate to national when a region is inactive (a named fallback approver per region). This is the only model that survives either of the other two, because permission scoping by organisation subtree is the general case.

**Evidence for the model [OBSERVED — public sources]:** Tanzanian regional handball associations exist and register separately with the National Sports Council (Rukwa, Kagera, Iringa and Kilimanjaro have been cited publicly). They are therefore real organisational units with their own compliance obligations, not merely geographic labels. That is a strong argument against Model B.

**[UNRESOLVED Q-02/Q-03]** How many regions; whether a district layer exists; whether Zanzibar is administered in the same structure.

---

## 7. Safeguarding operations

Safeguarding is the requirement most often reduced to a policy page. Operationally it is a small, tightly controlled case-management process with legal exposure.

### 7.1 What the platform must support **[RECOMMENDED]**

| Function | Requirement |
|---|---|
| Intake | A named, published route for a concern (the prototype's governance page already promises "report to the TAHA safeguarding officer") |
| Restricted storage | Incident records in a separate store with an explicit access list — not a permission *role*, an enumerated list of people |
| Triage and referral | Status, decision, referral to authority, dates |
| Non-disclosure by default | No public projection, no export, no search index, no inclusion in a club's data export |
| Evidence handling | Attachments stored with restricted access and their own retention |
| Retention and destruction | Defined periods, with destruction recorded rather than assumed |
| Audit | Every read of a safeguarding record is logged, not only writes |

**Architectural consequence:** safeguarding data must be *physically separable* (separate schema or separate database with its own credentials) so that an accidental query path cannot reach it. A boolean permission is not sufficient for this class of data.

### 7.2 Administrative accountability **[RECOMMENDED]**

- Every club nomination of a safeguarding officer and complaints manager carries a training date and an expiry; affiliation lapses when they expire (mirrors the netball affiliation evidence).
- Every override of an eligibility or safeguarding check requires a named actor and a written reason.
- Safeguarding actions are reported to the board as counts and statuses, never as content.

---

## 8. Technical support — the part nobody budgets for

A platform with volunteer administrators generates support demand with a seasonal spike. Design must assume it.

### 8.1 Support tiers **[RECOMMENDED]**

| Tier | Who | Handles | Target |
|---|---|---|---|
| 0 | Self-service | Help articles, in-product guidance, status page, FAQ | — |
| 1 | Club champion (one per club) | Password resets, form questions, "how do I submit a result" | Same week |
| 2 | Regional coordinator | Verification disputes, registration blocks, fixture problems | 2 working days |
| 3 | TAHA operations | Rule interpretation, competition configuration, publication decisions | 3 working days |
| 4 | Engineering | Defects, data correction requiring code or database work, outages | Per severity |

**Observation that should shape the interface [INFERRED]:** most tier-1 volume in systems like this is *not* defects. It is users who cannot find the action that applies to them. A single "what do I need to do now?" worklist per user removes a large share of it — which is why the admin home screen is a task list, not a dashboard of charts.

### 8.2 Operating targets **[RECOMMENDED]**

| Scenario | Target |
|---|---|
| Platform unavailable during a competition weekend | Detected within 15 minutes; communicate within 30 |
| Result cannot be submitted | Offline scoring path (doc 17) or paper fallback documented per competition |
| Data correction requested | Assessed within 2 working days; executed only with audit |
| New season setup | Completed and rehearsed before the draw, not during it |
| Onboarding a new club administrator | One 30-minute session plus a one-page guide |

**[UNRESOLVED Q-27]** Who staffs tiers 1–3, in what hours, and in which language(s). Support in Swahili is a staffing decision, not a software one, and it must be resourced before launch.

---

## 9. RACI for the seven processes that define the platform

R = responsible, A = accountable, C = consulted, I = informed.

| Process | Club admin | Region | TAHA ops | Tech committee | Safeguarding | Platform admin |
|---|---|---|---|---|---|---|
| Club affiliation | R | C | A | I | C | I |
| Player registration | R | C | A | I | I (minors) | I |
| Registration verification | C | R | A | I | C (minors) | I |
| Competition setup | I | C | R | A | I | C |
| Fixture scheduling | I | C | R | A | I | C |
| Result submission | R | I | C | I | I | I |
| Result approval | I | C | R/A | I | I | I |
| Discipline | C | C | R | C | C | I |
| Safeguarding case | C | C | I | I | R/A | I |
| Technical support | C | R (tier 2) | A (tier 3) | I | I | R (tier 4) |

**Note on the last column.** "Platform admin" is a technical role that must **not** be able to approve results or alter disciplinary records. Separation of duties is a control, not a courtesy; document 16 §6 sets out how it is enforced.

---

## 10. What this means for the architecture

The operating model above implies concrete, checkable requirements. These are the ones that would be expensive to add later:

| Requirement | Why | Where |
|---|---|---|
| Organisation-scoped permissions over a subtree | Region verifier model (§6) | doc 16 |
| Explicit record states with transitions | Registration, result, fixture (§3, §4, §5) | doc 08 |
| Worklists per actor | Volunteer load, support reduction (§8) | doc 05 |
| Bulk operations | Verification and publication at season scale (§3.3) | doc 05 |
| Evidence attachments | Verification and safeguarding (§3, §7) | doc 06 |
| Append-only audit with reason codes | Disputes and corrections (§5) | doc 16 |
| Physically separated safeguarding store | Legal exposure (§7) | doc 09, doc 16 |
| Export without vendor assistance | Data ownership (§2.2) | doc 10 |
| Support-tier tooling | Seasonal spike (§8) | doc 06 |
| Appointment records for officials | Referee pairs, delegates (§5) | doc 07 |

---

## 11. New open questions raised by this analysis

Added to the register in document 13:

| ID | Question | Must be answered by |
|---|---|---|
| Q-25 | How many clubs, teams and registrations does TAHA expect in the first season? | TAHA Secretary General |
| Q-26 | Who signs a match score sheet, and is a delegate appointed to every match? | TAHA Technical Committee |
| Q-27 | Who staffs support tiers 1–3, in which languages and hours? | TAHA management |
| Q-28 | Which regions are operational, and what may a region decide without national approval? | TAHA board / regional representatives |
| Q-29 | Does TAHA require identification evidence at registration, and in what form? | TAHA Technical Committee + counsel |
| Q-30 | What is the dispute window and process after a result is published? | TAHA Technical Committee |
| Q-31 | Who besides the safeguarding officer may read a safeguarding record (by name)? | TAHA Safeguarding Officer |
| Q-32 | What is the annual affiliation and competition-entry fee structure? | TAHA Treasurer |
