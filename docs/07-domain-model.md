# Conceptual Domain Model

**Supports:** Gate G2 (domain model approval)
**Status:** Concept only. **No physical schema, table DDL or migration is proposed in this phase** — that is Gate G4 and depends on G2 + G3.

---

## 1. Design principles

1. **Organisation is a tree, not a fixed set of levels.** TAHA → region → (district) → club. Depth is data, and the same entity type serves every level.
2. **A person is not a registration.** People exist independently of clubs, seasons and roles, and their history accumulates.
3. **A club is not a team.** A club is an affiliated organisation; a team is a competitive unit that enters a season.
4. **A match result is derived from events**, not typed in as a pair of numbers — although a manual result entry mode must exist for legacy data.
5. **Nothing is overwritten.** Transfers close a roster entry; corrections supersede a result; sanctions run their course. The audit trail is the history.
6. **Rules are data, not code constants.** Points systems, tie-breaks, age groups, positions and sanction types are reference data.
7. **Publication is a state**, distinct from existence.

---

## 2. Organisation hierarchy

```
TAHA (NATIONAL)
└── Region (e.g. Dar es Salaam, Mwanza, Arusha, Mara, Shinyanga, Iringa, Rukwa, Kagera…)
    └── District / Council  (optional, unresolved — see Q-03)
        └── Club
            └── Team (per season, per gender/age group)
```

Two viable representations were considered:

| Option | How it works | Trade-off |
|---|---|---|
| **A. Adjacency list + closure table** | `organisation.parent_id` plus a `organisation_path(ancestor_id, descendant_id, depth)` table maintained on write | Simple writes, fast subtree queries, supports arbitrary depth |
| B. Fixed level columns | `region_id`, `district_id`, `club_id` on every row | Fast, but cannot express a different hierarchy (e.g. Zanzibar) without a migration |
| C. Nested sets | Left/right bounds | Fast reads, painful writes, fragile under frequent reorganisation |

**[RECOMMENDED] Option A.** Federation structures change — regions split, districts are created, clubs move. A closure table handles this without schema change and keeps the "all clubs under this region" query cheap, which is the most common scoping question in the admin platform.

### 2.1 Organisational roles

Governance roles are assignments, not columns:

```
GovernanceRoleAssignment
  organisation_id, role_type, person_id, term_start, term_end, status, evidence_document_id
```

`role_type` reference data includes: President, Vice President, Secretary General, Treasurer, Committee Member, **Child Safety Officer**, **Complaints Manager**, Technical Director, Referee Coordinator, Coaching Coordinator, Media Officer, Voting Delegate.

This directly mirrors the observed Australian affiliation pattern (document 02, §5.1) and makes compliance checkable: an affiliation can be flagged incomplete when a required role is vacant or its evidence has expired.

---

## 3. Core ERD — organisation, people, registration

```mermaid
erDiagram
    ORGANISATION ||--o{ ORGANISATION : "parent of"
    ORGANISATION ||--o{ ORGANISATION_PATH : "ancestor/descendant"
    ORGANISATION ||--o{ GOVERNANCE_ROLE_ASSIGNMENT : "governs"
    ORGANISATION ||--o{ AFFILIATION : "affiliates"
    ORGANISATION ||--o{ VENUE : "operates"
    ORGANISATION ||--o{ TEAM : "fields"

    PERSON ||--o{ ATHLETE_PROFILE : "may have"
    PERSON ||--o{ COACH_PROFILE : "may have"
    PERSON ||--o{ OFFICIAL_PROFILE : "may have"
    PERSON ||--o{ GUARDIANSHIP : "minor of"
    PERSON ||--o{ USER_ACCOUNT : "may hold"
    PERSON ||--o{ MEMBERSHIP : "holds"
    PERSON ||--o{ ROSTER_ENTRY : "occupies"

    AFFILIATION }o--|| ORGANISATION : "child"
    AFFILIATION }o--|| SEASON : "for year/season"

    TEAM ||--o{ ROSTER_ENTRY : "rosters"
    TEAM ||--o{ SEASON_ENTRY : "enters"
    SEASON_ENTRY }o--|| SEASON : "in"
    SEASON_ENTRY }o--|| GRADE : "allocated to"

    ROSTER_ENTRY }o--|| PERSON : "is"
    ROSTER_ENTRY }o--|| TEAM : "for"
    ROSTER_ENTRY }o--|| SEASON : "in"

    TRANSFER_REQUEST }o--|| PERSON : "subject"
    TRANSFER_REQUEST }o--|| TEAM : "from"
    TRANSFER_REQUEST }o--|| TEAM : "to"
    TRANSFER_REQUEST ||--o{ TRANSFER_APPROVAL : "requires"
```

