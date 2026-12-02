# Prototype Inventory — `TAHA – Handball Website.html`

**Status: AVAILABLE AND ANALYSED.**
**Provenance:** supplied by the requester on 30 November 2026 as an attachment to the review message. The file path given (`/home/admin_perfect/TAHA – Handball Website.html`) is on the requester's own machine and is **not** on the platform's build workspace, so the copy analysed is the attached document itself.
**Recommendation:** commit a byte-identical copy to `reference/taha-prototype.html` in the repository at Phase 1 so that every later claim about the prototype is checkable against a fixed artefact. Until that is done, this document is the recorded analysis of the attachment.

**What this document is not.** The prototype is an *initial product concept*. It is **not** a specification, not a data model, not an acceptance criterion, and its sample records are demonstration data. Where the prototype contradicts the domain model in document 07, the domain model wins and the deviation is recorded here.

---

## 1. Correction to earlier statements

The first issue of this documentation recorded the prototype as missing, and two documents depended on that:

| Location | Earlier statement | Correction |
|---|---|---|
| `00-README.md` §3 | "Critical blocker — the HTML prototype is not available" | **Withdrawn.** The prototype is available and has been analysed. |
| `ADR-012` context | "…and the prototype is unavailable" | **Corrected.** ADR-012 now rests on the brief's gate requirement alone, which is a sufficient basis. |
| `Q-22` | "Where is the HTML prototype file?" | **Closed.** Replacement question Q-22 records the open decision the prototype now raises. |
| `03` §5 | Gap table empty "pending file" | **Completed** from the inventory below. |
| `A-10` | Assumption that the prototype is a static concept | **Confirmed** as observation (§2). |

Nothing else in documents 01–13 assumed the prototype's absence; statements about "features in the current prototype" were placeholders and are now replaced with the evidence in §9.

---

## 2. Technical shape **[OBSERVED]**

| Property | Finding |
|---|---|
| Form | One self-contained HTML file; inline `<style>`, two inline `<script>` blocks, no build step, no framework, no bundler, no dependencies |
| Approximate size | ~40 KB of markup, CSS and JavaScript |
| External requests | Google Fonts only (Barlow, Barlow Condensed). No analytics, no map, no video, no images |
| Rendering | Client-side only. All content lives in a global `const DATA` and is rendered by string concatenation into `<main id="app">` |
| Routing | Hash router with 21 pattern rules plus a 404 fallback (`location.hash`, `hashchange`) |
| Persistence | `localStorage` only: `lang`, `taha_reg` (club registrations), `taha_msg` (enquiries) |
| Backend | None. No `fetch`, no XHR, no form action, no endpoint of any kind |
| Identity | None. There is no login, no session, no role, no permission check anywhere in the file |
| Data volume | 4 competitions, 6 clubs, 8 players, 7 matches, 4 news items, 3 videos, 7 static pages |
| Language | `lang="en"`; an EN/SW toggle exists (§7) |

**Architectural reading.** It is a presentation prototype: a proof of *tone, terminology, information architecture and screen composition*. It deliberately contains no operations. That is the correct way to read it, and it is why it cannot be assessed as a specification.

---

## 3. Screen inventory **[OBSERVED]**

