# Business Logic and Workflow Specification

**Supports:** Gate G3 (business rules approval)
**Status:** Draft rules. Nothing here is authorised for implementation.

Rule status legend: **[P]** proposed by us · **[E]** evidenced in reference material · **[A]** assumption · **[Q]** unresolved, needs TAHA decision · **[L]** local/legal requirement to confirm.

Rules are identified so they can be reviewed, rejected and traced into tests.

---

## 1. Organisation and affiliation

| ID | Rule | Status |
|---|---|---|
| BR-ORG-01 | An organisation has exactly one parent, except the national body. | [P] |
| BR-ORG-02 | A club must be affiliated to a region to enter any TAHA competition. | [P] |
| BR-ORG-03 | Affiliation is granted per year/season and expires; expiry blocks new entries but does not delete history. | [P] |
| BR-ORG-04 | Affiliation requires a completed organisation profile, a nominated primary contact, and evidence of required governance roles. | [E — Netball Victoria affiliation policy] |
| BR-ORG-05 | Affiliation is not valid while fees for the current period are unpaid; status is visible to the club and the region. | [P] |
| BR-ORG-06 | Moving a club between regions preserves its history and requires a recorded reason and national approval. | [P] |
| BR-ORG-07 | An organisation cannot be its own ancestor; cycles are rejected at write time. | [P] |
| BR-ORG-08 | Deactivating a region does not deactivate its clubs automatically; it flags them for re-assignment. | [P] |
| BR-ORG-09 | Required governance roles per organisation type are configuration, not code. | [P] |

**Workflow — affiliation renewal**

```
Club admin opens renewal → confirms org profile and governance roles
  → uploads evidence for any changed office-holder
  → submits → regional admin reviews → approve / return for amendment
  → fee recorded → affiliation active for the period
  → club unlocked for season entry
```

---

## 2. Person, membership and registration

| ID | Rule | Status |
|---|---|---|
| BR-REG-01 | A person is registered once nationally; registrations to clubs and competitions reference that person. | [P] |
| BR-REG-02 | Duplicate person detection runs on name + date of birth + guardian contact; merges are reviewed, never automatic. | [P] |
| BR-REG-03 | A person under 18 requires a recorded guardian and a consent record before competition entry. | [P] |
| BR-REG-04 | National membership is annual and carries a member number; competition entry requires a current membership. | [A — needs TAHA confirmation] |
| BR-REG-05 | Registration to a club for a season creates a roster entry with a status (contracted, training, guest). | [P] |
| BR-REG-06 | A person may hold only one active player roster entry per team per season; multi-team registration across different competitions requires an explicit rule. | [Q — Q-06] |
| BR-REG-07 | Registration windows are per competition and close automatically; late registration requires an administrator override with a reason. | [E — PlayHQ registration period] |
| BR-REG-08 | A registration is only complete when required documents, consent and payment status are satisfied. | [P] |
| BR-REG-09 | Withdrawing from a season closes the roster entry with a reason; it never deletes it. | [P] |
| BR-REG-10 | Registration data is minimised: only fields required for eligibility, safety and communication are mandatory. | [L — PDPA] |

**Workflow — player registration**

```
Player/guardian selects club → selects competition → form
  → identity & DOB → guardian (if minor) → position/experience
  → consent & policy acknowledgement → fee (if any) → submit
  → club admin verifies → regional/competition admin eligibility check
  → accepted → roster entry created → member number issued
  → notification with member card (digital)
```

---

## 3. Eligibility

| ID | Rule | Status |
|---|---|---|
| BR-ELG-01 | Age eligibility is evaluated against the competition's configured cut-off date. | [Q — Q-07] |
| BR-ELG-02 | A player with an active sanction is ineligible for selection until the sanction is served. | [P] |
| BR-ELG-03 | A player registered after the competition's registration cut-off is ineligible unless granted a dispensation. | [P] |
| BR-ELG-04 | Finals eligibility requires a configurable minimum number of regular-season matches. | [E — PlayHQ finals eligibility] |
| BR-ELG-05 | Eligibility is evaluated when a player is added to a line-up, with a visible reason when refused. | [P] |
| BR-ELG-06 | Overriding an eligibility failure requires a named administrator, a reason, and is audited. | [P] |
| BR-ELG-07 | Regional/territorial eligibility for representative selection requires a documented basis (residence, birth, schooling). | [E — state pathway policy] [Q — Q-08] |

