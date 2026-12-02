# Rendering Architecture — Technology and Operational Trade-offs

**Purpose:** answer point 6 (second half) of the review. ADR-011 proposed "one application, two route groups with different rendering". That is a *shape*, not a technology choice, and it was written before the operational costs were examined. This document sets out the real options, what each costs to run, and what would have to be true for each to be correct.

**Outcome: no framework is selected here.** The document deliberately ends with a decision procedure and the evidence required, not a preference. Committing to Next.js (or Astro, or Laravel) before Q-18 is answered would be exactly the failure the review warns against — an assumption becoming a technical commitment.

| Label | Meaning |
|---|---|
| **[OBSERVED]** | Measured or published evidence. |
| **[INFERRED]** | Reasoned conclusion about operation. |
| **[RECOMMENDED]** | Proposal requiring approval. |
| **[UNRESOLVED]** | Requires information we do not have. |

---

## 1. Separate the three questions that "SSR vs CSR" conflates

| Question | Options | What it actually costs |
|---|---|---|
| **Where is HTML produced?** | At build time (static) · per request on a server (SSR) · in the browser (CSR) | Static is cheapest to serve, SSR needs a running process, CSR needs nothing but ships more code |
| **Where is data fetched?** | At build · on the server at request time · in the browser after load | Server-side fetches are cacheable and invisible to the user; browser fetches add a round trip and a loading state |
| **What JavaScript runs in the browser?** | None · tiny islands · a full application | Every kilobyte is paid for by the user's data bundle and their phone's battery |

The prototype answers all three the expensive way: HTML in the browser, data embedded in the page, a full router in JavaScript, hash-based URLs (doc 14 §2). For a concept that is correct — there is no server to run and it opens from a file. For production it fails on crawlability, shareability and data cost.

---

## 2. The options, with their actual operating consequences

### 2.1 Option A — Server-rendered pages from a server-side framework

Laravel, Django, Rails, Phoenix, ASP.NET MVC, or a templating layer with htmx.

| Property | Reality |
|---|---|
| What it is | HTML produced by the server on each request from templates; small amounts of JS for interactivity |
| Strengths | Simplest mental model; one deployable; excellent for forms, permissions and admin screens; mature auth and authorisation libraries; cheap hosting; easy to hire for in East Africa |
| Weaknesses | Rich interaction (a live scoring screen, a drag-and-drop scheduler) needs hand-written JS; front-end developer experience is poorer; the design system is less componentised |
| Operational cost | One process + one database. No separate build pipeline for the front end. |
| Best fit here | The **management platform**, which is forms, tables and permissions |

### 2.2 Option B — React/Vue meta-framework with SSR (Next.js App Router, SvelteKit, Nuxt, React Router 7)

| Property | Reality |
|---|---|
| What it is | Components rendered on the server, hydrated in the browser; per-route caching strategies |
| Strengths | Strong component model; excellent public-site performance *when used as designed*; one language across public and admin; large ecosystem |
| Weaknesses | A Node (or edge) runtime in production; frequent framework releases with breaking changes; the boundary between server and client components is a genuine skill; misconfiguration silently ships large client bundles; hosting is more expensive than static files |
| Operational cost | Build pipeline, Node runtime, cache tier, and a framework upgrade every ~12 months |
| Observed warning | **netball.com.au ships a 2.06 MB JavaScript aggregate in its footer alone** for a public content site. That is the failure mode of this option used carelessly. |

### 2.3 Option C — Astro (or similar MPA-first, islands architecture)

| Property | Reality |
|---|---|
| What it is | Each page is server-rendered or pre-rendered; interactivity is added per component ("islands") |
| Strengths | The public site ships almost no JavaScript; excellent Core Web Vitals by default; can use React/Vue/Svelte components where interactivity is needed; static output can be served from object storage + CDN |
| Weaknesses | Smaller ecosystem than Next.js; a second mental model (islands) alongside the admin app; less familiar to many developers |
| Operational cost | Lowest of the three for the public site: often **zero server process** — build, upload to object storage, serve via CDN |
| Best fit here | The **public platform**, if the public site must be cheap and fast on mobile data |

