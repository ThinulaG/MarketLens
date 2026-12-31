# Product brief

**Status:** Proposed · **Authoritative for:** vision, scope, requirements, milestones and release gates · **Last reviewed:** 2026-12-31

The pilot scope on this page comes from the owner's working brief. Numeric targets are proposals until the owner approves them in [ML-001](../planning/implementation-plan.md#ml-001).

## Vision

MarketLens helps buyers in Sri Lanka find comparable offers for the same product, see when each price was last checked, and understand how it has changed. The long-term goal is search across many categories and many Sri Lankan sellers.

The first release is deliberately narrow: printer consumables → original ink bottles → Epson, Canon and HP. It must stay small enough for one person to check every match by hand. If matching cannot be trusted at this size, a wider catalogue would only hide the errors.

## Who it is for

| Buyer | Situation | What they need |
| --- | --- | --- |
| Home or student printer owner | Knows the code on the empty bottle, buys one or two at a time | The same bottle at different sellers, with the total price basis clear |
| Small office or print shop | Rebuys the same colours often | Stock state, recent price movement and quick repeat lookup |
| The operator (the owner) | Runs the pilot alone | A short review queue, clear failures and a full audit trail |

## Scope of the first release

**Included:** single bottles, advertised by the seller as original manufacturer products, from Epson, Canon and HP, priced in LKR.

**Excluded from the comparison catalogue:** compatible or third-party ink, refills, remanufactured items, bundles, multipacks, cartridges, toner, printers and general electronics.

**Held for review:** anything whose identity or originality claim is unclear. A held item is never shown publicly.

Three rules apply everywhere:

1. Originality is a **seller claim**. MarketLens repeats it with attribution and never suggests that it has authenticated a product.
2. A **seller** (who sells) and a **source** (where the offer was observed) are different things, even when one shop is both.
3. Prices are in LKR. Timestamps are stored in UTC and displayed in Asia/Colombo (UTC+05:30).

### Non-goals for the MVP

Accounts, alerts, recommendations, broad analytics dashboards, machine learning, distributed infrastructure, adaptive crawling, checkout, reviews, seller ratings, printer-to-ink compatibility lookup, and independent verification of originality. Each can be moved forward only when evidence justifies it; see [future upgrades](../planning/future-upgrades.md).

## Milestones and what proves them

The numbers are those of the [implementation plan](../planning/implementation-plan.md). Its other milestones prepare for these two: 0 decides and verifies, 2 collects from two sources, and 4 is the public release.

### Milestone 1: one honest comparison

> A buyer searches for "HP GT52 cyan", sees a single comparable bottle variant with offers from two distinct sellers, checks stock and freshness, opens a seller link and can see a later price change. A different colour, an aftermarket bottle and a multipack never enter that comparison.

Milestone 1 runs on fictional fixtures. It does not depend on any store's permission.

### Milestone 3: a repeatable, auditable pilot

> Three permitted sources are checked daily for 14 consecutive days. Every public match has been confirmed by a person, every price on screen can be traced to a recorded observation, and every failed check is visible to the operator and never presented as a price or stock change.

### Three gates, kept separate

