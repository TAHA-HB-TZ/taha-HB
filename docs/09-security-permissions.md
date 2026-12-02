# Security and Permissions Model

**Status:** Proposal. Must be read with G2 (domain model) and G3 (business rules).

---

## 1. Security principles

1. **Deny by default.** A permission must be explicitly granted; absence of a rule means refusal.
2. **Server-side enforcement only.** The UI hides what a user cannot do, but hiding is convenience, never control.
3. **Scope travels with the actor.** Every query and command resolves the actor's organisation scope from the session, never from a request parameter.
4. **Least privilege, time-bounded.** Roles have terms and can expire; former office-holders lose access without losing history.
5. **Every administrative write is attributable.** Audit is not optional.
6. **Sensitive data is separated by audience**, not merely by endpoint: safeguarding and medical-adjacent records live behind a distinct permission and a distinct access path.
7. **Assume hostile input.** All external input is validated, all output encoded, all files scanned and type-checked.

---

## 2. Identity model

```
Person (may exist without an account)
  └── UserAccount (email/phone, credentials, MFA state)
        └── RoleAssignment (role × organisation scope × term)
```

Key consequences:

- A person can be an athlete in one club and a coach in another.
- A user can administer two organisations (e.g. a club and a regional body).
- A user with no role is still a legitimate "registered participant" and can manage their own profile, registrations and consents.
- Removing a role never deletes the person, their history, or their audit trail.

---

## 3. Role catalogue

| Role | Scope | Purpose |
|---|---|---|
| **Platform Admin** | Global | System configuration, feature flags, user administration. Not a sporting authority. |
| **National Admin** | National | Full sporting administration: organisations, competitions, rulesets, users. |
| **National Registrar** | National | Person registry, memberships, transfers, eligibility decisions, duplicates. |
| **Competition Manager** | National or regional | Competition/season/grade setup, entries, fixtures, finals. |
| **Match Manager** | Competition scope | Match scheduling, official appointments, result confirmation. |
| **Referee Coordinator** | National or regional | Official registry, grading, appointments, assessments. |
| **Integrity Officer** | National | Incidents, cases, sanctions. |
| **Safeguarding Officer** | National, restricted | Safeguarding records and restricted participant data. |
| **Development Officer** | National or regional | Courses, enrolments, accreditations. |
| **Commercial Manager** | National | Sponsors, membership products, campaigns. |
| **Editor** | National | Articles, pages, media, promotions, locales. |
| **Regional Admin** | Region subtree | Administration of the region and its clubs. |
| **Club Admin** | Own club | Club profile, teams, staff, rosters, registrations, entries. |
| **Team Manager** | Own team(s) | Line-ups, match-day admin for their teams. |
| **Scorer** | Assigned matches | Match event entry and submission. |
| **Coach** | Own team(s) | View squad, submit availability, view own team's statistics. |
| **Referee / Official** | Self | Accept appointments, submit reports, view own record. |
| **Registered Participant** | Self | Own profile, registrations, memberships, consents. |
| **Anonymous** | Public | Published content only. |

Roles are **composable**. A Club Admin is not automatically a Scorer unless granted; the pairing is a policy decision per competition.

---

## 4. Permission matrix (abridged)

Legend: **F** full · **M** manage within scope · **R** read · **S** read summary only · — none

| Capability | Platform Admin | National Admin | Competition Mgr | Regional Admin | Club Admin | Team Mgr | Scorer | Official | Participant | Anonymous |
|---|---|---|---|---|---|---|---|---|---|---|
| Organisation tree | F | F | R | M (subtree) | R (own) | R | — | — | — | S (published clubs) |
| Affiliation records | F | F | R | M | R | — | — | — | — | — |
| Governance role assignments | F | F | — | M | M (own) | — | — | — | R (self) | — |
| Person registry | F | F | R | M (subtree) | M (own members) | R (own team) | R (line-up) | R (assigned) | R (self) | — |
| Athlete profile (public fields) | F | F | R | R | M | R | R | R | M (self) | S (published) |
| Sensitive person data (guardian, ID, contact) | F | R | — | R (subtree) | M (own members) | — | — | — | M (self) | — |
| Memberships | F | F | R | M | M | R | — | — | R (self) | — |
| Registration forms & windows | F | F | M | R | R | — | — | — | R (open forms) | — |
| Registration decisions | F | F | M | M | M (own) | — | — | — | — | — |
| Transfers | F | F | M | M | M (own club) | — | — | — | Initiate (self) | — |
| Eligibility overrides | F | F | M | — | — | — | — | — | — | — |
| Competitions & seasons | F | F | M | M (regional comps) | R | R | — | — | — | S (published) |
| Grades & entries | F | F | M | R | M (own entries) | — | — | — | — | — |
| Fixture generation | F | F | M | M (regional) | — | — | — | — | — | — |
| Fixture rescheduling | F | F | M | M (regional) | Request | — | — | — | — | — |
| Match line-ups | F | F | R | R | M | M | R | R | — | S (published) |
| Match events / scoring | F | R | R | R | — | M (own team) | M (assigned match) | — | — | — |
| Result confirmation | F | F | M | M (regional) | — | — | — | — | — | — |
| Result correction | F | F | M | — | — | — | — | — | — | — |
| Standings recompute | F | F | M | — | — | — | — | — | — | — |
| Official appointments | F | F | M | M (regional) | — | — | R (self) | R (self) | — | — |
| Match reports | F | F | R | R | R (own) | — | — | M (assigned) | — | — |
| Incidents & cases | F | F | Report | Report | Report | Report | Report | Report | Report | — |
| Sanctions | F | F | R | R | R | — | — | — | R (self summary) | — |
| Safeguarding records | — | — | — | — | — | — | — | — | — | — |
| Courses & accreditations | F | F | R | M | R | — | — | — | R (self) | S (catalogue) |
| Sponsors & campaigns | F | F | R | R | — | — | — | — | — | S (published) |
| Editorial content | F | F | — | — | — | — | — | — | — | R (published) |
| Users & role assignments | F | M | — | M (scope) | M (own club) | — | — | — | M (self) | — |
| Audit log | F | R | R (own scope) | R (subtree) | R (own) | — | — | — | — | — |
| System settings & flags | F | — | — | — | — | — | — | — | — | — |