| # | Route | Purpose | Key components | Records shown | States present |
|---|---|---|---|---|---|
| 1 | `/` | Home | hero + next-match card, 4 match cards, feature article + 3 links, 4 competition cards, national-team banner, 3 video cards, 3 pathway cards | match, news, competition, video | empty: no |
| 2 | `/news` | News index | search input, category select, card grid | news | empty (a "no stories match" message exists) |
| 3 | `/news/:id` | Article | hero, body paragraphs, sidebar with linked match card + 2 related articles | news, match | 404 for unknown id |
| 4 | `/videos` | Video index | card grid with category + duration | video | — |
| 5 | `/videos/:id` | Video detail | simulated player (play/pause + progress bar advancing 1% every 400 ms), transcript excerpt with timestamps, "Up next" | video | — |
| 6 | `/fixtures` | Upcoming fixtures | tab bar, competition filter, club filter, date-grouped match rows, sidebar mini-table | match, club | empty filter message |
| 7 | `/results` | Completed results | same components, reversed order | match | empty filter message |
| 8 | `/table` | Full league table | standings table | club (derived) | — |
| 9 | `/match/:id` | Match centre | scoreboard, starting seven list, court diagram with shirt numbers, event log, team-statistic bars, related news, CTA | match, line-up, event, statistic | "being compiled" state for unplayed matches |
| 10 | `/competitions` | Competition index | 4 cards with ordinal numerals | competition | — |
| 11 | `/competitions/:id` | Competition hub | season tiles, league table, "how it works" steps, fixture list, CTA | competition, club, match | per-competition variation |
| 12 | `/clubs` | Club directory | card grid showing code, name, city, venue | club | — |
| 13 | `/clubs/:id` | Club page | hero, 4 season-record tiles, squad grid, fixtures, CTA | club, player, match | squad section hidden when empty |
| 14 | `/teams` | National teams | 3 cards (men's squad lists 4 players; women's and U21 say "squad named after the next selection camp") | team, player | empty squad |
| 15 | `/players` | Player index | search, position filter, tabs Players \| Stats | player | empty search message |
| 16 | `/players/:id` | Player profile | oversized shirt number, position, club link, age, height, role-dependent stat tiles, recent matches, team-mates | player, club, match | — |
| 17 | `/stats` | Leaderboards | 5 ranked lists (scorers, goalkeeper save %, 7 m conversion, assists, suspensions) | player (derived) | — |
| 18 | `/get-involved` | Pathway hub | 4 pathway cards, 3 steps, FAQ accordion, CTA | page content | — |
| 19 | `/register` | Club registration | 6-field form, 2 information cards, success panel | — | validation errors, success |
| 20 | `/contact` | Enquiry | 4-field form, 3 office cards, FAQ | — | validation errors, success |
| 21 | `/about`, `/governance`, `/play`, `/coach`, `/referees`, `/rules`, `/partners` | Static pages | hero + 2 sections each, rendered from one `pages` object with `secs[].h` / `secs[].i[[title, description]]` | page content | — |
| 22 | unmatched hash | 404 | hero + "Back to home" | — | error |

**Navigation model.** Eight primary items (Home, News, Videos, Fixtures & results, Competitions, Clubs, Players, Get involved) plus a header CTA "Register a club". Seven secondary routes are aliased into those items (`/results`, `/table`, `/match` → Fixtures; `/stats` → Players; `/teams` → Clubs; `/play`, `/coach`, `/referees`, `/register` → Get involved). Footer repeats the same set in four columns.

---

## 4. Content types and fields **[OBSERVED]**

Field names are the prototype's own keys, so the mapping is checkable.

| Prototype type | Fields present | Implied relationships | Platform entity (doc 07) | Classification |
|---|---|---|---|---|
| `comps` | `id, n, s (category), d, tiles[][], wt[][] (women's table), steps[][]` | competition → matches; competition → table | `competition`, `season`, `grade` | **Supported with change** — season is hardcoded |
| `clubs` | `id, n, c (3-letter code), city, v (venue string), f (founded), k (head coach name), r [W,D,L], gd` | club → players, club → matches, club → venue | `organisation` (type=club), `venue`, `team` | **Supported with change** — venue is a string, coach is a string, no region |
| `players` | `id, n, no (shirt), pos, club, age, ht, g, sh, a, sv, sf, m7, m7a, s (2-min), ap (appearances)` | player → club; player → match statistics | `person`, `athlete_profile`, `roster_entry`, `match_statistic` | **Supported with change** — age not date of birth; statistics are season totals not match-linked |
| `matches` | `id, comp, rd, d, t, h, a, hs, as, half, ref, ln[2][7], nu[2][7], ev[][], st[][]` | match → 2 clubs, match → 2 line-ups, match → events, match → statistics | `fixture`, `match`, `lineup_slot`, `match_event`, `match_statistic` | **Supported with change** — no officials as entities, no venue per match, no status field |
| `news` | `id, cat, t, d, rt (read minutes), m (match id), b[]` | news → optional match | `article`, `category`, `media` | **Supported** |
| `vids` | `id, cat, t, dur, tx[][time, text]` | video → transcript segments | `media_asset`, `transcript_segment` | **Out of scope for v1** — see §10 |
| `pages` | `e (eyebrow), t, s, secs[{h, i[[title, desc]]}]` | page → sections → items | `page`, `page_block` | **Supported** |
| form: club registration | `club, region, contact, email, phone, about` | registration → region (as a label only) | `registration_request`, `organisation`, `region` | **Supported with change** — region is a fixed list of 7, and nothing is transmitted |
| form: enquiry | `name, email, topic, msg` | enquiry → topic | `enquiry`, `enquiry_topic` | **Supported** |