---

## 4. Transfers and clearances

| ID | Rule | Status |
|---|---|---|
| BR-TRF-01 | A transfer is required only when a player moves between clubs within the same competition and that competition has transfers enabled. | [E — PlayHQ] |
| BR-TRF-02 | Approvals required: current club, competition/regional authority, new club. | [E — PlayHQ] |
| BR-TRF-03 | Each party has a configurable decision window; expiry may auto-approve or auto-reject depending on competition policy. | [E, configurable] |
| BR-TRF-04 | An outstanding fee balance or active sanction blocks completion. | [P] |
| BR-TRF-05 | A completed transfer closes the previous roster entry with an end date and reason. | [P] |
| BR-TRF-06 | Only one transfer per player per competition season by default. | [E — state clearance policy] |
| BR-TRF-07 | Transfers after a configured round are refused unless the competition policy allows them. | [E — clearance cut-off] |
| BR-TRF-08 | The platform records `clearance` and `transfer` as distinct concepts if TAHA uses both terms differently. | [Q — Q-09] |

---

## 5. Competition and season management

| ID | Rule | Status |
|---|---|---|
| BR-COM-01 | A competition has one or more seasons; a season belongs to exactly one competition. | [E] |
| BR-COM-02 | Competition types supported at launch: league (round robin, single or double), championship (groups + knockout), cup (single-venue knockout), beach variant. | [P] [Q — Q-10] |
| BR-COM-03 | A season defines start/end dates, exception dates and permitted venues; fixtures must fall inside them. | [E] |
| BR-COM-04 | A grade defines gender, age group and division; a team enters a grade, not a competition directly. | [E] |
| BR-COM-05 | Entry is invitation or open nomination; accepted entries become fixtures candidates. | [E, adapted] |
| BR-COM-06 | A grade cannot be fixtured with fewer than the configured minimum number of teams. | [E — PlayHQ] |
| BR-COM-07 | Regrading a team preserves its playing record according to the season's ruleset. | [E] |
| BR-COM-08 | A season is closed explicitly; closing locks fixtures, results and standings. | [P] |
| BR-COM-09 | Each season references a ruleset; changing rules mid-season requires a new ruleset version and an audit entry. | [P] |
| BR-COM-10 | Points and tie-break order are configurable per grade. | [E] |

---

## 6. Fixture generation and scheduling

| ID | Rule | Status |
|---|---|---|
| BR-FIX-01 | Fixture generation is deterministic for a given set of teams, rounds and settings, and is idempotent. | [P] |
| BR-FIX-02 | Round-robin generation supports single and double round robin, with a bye when the team count is odd. | [P] |
| BR-FIX-03 | Venue and time slot assignment respects venue availability, configured slots and a minimum rest interval between a team's matches. | [P] |
| BR-FIX-04 | Home/away balance is optimised; no team receives more than a configurable number of consecutive home or away fixtures. | [E — PlayHQ home/away pattern rule] |
| BR-FIX-05 | A fixture can be moved with a reason; both affected clubs are notified and the original slot is recorded. | [P] |
| BR-FIX-06 | Postponed matches retain their identity and are rescheduled, never recreated. | [P] |
| BR-FIX-07 | A match cannot be scheduled at a venue not permitted for the season. | [P] |
| BR-FIX-08 | Multi-venue championship scheduling is supported by venue-day blocks, not by home/away alternation. | [P] |

---

## 7. Match operations and results