**Safeguarding records** are intentionally unreachable from every role in this table: they require a separate, explicitly granted credential with its own audit and a documented access policy (see §6.3). This is a deliberate refusal to fold child-protection data into general administration.

---

## 5. Authorisation mechanics

```
authorise(actor, action, resource) →
  1. resolve actor's role assignments
  2. filter to assignments whose scope covers resource.organisation_id
  3. check action against role capability set
  4. check additional constraints (assignment term, match assignment, team membership)
  5. check resource state constraints (e.g. cannot edit a confirmed result)
  → allow | deny(reason)
```

Implementation requirements:

- **Scope filter in the data layer.** A repository for organisation-owned data receives the scope and never returns rows outside it. This is the single most important control against data leakage between clubs and regions.
- **Object-level checks** for anything with an assignment (matches, teams, courses).
- **State guards** in the domain: a confirmed result rejects writes regardless of role.
- **Action-level audit** for every grant, denial of a sensitive action, and override.
- **Permission changes are themselves audited** — who granted what, to whom, when, with what reason.

---

## 6. Data protection and safeguarding

### 6.1 Legal context

Tanzania's **Personal Data Protection Act, 2022** (Act No. 11 of 2022, Cap. 44 — in force 1 May 2023) establishes the Personal Data Protection Commission, requires registration of data controllers/processors, requires a Data Protection Officer, sets processing principles (lawfulness, purpose limitation, minimisation, accuracy, storage limitation, security, no unlawful cross-border transfer), and provides specific provisions for children's data. Penalties are significant and include criminal offences for unlawful disclosure. **[OBSERVED — statute and secondary summaries]**

**This is an architectural constraint, not a legal opinion.** TAHA should obtain local counsel confirmation on: controller registration, DPO appointment, cross-border transfer permits (which directly affects hosting-region choice — see document 10), retention periods, and the consent basis for minors.

### 6.2 Design consequences

| Obligation | Architectural control |
|---|---|
| Lawful basis & consent | Explicit consent records with version, timestamp and withdrawal; separate consents for participation, media use and marketing |
| Purpose limitation | Data classified by purpose; media consent cannot be inferred from registration consent |
| Minimisation | Mandatory fields justified in the data dictionary; optional fields clearly marked; no national ID or address collected without a stated need |
| Accuracy | Participant self-service profile correction; registrar merge tool for duplicates |
| Storage limitation | Retention schedule per entity (see §6.4); automatic archival, not indefinite retention |
| Security | Encryption in transit and at rest, least privilege, audit, backups with restore testing |
| Cross-border transfer | Hosting region and sub-processors documented; transfer only with a recorded basis or Commission permit |
| Children's data | Guardian consent, restricted public profiles, no public display of minors' contact data or exact date of birth |
| Rights (access, rectification, erasure, objection) | A participant data-export and deletion request workflow, with legal-hold exceptions for competition records |
| Breach notification | Incident response runbook with assessment, containment and notification steps |

### 6.3 Safeguarding data isolation

- Separate tables/namespace for safeguarding and welfare records, with their own access path.
- Access requires an explicitly granted safeguarding credential, MFA, and a recorded justification per access.
- No safeguarding field is ever included in a public API projection, an export available to general administrators, or a data-warehouse feed.
- Access is logged with actor, record, purpose and time; the log is reviewed periodically.
- Paper-process fallback must exist, because the absence of a system cannot be allowed to block a safeguarding report.

### 6.4 Retention (proposed, subject to legal confirmation)