### 4.1 Field-level observations with architectural consequence

1. **No date of birth.** Players carry `age` (an integer). Age-grade eligibility, safeguarding (minor detection) and statistics-by-age all require a date of birth. This is the single most consequential prototype/domain gap. **[OBSERVED]**
2. **No person identity beyond display name.** Players have a name and a club; there is no membership number, no registration record, no eligibility flag. Document 07's separation of person / registration / roster is therefore not contradicted, merely absent.
3. **Statistics are season totals, not per match.** `g`, `sh`, `a`, `sv`, `sf`, `m7`, `m7a`, `s` are aggregates. Nothing links a goal to the match it happened in, which is why the match event log and the player totals cannot be reconciled. Document 07's "results derive from events" is the correction.
4. **Referees are free text.** `ref: 'M. Kileo, S. Omari'` — two names in one string. Handball appoints referee *pairs*; the prototype confirms the pairing convention but cannot express an appointment, an assessor or a delegate. **[OBSERVED]**
5. **Venue is a club attribute.** Each club has one `v` (home hall), and a partner record is also called a "venue partner". Venues are therefore modelled twice and owned by nobody. Document 07 keeps `venue` as its own entity with matches referencing it.
6. **No season entity.** The string "2026 season" is used in headings and dates; competition records do not reference a season. Every "season" statement in the prototype is presentation only.
7. **Region exists only as a form option list** (`Dar es Salaam, Dodoma, Arusha, Mwanza, Tanga, Mbeya, Other`). Clubs carry `city`. There is consequently no way to answer "which clubs are in Kagera?" — the domain's central structural question. This is direct product evidence for Q-02/Q-03.
8. **No status fields anywhere.** Nothing is draft, submitted, approved, published, postponed, cancelled or forfeited. The prototype shows only finished or scheduled matches, which is the state most real competitions are *not* in.

---

## 5. Component inventory **[OBSERVED]**

| Component | Used on | Variants | Data inputs | Interaction |
|---|---|---|---|---|
| Flag stripe bar | every page | — | — | none |
| Utility bar | every page | — | — | language toggle |
| Header | every page | desktop nav / mobile menu | nav labels, CTA | menu toggle with `aria-expanded` |
| Hero | every page | home (split), standard, match scoreboard, 404 | eyebrow, title, subtitle, actions | — |
| Section header | every section | with/without "see all" link | title, link | — |
| Card | everywhere | plain, linked, padded, image-top | arbitrary | hover border colour |
| Match row | fixtures, results, club, player | played / scheduled | two clubs, score, time, venue | link |
| Match card | home, article sidebar | result / next | clubs, score, round, date | link |
| News card | home, index, article | feature (large art) / standard | category, title, date, read time | link |
| Player card | club, index, player | — | shirt number, name, position, club | link |
| Data table | table, fixtures sidebar, competition hub | men's (computed), women's (static) | standings rows | club links |
| Tab bar | fixtures/results/table, players/stats | 2–3 tabs | labels, targets | link-styled, not ARIA tabs |
| CTA banner | most pages | — | title, text, button | link |
| Numbered step block | home, competition hubs, get-involved | 3-up grid | step title, description | — |
| Statistic tile | competition hub, club, player | small / large / oversized | value, label | — |
| Court diagram (SVG) | home, match | decorative / line-up with shirt numbers | line-up positions | none |
| Line-up list | match | — | 7 slots × 2 teams | — |
| Event row | match | — | minute, type, actor, running score | — |
| Statistic bar | match | — | label, two values | — |
| Accordion | get-involved, contact | native `details` | question, answer | native |
| Form field / select / textarea | register, contact | required / optional | label, name, type | inline validation |
| Success panel | register, contact | — | message | replaces the form |
| Footer | every page | — | 4 link columns, contact block | — |

