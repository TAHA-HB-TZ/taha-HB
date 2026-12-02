# Investigation Report 2 — Netball Australia (netball.com.au)

**Target:** https://netball.com.au/
**Type:** National governing body for netball in Australia, with a separate community competition platform (NetballConnect / PlayHQ)
**Investigated:** 30 November 2026, anonymous public HTTP only, plus published vendor and support documentation

---

## 1. Executive summary

Netball Australia runs a **federation hub site** whose content is largely editorial and promotional, with a thin but real layer of sporting data (fixtures, match centres, player pages, team pages). The heavy lifting — registration, competition management, scoring, ladders, eligibility — is performed by **a separate commercial platform, PlayHQ**, branded in Australia as **NetballConnect**.

The architectural pattern is therefore *two systems, one brand family*:

```
Editorial / public presentation        Sporting operations
(Drupal 11, netball.com.au)      ←    (PlayHQ / NetballConnect)
        │                                     │
        └──── public read API ────────────────┘
             api.netball.com.au/v1        api.playhq.com/v1
```

The public site consumes a national read API; the competition platform is a distinct vendor product with its own public API, its own accounts and its own permission model. This is exactly the shape TAHA must decide about: **buy the competition platform, or own it**. The evidence below exists to make that decision properly rather than by imitation.

---

## 2. Observed information architecture

### 2.1 Primary navigation and hubs **[OBSERVED]**

```
netball.com.au
├── Competitions
│   ├── Super Netball               /supernetball
│   ├── Australian Diamonds         /diamonds
│   ├── National Netball Championships  /national-netball-championships
│   ├── International Test Series   /international-test-series-2026
│   └── Suncorp Super Netball       /suncorp-super-netball
├── Fixture & results               /fixture?season_group={group}&season_id={id}
├── Teams                           /supernetball/teams → /team/{slug}
├── Players                         /player/{slug}
├── Match centre                    /matchcentre/{home}-vs-{away}-{date}
├── News                            /news, /news/category/{category}
├── Videos                          /videos, /video/{slug}
├── Membership                      → am.intix.com/netball-australia/home
├── Tickets                         /tickets, /super-netball-tickets
├── Play / participate
│   ├── NetSetGO, schools, senior netball, play-netball, find a club
│   ├── Umpiring, umpire resources
│   └── Coaching
├── Community & inclusion           /inclusion, /first-nations, /disability-inclusion,
│                                   /lgbtqi-community, /community, /volunteers
├── About & governance              /about, /member-organisations, /history
├── Policies                        /privacy-policy, /terms-use, /social-media-policy,
│                                   /sports-betting, /responsible-gambling
└── App                             Netball Live (App Store / Google Play)
```

### 2.2 Page-type distribution from the sitemap **[OBSERVED]**

| Page type | URL pattern | Approx. count |
|---|---|---|
| News article | `/news/{slug}` | 1,030 |
| Match centre | `/matchcentre/{home}-vs-{away}-{dd-mmm-yyyy}` | 669 |
| Legacy match centre | `/matchcenter/...` | 205 |
| Player profile | `/player/{slug}` | 564 |
| Team profile | `/team/{slug}` | 9 |
| Competition hub | `/{competition}` | ~40 |
| Video | `/video/{slug}` | dozens |
| Promotion/landing | `/{campaign}` | ~40 |

Three findings of substance:

1. **Match centre pages scale to hundreds and are generated per fixture**, not per round. They carry a stable URL keyed on teams and date, which is a sane permanent identifier. **[OBSERVED]**
2. **Player pages outnumber team pages by 60:1.** The public model is *person-centric*: an athlete has a durable profile that persists across teams and seasons. **[OBSERVED]** This is the single most reusable structural idea in either reference site.
3. **Same migration archaeology as the club site** — `matchcentre` and `matchcenter` both exist, and root-level legacy article URLs coexist with `/news/{slug}`. **[OBSERVED]** A shared content-platform problem, not two independent mistakes.

### 2.3 Fixture interface **[OBSERVED]**

The fixture page is addressed by **query parameters identifying a competition group and a season**:

```
/fixture?season_group=Super%20Netball&season_id=20261
```