| ID | Rule | Status |
|---|---|---|
| BR-MAT-01 | Match status transitions are explicit: scheduled → confirmed → live → completed → result confirmed; with postponed, abandoned and awarded as side exits. | [P] |
| BR-MAT-02 | A line-up has at most 7 on-court players, at most 1 goalkeeper, at most 1 captain; substitutions are unlimited. | [P] |
| BR-MAT-03 | A match result derives from recorded events; the score is never independently editable. | [P] |
| BR-MAT-04 | A manual score override is allowed only through a correction workflow with a reason and audit trail. | [P] |
| BR-MAT-05 | A match cannot be confirmed as a result without both line-ups and both officials' confirmation. | [P] |
| BR-MAT-06 | Match duration, period count and clock rules come from the ruleset, not from constants in code. | [P] |
| BR-MAT-07 | A result becomes publicly visible only after confirmation (or immediately if the competition is configured for live publication). | [E — visibility settings] |
| BR-MAT-08 | An abandoned match records the reason, the score at abandonment and the competition authority's decision. | [P] |
| BR-MAT-09 | Corrections to a confirmed result are versioned; the prior version remains retrievable. | [P] |
| BR-MAT-10 | Offline submissions are accepted in batches and reconciled by sequence; duplicates are ignored. | [P] |

**Workflow — match day**

```
Pre-match   appoint officials → confirm venue/time → publish line-ups → print/export scoresheet
In-match    record events (goal type, save, suspension, substitution, timeout)
            → seventh player / goalkeeper changes tracked
Post-match  confirm final score → attach delegate & referee reports
            → incidents flagged → result confirmed
            → standings recomputed → public pages updated → notifications
```

---

## 8. Standings, statistics and rankings

| ID | Rule | Status |
|---|---|---|
| BR-STA-01 | Points are awarded by the grade's ruleset (e.g. win/draw/loss values), not by a global constant. | [P] |
| BR-STA-02 | Tie-breaks are applied in configured order; the default order must be agreed by TAHA. | [Q — Q-11] |
| BR-STA-03 | Standings recomputation is idempotent and reproducible from match results alone. | [P] |
| BR-STA-04 | Points deductions are explicit records with a reason, not adjustments to a total. | [P] |
| BR-STA-05 | A ladder may be configured to start from a specific round (e.g. to hide trial-round results). | [E] |
| BR-STA-06 | Statistics are aggregated from events; a match without events contributes only its result. | [P] |
| BR-STA-07 | Public statistics respect participant visibility preferences. | [E — public API visibility] |
| BR-STA-08 | Cross-season and all-time aggregates are derived, not stored per person. | [P] |

---

## 9. Finals

| ID | Rule | Status |
|---|---|---|
| BR-FIN-01 | Finals teams are seeded from the final regular-season standings, or selected manually where the format requires it. | [E] |
| BR-FIN-02 | Until seeding is resolved, finals fixtures display placeholders. | [E] |
| BR-FIN-03 | Finals eligibility (minimum matches) is applied at selection time. | [E] |
| BR-FIN-04 | A finals format without automatic progression must be configurable as a manual bracket. | [E] |
| BR-FIN-05 | A finalised finals result cannot be edited without the correction workflow. | [P] |

---

## 10. Discipline and match reports

This domain is **weakly evidenced** in the reference sites, because netball rarely needs it. Rules are therefore marked as proposals to be validated by TAHA's technical committee.

| ID | Rule | Status |
|---|---|---|
| BR-DIS-01 | A sanction is recorded against a person and a match; it specifies duration in matches or dates. | [P] |
| BR-DIS-02 | Two-minute suspensions are match events; three in one match produce a disqualification event. | [P] [L — confirm IHF rules edition in force] |
| BR-DIS-03 | A disqualification creates an incident automatically for review. | [P] |
| BR-DIS-04 | Match bans are served in the next fixtures of the same competition, unless the sanction states otherwise. | [P] [Q — Q-12] |
| BR-DIS-05 | An active sanction blocks selection and registration completion. | [P] |
| BR-DIS-06 | Sanction serving is recorded per match, so the remaining balance is always computable. | [P] |
| BR-DIS-07 | Appeals suspend enforcement only if the competition authority explicitly grants a stay. | [P] |
| BR-DIS-08 | Referee and delegate reports are required before a case can be opened. | [P] |