**Design tokens observed:** background `#0B130E`, panel `#121E16`, line `#223528`, green `#1EB53A`, yellow `#FCD116`, text `#F2F5F0`, muted `#A7B8AC`; a four-colour gradient stripe uses the Tanzanian flag palette (green, yellow, black, blue). Typography: Barlow Condensed 600/700/800 for display, Barlow 400–600 for body. Spacing scale via `.p` (20 px) and grid `minmax(240px, 1fr)`. Breakpoint: 860 px.

---

## 6. Business rules observable in the prototype **[OBSERVED]**

These are the only competitive rules the concept commits to. Each is a *proposal to be confirmed*, not a decision.

| Ref | Rule as implemented | Confidence it matches TAHA practice |
|---|---|---|
| PR-01 | League points: win = 2, draw = 1, loss = 0 (computed as `W*2 + D`) | **[UNRESOLVED]** — see Q-11 |
| PR-02 | Standings order: points, then goal difference. No other tie-break exists | **[UNRESOLVED]** — head-to-head and goals-for are commonly used |
| PR-03 | Table columns: played, won, drawn, lost, goal difference, points | Plausible |
| PR-04 | Starting seven: goalkeeper, left wing, left back, centre back, right back, right wing, pivot; shirt numbers 1–11+ | Matches IHF positional naming |
| PR-05 | Match record includes half-time score, referee pair, event log with minute/type/actor/running score, and team statistics | Strong product intent |
| PR-06 | Event vocabulary: goal, 7 m goal, save, 2-minute suspension, timeout, half time, full time | Partial — no yellow/red card, no substitution, no team or delegate events |
| PR-07 | Statistic sets differ by role: keeper (saves, save %, appearances, suspensions) vs court player (goals, shooting %, assists, 7 m made/attempted, 2-minute) | Sensible; needs technical-committee confirmation |
| PR-08 | Club record: 3-letter code, city, home hall, founded year, head coach name | Reasonable public fields |
| PR-09 | Competition categories: national league (men), national league (women), cup & regional, youth & schools | Four-category structure worth preserving as a taxonomy |
| PR-10 | Club registration captures club name, region, contact person, email, optional phone, description; response promised within five working days | **Operational claim** — see document 15 |
| PR-11 | Referee pathway: open to over-16s, two weekends of training, courses in Dar es Salaam and Arusha | **[ASSUMPTION]** — must be confirmed |
| PR-12 | Enquiry topics: playing, coaching, refereeing, media, general | Reasonable routing taxonomy |
| PR-13 | A news article may be attached to a match | Cross-domain editorial link worth keeping |
| PR-14 | Video records carry a duration and a timestamped transcript | Editorial ambition, not a v1 requirement |
| PR-15 | Governance documents list: constitution, competition regulations, safeguarding policy, codes of conduct, annual reporting, privacy & complaints | Directly matches the compliance needs in documents 09 and 15 |
| PR-16 | Partner records are typed by role: principal, competition, community, media, equipment, venue | Useful; confirms sponsor inventory is structured, not a logo strip |

**[RECOMMENDED]** Treat PR-01, PR-02, PR-06, PR-07, PR-10 and PR-11 as the first six items of the Gate G3 agenda, because each currently has exactly one unverified source: the prototype's own sample data.

---

## 7. Bilingual readiness **[OBSERVED]**

The prototype ships an EN | SW toggle and a `lang` key in `localStorage`. What it actually translates:

- the 8 navigation labels, in both languages;
- the hero headline and subheading (`h`, `s`);
- the two hero button labels (`c1`, `c2`).

That is **11 strings**. Every other string in the file — page titles, section headings, card text, news bodies, squad labels, table headers, form labels, validation messages, footer — is English-only and hardcoded.

Two further gaps: the `<html lang>` attribute is never updated when the language changes, and no `hreflang` or locale-aware URL exists (routes are language-independent).

**Reading:** the prototype expresses the *intent* to be bilingual — which is more than either reference site does — but implements only a demonstration. It does not validate or invalidate ADR-013. What it does show is the failure mode to avoid: string-level translation bolted on late. Document 05's per-locale content model stands.

**[RECOMMENDED]** Adopt the prototype's eight navigation labels as the seed of the Swahili interface glossary, subject to TAHA review. "Vilabu" for clubs and "Ratiba na matokeo" for fixtures & results are usable starting points, not authoritative translations.

---

## 8. Accessibility observations **[OBSERVED]**