### 3.1 Entity catalogue (organisation and people)

| Entity | Purpose | Key attributes | Notes |
|---|---|---|---|
| `organisation` | National body, region, district, club | `id`, `type`, `name`, `slug`, `parent_id`, `status`, `founded_year`, `colours`, `crest_media_id` | One table, typed rows |
| `organisation_path` | Ancestry closures | `ancestor_id`, `descendant_id`, `depth` | Maintained on org move |
| `affiliation` | A club's affiliation to a region for a period | `id`, `child_org_id`, `parent_org_id`, `season_year`, `status`, `fee_status`, `approved_at`, `valid_from`, `valid_to` | Status: pending / active / lapsed / withdrawn |
| `governance_role_assignment` | Who holds which office | `id`, `organisation_id`, `role_type`, `person_id`, `term_start`, `term_end`, `evidence_media_id` | Drives compliance checks |
| `venue` | Where matches are played | `id`, `name`, `organisation_id`, `address`, `region_id`, `surface`, `capacity`, `coordinates` | Surface matters for beach vs indoor |
| `person` | Any human in the system | `id`, `given_name`, `family_name`, `other_names`, `date_of_birth`, `gender`, `nationality`, `photo_media_id`, `status` | Single identity across roles |
| `guardianship` | Adult responsible for a minor | `person_id` (minor), `guardian_person_id`, `relationship`, `consent_status` | Required before minor competition entry |
| `user_account` | Login identity | `id`, `person_id?`, `email`, `phone`, `password_hash`, `status`, `last_login_at` | Not every person has an account |
| `athlete_profile` | Sporting attributes | `person_id`, `height_cm`, `weight_kg`, `dominant_hand`, `primary_position_id`, `eligibility_basis` | Positions are reference data |
| `official_profile` | Referee/delegate attributes | `person_id`, `grade`, `disciplines`, `accreditation_ref`, `active_from` | Referees are appointed in pairs |
| `membership` | National/season membership | `id`, `person_id`, `membership_type`, `season_year`, `member_number`, `status`, `valid_from`, `valid_to` | Financial status is a field, not a separate system |
| `roster_entry` | A person occupying a team role in a season | `id`, `team_id`, `person_id`, `season_id`, `role` (player/coach/manager), `status` (contracted/training/guest), `shirt_number`, `start_date`, `end_date`, `end_reason` | Closed, never deleted |
| `transfer_request` | Movement between clubs | `id`, `person_id`, `from_team_id`, `to_team_id`, `competition_id`, `status`, `initiated_at`, `completed_at` | See BR-TRF rules |
| `transfer_approval` | Party decisions | `transfer_request_id`, `organisation_id`, `decision`, `decided_by`, `decided_at`, `note` | Three-party approval |

---

## 4. Core ERD — competition, matches, statistics

```mermaid
erDiagram
    COMPETITION ||--o{ SEASON : "runs"
    SEASON ||--o{ GRADE : "divides into"
    SEASON ||--o{ SEASON_ENTRY : "receives"
    GRADE ||--o{ SEASON_ENTRY : "contains"
    GRADE ||--o{ ROUND : "schedules"
    ROUND ||--o{ MATCH : "contains"
    MATCH }o--|| VENUE : "at"
    MATCH ||--o{ LINEUP_PLAYER : "selects"
    MATCH ||--o{ MATCH_EVENT : "records"
    MATCH ||--o{ OFFICIAL_APPOINTMENT : "staffed by"
    MATCH ||--o{ MATCH_REPORT : "documented by"
    MATCH ||--o{ INCIDENT : "raises"

    MATCH_EVENT }o--|| PERSON : "by"
    OFFICIAL_APPOINTMENT }o--|| PERSON : "is"
    LINEUP_PLAYER }o--|| PERSON : "is"

    GRADE ||--o{ STANDING : "computes"
    STANDING }o--|| SEASON_ENTRY : "for"
    PERSON ||--o{ PLAYER_SEASON_STAT : "accumulates"
    MATCH_EVENT ||--o{ SANCTION : "may cause"
    DISCIPLINE_CASE ||--o{ SANCTION : "imposes"
```