---

## 11. Officials

| ID | Rule | Status |
|---|---|---|
| BR-OFF-01 | Referees are appointed in pairs; a single-referee appointment is a configured exception. | [P] |
| BR-OFF-02 | An official cannot be appointed to a match involving a club they are affiliated with. | [P] |
| BR-OFF-03 | Each match requires a delegate, timekeeper and scorekeeper where the competition requires it. | [P] |
| BR-OFF-04 | Appointments are confirmed by the official; unconfirmed appointments escalate to the coordinator. | [P] |
| BR-OFF-05 | Official assessment and grading are recorded per match, feeding promotion decisions. | [P] |
| BR-OFF-06 | Officials' contact details are visible only to coordinators, not to the public. | [P] |

---

## 12. Coaching, refereeing and development pathways

| ID | Rule | Status |
|---|---|---|
| BR-DEV-01 | Courses are published with level, mode, fee, capacity and prerequisites. | [P] |
| BR-DEV-02 | Enrolment requires a person account and, where required, a current membership. | [P] |
| BR-DEV-03 | Completion issues an accreditation with an expiry date. | [P] |
| BR-DEV-04 | Accreditation expiry surfaces as an affiliation compliance warning. | [P] |
| BR-DEV-05 | Course outcome is recorded by the instructor, not the participant. | [P] |
| BR-DEV-06 | Qualification levels and prerequisites are configuration, not hardcoded stages. | [P] |

---

## 13. Membership, ticketing and supporter engagement

| ID | Rule | Status |
|---|---|---|
| BR-MEM-01 | Supporter membership products are defined per season with benefits and a sales window. | [E — club membership tiers] |
| BR-MEM-02 | Supporter memberships are separate from player membership; a person may hold both. | [P] |
| BR-MEM-03 | Ticketing is integrated by reference (external provider), not issued by the platform in v1. | [P] |
| BR-MEM-04 | Seat allocation and redemption remain with the ticketing provider. | [E — Ticketek redemption flow] |
| BR-MEM-05 | Sponsor placements carry date windows and placement type; expired placements disappear automatically. | [E — partner tier structure] |
| BR-MEM-06 | Communication consent is captured separately from registration consent and can be withdrawn. | [L — PDPA] |

---

## 14. Governance, safeguarding and administration

| ID | Rule | Status |
|---|---|---|
| BR-GOV-01 | Policies are versioned; acknowledgements record the version accepted. | [P] |
| BR-GOV-02 | Required governance roles per organisation type are checked automatically for affiliation. | [E] |
| BR-GOV-03 | Child safety and complaints roles require evidence with an expiry date. | [E — state affiliation requirements] |
| BR-GOV-04 | An incident can be reported by a referee, delegate, club official or administrator. | [P] |
| BR-GOV-05 | A case is visible only to the parties involved and the handling authority. | [P] [L] |
| BR-GOV-06 | Safeguarding records are restricted to a named saf role and are never exposed via the public API. | [P] [L] |
| BR-GOV-07 | Minor participants' personal data is minimised and their public profile is opt-in. | [P] [L — PDPA children's data] |
| BR-GOV-08 | Disciplinary outcomes that affect eligibility are published in summary form without personal detail. | [P] |

---

## 15. Rules explicitly left unresolved

These are listed rather than guessed, per the instruction not to invent business rules.