Present and worth keeping:

- skip link to `#app`, revealed on focus;
- `:focus-visible` outline in yellow on every interactive element;
- `aria-expanded` maintained on the mobile menu button;
- `aria-label` on icon-only controls (menu, language, play, home);
- `aria-live="polite"` on inline field-error spans;
- `prefers-reduced-motion` block that disables transitions and animation;
- semantic `header` / `nav` / `main` / `footer` and a single `h1` per screen;
- decorative SVGs marked `aria-hidden="true"`, with the court diagram given `role="img"` and a label on the match screen;
- tables use `thead`/`th`, not styled divs.

Gaps and risks:

| Finding | Consequence |
|---|---|
| Tab bars are anchors styled as buttons; no `role="tablist"`, no `aria-selected`, no arrow-key behaviour | Announced as links, not tabs — acceptable, but then they should not look like tabs |
| Filters re-render results without announcing the change | Screen-reader users get no confirmation that the list changed |
| Language toggle changes text but not `lang` | Screen readers keep the English voice for Swahili content |
| Mobile menu is a `div` with `.open`, not a disclosure with focus management | Focus is not returned to the trigger on close |
| Contrast of muted `#A7B8AC` on `#0B130E` is adequate; yellow-on-green button (`#FCD116` on `#1EB53A` in the CTA banner uses dark text, fine) | Not measured — flagged for a real audit, not asserted |
| No `main` landmark skip target beyond `#app`; `<div class="hdw">` wraps the `header` | Recycled wrapper markup; harmless but unowned |

No audit was run: these are inspection findings, not conformance results. **[OBSERVED]** plus **[INFERRED]** where stated as consequence.

---

## 9. Two-way gap analysis

### 9.1 Prototype → platform (what the concept commits the platform to)

| Capability | Classification | Note |
|---|---|---|
| Home page composed of live sporting data and editorial | **Supported** | Requires publication flags per record |
| News index with search and category filter | **Supported** | Document 07 `article` + `category`; search via ADR-008 |
| Article attached to a match | **Supported** | Editorial-to-sporting relation, needs a nullable FK |
| Competition index and hub | **Supported with change** | Hub must be a view over season data, not a hand-built page |
| Competition hub tiles ("6 clubs", "331 goals") | **Supported with change** | These are aggregates; they must be computed, not authored |
| Fixtures with competition and club filters, grouped by date | **Supported** | Needs `fixture` with status and venue |
| Results list | **Supported** | Needs `match` status = completed |
| League table with P/W/D/L/GD/Pts | **Supported with change** | Points and tie-breaks must come from the ruleset (ADR-014), not `W*2+D` |
| Match centre with line-ups, events, statistics | **Supported** | Core justification for ADR-007 |
| Court diagram with positional line-up | **Supported** | Presentation only; needs positions per lineup slot |
| Club directory and club page with record, squad, fixtures | **Supported** | Needs `organisation` + `team` + `roster_entry` |
| Club crest / code / founded / coach | **Supported with change** | Coach should reference a person, not a string |
| Player profile with role-dependent statistics | **Supported with change** | Statistics must aggregate from match events |
| Player leaderboards | **Supported** | Derived views over statistics |
| National team pages | **Supported with change** | Prototype reuses club players; a national squad is a distinct roster with its own selection record |
| Pathway pages (play, coach, referee, rules) | **Supported** | Editorial |
| Governance page listing policies | **Supported** | Confirms the document library requirement in doc 09 §6 |
| Partner inventory with typed roles | **Supported** | `partner` with `tier` |
| Club registration form | **Supported with change** | Prototype stores in `localStorage`; the platform must create a `registration_request` with a status and an assigned verifier |
| Enquiry form with topic routing | **Supported** | `enquiry` with assignment and SLA |
| Bilingual interface | **Not implemented** | 11 strings only; see §7 |
| Video library with transcript | **Out of scope (v1)** | Presence of a *simulated* player is not a requirement; embed an external host later |

### 9.2 Platform → prototype (what the architecture requires that the concept does not show)

Every one of these is a screen or state the prototype omits, and therefore a scope item for Gate G1 rather than a prototype defect:

