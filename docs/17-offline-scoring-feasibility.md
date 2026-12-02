# Offline Scoring — Feasibility, Conflicts and Finalisation

**Purpose:** answer point 6 (first half) of the review. ADR-010 proposed offline-first scoring. This document tests whether that is engineering that can actually be delivered, what breaks, and under which conditions the proposal should be withdrawn.

**Status of ADR-010 after this analysis:** remains **Proposed**, now with explicit conditions and a validation plan. It is not promoted on the strength of this document alone.

| Label | Meaning |
|---|---|
| **[OBSERVED]** | Public evidence (vendor documentation, published behaviour, the prototype). |
| **[INFERRED]** | Reasoned conclusion about behaviour under failure. |
| **[RECOMMENDED]** | Proposal requiring approval. |
| **[ASSUMPTION]** | Needed to proceed. |
| **[UNRESOLVED]** | Requires a field trial or a TAHA decision. |

---

## 1. Why offline is even on the table

**[ASSUMPTION A-08]** Venues frequently lack reliable connectivity and power. This is the assumption that justifies the entire offline design, and it is currently unvalidated. If it is wrong, most of this document is unnecessary complexity.

**What the references actually establish [OBSERVED]**:

- PlayHQ documents an offline-capable e-scoring product and a separate *Live Scoreboard Integration* API, and its public API exposes live game summaries. The existence of a dedicated live-scoring integration indicates that score capture is treated as its own problem, distinct from the fixture/ladder API.
- PlayHQ's public API documentation covers game summaries *including participant line-up information and statistics*, i.e. the output of scoring is a structured record, not a number.
- Nothing in either reference site demonstrates how they resolve a scoring conflict. The vendor documentation describes capability, not failure semantics.

**[INFERRED]** Therefore: offline capture is a known-solvable problem in this domain, but the *hard* part — reconciliation — is not visible in public evidence and must be designed here rather than copied.

### 1.1 Where offline should apply, and where it should not

| Workflow | Offline? | Reason |
|---|---|---|
| Match scoring and event capture | **Yes** | The venue is the one place with no fallback |
| Result submission / verification | **Partial** | Submission can queue; verification needs the referee's confirmation, which may be on the same device |
| Registration, transfers, competition setup | **No** | These are office tasks; a queued conflict here is a data-quality risk with no time pressure |
| Public browsing | **No** (cache only) | Read-only staleness is acceptable, write-offline is meaningless |
| Safeguarding intake | **No** | Must reach a human promptly; offline would delay a child-safety report |

**[RECOMMENDED]** Keep ADR-010 narrowly about match scoring. An "offline app" ambition would multiply the surface area for no operational gain.

---

## 2. Three architectures, honestly compared

| | **A. Online-only** | **B. Server-authoritative + durable queue** | **C. Local-first / CRDT** |
|---|---|---|---|
| Capture | Requires connectivity at capture time | Captures locally, queues idempotent batches, server decides | All replicas converge automatically; server stores result |
| Conflict handling | None (no concurrent state) | Explicit: server rejects or merges, client reconciles | Implicit by data type; ordering not meaningful for counters |
| Fit to handball | Fails the venue assumption | Good — the authoritative record stays single | Poor fit — see §2.1 |
| Engineering cost | Low | Medium | High |
| Failure visibility | Total outage | Degraded but usable | Degraded but usable |
| Risk | Lost match | Lost *or duplicated* events if idempotency is wrong | Silent divergence; very hard to debug in the field |

### 2.1 Why not CRDTs **[RECOMMENDED]**

A match is not a set of independently mergeable facts. It is a **totally ordered narrative** with a running score, sanctions that accumulate against a person, and a clock that stops. Two devices that each record "goal at 12:31" cannot be merged by a set-union rule: the score sequence, the shooter's statistics and the suspension state all depend on *order*, and the correct order may be unknowable from timestamps alone.

CRDTs are the right tool when replicas edit independent fields (presence, counters, text). They are the wrong tool for a sequence that must be explained to a disciplinary committee.

**Decision:** server-authoritative ordering with client-side buffering (B), plus an explicit, human-adjudicated reconciliation path for genuinely concurrent edits.

---

## 3. The conflict taxonomy

Every one of these must have a defined resolution **before** the feature is built. This table is the specification of that behaviour.