This is direct evidence that the public fixture view is **season-scoped and competition-scoped**, i.e. the underlying model distinguishes competition, season and fixture. **[OBSERVED]**

The homepage also carries a client-side data attribute, `data-api-endpoint="https://api.netball.com.au/v1/"`, on an element declared as `class="player-rankings-loader-react"` with `data-competition-id`, `data-team-ids-for-player-links`, `data-items-per-ranking` and `data-rankings-heading="SN Stat Leaders"`. That is evidence of a React widget hydrated from a national API. It is **not**, by itself, evidence of what the API does — see §3.4, where the claim was tested directly. **[OBSERVED]**

---

## 3. Front-end and platform evidence

| Property | Observation | Label |
|---|---|---|
| CMS | Drupal 11 (`x-generator`, generator meta tag, Drupal robots.txt, Simple XML Sitemap module) | **[OBSERVED]** |
| Theme | Custom `netball_theme`; shared with the club site; SVG sprite icons | **[OBSERVED]** |
| Hosting platform | `x-platform-cluster`, `x-platform-processor`, `x-platform-router` headers — Platform.sh signature | **[OBSERVED]** |
| Edge | Cloudflare (`Server: cloudflare`, `CF-RAY`) plus a Fastly cache layer (`x-served-by`, `x-cache`, `Age`) | **[OBSERVED]** |
| Page cache | Drupal internal cache `HIT`; `max-age=900`; `Vary: x-netball-source, Cookie` | **[OBSERVED]** |
| Front-end data API | `https://api.netball.com.au/v1/` — referenced by a React loader element in the markup; root returns `{"status":"fail","data":{"title":"No API at this address."}}`; `/v1/` returns a 404 error page | **[OBSERVED]** |
| Shared API across sites | The Adelaide Thunderbirds homepage carries the **same** `data-api-endpoint` value as netball.com.au | **[OBSERVED]** |
| Analytics | Google Tag Manager container | **[OBSERVED]** |
| Membership/ticketing | Intix (`am.intix.com/netball-australia/home`), Ticketek for venue ticketing | **[OBSERVED]** |
| Registration/competitions | PlayHQ, branded NetballConnect | **[OBSERVED in vendor + support docs]** |
| Live scoring | PlayHQ e-scoring web portal and mobile app | **[OBSERVED in support docs]** |

`Vary: x-netball-source` suggests the same Drupal installation serves multiple front ends or brands distinguished by a request header **[INFERRED]**. Nothing more can be concluded from outside.

**Explicit caution:** the existence of `api.netball.com.au/v1/` tells us a versioned HTTP API is used by the front end. It does **not** tell us the data store, the service boundaries or the internal architecture.

---

### 3.4 Re-verification of the API claim (30 November 2026)

The review correctly asked whether the earlier claim — that the Netball Australia front end consumes a public API — was inference dressed as observation. It was partly both, and it has now been tested. Results:

| # | Test | Result | Classification |
|---|---|---|---|
| 1 | Is the API base URL present in served markup? | Yes: one `data-api-endpoint="https://api.netball.com.au/v1/"` attribute on the homepage, on a `player-rankings-loader-react` element | **[OBSERVED]** |
| 2 | Does the site's JavaScript build URLs from that value? | Yes. The footer aggregate (2.06 MB) contains a `withFetching` higher-order component, 25 `fetch(` call sites, and path construction such as `apiEndpoint + "fixtures/competitions" + "?competitions=" + id` | **[OBSERVED]** |
| 3 | Does the referenced path return data? | `GET https://api.netball.com.au/v1/fixtures/competitions?competitions=12949` → `200`, `application/json`, `{"status":"success","fixtures":{"squads":[…8 Suncorp Super Netball squads…],"upcoming":[],"results":[]}}` | **[OBSERVED]** |
| 4 | Is it documented for public use? | No evidence of documentation. The API root returns `{"status":"fail","data":{"title":"No API at this address."}}` and `/v1/` returns 404 HTML. No developer portal, no key issuance, no published reference was found. Contrast PlayHQ, which publishes documentation and issues keys (§4.1). | **[OBSERVED]** |
| 5 | Is it intended for third-party consumption? | `OPTIONS` returns `200` with no `Access-Control-Allow-*` headers observed, i.e. no cross-origin grant. Same-origin widget use only. | **[INFERRED]** |
| 6 | Is the page content itself rendered server-side? | Yes: `x-drupal-cache: HIT`, `x-drupal-cache-max-age: -1 (Permanent)`, and cache tags naming nodes, paragraphs, media, taxonomy terms and views | **[OBSERVED]** |