| ID | Question | Why it blocks design |
|---|---|---|
| Q-01 | Build or buy the competition platform? | Determines whether documents 06–08 become our implementation or an integration contract |
| Q-02 | How many regional associations exist, and are all registered with the National Sports Council? | Defines organisation seed data and affiliation rules |
| Q-03 | Is there a district/council level between region and club? | Determines hierarchy depth and scoping |
| Q-04 | Is Zanzibar administered within the same national structure? | Determines root-level organisation(s) |
| Q-05 | What is the official competition calendar, and which competitions are league vs tournament? | Defines the format engine's v1 scope |
| Q-06 | Can a player register for multiple teams or competitions in one season? | Affects registration uniqueness constraints |
| Q-07 | What is the age cut-off date and what age groups exist (U16/U18/U20/senior)? | Affects eligibility engine |
| Q-08 | How is regional eligibility for national selection determined? | Affects representative selection rules |
| Q-09 | Does TAHA use "transfer" and "clearance" as the same or different processes? | Affects workflow design and terminology |
| Q-10 | Which match formats will be used (2×30, 2×25, beach 2×10)? | Affects ruleset configuration |
| Q-11 | What is the default points system and tie-break order? | Affects standings |
| Q-12 | How are match bans carried across competitions and seasons? | Affects sanction model |
| Q-13 | Who owns and approves referee appointments nationally vs regionally? | Affects permission boundaries |
| Q-14 | Are registration fees charged, and through which payment channels? | Affects payments integration and fee rules |

---

## 16. Rule candidates observed in the supplied prototype (Gate G3 agenda)

The prototype was not available when sections 1–15 were written. It has since been inventoried (document 14). Sixteen rules are visible in its demonstration data; they are **candidate rules to be confirmed**, not decisions, because each currently has exactly one source: a concept built by the requester.

| Ref | Candidate rule | Related sections | Verdict needed from |
|---|---|---|---|
| PR-01 | League points: win 2, draw 1, loss 0 | §8 | Technical Committee (Q-11) |
| PR-02 | Standings ordered by points, then goal difference only | §8 | Technical Committee (Q-11) |
| PR-03 | Table columns P/W/D/L/GD/Pts | §8 | Low risk |
| PR-04 | Starting seven with IHF position names | §7 | Low risk |
| PR-05 | Match record includes half-time score, referee pair, event log, team statistics | §7 | Technical Committee (Q-26) |
| PR-06 | Event vocabulary: goal, 7 m goal, save, 2-minute suspension, timeout, half time, full time | §7, §10 | Technical Committee — the taxonomy is missing cards, substitutions and delegate events |
| PR-07 | Role-specific statistic sets for goalkeepers and court players | §8 | Technical Committee |
| PR-08 | Club public record: code, city, home hall, founded year, head coach | §1 | Communications |
| PR-09 | Four competition categories: men's league, women's league, cup/regional, youth/schools | §5 | Technical Committee (Q-05) |
| PR-10 | Club registration captures six fields and promises a five-working-day response | §1 | Secretary General — this is a service commitment, not a form field |
| PR-11 | Referee pathway: over-16, two weekends, two venues | §11, §12 | Referee Coordinator |
| PR-12 | Enquiry topics: playing, coaching, refereeing, media, general | §13 | Communications |
| PR-13 | A news article may be attached to a match | §7 | Communications |
| PR-14 | Video records carry duration and a timestamped transcript | §13 | Out of scope for v1 |
| PR-15 | Published governance documents: constitution, competition regulations, safeguarding, codes of conduct, annual report, privacy and complaints | §14 | Secretary General |
| PR-16 | Partner records are typed by role (principal, competition, community, media, equipment, venue) | §13 | Commercial lead |

**Two cautions.**

1. PR-01 and PR-02 are the prototype's *assumptions*, and its own sample data contradicts PR-01 in one table (document 14 §9.3, D-1: a team shown with 2W 1D 0L and 9 points under a 2/1/0 rule). They must be confirmed by the Technical Committee, not adopted because they are implemented.
2. PR-06 is the most useful thing in the prototype for this document: it is the first concrete proposal for an event taxonomy in handball terms. It is nonetheless incomplete for disciplinary purposes — a 2-minute suspension is not the same record as a yellow card, a red card or a written report, and §10 requires all four.

**Proposal:** take PR-01, PR-02, PR-06, PR-07, PR-10 and PR-11 as the first six items of the Gate G3 agenda, because each one changes either the standings engine, the event model or an operational commitment.