| # | Conflict | Example | Resolution | Records affected |
|---|---|---|---|---|
| C-1 | Same event submitted twice | Device retried after a timeout that had actually succeeded | Reject by idempotency key (device-generated event UUID); return the stored version | Event |
| C-2 | Two devices, same event, different details | Scorer A records goal by #7, scorer B by #9 | Both accepted into a *dispute set*; match flagged `needs_reconciliation`; human chooses; loser retained as voided, not deleted | Event, statistics |
| C-3 | Two devices, same minute, different events | Timekeeper adds a suspension another device did not see | Order by (game clock, device sequence, server receipt); both kept | Event |
| C-4 | Score mismatch between devices | 28–26 vs 28–27 at full time | Block finalisation; show both event lists side by side; require referee decision recorded with reason | Match |
| C-5 | Editing after finalisation | Club disputes a scorer's attribution | Correction workflow, not mutation: new version with reason, previous retained (doc 16 §3.2) | Match, statistics, standings |
| C-6 | Clock divergence | Devices disagree on elapsed game time; clock stopped for 4 minutes | Game clock is authoritative and owned by one nominated device (the "clock master"); others derive | All events |
| C-7 | Out-of-order delivery | Events arrive shuffled after reconnection | Order by (game clock, sequence), not by arrival; server assigns final ordinal | Event |
| C-8 | Line-up differs between devices | One device has a player not on the submitted roster | Server validates against the roster at submission; ineligible participant flags the match, does not silently accept | Lineup, eligibility |
| C-9 | Event references a deleted/voided entity | Goal attributed to a corrected player | Soft-reference: events keep the id and a display snapshot; voiding an entity does not delete history | Event |
| C-10 | Same match opened on two devices, both offline, both finalise | Two full-time confirmations | First confirmation wins the *attempt*; second is rejected with the conflict view; referee confirms once | Match |

**The general rule [RECOMMENDED]:** *the server never silently chooses.* It accepts, rejects with a reason, or escalates to a human. Silent last-write-wins is the single design choice that makes offline scoring unsupportable in a dispute.

---

## 4. Multiple devices at one match — the realistic configuration

Handball officiating at a serious level already involves more than one person keeping a record: the referee pair, a delegate, a timekeeper/scorekeeper. The prototype models one score sheet with two referee names as free text (doc 14 §4.1), which understates it.

| Configuration | Devices | Authoritative for | Notes |
|---|---|---|---|
| **Single scorer** (most likely in year one) | 1 phone/tablet | Everything | Simplest; acceptable for regional competition |
| **Scorer + clock** | 2 devices | Scorer: events; clock device: game clock and period | Requires the clock-master rule (C-6) |
| **Scorer + delegate** | 2 devices | Scorer: events; delegate: verification and incidents | Delegate does not re-enter events; they confirm |
| **Two independent scorers** (finals) | 2 devices | Each records independently; reconciliation is required for any difference | Only justified where the result's integrity matters most; costs officer time |

**[RECOMMENDED]** Support 1–3 devices per match with explicit roles: `scorer`, `clock`, `delegate`. Do **not** support "two equal scorers" in year one. It doubles the reconciliation burden for a benefit TAHA has not asked for.

**[UNRESOLVED Q-34]** How many devices TAHA intends to use per match, and whether a delegate is appointed to every match (Q-26).

---

## 5. Duplicate and stray events

Three distinct problems hide behind the word "duplicate":

1. **Transport duplicates** — the same submission retried. Solved by an idempotency key: the client generates a UUID per event at capture time; the server stores `(match_id, event_uuid)` uniquely and returns the existing record on retry. This must be in place before offline capture is enabled, not after.
2. **Operator duplicates** — the same goal tapped twice by a person. Not solved by idempotency. Solved by UI: a 2-second undo affordance on the last event, and a duplicate heuristic at finalisation ("two goals by #7 within 3 seconds — confirm").
3. **Semantic duplicates** — a goal and a 7 m goal for the same throw, or a suspension recorded by two devices. Solved by the conflict view (§3 C-2), never by automatic deletion.

**[RECOMMENDED]** Report all three to the operator at finalisation, as a checklist rather than a blocking error: "3 items need attention" with the ability to accept each with a reason.

---

## 6. Recovery

Offline capture is only as good as its recovery story when the device dies.