### 4.1 Entity catalogue (competition and match)

| Entity | Purpose | Key attributes | Notes |
|---|---|---|---|
| `competition` | A recurring competition | `id`, `name`, `slug`, `type`, `sport`, `organiser_org_id`, `gender`, `age_group_id`, `visibility` | Type: league / championship / cup / tournament / beach |
| `season` | One running of a competition | `id`, `competition_id`, `name`, `start_date`, `end_date`, `exception_dates`, `status`, `ruleset_id` | Rules may differ per season |
| `ruleset` | Configurable competition rules | `id`, `win_points`, `draw_points`, `loss_points`, `tiebreak_order[]`, `periods`, `period_minutes`, `finals_eligibility_min_matches`, `transfer_policy` | Referenced by season/grade |
| `grade` | A division within a season | `id`, `season_id`, `name`, `gender`, `age_group_id`, `division`, `format`, `max_teams`, `visibility` | This is where fixtures belong |
| `season_entry` | A team's accepted participation | `id`, `season_id`, `grade_id`, `team_id`, `status`, `submitted_at`, `accepted_at`, `seed` | Status: submitted / accepted / withdrawn |
| `round` | A scheduling unit | `id`, `grade_id`, `number`, `name`, `type` (regular/final), `start_date`, `end_date` | Finals rounds use placeholders |
| `match` | A single game | `id`, `grade_id`, `round_id`, `home_entry_id`, `away_entry_id`, `venue_id`, `kickoff_at`, `status`, `home_score`, `away_score`, `result_type`, `version` | Status: scheduled / confirmed / live / completed / confirmed_result / abandoned / postponed |
| `lineup` / `lineup_player` | Who played, where | `match_id`, `entry_id`, `person_id`, `shirt_number`, `is_starter`, `position_id`, `is_captain`, `is_goalkeeper`, `minutes_played` | Line-up is per team per match |
| `match_event` | Fact-level record | `id`, `match_id`, `period`, `clock_seconds`, `team_entry_id`, `person_id`, `event_type`, `related_event_id`, `sanction_minutes`, `sequence` | Types: goal, 7m goal, miss, save, turnover, sanction, substitution, timeout |
| `official_appointment` | Staffing a match | `id`, `match_id`, `person_id`, `role`, `confirmed`, `attendance` | Roles: referee 1/2, delegate, timekeeper, scorekeeper |
| `match_report` | Referee/delegate narrative | `id`, `match_id`, `author_person_id`, `report_type`, `body`, `submitted_at` | Required before result finalisation in some competitions |
| `standing` | Derived league table | `grade_id`, `entry_id`, `played`, `won`, `drawn`, `lost`, `goals_for`, `goals_against`, `goal_difference`, `points`, `position`, `deductions`, `computed_at` | Never hand-edited |
| `player_season_stat` | Derived aggregates | `person_id`, `season_id`, `entry_id`, `matches`, `goals`, `seven_meter_goals`, `saves`, `suspensions`, `disqualifications` | Recomputable from events |
| `sanction` | Disciplinary outcome | `id`, `case_id`, `person_id`, `type`, `matches_banned`, `matches_served`, `effective_from`, `effective_to`, `status` | Blocks eligibility while active |
| `incident` | Reported event | `id`, `match_id`, `type`, `reported_by`, `description`, `status`, `case_id` | Feeds discipline |

---

## 5. Governance, development and commercial entities

