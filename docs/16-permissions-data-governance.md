# Permissions and Data Governance — Architecture Considerations

**Purpose:** expand point 5 of the review: organisation-scoped permissions, historical records, minors' privacy, consent, auditability and administrative accountability — treated as architectural constraints rather than policy prose.

**Relationship to document 09:** document 09 defines *roles* and the abridged permission matrix. This document defines *how the mechanism works* and governs the record itself: scope, time, consent, audit and accountability. Read 09 for "who", 16 for "how and under what limits".

**Gate:** contributes evidence to **G3 (business rules)** and to the security review that must precede G4.

| Label | Meaning |
|---|---|
| **[OBSERVED]** | Public evidence (site, vendor doc, published policy). |
| **[INFERRED]** | Reasoned conclusion. |
| **[RECOMMENDED]** | Proposal requiring approval. |
| **[UNRESOLVED]** | Needs a named TAHA/legal decision. |

---

## 1. The governing principle: authority is derived, not assigned

The most common failure in sports platforms is a flat `role` column. It works until the first region needs to approve only its own clubs, and then every query needs a special case.

**[RECOMMENDED]** Model authority as a triple:

```
(authority) = (permission) × (scope) × (time)
```

- **Permission** — a verb on a resource type: `registration.verify`, `result.approve`, `safeguarding.read`.
- **Scope** — an organisation node, and optionally the subtree beneath it. A region's scope is its own subtree; a club's is itself; national's is the root.
- **Time** — valid from / valid to. Committee membership is seasonal; a delegate's authority ends when the appointment does.

Every authorisation check therefore answers: *may this actor do this verb, to this entity, given the entity's position in the organisation tree, now?* The organisation closure table in ADR-004 exists precisely to make that a single indexed query rather than a recursive one.

**Consequence:** roles become *bundles* of these triples, not the security boundary. Adding a "Regional Registrar" is then a data change, not a deployment. This is the difference between a permission model that survives reorganisation and one that does not.

### 1.1 Enforcement point **[RECOMMENDED]**