**Corrected statement of the finding.** Netball Australia runs a **hybrid**: Drupal-rendered HTML for the page body, plus isolated React widgets that fetch from an internal, versioned, unauthenticated but undocumented API at `api.netball.com.au/v1/`. The frontend→API consumption is verified at code and response level. The API's catalogue, ownership model and stability guarantees are **not** public, and it must not be described as a "public API" in the sense that PlayHQ's is.

The same attribute appears on the Adelaide Thunderbirds site, which indicates that the national API serves the club site too — one API, several branded front ends. **[OBSERVED]**

**Method note.** One endpoint was requested, the one whose path is constructed in the site's own public JavaScript. No endpoint was guessed, no parameter was fuzzed, no key was sought and nothing was submitted. This remains anonymous `GET` access to publicly served resources.

*One correction to the first issue of this report: the attribute appears once in the homepage markup, not five times as stated; the earlier count referred to a fixture view.*

---

## 4. The competition platform layer (PlayHQ / NetballConnect)

This section draws on PlayHQ's and Netball Australia's **published support documentation**, not on inference from the public site.

### 4.1 Documented public API **[OBSERVED — vendor documentation]**

| Item | Detail |
|---|---|
| Base URL (AU/NZ) | `https://api.playhq.com` |
| Base URL (UK/EU) | `https://api.euprod.playhq.com` |
| UAT | `https://api.uat.playhq.com` |
| Required headers | `x-api-key` (a client UUID) and `x-phq-tenant` (sport/tenant short name, e.g. `bv`, `afl`, `ca`) |
| Documented public endpoints | `GET /v1/organisations/:id/seasons`, grades for a season, fixture for a grade, "Summary for game (Public)" |
| Pagination | Cursor-based, typically 100 items, with `metadata.hasMore` and `metadata.nextCursor` |
| Public vs private | Public APIs honour visibility settings in the admin portal; private APIs return hidden data and require a Bearer JWT plus a commercial agreement |
| Object identifier | Organisation IDs are 32-character UUIDs, not visible on the website |

Two architectural lessons, and they are important:

1. **Visibility is enforced in the API, not the UI.** If an organisation, team or participant is hidden in the platform, it and its subsidiaries disappear from public responses. TAHA should copy this principle: publishing is a property of the record, checked server-side on every read.
2. **The API is designed for embedding** — "display fixtures and results on your website" is the stated use case. Fixture widgets are a first-class product concern, not an afterthought.

### 4.2 Documented domain behaviour **[OBSERVED — support documentation]**