### 2.4 Option D — Pure SPA (Vite + React/Vue) with a separate API

| Property | Reality |
|---|---|
| What it is | One HTML shell; all rendering in the browser |
| Strengths | Simplest front-end development; ideal for authenticated, dense, app-like screens; no server rendering to reason about |
| Weaknesses | No crawlable HTML, no per-page social preview without extra work, slow first paint on poor networks, an empty page if JS fails |
| Operational cost | Static hosting (cheap) + the API. But the public site then depends entirely on the API being fast and the user's bundle being downloaded. |
| Best fit here | The **management platform**, and only there |

### 2.5 Option E — Hybrid: static/SSR public + SPA admin

**[RECOMMENDED as the working hypothesis, not as a decision]** Option C or B for `(public)`, Option D (or A's server-rendered screens) for `(admin)`. This is what ADR-011 meant, and §4 explains why it might still be one codebase rather than two.

---

## 3. Trade-off matrix against TAHA's actual constraints

Scores: ● strong, ◐ acceptable, ○ weak.

| Criterion (weight) | A: server-templated | B: SSR meta-framework | C: Astro + islands | D: SPA |
|---|---|---|---|---|
| Public page speed on low-end Android (high) | ● | ◐ (bundle discipline required) | ● | ○ |
| User data cost (high — prepaid mobile data) | ● | ◐ | ● | ○ |
| SEO and shareable URLs (high) | ● | ● | ● | ○ (needs prerender work) |
| Admin screen richness (high) | ◐ | ● | ◐ | ● |
| Hosting cost at low volume (high) | ● | ○ (Node runtime) | ● (static) | ● |
| Operational simplicity (medium) | ● | ○ | ◐ | ◐ |
| Team skills and hiring in Tanzania (high) | ● (PHP/Python widely available) | ◐ | ○ | ● |
| Upgrade burden (medium) | ● | ○ | ◐ | ◐ |
| Offline scoring client (medium) | ○ | ● | ◐ | ● |
| One design system, one type model (medium) | ◐ | ● | ● | ● |
| **Honest summary** | Best for admin, weak for rich UI | Best all-round, most expensive to run | Best for public, weakest ecosystem | Best for app UI, worst for public |

### 3.1 What the weights mean

For TAHA the two highest-weight criteria are **data cost and page speed on cheap phones**, and **who will maintain this**. They point in the same direction for the public site (server-rendered, minimal JS) and in a different direction for the admin (rich client app). They say nothing at all about which framework brand is correct — that depends on the team, which is Q-18.

---

## 4. Should it be one application or two?

ADR-011's "one application, two route groups" is a reasonable default and a real trade-off.

| | **One deployable, two route groups** | **Two deployables sharing packages** |
|---|---|---|
| Shared design system and types | Trivial | Requires a monorepo and versioned packages |
| Deployment | One pipeline | Two pipelines, two failure domains |
| Isolation of public and admin | Logical only — a public bug can affect admin availability | Physical |
| Authentication boundary | Careful middleware inside one app | Naturally separated |
| Cost | One runtime | One runtime + one static host (option C) |
| Public-site caching | Must be configured inside the framework | Can be a pure CDN with no origin for static pages |

**[RECOMMENDED]** Choose **one deployable** if Option A or B is used for both surfaces, and **two** if the public site is statically generated (Option C) — because a static public site that still needs a Node origin is paying for both. Record the decision only when the framework is chosen; ADR-011 stays Proposed and is amended, not accepted, at that point.

---

## 5. The rendering strategy that follows from the content model

Regardless of framework, the strategy per page type is determined by the content, not by fashion.

| Page type | Rendering | Cache | Why |
|---|---|---|---|
| Home, static pages, governance documents | Static at build, rebuild on publish | CDN, long | Changes a few times a week |
| News index and article | Static, rebuilt on publish | CDN, long, purge on publish | Editorial, high read volume |
| Competition hub, fixtures, table | Server-rendered with short cache (60–300 s) or ISR | CDN, short, purge on result approval | Changes on match days |
| Match detail | Server-rendered, revalidated on publish | CDN, short | Must be linkable and previewable; changes at final whistle |
| Player, club profile | Server-rendered, revalidated on change | CDN, medium | Stable, frequently linked |
| Search results | Server-rendered, never cached publicly | None | Query-dependent |
| Admin screens | Client-rendered in an authenticated shell | None | Personal, dense, stateful |
| Scoring screen | Client-rendered, offline-capable (doc 17) | Own local store | Must work without a network |

**[RECOMMENDED]** The unit of invalidation is a **publish event** (result approved, article published, roster changed), not a timer. This is why the outbox in ADR-009 exists: publication is the event that purges caches, not a cron.

---

## 6. What this costs to run — the part that decides the choice

| Item | Option A | Option B | Option C | Option D |
|---|---|---|---|---|
| Application server | 1 small instance | 1 small instance + cache | **0** for static; 1 for dynamic routes | 0 (static) + API instance |
| Build pipeline | Optional | Required | Required | Required |
| Deploy artefact | App + assets | App + assets + build output | Static files + functions | Static assets |
| Typical monthly floor at TAHA scale | Lowest | Highest | Low | Low |
| Failure mode when traffic spikes | Queue/slow | Cold starts, memory | CDN absorbs it | CDN absorbs the shell, API is the bottleneck |

**[INFERRED]** At TAHA's likely traffic — thousands of users, spikes at full time — every option is affordable. **Cost is not the deciding factor at this scale; maintenance capacity is.** That inverts the usual advice and should be stated plainly to the board: the cheapest architecture to *buy* is not the cheapest to *keep running for five years*.

---

## 7. Decision procedure **[RECOMMENDED]**

Framework selection happens after, not before, three inputs exist:

1. **Q-18 answered** — who builds and maintains this, with what skills, for how long. This is decisive and currently unknown.
2. **A one-day spike** — the same two pages (a fixtures list and a match detail) built in the two leading candidates, measured for JS shipped, build time and developer friction by the actual team.
3. **A hosting decision** (doc 10) — because a Node runtime requirement and a static CDN requirement imply different providers and different monthly costs.

Until then the following is recorded as the **working hypothesis**, explicitly not an ADR:

> Public platform: server-rendered HTML with minimal client JavaScript (Option C or B), served from a CDN with publish-driven invalidation. Management platform: client-rendered SPA or server-templated screens depending on team skills (Option D or A). One API shared by both. Offline scoring as a client module (doc 17).

**What would change this hypothesis:**

| If… | Then… |
|---|---|
| The team is strongest in PHP or Python | Prefer Option A throughout; accept less rich admin UI; the public site is still fast |
| The team is a React team and will remain one | Option B throughout, with an enforced JS budget in CI (a hard 120 KB per public route) |
| There is no budget for a Node runtime | Option C for public + static hosting; the admin must then be Option A or D |
| The public site must support interactive live scores at scale | Reconsider a small realtime channel; do not make the whole site a SPA for one screen |
| A CMS is mandated by TAHA | Re-open ADR-011: headless CMS for editorial + platform for sporting data, two content stores, with the duplication cost made explicit |

---

## 8. Rejected framings

Recorded so they are not revisited:

- **"SSR is more secure."** Unrelated. Security comes from the permission and validation design (doc 16), not the rendering mode.
- **"We need a SPA because the admin is interactive."** True of the admin, irrelevant to the public site. Conflating them is what produces a public site that ships a megabyte of JavaScript to show a fixture list.
- **"Static is not dynamic enough."** Static pages plus publish-driven rebuild cover every non-personalised page here. Personalisation is limited to "my club", which is an authenticated route.
- **"Use a page builder."** It would recreate the failure this project exists to avoid: a page-shaped CMS alongside a sporting data model, with two sources of truth (doc 03 §3.3).