| Failure | What survives | Required behaviour |
|---|---|---|
| App closed / phone locked | Local queue in durable storage (IndexedDB), written before the UI confirms the event | Reopen resumes the session at the last confirmed event |
| Battery dies mid-event | Last written record | No partially-written event: append is atomic |
| Browser cleared / storage evicted | Nothing on device | Server-side draft after first successful sync; warn before permitting long offline sessions |
| Device lost or replaced | Everything already synced | New device adopts the session **only** with a fresh authorisation and a single-writer lease |
| Corrupt local state | Possibly nothing | Detect on load, refuse to append, preserve what exists for diagnostics, allow a fresh session |
| Sync interrupted mid-batch | Whole batch or none | Batches idempotent and atomic per batch |
| Server rejects a batch | Local queue intact | Show the rejection reason, never drop silently |

**[RECOMMENDED] Three non-negotiables:**

1. **Write-before-confirm.** The UI must not show an event as recorded until it is durably stored locally. A scorer who sees "goal" and loses it will not trust the system again.
2. **Single-writer lease per match role.** One device holds the `scorer` lease at a time, with an expiry and an explicit takeover. Two writers on the same role is the source of C-2.
3. **Export at any time.** The device can produce a human-readable score sheet (PDF or text) that stands as the paper fallback. A federation that cannot print a result when the software fails will not adopt the software.

---

## 7. Finalisation — the protocol that makes the result trustworthy

Scoring is reversible until a result is *accepted*. The design must make the boundary explicit.

**[RECOMMENDED] Protocol:**

1. **Local close** — the scorer ends the match; totals are computed locally and shown against the event list.
2. **Reconciliation gate** — all conflicts (§3) and duplicate candidates (§5) must be resolved or explicitly accepted with a reason.
3. **Referee confirmation** — the referee pair or delegate confirms the final score and any sanctions on the same or another device. This is a *distinct actor* from the scorer where the competition requires it (doc 15 §5).
4. **Submission** — the match enters `score_submitted` and syncs. It is still not public.
5. **Approval** — a competitions officer approves (doc 15 §5.1). Only now does the result appear publicly and recompute the table.
6. **Immutability** — after approval, events are immutable; corrections create versions with a reason code.

**Offline consequence:** steps 1–4 must work with no connectivity; steps 5–6 require it. The device therefore holds a signed, self-consistent match record that can be handed over physically if the network never returns — which is why step 3 must be attestable offline (a confirmation gesture with the referee's identity and a local timestamp, itself included in the queued payload).

---

## 8. What can be validated cheaply, and what cannot

| Question | Method | Cost |
|---|---|---|
| Do venues actually lack connectivity? | Structured survey of 10 clubs plus a volunteer with a phone at 3 matches | Low — **do this first** |
| Can a scorer capture a full match on a phone? | Paper-vs-tablet trial at one competition round | Low |
| Does the queue survive real conditions? | Field trial with airplane mode deliberately enabled for a half | Low |
| Do two devices conflict in practice? | Trial with scorer + clock device only | Low |
| Is the reconciliation view usable under time pressure? | Exercise with a referee and a disputed match | Low |
| Is battery life sufficient for 2×30 minutes? | Measurement on the two lowest-spec devices in use | Low |

**[RECOMMENDED]** A **one-competition-round pilot** (perhaps six matches) answers all six. It needs no architecture decision, no infrastructure and no production data — which is exactly why it should precede, not follow, the commitment to ADR-010.

---

## 9. Conditions attached to ADR-010

ADR-010 stays **Proposed** and may only be accepted when:

1. A-08 (venue connectivity) is confirmed by the survey above, not assumed.
2. Q-34 (devices per match) and Q-26 (delegate appointment) are answered.
3. The conflict taxonomy in §3 is approved as the accepted resolution for each case — in particular that the server never silently resolves a conflict.
4. Q-30 (dispute window) is answered, because finalisation without a correction path is worse than no finalisation.
5. The paper fallback (§6, item 3) is specified, printed and accepted by the competitions committee.

**Withdrawal trigger [RECOMMENDED]:** if the survey shows that connectivity at the venues used by the pilot competition is adequate, reduce scope to *resilient online capture with local buffering* — the same client architecture minus the lease, the reconciliation view and the offline attestation. This is materially cheaper and is the right answer if the assumption was overstated.

**Cost warning [INFERRED]:** the offline path is plausibly the single most expensive feature in the roadmap relative to its user count. It should be justified by evidence from the field, not by the plausibility of the assumption.