| Concept | Documented behaviour |
|---|---|
| Competition | Contains one or more seasons. Three types: **Domestic** (matches at the association's venues), **Home & Away** (matches at the home team's venue), **Tournament** (group phase with optional pools plus knockout finals). Has a format, visibility, and toggles for transfers and new-player approvals. |
| Season | Has a name, start/end dates, **exception dates** (e.g. public holidays), allocated **venues**, age limits and visibility. Rollover of a previous season is supported. |
| Grade | Created within a season; attributes include day of week, age group, gender, division (A/B/C or 1/2/3), name and visibility. Contains the teams that are fixtured against each other. |
| Club participation | Association **invites** clubs into a competition season; on acceptance the club can open participant registration and create teams. Registration can be restricted by role (Player, Coach, Team Manager, Official, Volunteer). |
| Registration forms | **Participant→Club**, **Participant→Team** (association-only, requires a team-specific link), and **Team→Season** forms, each with registration window, fees and custom fields. |
| Transfers | Required only when moving between clubs **within the same competition** and when the competition has transfers enabled. Requires approval by current club, the association, and the new club; supports an auto-approve timeout in days. Never required for coaches/managers, first registration, or same-club re-registration. |
| Clearances (state policy) | A separate concept in state association policy: permission to move between clubs within a league, typically capped at one per season and closed after the first half of the season. |
| Finals eligibility | Minimum number of regular-season games a participant must have played; configurable at competition level and overridable per grade; blocks selection of ineligible players into a finals lineup. |
| Ladder | Configurable points for win/loss/draw, a **ranking order of up to five tie-break fields**, per-column public visibility, optional carry-over of results after a regrade, and a configurable **round from which the ladder is computed**. |
| Finals | Teams assigned from ladder positions once all regular-season results exist, or manually; placeholder names ("Ladder Position 1 v Ladder Position 2") until resolved; custom finals formats have no automatic progression. |
| E-scoring | Match events recorded live on phone/tablet; goal and miss attributed to a shooter; player position tracking and interchange; session created per venue/date with a 4-digit PIN used to finalise the game; sessions can be prepared in advance for venues without connectivity; live score appears in Game Day during play. |
| Game day | Pre-game (find games, print scoresheets, set up e-scoring, review line-ups), in-game (record scores, track participation, log incidents), post-game (final scores, incident reports). |
| Admin access | Three visible access levels: **Full** (association only), **Affiliate** (association plus clubs beneath it), **E-Scoring** (scoring only). |

This is the most valuable evidence in the whole investigation. It is a documented, battle-tested functional specification for exactly the domain TAHA needs — and it comes from a real national federation deployment, not from conjecture. It also shows where netball's model is *not* handball's, and those differences are listed in §7.

### 4.3 What is not observable

- PlayHQ's internal architecture, database, queueing, tenancy model or hosting.
- Whether Netball Australia's `api.netball.com.au` is fed by PlayHQ, by internal editorial data, or both (the `competitions=12949` response returned squad names consistent with SSN, which is suggestive but not conclusive).
- Whether `api.netball.com.au` has any versioning commitent or deprecation policy; nothing public indicates one.
- Commercial terms, data ownership and exit provisions between Netball Australia and PlayHQ.
- Whether club and association identity in PlayHQ is federated with any national identity provider.

These are precisely the questions TAHA must answer for itself in a **buy-versus-build** decision (see document 13, Q-01).

---

## 5. Governance and organisational model

Australia's netball hierarchy is documented, not inferred:

```
World Netball (international federation)
└── Netball Australia Limited        national governing body, sole Australian member of World Netball
    └── Member Organisations (8)     one per state/territory: ACT, NSW, NT, QLD, SA, TAS, VIC, WA
        └── Associations / Affiliates / Leagues   regional or district bodies
            └── Clubs                                affiliated clubs of an association
                └── Teams                            per competition, per season
                    └── Participants                 players, coaches, managers, officials, volunteers
```

Evidence: the Netball Australia **Constitution** (April 2026) defines the company as the sole Australian member of World Netball and its objects as conducting the sport "through and by the Member Organisations"; the **Member Organisations** page lists the eight bodies with addresses; the **State of the Game Review** defines Associations/Affiliates as "a region, district, association or club which is a member of a Member Organisation"; Netball SA publishes "35 affiliated associations, two divisions and 340 clubs". **[OBSERVED]**

### 5.1 Governance obligations that land on clubs **[OBSERVED — state affiliation policy]**

Affiliation is conditional on maintaining named office-bearers in the national platform, including:

- Primary and secondary organisation contact, President, Vice President, Secretary, Treasurer, committee members
- **Child Safety Officer** (with evidence of completed child-safe training)
- **Complaints Manager** (with evidence of complaints-management training)
- Voting delegate (associations/leagues only), NetSetGO coordinator, championship contact, representative-teams coordinator

This is a real, recurring federation pattern: **the affiliation rule is enforced through role assignments in the platform**. That is a strong candidate for TAHA's own compliance model (document 08, §9; document 09, §6).

### 5.2 Membership and eligibility rules observed in policy