| Data | Proposed retention |
|---|---|
| Competition results and statistics | Permanent (sporting record) |
| Registration and eligibility records | Duration of participation + 7 years |
| Financial references | 7 years |
| Safeguarding records | Per legal requirement; minimum 7 years, restricted |
| Audit log | 7 years |
| Media consent records | Until withdrawn + 2 years |
| Inactive user accounts | Archived after 3 years of inactivity, then deleted |
| Application logs | 90 days |

---

## 7. Threat model (selected)

| Threat | Vector | Control |
|---|---|---|
| Cross-club data access | Crafted IDs in requests | Server-side scope filtering, object-level checks, no client-supplied scope |
| Result manipulation | Club admin editing a confirmed result | State guards, permission separation, audit with before/after |
| Registration fraud (age/identity) | False date of birth, duplicate account | Document verification by registrar, duplicate detection, guardian attestation |
| Credential stuffing | Public login | Rate limiting, lockout/backoff, MFA for administrative roles |
| Session hijacking | Shared devices in clubs | Short sessions, secure cookies, re-auth for sensitive actions, session revocation |
| Malicious file upload | Media and documents | Type/size validation, re-encoding of images, scanning, private-by-default storage |
| Public exposure of minors | Careless publication | Publication defaults off for minors, projection-level field allowlists |
| Scraping of participant data | Public API enumeration | Published projections only, rate limits, no bulk person export |
| Insider misuse | Over-broad admin roles | Least privilege, segregation of duties (registrar ≠ integrity officer ≠ scorer), audit review |
| Payment tampering | Client-side amount changes | Server-computed amounts, webhook signature verification, idempotency |
| Denial of service on match day | Traffic spike during scoring | Cached public pages, rate limits, separate worker, degraded read-only mode |

---

## 8. Security controls checklist

**Application**
- Output encoding everywhere; parameterised queries only; strict Content-Security-Policy; CSRF protection on cookie-based mutations; `SameSite` cookies; HSTS.
- Input validation at the boundary, with the domain re-validating invariants.
- No secrets in client bundles, source maps, logs or the repository.
- Dependency scanning and lockfile integrity in CI.

**Infrastructure**
- Private network for the database; no public database endpoint.
- TLS everywhere, including internal connections.
- Encrypted backups with tested restore; documented RPO/RTO.
- Least-privilege service credentials, rotated; no shared admin accounts.
- Environment separation with no production data in development.

**Operations**
- Audit review cadence for sensitive actions.
- Access review at each season start and on office-holder change.
- Incident response runbook, including data breach and safeguarding escalation paths.
- Annual penetration test once the platform has real participant data.

---

## 9. Open security questions

| # | Question | Impact |
|---|---|---|
| S-01 | Will TAHA use institutional email or phone-based accounts as the primary login? | Affects identity provider choice and recovery flows |
| S-02 | Is MFA acceptable for club administrators, many of whom share a single device? | Affects authentication design and practical adoption |
| S-03 | Which hosting region satisfies both cost and data-transfer requirements? | Affects document 10 and PDPA transfer permits |
| S-04 | Does TAHA already have an institutional data-protection policy or DPO? | Affects whether we implement or integrate compliance |
| S-05 | Are there statutory retention rules for sports registrations in Tanzania? | Affects retention schedule |
| S-06 | Who is authorised to see a minor's guardian contact details across clubs? | Affects scoping granularity |

---

## 10. Expansion after review — where the mechanism is defined

Sections 1–9 define roles and an abridged matrix. The review asked for the *mechanism* and the governance of the record itself. That is now document 16, and this section records the three places where it changes what is written above.

### 10.1 Authority is derived, not assigned

§3's role catalogue should be read as **bundles**, not as the security boundary. The boundary is the triple `(permission) × (scope) × (time)` — a verb on a resource, over an organisation subtree (and optionally a competition), valid for a period. The organisation closure table in ADR-004 exists to make that a single indexed check. Consequences for this document:

- §4's matrix is a *default* mapping of roles to permissions; the enforced check is always scope-aware.
- A "Regional Registrar" becomes configuration, not a deployment.
- Records fetched outside an actor's scope return `404`, not `403`, so existence is not disclosed.

### 10.2 Safeguarding storage must be physically separate

§6.3 proposed isolation. It is strengthened: a separate schema or database with its own credentials, an **enumerated** access list of named people (not a role), exclusion from search indexes, exports and logs, and logging of **reads** as well as writes. A boolean permission is not an adequate control for this class of data. **Q-31** requires the names.

### 10.3 Separation of duties is a control, not a courtesy

Four duties must not combine without a second approval: create, verify, approve, administer. The platform administrator is the highest-risk role — able to change anything, least visible when doing so — and technical administration must be break-glass: time-limited, ticketed, logged, and unable to read personal or safeguarding data in bulk without a recorded decision. See document 16 §6.

### 10.4 Corrections to this document

- §6.4's retention periods remain proposals and are now explicitly subordinate to **Q-33** (legal retention periods) and the destruction requirement in document 16 §3.3.
- The role count (18) is unchanged; what changes is that no role is a blanket grant.
