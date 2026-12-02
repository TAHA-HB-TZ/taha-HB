# Infrastructure and Deployment Architecture

**Status:** Proposal. No infrastructure has been provisioned.

---

## 1. Constraints that drive the design

| Constraint | Consequence |
|---|---|
| Tanzanian audience on mobile data, often 3G-class **[ASSUMPTION]** | Aggressive CDN caching, small payloads, image resizing at the edge |
| Venues with unreliable power and connectivity | Offline-capable scoring, queued sync, tolerant of long gaps |
| Small operations team | Managed services over self-hosted infrastructure; few moving parts |
| Data-protection regime with cross-border transfer controls | Hosting region is a decision, not a default (see §7) |
| Seasonal traffic (competition peaks, cup weekends) | Scale on demand without permanent over-provisioning |
| Limited budget | One database, one app service, one worker, one bucket to start |
| National scale, not continental | Vertical scaling and read replicas are sufficient for years |

---

## 2. Environment topology

```
┌───────────┐   ┌───────────┐   ┌───────────┐   ┌────────────┐
│   local   │   │    CI     │   │  staging  │   │ production │
├───────────┤   ├───────────┤   ├───────────┤   ├────────────┤
│ app+db    │   │ ephemeral │   │ full stack│   │ full stack │
│ seeded    │   │ db per run│   │ anonymised│   │ real data  │
│ fake      │   │ fake      │   │ copy      │   │            │
│ services  │   │ services  │   │ sandbox   │   │ live       │
└───────────┘   └───────────┘   └───────────┘   └────────────┘
```

Plus a **demo/training environment** with synthetic data for club administrator training and for TAHA workshops. Training on production data is prohibited.

### 2.1 Environment rules

| Rule | Reason |
|---|---|
| Production data never flows into local or CI | Data protection |
| Staging receives an anonymised copy on a schedule | Realistic testing without exposure |
| Payment and SMS providers are sandboxed outside production | Avoid real charges and messages |
| Secrets are per environment and never shared | Containment |
| Feature flags gate incomplete work | Safe continuous deployment |
| Every environment has its own domain and search-engine `noindex` | Prevent indexing of non-production |

---

## 3. Production topology

```
                       ┌──────────────────┐
   DNS (TAHA domain) → │  CDN / WAF       │  TLS, caching, rate limiting,
                       │  (edge)          │  bot protection, image resizing
                       └────────┬─────────┘
                                │
                    ┌───────────▼────────────┐
                    │  Web application        │  2+ instances, autoscaled
                    │  (container)            │  stateless, no local disk
                    └───┬────────────┬───────┘
                        │            │
          ┌─────────────▼──┐   ┌─────▼──────────────┐
          │ PostgreSQL     │   │ Object storage     │
          │ managed,       │   │ S3-compatible      │
          │ PITR backups,  │   │ public + private   │
          │ read replica   │   │ buckets            │
          └─────────────┬──┘   └────────────────────┘
                        │
          ┌─────────────▼──┐   ┌────────────────────┐
          │ Worker process │   │ Cache / rate-limit │
          │ (jobs, outbox) │   │ store (optional)   │
          └────────────────┘   └────────────────────┘
                        │
          ┌─────────────▼──────────────────────────────┐
          │ External services                          │
          │ payments · SMS · email · error tracking    │
          └────────────────────────────────────────────┘
```

### 3.1 Component choices **[RECOMMENDED]**

| Layer | Recommendation | Alternatives considered |
|---|---|---|
| Edge/CDN | Cloudflare (or equivalent with free tier and African PoPs) | Fastly, CloudFront |
| App hosting | Managed container platform (Fly.io / Render / AWS ECS) with 2 instances in one region | Kubernetes (rejected: ops burden), serverless functions (rejected: cold starts, offline scoring) |
| Database | Managed PostgreSQL with PITR, one primary + one read replica when needed | Self-managed (rejected), MySQL (rejected: weaker JSON/analytics), NoSQL (rejected: relational domain) |
| Object storage | S3-compatible bucket, public read prefix + private prefix | Database blobs (rejected) |
| Cache | PostgreSQL materialised views + HTTP CDN caching; add Redis only when measured | Redis from day one (deferred) |
| Queue | Database-backed outbox table drained by the worker | Broker (deferred until job volume justifies) |
| Search | PostgreSQL full-text + trigram | Elasticsearch/Meilisearch (deferred) |
| Email | Transactional email provider with API | SMTP relay |
| SMS | Local aggregator with an HTTP API **[ASSUMPTION — vendor TBD]** | — |
| Payments | Mobile-money aggregator + card gateway behind one adapter **[TBD]** | — |
| Error tracking | Hosted error tracker with release tagging | Self-hosted (deferred) |
| Metrics/logs | Managed observability with retention limit | Self-hosted stack (deferred) |

Every choice above is a **recommendation with an exit path**: the app talks to interfaces, not vendors.