- Affiliation requires acknowledgement of the current affiliation and membership policy; paying the fee implies acceptance. **[OBSERVED]**
- Pathway/representative selection requires **current financial membership**, no unpaid debts, no unresolved integrity-framework breach, and a residency or birth-based territorial eligibility test. **[OBSERVED — ACT pathway policy]**
- Integrity, safeguarding, inclusion and anti-gambling policies are published as public pages, i.e. governance is a *publishing* concern as well as an operational one. **[OBSERVED]**

---

## 6. Content, presentation and discovery

- **News dominates by volume** (1,030 articles) and is organised by free-text category (`/news/category/SSN`, `/news/category/Netball`, etc.). Categories appear both as page facets and as inline article kickers. **[OBSERVED]**
- **Video is a first-class content type** with its own index and detail pages, and items carry duration and category. **[OBSERVED]**
- **Competition hubs are curated landing pages**, not generated from the competition record: a hub mixes promotions, latest news for that competition, and fixture CTAs. **[OBSERVED]** This is editorial scaffolding around structured data.
- **Player pages exist at scale but were not enumerable in detail** through text extraction; fields visible on a sampled page include position, height, club and goals. **[OBSERVED — partial]**
- **No cross-entity search** (no unified search across players, teams, competitions and news) was observed. Discovery relies on hierarchical browsing. **[OBSERVED absence]**

---

## 7. Where netball's model does **not** transfer to handball

The reference platform encodes netball's rules. Handball differs in ways that invalidate direct copying:

| Dimension | Netball (observed) | Handball (domain reality) | Architectural consequence |
|---|---|---|---|
| Scoring granularity | Goal attributed to a shooter (GS/GA) | Goals from open play, 7 m throws, fast breaks, plus **saves**, **2-minute suspensions**, disqualifications | A generic "score event" model is insufficient; events need type, player, and sanction linkage |
| Discipline | Rare; not central | 2-minute suspensions accumulate to disqualification; red cards; suspension carry-over across matches; match reports | Discipline is a **first-class subsystem**, not a match attribute |
| Player count / positions | 7 on court, fixed positional bibs | 7 on court, positions are tactical roles; substitutions are **rolling, unlimited, on the fly** | Roster and interchange model differs; no fixed-bib constraint |
| Match timing | 4 × 15 min quarters | 2 × 30 min halves (adult); shorter for youth; technical timeouts; shot clock | Rule parameters must be **configuration per competition/age group** |
| Officials | Umpires (2), scorer, timekeeper | **Referee pair**, delegate, timekeeper, scorekeeper; observer/assessor roles | Officials are assigned in **pairs/crews**, with appointments and reports |
| Competition shape | Domestic, home & away, tournament | League (home/away, double round robin), national championship (group + knockout), cup (single-venue tournament), **beach handball** variant | Format engine must support more shapes, including multi-venue short tournaments |
| Hierarchy | National → state → association → club | National → **region** → club (with district/council layers unresolved) — see Q-02 | Hierarchy must be configurable, not hardcoded to two levels |
| Registration scale | Hundreds of thousands nationally | Smaller, but with **manual and paper-based** processes today | Offline-first and low-bandwidth design matter more than throughput |

Netball's platform also assumes reliable connectivity, per-participant payment of fees, and a mature club administrator population. None of those can be assumed for TAHA at launch **[ASSUMPTION]**.

---

## 8. Accessibility and performance observations

**Observed:** server-rendered pages with a 15-minute CDN TTL; Drupal page cache; Cloudflare + Fastly in front; aggregated CSS/JS; images from a managed file system; a public browser-support banner naming Chrome, Firefox, Edge and Safari.

**Not verified:** WCAG conformance, contrast, keyboard behaviour, Core Web Vitals, mobile layout at specific widths. No audit was run. Also unverified: whether the fixture and match-centre widgets degrade gracefully when `api.netball.com.au` is slow — but the client-side data attribute makes that a genuine risk worth designing against.

**For TAHA:** a CDN with aggressive caching, server rendering, and a hard budget on JavaScript are the transferable practices. The reference site's media weight is not transferable to a Tanzanian mobile audience.

---

## 9. Findings register