1. Authentication, sessions, and role-scoped navigation.
2. Any administrative surface at all — no create, edit, approve, publish or reject action exists anywhere.
3. Draft / submitted / approved / published / cancelled states on any record.
4. Registration verification, eligibility decisions, and rejection reasons.
5. Transfers and clearances.
6. Sanctions beyond a 2-minute suspension count: cards, reports, hearings, carry-over bans.
7. Officials as people: appointments, referee pairs, delegates, assessors.
8. Scheduling: rounds, venues, dates, clashes, postponements, forfeits.
9. Season and grade management, promotion/relegation, finals qualification.
10. Regions as first-class entities and any region-scoped view or permission.
11. Person identity: date of birth, membership number, guardian, consent.
12. Consent, publication preferences, and privacy controls for minors.
13. Audit trail, correction workflow, and dispute handling.
14. Notifications, worklists, and task assignment for administrators.
15. Offline scoring and result finalisation.
16. Financial records: fees, invoices, mobile-money reconciliation.
17. Reporting: participation counts, competition compliance, annual-report extracts.
18. Payment, ticketing, and streaming integrations.

### 9.3 Contradictions inside the demonstration data **[OBSERVED]**

Recorded because they are the kind of defect that propagates into requirements if a prototype is read as a specification. All are in sample data only.

| Ref | Finding |
|---|---|
| D-1 | Women's table: Arusha Peaks shown with 3 played, 2W 1D 0L and **9 points**. Under the prototype's own 2/1/0 rule that is 5. The men's table is internally consistent (36 appearances, 18 matches, 16 wins, 2 draws), so this is a data error, not a different points system. |
| D-2 | Men's competition tiles claim "6 rounds played, 4 rounds to go" (a 10-round double round-robin for 6 clubs, consistent with 18 matches) while only rounds 6 and 7 exist as fixtures. |
| D-3 | `ap: 6` (appearances) is hardcoded for every player, including players whose clubs have played a different number of matches. |
| D-4 | "331 goals scored" is not derivable from any listed match. |
| D-5 | "2026 season" is a literal string; there is no season record. |
| D-6 | Venue appears both as `club.v` and as a partner of type "venue". |
| D-7 | Region appears only in the registration form's option list; clubs have `city`, so no region-scoped query is possible. |
| D-8 | Referees are one free-text string, so no appointment, assessment or payment can reference them. |
| D-9 | Football terminology is used for handball: "Kick-off" (should be throw-off) and "FT". A terminology pass is needed before the interface is localised. |
| D-10 | The men's national squad is `players.slice(1,5)` — the same club players. National representation has no separate record. |
| D-11 | The language toggle does not update `<html lang>`; body content never translates. |
| D-12 | "Watch the game" is a simulated progress bar, not media. |
| D-13 | Both forms write to `localStorage` and then replace themselves with a success panel; repeated submissions accumulate in a local array. Nothing is sent anywhere. |

**D-1 through D-4 and D-13 are the reason this document insists the prototype is not a specification.** They are harmless in a concept and would be serious in production.

---

## 10. What the prototype does and does not settle

**It settles (as product intent, subject to G1):**

- the eight-item public navigation, and the four public content domains (news, competition, club/player, pathway);
- that the public face is data-composed, not page-composed;
- that match detail is a first-class screen, with line-ups, events and statistics;
- that statistics are role-aware;
- that club registration is inbound and promises a service level;
- that governance documents are published, not merely linked;
- that the visual language is dark, condensed, high-contrast, flag-derived;
- that bilingual operation is intended.

**It does not settle:**

- anything about operations, permissions, approval or audit;
- the competition structure (season, grade, round, finals);
- the organisational hierarchy, including whether regions and districts exist;
- points, tie-breaks, eligibility, age groups;
- officials, discipline, safeguarding records;
- whether the video library, national-team pages or partner tiers are in the first release.

---

## 11. Consequences for the other documents

| Document | Change made |
|---|---|
| 00 | Blocker section replaced with provenance and status |
| 03 §5 | Gap table completed from §9 |
| 04 | Module map confirmed: no module in the prototype contradicts the proposed modules |
| 05 | Component list in §5.2 reconciled with §5 above; bilingual finding recorded |
| 07 | No entity changes required; date of birth, season, venue, region and officials confirmed as necessary additions |
| 08 | PR-01…PR-16 added to the Gate G3 agenda |
| 13 | ADR-012 and Q-22 corrected |