| Gate | Question it answers | Acceptance criteria |
| --- | --- | --- |
| **A. Fixture design validation** | Does the design work? | Acceptance tests AT-01 to AT-10 in the [quality guide](../engineering/quality.md#acceptance-tests) pass offline. The labelled evaluation set has zero wrong automatic matches. No network access is needed. |
| **B. Live source onboarding** (once per source) | May we, and can we, observe this source? | A dated access record shows that the source's terms allow collection or say nothing about it, or that the seller gave written permission. Robots guidance allows the pages needed. The adapter passes against saved samples. A supervised dry run stays within the request budget. Every discovered listing has a decision or is on hold, and every page that could not be read is listed and settled or dismissed with a reason. The seller's identity is recorded. Nothing is published yet. |
| **C. Public release** | Is it honest and operable? | Milestone 3 is complete. **No known wrong match and no unconfirmed match is public. No exception can waive this.** At least two sources are approved for publication. At least 5 variants have eligible offers from two distinct sellers. A restore has been rehearsed. The removal-request route works. Security and accessibility checks pass. |

The "at least 5 variants" threshold is a proposal. It is one third of the 15 overlapping products reported in the [earlier research](../research/source-feasibility.md#prior-evidence), which leaves room for that figure to be optimistic. If fewer than five remain, the owner decides whether to replace a source or stop.

### If overlap disappears

A variant with one eligible seller is still useful, but it is not a comparison. The page then says "Only one seller currently has an eligible offer", shows no "lowest" badge and shows no price range. The rules for zero, one and several sellers are in [prices](../analytics/prices.md#zero-one-and-several-sellers).

## User stories

| ID | Story | Accepted when |
| --- | --- | --- |
| US-01 | As a buyer, I search by brand, code and colour so that I reach the exact bottle. | "HP GT52 cyan", "gt-52 cyan" and "GT52 CYAN hp" all return the same single variant. |
| US-02 | As a buyer, I compare sellers for one bottle. | Each offer shows price, price basis, stock, last observation time, the seller's originality claim and delivery uncertainty. |
| US-03 | As a buyer, I can tell how current a price is. | Fresh, stale and expired offers are labelled in words. Stale offers cannot be "lowest". |
| US-04 | As a buyer, I can see how a price changed. | The history shows each change with its date, and shows periods with no successful check as gaps. |
| US-05 | As a buyer, I understand what is left out. | Pages explain that compatible ink, refills and multipacks are excluded and that coverage is limited to named sources. |
| US-06 | As the operator, I decide unclear listings. | Each queue item shows raw claims, normalized fields, the blocking reason and one-step decisions. |
| US-07 | As the operator, I correct a wrong match. | The offer moves, its price history moves with it, and the earlier decision stays on record. |
| US-08 | As the operator, I know when collection breaks. | A failed or missed run alerts me within the target in NFR-05. |
| US-09 | As a seller, I can ask to be removed or corrected. | A published contact route exists, and publication can be turned off in one action. |

## Main journeys

**Buyer.** Search "HP GT52 cyan" → one grouped result → variant page → compare two sellers → read stock and observation time → open the seller's page → return later and see the price change.

**Operator.** Open the review queue → read the reason → compare raw claims with the candidate variant → confirm, reassign, exclude or hold → the public page updates.

## Functional requirements

| ID | Requirement | Detail lives in |
| --- | --- | --- |
| FR-01 | Ingest listings from approved sources or fixtures through one adapter contract. | [Ingestion](../data-pipeline/ingestion.md) |
| FR-02 | Preserve raw seller claims separately from normalized attributes. | [Schema](../database/schema.md) |
| FR-03 | Match listings to variants with deterministic rules. Conflicts block automatic matching. | [Matching](../data-pipeline/matching.md) |
| FR-04 | Require human confirmation before any matched listing is public. | [Matching](../data-pipeline/matching.md#human-confirmation) |
| FR-05 | Search by brand, family code, manufacturer part number, colour and volume. | [API](../backend/api.md#search-behaviour) |
| FR-06 | Compare visible offers for one variant and mark the lowest only when eligible. | [Prices](../analytics/prices.md) |
| FR-07 | Store the first observed price and each later change, never a daily duplicate. | [Prices](../analytics/prices.md#worked-trace) |
| FR-08 | Track attempted check, successful observation, last time a price was seen, last price change and next scheduled check separately. | [Schema](../database/schema.md#listings) |
| FR-09 | Show source attribution and link to the seller's own page. | [Frontend](../frontend/design.md) |
| FR-10 | Provide private review, correction and source-control operations. | [API](../backend/api.md#internal-endpoints) |
| FR-11 | Stop publishing a source or listing in one action. | [Ingestion](../data-pipeline/ingestion.md#removal-requests) |

## Non-functional requirements

All targets are **Proposed** design objectives. None has been measured.

| ID | Objective | Measured by |
| --- | --- | --- |
| NFR-01 | Search and variant pages: p95 ≤ 300 ms at the server, including the API call and rendering, with pilot data at 5 requests per second. | Load check in ML-053 |
| NFR-02 | Largest Contentful Paint ≤ 2.5 s on a simulated mid-range phone over 4G. | Lab run in ML-053 |
| NFR-03 | Freshness: ≥ 95% of active, non-excluded listings from approved sources successfully observed within the previous 36 hours. Sampled hourly over 14 days; the denominator is all active, non-excluded listings on sources whose access is approved. | Pilot run, ML-044 |
| NFR-04 | Matching: zero known wrong matches in public. Every public match confirmed by a person. This one is a rule, not a target, and cannot be waived. | Audit in ML-044 |
| NFR-05 | Failure detection: the operator is alerted within 2 hours of a job's final failed attempt, and within 26 hours of the last completed run if the scheduler itself stops. | Failure drills in ML-032 |
| NFR-06 | Recovery: lose at most 24 hours of data (RPO) and restore within 4 hours (RTO). | Restore drill in ML-035 |
| NFR-07 | Availability: 99% per month, which allows about 7.3 hours of downtime. One server is acceptable at this target. | External uptime check |
| NFR-08 | Accessibility: WCAG 2.2 level AA for public pages. | ML-050 |
| NFR-09 | Politeness: one request at a time per source, at least 5 seconds apart, and at most 200 requests per source per day, or the source's own limit if stricter. | Job counters |

## Measures of success for the pilot

- Every public price can be traced to a recorded observation (sampled audit, count reported).
- Number of variants with two or more eligible sellers, reported beside the total number of active variants.
- Operator time spent on review each week, recorded by hand during the 14-day run. This decides whether the next category is affordable.

MarketLens should never describe these counts as market-wide. The accurate wording is "among the sources MarketLens checks".