---

## 4. Deployment model

| Aspect | Approach |
|---|---|
| Artefact | Immutable container image built once in CI, promoted between environments |
| Database migrations | Separate job, forward-only, executed before the new image receives traffic; backup taken first |
| Zero-downtime | Expand/contract migration pattern; two instances minimum behind the edge |
| Rollback | Redeploy previous image; migrations are written to be backward-compatible for one release |
| Configuration | Environment variables and secrets from the platform's secret store; none in the image |
| Static assets | Hashed filenames, immutable caching, served from the edge |
| Worker | Deployed from the same image with a different entry command |
| Cron | Platform scheduler invoking worker tasks; no long-running loop without health checks |

### 4.1 Release flow

```
PR merged → CI builds image + runs tests → deploy to staging → smoke tests
   → manual approval (first releases) → deploy to production → verify
   → monitor error rate and latency for 30 minutes → announce
```

---

## 5. Backup, recovery and resilience

| Concern | Approach | Target |
|---|---|---|
| Database backup | Automated daily snapshot + continuous WAL archiving | RPO ≤ 15 min |
| Restore test | Monthly restore into staging from a production snapshot | RTO ≤ 4 h |
| Object storage | Versioning enabled; lifecycle rules for old versions | RPO ≤ 24 h for deleted media |
| Configuration/secrets | Documented in a secure vault, not only in a platform UI | Recoverable |
| Match-day load | Public pages CDN-cached; scoring endpoints isolated; read-only degradation mode | Score submission succeeds |
| Offline venues | Scoring PWA queues events locally and syncs later | No data loss |
| Provider outage (SMS/email) | Queue retains messages; retry with backoff; visible failure status | No silent loss |
| Database failure | Managed failover + read replica promotion path documented | RTO ≤ 1 h |

**Single points of failure accepted in v1:** one application region, one database primary. Both are documented as accepted risks (document 12) with the upgrade path (replica in a second region) deferred until the platform carries critical live competition operations across multiple simultaneous venues.

---

## 6. Observability and operations

| Area | Minimum viable implementation |
|---|---|
| Uptime | External synthetic check on homepage, fixture page and login every minute |
| Errors | Grouped error tracking with release and route tags; alert on new issue class |
| Latency | p50/p95 per route; alert when p95 crosses the performance budget |
| Jobs | Failure count, retry count, queue age; alert on stale queue |
| Sync health | Scoring sessions that have not synced within an hour during a live match |
| Database | Connection saturation, slow query log, replication lag |
| Security | Failed-login spikes, permission-denied spikes, WAF blocks |
| Audit | Weekly review of sensitive actions (sanctions, eligibility overrides, role grants) |
| Runbooks | Match-day operations, score correction, club affiliation fix, user lockout, breach response |

---

## 7. Data residency and cross-border transfer

The PDPA restricts transfer of personal data outside Tanzania except in defined circumstances. Hosting decisions therefore affect compliance, not just latency.

| Option | Notes |
|---|---|
| Host in Tanzania | Best for compliance; limited managed-service availability; higher cost and lower reliability |
| Host in an African region (e.g. South Africa) | Reasonable balance; still a cross-border transfer requiring a documented basis |
| Host in Europe with an African edge | Best managed services; clearest cross-border exposure |

**[RECOMMENDED]** Choose the managed region that the compliance position supports, and record the transfer basis. Do not let an engineering preference silently create a legal exposure. This is **Q-15** in document 13 and requires TAHA's counsel input.

Practical mitigation regardless of region: edge caching means most public reads are served from a nearby PoP; only writes and uncached reads reach the origin.

---

## 8. Indicative cost envelope

Deliberately approximate — the point is the shape of the curve, not the numbers.

| Stage | Configuration | Relative cost |
|---|---|---|
| Development | 1 small app instance, 1 small DB, no replica | low |
| Launch | 1–2 app instances, small managed DB with PITR, CDN, storage, email/SMS credits | moderate |
| National season peak | 2–4 app instances, DB with read replica, higher SMS volume | moderate–high |
| Media growth | Storage and egress dominate; image resizing at the edge controls cost | scale with content |

**Cost drivers to watch:** image egress, SMS volume, and database size from event-level match data. All three are controllable by policy (image budgets, notification preferences, aggregation retention).

---

## 9. Infrastructure decisions deferred

| Deferred | Trigger to revisit |
|---|---|
| Kubernetes | Team needs independent deploy cadence for multiple services |
| Message broker | Job volume or cross-service events exceed the outbox comfortably |
| Redis | Measured cache pressure or rate-limiting needs |
| Dedicated search engine | Search relevance complaints or >100k documents |
| Multi-region | Live multi-venue national operations require regional resilience |
| Native mobile app | PWA adoption plateaus and store presence becomes a requirement |
| Data warehouse | Reporting queries begin to affect transactional latency |