| Entity | Purpose | Key attributes |
|---|---|---|
| `policy_document` | Published rule or policy | `id`, `title`, `version`, `effective_from`, `media_id`, `locale` |
| `policy_acknowledgement` | Who accepted which version | `policy_id`, `person_id` or `organisation_id`, `accepted_at` |
| `discipline_case` | A disciplinary matter | `id`, `incident_id`, `person_id`, `status`, `opened_at`, `hearing_at`, `outcome`, `panel_notes` |
| `course` | Coaching/refereeing course | `id`, `title`, `level`, `delivery_mode`, `provider_org_id`, `fee` |
| `course_session` | Scheduled delivery | `id`, `course_id`, `venue_id`, `start_at`, `end_at`, `capacity`, `instructor_id` |
| `course_enrolment` | Participant enrolment | `id`, `course_session_id`, `person_id`, `status`, `result`, `certificate_media_id` |
| `accreditation` | Resulting qualification | `id`, `person_id`, `type`, `level`, `issued_at`, `expires_at`, `certificate_media_id` |
| `sponsor` | Commercial partner | `id`, `name`, `tier_id`, `logo_media_id`, `url`, `start_date`, `end_date` |
| `sponsor_placement` | Where a sponsor appears | `id`, `sponsor_id`, `placement_type`, `organisation_id?`, `competition_id?`, `match_id?`, `weight` |
| `membership_product` | Supporter membership offering | `id`, `name`, `season_year`, `price_minor`, `currency`, `benefits`, `sales_window` |
| `supporter_membership` | A supporter's purchase | `id`, `person_id`, `product_id`, `status`, `purchased_at`, `external_reference` |
| `ticket_reference` | Link to an external ticketing system | `id`, `match_id?`, `product_id?`, `provider`, `external_id`, `entitlements` |
| `article` | News | `id`, `slug`, `title`, `summary`, `body`, `author_id`, `category_id`, `hero_media_id`, `locale`, `status`, `published_at` |
| `page` | Static/editorial page | `id`, `slug`, `title`, `body`, `locale`, `status`, `nav_section` |
| `media_asset` | Image/video/document | `id`, `storage_key`, `mime_type`, `width`, `height`, `checksum`, `alt_text`, `visibility`, `owner_org_id` |
| `promotion` | Homepage/hero placement | `id`, `title`, `media_id`, `cta_label`, `cta_url`, `starts_at`, `ends_at`, `weight` |
| `audit_entry` | Append-only change log | `id`, `actor_id`, `organisation_id`, `entity_type`, `entity_id`, `action`, `diff`, `occurred_at`, `request_id` |

---

## 6. Relationships that carry the most business risk

| Relationship | Cardinality | Risk if modelled loosely |
|---|---|---|
| Person ↔ RosterEntry | 1 : many over time | Player history lost on club change |
| Team ↔ SeasonEntry ↔ Grade | 1 : many, must be unique per season | A team appearing in two grades, or fixtured twice |
| Match ↔ LineupPlayer | 1 : many per team | Eligibility and participation counts become unreliable |
| MatchEvent ↔ Sanction | 1 : many | Suspensions cannot be traced to the match that caused them |
| Organisation ↔ Affiliation | many per season | A club silently belonging to two regions |
| Season ↔ Ruleset | 1 : 1 effective | Different grades silently using different points systems |
| Standing ↔ Match | derived | Tables drift from results, destroying trust |

---

## 7. Modelling decisions requiring approval

| # | Decision | Options | Recommendation |
|---|---|---|---|
| M1 | Hierarchy depth | Two levels (region, club) / three (add district) / configurable | **Configurable, launch with two** |
| M2 | Team identity | Team is permanent per club+age+gender, or recreated each season | **Permanent team, season entry per season** |
| M3 | Player registration scope | National annual registration / per competition / both | **Both: national membership + per-season entry** |
| M4 | Result derivation | Events only / manual score entry only / events with manual override | **Events, with auditable manual override** |
| M5 | Statistics depth | Match-level only / event-level | **Event-level captured, aggregates derived** |
| M6 | Age eligibility basis | Age at season start / age at 31 Dec / competition-specific | **Competition-configurable, default 31 Dec** |
| M7 | Officials' community | Separate person records / one person record with official profile | **One person, multiple profiles** |
| M8 | Beach handball | Separate competition type / separate sport | **Same sport, different competition type and ruleset** |
| M9 | Zanzibar / additional bodies | Included in the same tree / separate root | **Same tree with a root-level node (Q-04)** |

Every decision above is provisional until G2 is signed off. Physical schema design begins only after that.

---

## 8. Explicit non-goals for the conceptual model

- No handling of player contracts, transfer fees or employment terms (professional club concern, out of scope).
- No medical records beyond a clearance status flag and emergency contact.
- No anti-doping case management.
- No financial accounting ledger; fee tracking is status plus reference only.
- No TV/broadcast rights modelling in v1.