| ID | Finding | Label |
|---|---|---|
| N1 | Public presentation and sporting operations are separate systems, joined by a public read API | **[OBSERVED]** |
| N2 | Registration, competitions, scoring and ladders are delegated to a commercial platform, not built in-house | **[OBSERVED]** |
| N3 | Athletes are modelled as durable, person-centric records with their own URLs | **[OBSERVED]** |
| N4 | Fixtures are addressed by competition group + season ID | **[OBSERVED]** |
| N5 | Visibility governs publication at the API layer, not just the UI | **[OBSERVED]** |
| N6 | Affiliation is enforced through named role assignments, including child safety and complaints roles | **[OBSERVED]** |
| N7 | Transfers require three-party approval with an auto-approve timeout | **[OBSERVED]** |
| N8 | Finals eligibility is a configurable minimum-games rule | **[OBSERVED]** |
| N9 | Ladders support configurable points, up to five tie-break fields, and a ladder start round | **[OBSERVED]** |
| N10 | Scoring is designed to work offline and be finalised with a PIN | **[OBSERVED]** |
| N11 | Content platform is Drupal on a managed PaaS behind two CDNs | **[OBSERVED]** |
| N12 | The national body reuses one theme across club and national sites (multi-site model) | **[INFERRED]** |
| N13 | There is no unified cross-entity search | **[OBSERVED absence]** |
| N14 | Editorial hubs sit on top of structured competition data rather than replacing it | **[INFERRED]** |
| N15 | Netball-specific stat and discipline models cannot be reused for handball | **[INFERRED]** |

---

## 10. Recommendations carried forward to TAHA

| # | Recommendation | Rationale |
|---|---|---|
| N-R1 | Separate **presentation domain** from **sporting operations domain** in code, even if deployed as one application | The reference splits them at the vendor boundary and pays an integration tax; we can get the separation without the tax |
| N-R2 | Publish a **versioned public read API** from day one, and build the public site on it | Guarantees the website cannot diverge from the system of record, and enables future apps and media partners |
| N-R3 | Make **publication/visibility a record attribute** enforced server-side | Proven pattern for clubs with incomplete or sensitive data |
| N-R4 | Model **persons separately from registrations and roster entries** | Athletes move clubs, regions and seasons; their history must survive |
| N-R5 | Implement a **configurable competition format engine** (league, group+knockout, cup, beach) | Netball needed three competition types; handball needs more |
| N-R6 | Treat **discipline, officials and match reports** as core, not optional | They are absent from netball's public model because netball's rules rarely need them; handball's always do |
| N-R7 | Support **offline scoring and late sync** explicitly | Documented as necessary in Australia; more so in Tanzania |
| N-R8 | Enforce **role-based compliance** (child safety officer, complaints officer, first aider) in the affiliation workflow | Directly transferable governance mechanism |
| N-R9 | Do **not** adopt a per-competition paid registration model as the only path | TAHA needs free, low-friction registration alongside paid competition entry |

---

## Appendix B — Corrections and residual uncertainty after review

This appendix exists so that a reader can see exactly what changed and what remains unknown, without re-reading the report.

| Item | First issue | Now |
|---|---|---|
| API claim | "the front end consumes a public API", supported by an attribute and a failed root request | Verified at code and response level, then **narrowed**: real, versioned, unauthenticated, **undocumented**, same-origin, no CORS grant. Not a public API in the PlayHQ sense (§3.4) |
| Attribute count | "five times" on the homepage | Once on the homepage; the earlier count was from a fixture view |
| Hosting | "Platform.sh + Cloudflare + Fastly" | Confirmed as Platform.sh behind Cloudflare, with a Varnish/Fastly cache tier in front (`via: 1.1 varnish`, `x-served-by: cache-bfi-…`). The precise CDN topology is still only partly observable |
| Rendering | described as "hybrid" without evidence | Confirmed: Drupal page cache HIT on the body; React widgets fetch from the API (§3.4) |
| Club-site relationship | not noted | The club site consumes the same national API (§doc 01 Appendix A) |

**What remains unknown, and is not guessed at anywhere in this documentation:** the API's endpoint catalogue beyond the two paths observed, its data store, its authentication model for write operations, whether it is fed by PlayHQ or by internal systems, its versioning or deprecation policy, and its availability characteristics. None of these is needed to make TAHA's decisions, which is why they are left as questions rather than pursued.