- **Server-side, per request, on the entity** — never in the browser, never on a list endpoint only.
- List endpoints must filter by scope in the query (a `WHERE` clause built from the actor's scope), not fetch-then-filter in application code.
- A record fetched outside scope returns `404`, not `403`, so existence is not disclosed.
- Two independent checks for the sensitive paths: scope check, and state check (e.g. "may approve" is meaningless if the result is not `verified`).

### 1.2 The failure modes to design against **[INFERRED]**

| Failure | Example | Mitigation |
|---|---|---|
| Scope creep | Region approves a club from another region because the club id was in the request body | Scope derived from the entity's stored organisation, never from client input |
| Role accumulation | A departing secretary keeps the account "because it's easier" | Time-bounded authority; quarterly access review list |
| Shared credentials | One club login used by four people | Named accounts, delegation instead of sharing (Q-16) |
| Orphaned authority | A region goes dormant, its clubs cannot be verified | Named fallback approver per region (doc 15 §6) |
| Silent escalation | An admin grants themselves a role | Role changes are themselves audited and visible to a second party |

---

## 2. Organisation-scoped permissions in practice

### 2.1 Scope rules **[RECOMMENDED]**

| Actor scope | May read | May write | Explicitly may not |
|---|---|---|---|
| Club | Its own organisation, teams, rosters, fixtures | Its own roster submissions, registrations, enquiries | Verify its own registrations; see other clubs' contact data |
| Region | Own subtree, including clubs and their teams | Verify registrations and affiliations in subtree; configure regional competitions | Approve national competition results; read safeguarding records |
| National | Root subtree | Everything within policy, including publication | Read safeguarding records without being on the access list; alter audit |
| Competition officer | Season/grade entities in an assigned competition | Fixtures, result approval, publication | Registration verification outside the competition's entrants |
| Referee / delegate | Matches they are appointed to | Result verification for those matches | Any other match |
| Technical platform admin | Infrastructure and configuration metadata | Deployments, feature flags, job retries | Approve results, alter disciplinary records, read personal data in bulk |

### 2.2 Two-level scoping: organisation *and* competition

**[RECOMMENDED]** A single organisation axis is insufficient. A national competition officer must approve results for a national league without thereby gaining authority over regional leagues, and a regional referee coordinator must appoint officials for regional matches without gaining national rights. Scope therefore has two dimensions:

- **organisational** (which bodies' data), and
- **competitive** (which competitions, seasons or grades).

Either dimension alone produces a model that has to be worked around within a season.

### 2.3 What the prototype implies **[OBSERVED]**

The prototype contains no identity, role or permission check whatsoever (doc 14 §2). It therefore constrains nothing — and it confirms the risk: a product concept with no operations invites an implementation with no permission model. The gap is architectural, not cosmetic.

---

## 3. Historical records and temporal integrity

Federation records are used to answer questions about the past: *was this player eligible in March? which club was she registered to? what did the table say before the correction?*

### 3.1 The three kinds of history **[RECOMMENDED]**

| Kind | Question answered | Mechanism |
|---|---|---|
| **Bitemporal person/organisation history** | What was true at time *T*? | Valid-from/valid-to on roster entries, affiliations, role assignments, organisation membership |
| **Append-only event history** | What happened, in what order, by whom? | Audit log (ADR-015); immutable match events; versioned results |
| **Snapshot history** | What did the public see then? | Immutable published standings per round; published corrections retained with their predecessor |

None of the three is optional, and none substitutes for another. A valid-from/valid-to model cannot reconstruct what the website displayed; an audit log cannot cheaply answer "who was in this squad in round 3".

### 3.2 Rules that keep history honest **[RECOMMENDED]**

1. **Never delete a record that a competition referenced.** Withdraw, void or supersede it, with dates and a reason.
2. **Corrections create versions.** A published result has `version`, `previous_version_id`, `reason_code`, `actor`, `decided_at`. Clubs screenshot; the platform must be able to explain a change six months later.
3. **Standings are recomputed, never edited.** If a table is wrong, the input is wrong. Manual table editing is prohibited; a ruleset change is a version, not an edit.
4. **Registration is interval-based.** A person's club membership has a start and end; "current club" is a derived convenience, not a stored truth.
5. **Deleted persons are anonymised, not erased**, where a competition record must survive — subject to legal advice (Q-33). Competition history that loses its participants is worthless.

### 3.3 The one place history must be destroyed **[RECOMMENDED]**

Safeguarding records and some personal data carry retention limits, after which destruction is required rather than permitted. Destruction must be *recorded* (what was destroyed, when, under which policy) without retaining the content. This is the opposite of the audit principle and must be designed as an explicit, privileged, logged operation.

**[UNRESOLVED Q-33]** Legal retention periods for registration data, disciplinary records, safeguarding records and financial records under Tanzanian law, and how they interact with PDPA minimisation.

---

## 4. Minors: privacy, consent and publication

The prototype freely publishes player names, shirt numbers, positions, ages and statistics, and has no notion of a minor (doc 14 §4.1). Handball is a sport with substantial youth participation. This is the highest-risk area in the whole design.

### 4.1 What the law requires, in architectural terms **[OBSERVED — Tanzania PDPA, Act No. 11 of 2022]**

The Act imposes obligations on processing children's personal data and on transfer outside Tanzania. This documentation treats those as constraints on the design, not as legal advice; TAHA's counsel must confirm the operating position (Q-19, Q-33).

**[RECOMMENDED]** Translate them into four mechanisms:

| Mechanism | Implementation |
|---|---|
| **Detect** | Date of birth on the person record; `is_minor` derived from date of birth and competition age group, never stored as a settable flag |
| **Hold** | A registration for a minor is `pending_consent` until a guardian consent record exists; nothing about the minor is publicly visible in that state |
| **Limit** | A per-field publication policy for minors: name-with-initial, shirt number, position and team are publishable; date of birth, photograph, contact details and free-text notes are not |
| **Prove** | Consent records carry method (in-person, SMS, form), guardian identity, scope (what may be published), date, and withdrawal |

### 4.2 Consent must be scoped, not global **[RECOMMENDED]**

A single "I agree" checkbox is inadequate for a federation, because the interesting decisions differ:

- participating in a competition (necessary),
- appearing in a public squad list (optional),
- being photographed or filmed (optional),
- receiving communications (optional),
- medical information being available to an appointed first aider (necessary, restricted).

**[RECOMMENDED]** Model consent as a set of purposes, each with its own grant, withdrawal and audit. Withdrawal must be effective on the next publish, and the platform must be able to *reconstruct* what was published while consent was in force, so that a withdrawal does not require rewriting history.

### 4.3 Publication of minors — the safe default **[RECOMMENDED]**

| Item | Default | Changeable by |
|---|---|---|
| Full name of a minor | Display name with surname initial | Guardian, per season |
| Photograph of a minor | Not published | Guardian, per event or season |
| Date of birth | Never published | Nobody |
| Contact details | Never published | Nobody |
| Statistics of a minor | Published (aggregate) | Guardian may suppress the profile page |
| Match participation | Published (the fixture happened) | Nobody — hiding it would falsify the record |

**[UNRESOLVED Q-21]** Whether TAHA publishes minors' names at all, and in what form. The design above is a defensible default, not a decision.

**Architectural consequence:** publication policy cannot live in the view layer. Every public projection (API, page, widget, export) must consult the same policy function, or the first exception becomes a leak. Document 06's public-read API exists partly so that this one function governs every public output.

---

## 5. Auditability

### 5.1 What "auditable" has to mean **[RECOMMENDED]**

An audit entry is useful only if it can answer, without ambiguity: **who** (actor, acting scope), **what** (entity type and id), **which change** (before/after for the changed fields, not the whole record), **why** (reason code and free text where the action is consequential), **when** (server time, not client), **from where** (request id, and source surface), **under what authority** (the permission and scope that permitted it).

| Property | Requirement |
|---|---|
| Append-only | No update or delete path exists in the application at all; the database user has no `UPDATE`/`DELETE` grant on the table |
| Complete on consequential actions | Not every read — but every write to eligibility, result, sanction, consent, role, and publication |
| Readable by a human | A club secretary must be able to see the history of their own record without engineering help |
| Correlated | Request id links the audit entry to logs and to the trace |
| Retained | Longer than the data it describes, subject to legal advice |
| Separate from operational logs | Application logs rotate and are lossy; audit records are not |

### 5.2 Reads are events too, for some data **[RECOMMENDED]**

Reading a safeguarding record, a minor's contact details, or a full club roster export is itself an accountability event. Log reads for those classes only — logging all reads costs more than it returns and dilutes the signal.

### 5.3 Administrative accountability

| Control | Purpose |
|---|---|
| Self-approval prohibited | An actor may not approve a record they created or verified |
| Two-person rule on consequential exceptions | Eligibility override, result correction after publication, sanction removal |
| Reason codes required | Free text alone cannot be aggregated for oversight |
| Quarterly access review | Every elevated role re-confirmed by a second party; unconfirmed roles lapse |
| Board-level reporting | Counts of exceptions, corrections, disputes, overrides — never content |
| Named individual for every decision | No "system" or "admin" actor in consequential records |

**[RECOMMENDED]** These are cheap to build and impossible to retrofit credibly, because retrofitting means reconstructing decisions that were never attributed.

---

## 6. Separation of duties

**[RECOMMENDED]** Four duties must not be combinable in one account without a second approval:

1. **Create** a record (submit a registration, enter a result).
2. **Verify** it (confirm identity, confirm a score).
3. **Approve** it (admit to competition, publish the result).
4. **Administer** the platform (deploy, correct data directly).

The platform administrator is the dangerous role: the person who can change anything is the person whose changes are least visible. Technical administration must therefore be *break-glass*: time-limited, ticketed, logged, and unable to read personal or safeguarding data in bulk without an explicit, recorded decision.

---

## 7. Data governance register

| Data class | Lawful basis (proposed) | Who may read | Retention | Public projection |
|---|---|---|---|---|
| Person identity (name, DOB, contact) | Registration contract / legitimate interest | Club (own), region (subtree, limited fields), TAHA | Season + statutory period | Name/public name only |
| Guardian consent | Legal obligation | Club, safeguarding officer, DPO | Until withdrawal + period | Never |
| Registration and eligibility | Contract | Club, region, TAHA | Statutory period | Existence and status only where published |
| Match events and statistics | Legitimate interest | All | Permanent (sporting record) | Yes, subject to minor rules |
| Disciplinary | Legitimate interest / public task | Committee, TAHA, subject | Statutory period | Outcome only |
| Safeguarding | Vital interest / legal obligation | Enumerated access list | Per policy, then destroyed | Never |
| Financial | Contract / legal obligation | Finance, subject, TAHA | Statutory period | Never |
| Editorial and media | Consent / contract | All | Per licence | Yes |
| Audit | Legal obligation | DPO, board, auditors | Longest applicable | Never |
| Support tickets | Legitimate interest | Support tier, TAHA | Short | Never |

**[RECOMMENDED]** This register is the input to a data-protection impact assessment (DPIA) before Phase 2, and to the retention jobs in document 06. It is deliberately expressed as *roles and periods*, so that implementation is a configuration exercise with a review date, not a design exercise each time.

---

## 8. Threats this model is specifically shaped against

| Threat | Control |
|---|---|
| A club official edits a rival's roster | Scope by subtree; ownership checks on write; audit |
| A region official approves registrations to lift a rival's squad | Verification is separate from approval for competition entry; counts reported |
| An administrator silently corrects a published result | Self-approval prohibited; versioning; audit; notification to affected clubs |
| A minor's data leaks through an export or widget | Single publication-policy function applied to every projection; minors excluded from bulk export |
| A departing officer retains access | Time-bounded authority; quarterly access review |
| A shared phone leaks a session | Short sessions, explicit sign-out, no "remember me" on shared-device profiles (Q-16) |
| Safeguarding content appears in search or logs | Separate store; excluded from index; redaction in logs |

---

## 9. What would make this model wrong

Stated so it can be challenged:

- If TAHA operates with **one** national administrator and no regions in practice, the scope machinery is over-engineered for year one — though it remains the cheaper place to start, because retrofitting scope into a flat model is a rewrite of every query.
- If TAHA's counsel determines that **no** minors' data may be published, the public player profile for youth competitions must be removed, and document 05's player pages become adult-only.
- If a **shared organisational account** is mandated by practice (one club login), the audit trail degrades to "the club did it" and the named-actor controls in §5.3 must be relaxed — with the accountability loss recorded and accepted by TAHA, not absorbed silently by us.
