# Independent pre-implementation architecture review

**Date:** 2026-12-31  
**Scope:** the documentation-stage working tree, reviewed against `MarketLens-02-Review-Prompt.md`.  
**Status:** review recommendations only. No design decision, source or release is approved by this report.

## Executive verdict

| Decision | Verdict | Reason |
| --- | --- | --- |
| Start the offline milestone | **Ready after minor revisions** | The scope, modular backend, fixture-first plan and deterministic identity rules are suitable for one developer. Resolve the bounded observation and history contracts below before their implementation, and complete the owner decisions in ML-001 before starting its dependent tasks. No replacement architecture or live source is needed. |
| Launch live comparisons | **Major revisions required** | No candidate source has a completed access assessment, overlap is unverified, and no software or release evidence exists. Several history and publication contracts could mislead buyers if implemented literally. Gate B, the pilot and Gate C remain outstanding. |

“Minor revisions” describes the amount of design work needed to start offline, not the consequence of ignoring it. R-01 to R-03 address potentially wrong prices or histories. Bootstrap and fixture work can follow ML-001; do not implement the recorder against the current missing-price contract. This review is not authorization to implement tasks or accept ADRs.

The pilot is correctly limited to single bottles that sellers claim are original, from Epson, Canon and HP. There are no electronics-first implementation requirements. The distinction between product family, variant, listing, seller and source is useful rather than marketplace overengineering. Human confirmation is mandatory. Search suggestions do not decide identity. The documents consistently avoid claiming that MarketLens authenticates products.

The first concrete correction should be R-01: define a successful stock observation whose price is absent, then use the exact seven-step review fixture as an additional acceptance case. The existing worked example avoids that case by retaining a price when stock disappears.

## Evidence and limits

I read the root README, AGENTS.md, CLAUDE.md, documentation map, product brief, all three planning documents, source research, architecture, schema, matching, ingestion, prices, API, frontend, operations, quality guide and all 13 ADRs. The supplied review prompt was read directly. No existing review file or review directory was present.

The working tree initially contained a modified `README.md` and untracked `AGENTS.md`, `CLAUDE.md` and `docs/`. Those are pre-existing work, not changes made by this review. Only this review file was added. No application, migration, fixture dataset or executable test suite was present in the inspected repository files.

Checks actually performed:

- Read-only Markdown checks on the 32 existing Markdown files found **271 relative link occurrences, with no missing files or heading anchors** under the checker's GitHub-style heading rules. External links were not checked.
- The 39 task records have no missing dependency IDs or dependency cycles. The computed longest prerequisite chain is 16 tasks, matching the plan. All task boxes are empty.
- The 14 Mermaid blocks were inspected for their stated relationships. The module dependency graph is acyclic and the main state/sequence diagrams are coherent. Mermaid rendering and syntax validation with a Mermaid engine were not performed.
- Exact decimal arithmetic confirms the requested fixture statistics below. This calculation does not test the proposed pricing implementation.

No website was visited, source contacted, live product data collected, package installed, application run, commit made or push performed. External facts labelled “Verified” by the documentation are **not independently verified by this review**. In particular, manufacturer evidence, legal dates, framework support/security claims and hosting quotes must not be treated as new findings from this review. No legal conclusion is offered.

## Paper walkthrough: the eleven offers

These are the review prompt's fictional inputs, not the repository's differently priced Alpha/Beta example and not verified manufacturer specifications. Use fictional source URLs under `.example`. For this walkthrough only, assume the fixture catalogue contains the cyan 70 mL and magenta 70 mL variants, fixtures represent distinct sellers except J, matched listings have been confirmed by a person, and publication is enabled in the isolated fixture environment. Without those confirmation/publication preconditions, the public eligible set is empty.

All valid raw observations pass through the pure adapter parser; raw identity claims remain separate from normalized decision evidence. Valid amounts use exact decimals. The recorder writes listing state and history transactionally. The references for this trace are [Ingestion — Adapter contract](../data-pipeline/ingestion.md#adapter-contract), [Matching — Decision order](../data-pipeline/matching.md#decision-order), [Schema — Data dictionary](../database/schema.md#data-dictionary), [Prices — Eligibility](../analytics/prices.md#eligibility) and [API — Public endpoints](../backend/api.md#public-endpoints).

| Offer | Extraction and normalization | Identity and persistence | Price eligibility, API and visible result |
| --- | --- | --- | --- |
| A · 2,400 | HP / GT52 / cyan / 70 mL / one / seller claims original; cash, in stock | `M_FULL_ATTRIBUTES` to cyan 70 mL. Store one listing, claims, decision and initial price/stock records. Confirmation is separate. | Eligible after confirmation. Public variant endpoint returns 2,400.00, fresh/in-stock labels and seller attribution. Lowest observed price before delivery. |
| B · 2,700 | `GT-52`, `70ml`, `CYAN` normalize to the same attributes as A | Same variant, different seller and listing. The supplied confirmed alias is acceptable; the documented hyphen normalization already handles GT-52 without an alias row. | Eligible. Public endpoint returns 2,700.00. Counts as the second seller. |
| C · 1,900 | HP / GT52 / **magenta** / 70 mL / one / original claim | Matches the magenta variant, not cyan. Its listing and history remain separate. | Absent from the cyan comparison and cyan history. It can be eligible on its own variant page. This is a different product variant, not merely an ineligible cyan offer. |
| D · 850 | “Compatible replacement for” marks aftermarket; GT52 is a compatibility target | `X_AFTERMARKET`, before any identifier or attribute match. Excluded listing may be retained privately; no matched variant. | Absent from public results, offers and history. Its low price cannot enter the summary. |
| E · 6,000 | Bundle/four-colour wording establishes multiple items | `X_MULTIPACK`. Do not divide by four or infer an individual cyan offer. | Absent publicly. A bundle is outside this catalogue, not a discounted single bottle. |
| F · 1,600 | Same identity as A; price explicitly present; stock `out_of_stock` | Matches cyan 70 mL; stores an observed price and out-of-stock status separately. | Visible but ineligible: `out_of_stock`. Show “Out of stock. Last listed at LKR 1,600.00.” No badge or summary contribution. |
| G · 1,700 | Same identity; observation age is beyond the fresh limit | Match remains valid. Stored observation time does not advance merely because the page is requested. | Ineligible in all interpretations. If age is >36 h and ≤7 days, visible with `stale`; if >7 days, absent from current offers and available only in permitted history. The supplied age does not settle which visible state applies. |
| H · 1,500 | HP / GT52 / **unknown colour and volume** / one / original claim | `needs_review`; no variant assignment. Both missing facts belong in evidence. The single primary reason's precedence between `R_COLOUR_MISSING` and `R_VOLUME_MISSING` is unspecified. | Absent publicly. Neither the low price nor the family code resolves identity. |
| I · 2,000 | HP / GT52 / cyan / **100 mL** / one / original claim | Under the documented fixture catalogue, `R_VOLUME_CONFLICT`. It cannot merge into 70 mL. If a separate 100 mL variant were later supported by evidence, it would still be a separate comparison. | Held for review, absent from cyan 70 mL offers and history. No claim is made here about whether a real 100 mL product exists. |
| J · 2,400 | Same A page with a tracking parameter | Clean the URL and reuse A's stable key. Unique source key and source/URL/option constraints prevent a second listing. No new decision solely from the tracking URL. | No extra offer or seller. Even if a duplicate row escapes URL handling, seller-level summarization must still count A once. |
| K · 500 | Same identity; amount is a monthly installment | Match cyan 70 mL. Store basis `installment`, not `cash`; preserve the seller's qualification. | Visible but ineligible: `price_installment`. Explicitly label the monthly basis and “Not compared”; never display 500 as an ordinary full-payment offer. Exact installment wording is not in the frontend wording table. |

**Underlying comparable cash-price set:** A and B, representing two distinct eligible sellers.

| Quantity | Result |
| --- | ---: |
| Minimum | LKR 2,400.00 |
| Maximum | LKR 2,700.00 |
| Mean | LKR 2,550.00 |
| Median | LKR 2,550.00 |
| Spread | LKR 300.00 |
| Spread / lower price | 12.5% |

[Prices — Statistics](../analytics/prices.md#statistics) deliberately displays minimum, maximum and spread, but not mean or median. That is consistent with the requested result. The summary should report `eligible_seller_count = 2`, `comparison_state = comparison`, and `price_note = before_delivery`. Current visible offers number five if G is stale, or four if it is expired, under the stated fixture assumptions. No delivery amount is supplied, so neither offer can be called the cheapest delivered option.

The static identity and eligibility rules pass this paper exercise, subject to G's unspecified age, H's unspecified primary reason, and the publication/history gaps in R-04. This is not a matcher evaluation; there are no before/after software evaluation counts.

## Paper walkthrough: successive checks of seller A

Let `t1 < t2 < t3 < t4 < t5 < t7` be response/attempt times in UTC. Step 6 replays step 5; it is not a new successful observation. The following is the **required outcome**, including the missing-price semantics that the current design does not yet support.

| Step | Input | Required price event | Required availability/check state | Time and visible effect |
| --- | --- | --- | --- | --- |
| 1 | In stock at 2,400 | P1 = 2,400 cash | S1 = in stock; successful check | Attempted and observed at t1. `last_price_changed_at` remains null for the initial price. |
| 2 | Successful check, still 2,400 | None | Successful unchanged check; no stock event | Attempted and observed advance to t2. Price-confirmation time advances to t2. |
| 3 | Timeout | None | Failed check; availability unchanged | Attempted advances to t3. Last successful observation stays t2. Freshness ages from actual evidence, never t3. |
| 4 | Successful out-of-stock observation, **no price shown** | **None** | S2 = out of stock; record stock success and price absence | Last stock/page observation advances to t4; the last known price is still 2,400 from t2. Show out of stock and the price's real provenance. Do not imply the price was checked at t4. |
| 5 | Back in stock at 2,200 | P2 = 2,200 cash | S3 = in stock; successful check | Observed, price-confirmed and price-changed at t5. Price-change uncertainty starts from t2, the previous successful price observation, not stock-only t4. |
| 6 | Duplicate processing of step 5 | None | No extra check/history/decision row | No timestamp advances because of replay. |
| 7 | Return to 2,400 | P3 = 2,400 cash | Successful check; no stock change | Observed and price-changed at t7; previous successful price observation is t5. |

Required price history is exactly **2,400 → 2,200 → 2,400**, and stock history is **in stock → out of stock → in stock**. Initial price, successful unchanged checks, unsuccessful attempts, missing prices and stock observations must remain distinguishable.

**Literal current design:** [Ingestion — Adapter contract](../data-pipeline/ingestion.md#adapter-contract) permits an empty amount only for explicit “call for price”. Therefore step 4 is a `parse_failed` check under “What counts as a failure”. Stock remains in stock and `last_observed_at` remains t2. It may still produce three price events, but it loses S2 and the stock recovery event S3. If an implementer instead changes the basis to `unknown`, [Prices — Price events](../analytics/prices.md#price-events) requires an extra null-price event. Neither route meets the required trace. The existing repository trace, which says “same price, now out of stock”, cannot prove this case.

### Replays, late work and concurrency

The documented source advisory lock, per-listing row lock, unique job/check keys, transaction boundary and skip-resolved rule are appropriate. [Ingestion — Idempotency](../data-pipeline/ingestion.md#idempotency) explicitly rejects observations that are not newer; this is stronger than the schema's “older than” wording and should be the implementation rule.

Before claiming these safeguards work, ML-015/ML-030 must exercise concurrent inserts, equal timestamps, replay after a committed write, and an older result arriving after t7. The older result must not change current price, stock, identity confirmation, latest timestamps or eligibility. Failure timestamps also need monotonic handling; “every attempt” must not make `last_attempted_at` move backwards when old work is replayed. Storage of late attempt evidence is compatible with rejecting its effect on current state. None of these database behaviors has been executed here.

### Gaps and charts

[Prices — Reconstructing history](../analytics/prices.md#reconstructing-history) correctly uses checks, not missing price-change rows, to distinguish unchanged prices from failed checks. More than 36 hours between consecutive successes creates a dashed, labelled gap; no zero price or interpolation is allowed. The API returns `gaps` and `confirmed_until`, and the frontend specifies an accessible table.

Two cases need explicit contracts: a stock-only success must not close a price-evidence gap (R-01), and a latest failure has no following successful check yet. The current rule defines gaps only between two successful checks. Define an open-ended gap to the response's `generated_at` when the latest confirmation exceeds the threshold, clipped to the requested history window. A UI must not extend a solid, confirmed line indefinitely after the last success. Include a still-failing tail and an unchanged-price recovery in ML-017 tests.

### Correcting historical identity

The simple MC-10 correction is sound on paper. Append a new decision for the incorrectly assigned listing, effective at its first observation. Its listing-owned price rows remain unchanged; the wrong variant loses that listing's series and the correct one gains it. Other sellers' listing IDs, observations, decisions and price rows do not change. Recompute the two affected summaries rather than moving or editing their aggregate history. Keep both decisions for audit.

Page reuse introduces a harder case. A listing can be cyan until t4 and magenta from t5. A later correction of only the first period must not override the valid magenta period. Also, if the price is unchanged at t5, no price-change row is emitted: history reconstruction needs a correctly dated boundary point for the new identity, without pretending it was an extra price change. R-02 covers both omissions. Verify row identities as well as displayed series before and after correction, with a second seller as an unchanged control.

## Findings, ordered by severity

Severity describes possible impact if the design is implemented as written. “Unspecified” means a contract gap, not a demonstrated implementation defect. Each finding has one action stage; later verification can also be included in release tests.

### R-01 · High · A stock-only success cannot be represented honestly

- **Stage / kind:** before development; contradiction with the required review trace and an observation-model gap.
- **Documents and headings:** [Ingestion — Adapter contract / What counts as a failure](../data-pipeline/ingestion.md#adapter-contract); [Schema — listings / price_history](../database/schema.md#listings); [Prices — Four different times / Price events / Reconstructing history](../analytics/prices.md#four-different-times).
- **Evidence:** empty price requires “call for price”; a missing required field freezes stock as a parse failure. One `last_observed_at` also serves both freshness and confirmation of a price. The repository's stock-change example retains its old amount in the successful input.
- **Impact:** a successful observation that the bottle is unavailable can leave it labelled in stock. Naively preserving the old price while advancing the shared timestamp would falsely refresh that price. Writing `unknown` instead creates an unwanted price event.
- **Smallest effective correction:** distinguish absent price evidence from an explicit change to “call for price”. Define field-level success and a last successful price-observation time separately from stock/page observation. Preserve the last known amount with its original provenance when price is absent; do not make it currently eligible on that basis. Define price-change bounds and history gaps using price evidence.
- **Alternative:** an append-only observation record with explicit observed/missing fields can support the same semantics, but daily full snapshots are not needed just to solve this case.
- **Verification:** add the prompt's seven-step trace to ML-004, ML-015, ML-017 and AT-05/06/08. Assert three price events, three stock events, no refreshed price at step 4, and separate behavior for explicit “call for price”.

### R-02 · High · Corrections and reused pages need bounded identity periods

- **Stage / kind:** before development; unspecified temporal contract with a concrete counterexample to the lookup rule.
- **Documents and headings:** [Schema — Corrections without losing price history](../database/schema.md#corrections-without-losing-price-history); [API — Internal endpoints / price-history endpoint](../backend/api.md#internal-endpoints); [Prices — Reconstructing history](../analytics/prices.md#reconstructing-history).
- **Evidence:** the lookup takes the most recently decided row with `effective_from <= t`; there is no end bound. A correction recorded today for an earlier period therefore also outranks a valid page-reuse decision recorded yesterday for a later period. The internal API permits only first-observation/current-claims start choices. Price history is emitted only on amount/basis changes.
- **Impact:** correcting one historic period can reassign later observations to the wrong variant. An unchanged price across page reuse can also be shown with the earlier product's start date unless series are clipped and seeded at identity boundaries.
- **Smallest effective correction:** define an assignment-period resolver with explicit interval boundaries and deterministic decision ordering. Corrections must identify the period they replace and preserve later assignments. Seed a derived history point at a confirmed identity boundary when a price was observed there; do not count that synthetic point as a price change.
- **Alternative:** represent page reuse as a new listing incarnation, with an audited link to the earlier incarnation. This simplifies temporal querying but needs a clear stable-key lifecycle.
- **Verification:** ML-021 should cover cyan → magenta page reuse, then a correction of only the initial period, equal-price reuse, and multiple decisions at equal timestamps. Compare every interval, both variant histories, unchanged price rows and a second seller's unaffected data. Keep the simple AT-09 whole-history correction too.

### R-03 · High · A failed check can erase the effective held-price exclusion

- **Stage / kind:** before development; rule gap.
- **Documents and headings:** [Prices — Eligibility](../analytics/prices.md#eligibility); [Ingestion — Held prices, within What counts as a failure](../data-pipeline/ingestion.md#what-counts-as-a-failure); [Schema — listing_checks](../database/schema.md#listing_checks).
- **Evidence:** eligibility requires only that the **latest check** was not `held`. Held values live in that check's detail, with no documented persistent unresolved-hold state. Example: accepted 2,400; an hour later 5,000 is held; another manual job times out an hour later. The old observation is still fresh, while the latest check is now `fetch_failed`.
- **Impact:** literal evaluation can restore the old price's eligibility and lowest badge without any new accepted price evidence. A later failure may also obscure which held value the next daily check must corroborate.
- **Smallest effective correction:** define an unresolved price hold independently of the latest attempt outcome. Deriving it from checks is sufficient if its resolution rules are explicit. Failed checks must neither clear the hold nor confirm a new price. Specify whether a manual successful recheck can resolve it or whether the next daily slot is required.
- **Alternative:** store a pending-price state on the listing, maintained transactionally and checked against history.
- **Verification:** ML-015/017 tests should cover accepted → held → failed while still fresh, held → same value next day, held → different value, and manual rechecks. AT-06 should assert immediate ineligibility for a held offer, not only loss of eligibility after 36 hours.

### R-04 · High · Public history needs its own explicit publication predicate

- **Stage / kind:** before public release; unspecified endpoint contract, not an explicit permission to leak data.
- **Documents and headings:** [API — price-history endpoint](../backend/api.md#public-endpoints); [Prices — Eligibility / Reconstructing history](../analytics/prices.md#eligibility); [Quality — AT-10](../engineering/quality.md#acceptance-tests); [Ingestion — Removal requests](../data-pipeline/ingestion.md#removal-requests).
- **Evidence:** the current-offer predicate excludes expired/delisted listings, while history explicitly includes delisted listings and expired offers belong “only in history”. The history endpoint does not spell out how it preserves source publication, confirmation, review withdrawal and removal checks while relaxing current-offer conditions. AT-10 supplies the global requirement but not that distinct predicate.
- **Impact:** reusing the current-offer filter hides legitimate history; omitting it wholesale risks exposing unconfirmed, unpublished or removed data. Cached public history can also outlive an unpublish action unless the rule applies consistently.
- **Smallest effective correction:** specify a shared public-history policy for source publication, listing removal, confirmed identity periods and current holds/review. Explicitly permit historical stock/freshness states without waiving publication authorization. Apply it to all history points, opening-window seed points and summaries.
- **Alternative:** temporarily omit historical series for any listing not currently publishable; document the reduced history behavior rather than guessing.
- **Verification:** expand AT-10 to every public endpoint, including expired and delisted cases, direct history URLs, source unpublish, manual hold, reassignment and the public JSON cache. Use the stricter documented API removal limit of 60 seconds; ML-052 currently allows two minutes.

### R-05 · High · Live-source feasibility remains unproved

- **Stage / kind:** before live ingestion; explicitly acknowledged missing evidence, not a hidden design contradiction.
- **Documents and headings:** [Source feasibility — Prior evidence / Candidate assessment / Verification gaps](../research/source-feasibility.md#candidate-assessment); [Brief — Three gates](../product/brief.md#three-gates-kept-separate); [Plan — ML-002 / ML-003 / ML-040](../planning/implementation-plan.md#ml-002).
- **Evidence:** terms and robots reviews are Missing for all three candidates; access basis, feeds, stable IDs, eligible counts and verified overlaps are Unknown. The earlier research's date and method are absent. No distinct-seller ownership evidence is recorded.
- **Impact:** the candidate pair may provide no permitted, usable two-seller comparison. Three domains do not prove three independent sellers. Adapters, request budgets and publication cannot be justified from the 54-listing snapshot.
- **Smallest effective correction:** complete the existing dated onboarding records under owner authorization, including seller identity, method, parser samples, price basis, limits and variant-level overlap. Complete manufacturer evidence for the variants used. Keep uncertain volumes/identifiers pending or draft.
- **Alternative:** use an authorized feed or seller-supplied list; otherwise follow the existing replacement-source plan. Continue offline work while this is unresolved.
- **Verification:** ML-002/003/036/037/038 and later ML-040/041 must produce actual evidence. No source is approved by this report. Silent terms remain the owner's stated collection policy, not seller consent, and do not authorize republishing samples.

### R-06 · High · The pilot exception clause can waive the wrong-match target

- **Stage / kind:** before public release; contradictory acceptance language.
- **Documents and headings:** [Plan — ML-044](../planning/implementation-plan.md#ml-044); [Brief — NFR-04 and Three gates](../product/brief.md#non-functional-requirements); [AGENTS.md — Scope rules that do not bend](../../AGENTS.md#scope-rules-that-do-not-bend).
- **Evidence:** ML-044 says NFR-03 and NFR-04 may be met “or the owner accepts a documented exception”. NFR-04 includes zero known wrong public matches and human confirmation of every public match. Gate C requires milestone completion without defining a narrower exception.
- **Impact:** a checklist could mark the pilot complete with a known wrong or unconfirmed public match. The standing contributor rules do not permit waiving confirmation during the pilot.
- **Smallest effective correction:** limit any exception to an explicitly named operational target such as freshness. Require zero known wrong public matches and confirmation unconditionally; withdraw unresolved listings before calculating compliance.
- **Alternative:** reduce published coverage until every remaining public listing satisfies the invariant.
- **Verification:** Gate C must reject a checklist with any known wrong or unconfirmed published listing, even if a general exception was signed. Report the audit count and unresolved exclusions separately.

### R-07 · Medium · Multi-option listing keys are underspecified

- **Stage / kind:** before live ingestion; uniqueness-contract gap.
- **Documents and headings:** [Schema — listings / Stable identifiers and duplicates](../database/schema.md#stable-identifiers-and-duplicates); [Ingestion — Adapter contract](../data-pipeline/ingestion.md#adapter-contract).
- **Evidence:** discovery and parsing support one observation per page option. The primary uniqueness rule is `(source_id, source_listing_key)`, independent of `option_key`. The fallback key is the canonical URL, and a platform product ID can also be shared by multiple options. A second uniqueness rule on source/URL/option does not override the first constraint.
- **Impact:** cyan and magenta options on one page may collide or overwrite each other, despite the presence of an option field.
- **Smallest effective correction:** require a stable option identity in the source listing key whenever a page contains multiple offers, for every key kind. Define URL cleaning so identity-bearing option parameters survive or become `option_key`.
- **Alternative:** reject multi-option pages for the pilot unless each option has a distinct stable URL or variation ID.
- **Verification:** adapter/database tests should process two single-bottle colours under one parent ID and one URL, then repeat them with tracking parameters. Expect two distinct listings and no cross-option price changes.

### R-08 · Medium · Never-parsed discoveries have no durable review identity

- **Stage / kind:** before live ingestion; persistence gap.
- **Documents and headings:** [Ingestion — What counts as a failure / Scheduling and jobs](../data-pipeline/ingestion.md#what-counts-as-a-failure); [Schema — crawl_jobs / listing_checks](../database/schema.md#crawl_jobs); [Brief — Gate B](../product/brief.md#three-gates-kept-separate).
- **Evidence:** a newly discovered page that never parses successfully has no listing row; only `listings_failed` is counted. Checks require a listing FK. No documented persisted discovery list stores the failed reference, reason and unresolved status.
- **Impact:** an operator cannot account for every discovered listing or resume it reliably if the next discovery page no longer includes it. A numeric failure count cannot become the hold item required by Gate B.
- **Smallest effective correction:** persist unresolved discovered references with source key, URL/option, attempt time and failure reason, and expose them to the operator. They must not acquire a fabricated first successful observation.
- **Alternative:** allow a clearly separated unobserved listing lifecycle with nullable first-success fields and strict public exclusion.
- **Verification:** discover a new URL, fail its parse, restart, and remove it from the next discovery result. It must remain an identifiable unresolved item until explicitly resolved or excluded, with zero public offers.

### R-09 · Medium · Changed price and stock evidence is not retained consistently

- **Stage / kind:** before live ingestion; audit-contract gap.
- **Documents and headings:** [Schema — listing_claims / price_history / listing_checks / Lifecycle, retention and growth](../database/schema.md#listing_claims); [Quality — Data quality](../engineering/quality.md#data-quality); [Brief — FR-02 and pilot audit](../product/brief.md#functional-requirements).
- **Evidence:** raw price and stock text are in claims, but excluded from the claims hash. A price-only change creates no claims row. Price history stores normalized amount/basis and job ID, while checks specify no accepted raw price evidence. Saved successful pages expire after seven days; adapter version is on the claims row that may not change.
- **Impact:** an older price change cannot reliably be compared with the seller's actual price/stock text or the parser version that produced it. A later live page cannot establish what the earlier page said.
- **Smallest effective correction:** retain minimal observed evidence and adapter version for accepted price/stock events, linked to the event/check. Preserve only what is needed and permitted; full HTML and daily duplicate prices are unnecessary.
- **Alternative:** version claims when relevant price/stock text changes, accepting extra claims rows while keeping price events change-based.
- **Verification:** change only price text, then only stock text, upgrade the adapter without an identity edit, and expire saved pages. The audit must still explain each event and distinguish cash from installment parsing.

### R-10 · Medium · Some designed screens cannot be rendered from the stated API contract

- **Stage / kind:** before development; cross-document contract omissions.
- **Documents and headings:** [Frontend — Grouped results / States and wording / Variant page](../frontend/design.md#grouped-results); [API — Search behaviour / sources endpoint / Example response](../backend/api.md#search-behaviour); [Quality — Frontend](../engineering/quality.md#frontend).
- **Evidence:** search results contain only `variant` and `summary`; the documented summary lacks the observation-time range shown on grouped cards. The partial-data notice depends on each source's latest job status, but the sources endpoint exposes a last completed check without defining that status/summary. The current offer example has no first-observed date to support “No price change since 1 Mar” without another history call.
- **Impact:** the frontend must invent values, add unplanned requests, or acquire rules the architecture assigns to the API. Generating types from an incomplete example does not solve missing semantics.
- **Smallest effective correction:** supply server-computed observation bounds and coverage/partial-data fields, or simplify the affected screen copy. Specify where initial-observation dates come from. Add explicit installment-only and held-price wording.
- **Alternative:** document extra endpoint calls and their response fields, keeping calculation in the API.
- **Verification:** ML-019/020/023 contract fixtures must render every required screen state using generated types only, including no results, ambiguous family, one seller, partial source failure, installment-only and held prices.

### R-11 · Medium · Accepted evidence types disagree with catalogue activation rules

- **Stage / kind:** before live ingestion; actual documentation contradiction.
- **Documents and headings:** [Open questions — Q-10](../planning/open-questions.md#q-10); [Matching — Reference catalogue rules](../data-pipeline/matching.md#reference-catalogue-rules); [Schema — variants](../database/schema.md#variants).
- **Evidence:** Q-10's default allows a clear packaging photo taken by the owner. Matching says every active variant has a manufacturer page; the schema calls `evidence_url` the manufacturer page and requires it before activation. An owner photo need not have such a URL. Q-10 is still open, so neither path should be silently assumed approved.
- **Impact:** a developer either rejects evidence the plan intends to allow or inserts a misleading manufacturer link to activate a volume.
- **Smallest effective correction:** settle Q-10 and describe evidence kind, reference and date consistently. Keep unsupported variants draft until that decision is made.
- **Alternative:** use manufacturer publications only for the pilot and leave photo-supported variants out.
- **Verification:** ML-003/011 tests must accept exactly the approved evidence forms and refuse seller text or missing evidence. Offline catalogue evidence must remain explicitly fictional rather than represented as a real verification.

### R-12 · Low · Category expansion promises more isolation than the contracts provide

- **Stage / kind:** later; overstatement, not a reason to generalize the pilot now.
- **Documents and headings:** [Future upgrades — What changes for the next categories](../planning/future-upgrades.md#what-changes-for-the-next-categories); [Architecture — Logical modules](../architecture/overview.md#logical-modules); [API — Public endpoints / Search behaviour](../backend/api.md#public-endpoints); [Schema — products / product_aliases](../database/schema.md#products).
- **Evidence:** expansion says core price logic and screens stay the same, but paper explicitly adds a unit-price statistic. Search filters, response fields and screen labels are ink-specific. Product-code uniqueness includes category, while aliases are unique by brand alone; matching prose says codes are unique within brand.
- **Impact:** adding a calculator or paper is not just an attribute table and rules folder. Pretending otherwise can put category rules into search or shared formatting without a deliberate contract revision.
- **Smallest effective correction:** state that category storage and decision rules are isolated, while category-specific API fields, query vocabulary and presentation require intentional extensions. Resolve code/alias namespace rules when the second category is designed.
- **Alternative:** retain an ink-specific API until then and introduce a new API version for general categories. Do not build a generic category framework in this pilot.
- **Verification:** at the expansion gate, paper A4/80 GSM/500 sheets/one ream must differ from A4/75 GSM and five-ream cartons; calculator suffix/edition variants must remain distinct. Ingestion scheduling, existing ink decisions and listing-owned history should require no semantic changes.

## Assessment by design area

| Area | Verdict and evidence |
| --- | --- |
| Source feasibility | **Sound process; evidence absent.** [Source feasibility — Candidate assessment / Fallback plan](../research/source-feasibility.md#candidate-assessment) and [Ingestion — Onboarding / Source health](../data-pipeline/ingestion.md#onboarding-a-source) cover permission, methods, limits, parser health and replacements. R-05 is a live gate, not an offline prerequisite. |
| Identity | **Strong baseline; temporal fixes needed.** [Matching — What must be known / Printer lists / Human confirmation](../data-pipeline/matching.md#what-must-be-known) separates family, identifier, compatibility, colour, volume, pack and seller claim. Unknowns go to people. R-02 and R-11 address correction and evidence limits. |
| Architecture | **Appropriate within the accepted frontend choice.** [Architecture — Processes / Logical modules](../architecture/overview.md#processes-at-runtime) and ADRs 0007–0013 justify one database and one backend codebase. No persistent ingestion worker, broker, AI matcher or search cluster is necessary. The broad phrase “only matching/ink knows about ink” should be read as identity-rule isolation; the schema, catalogue and presentation necessarily contain ink-specific data. |
| Storage | **Mostly well constrained; several contracts incomplete.** [Schema — Conventions / Stable identifiers / Concurrent updates / Indexes / Retention](../database/schema.md#conventions) covers exact money, UTC, unique keys, locks, absent platform IDs and append-only history. Seller IDs make deduplication possible but onboarding must establish who the sellers actually are. R-01/02/07/08/09 remain. No index or capacity benchmark has been measured. |
| Experience | **Good planned coverage, incomplete data contract.** [Frontend — Responsive behaviour / Accessibility / States and wording](../frontend/design.md#responsive-behaviour) provides mobile cards, labelled uncertainty, zero/one-seller states, no-JavaScript public pages, keyboard access and a chart table. Unknown identities are private, while family-only searches can show several variants. Delivery is explicitly unknown. R-10 closes API and wording gaps; actual accessibility needs ML-050. |
| Consistency | **Good link and dependency hygiene; targeted contradictions remain.** Links and task DAG checks passed. [Documentation map — Labels](../README.md#labels-used-here) distinguishes proposals and estimates; ADR 0009 explicitly limits what is accepted. R-06/10/11/12 identify substantive drift. Product Milestone 2 means the three-source 14-day pilot, whereas plan Milestone 2 is the two-source stage and plan Milestone 3 proves the product milestone; align labels without renumbering tasks. |
| Operations | **Suitable proposed controls; unproved in practice.** [Operations — Security / Logs / Monitoring / Backup and recovery](../operations/deployment.md#security) specifies private admin access, API password checks, Host/Origin checks, untrusted text treatment, outbound destination checks, bounded retries, recovery drills and external monitoring. R-03/04/08/09 need implementation detail. Q-07 deletion handling and Q-08 legal review remain public-release gates. No security, recovery or capacity claim is established by prose. |
| Execution | **A useful offline slice is feasible.** [Plan — ML-001 through ML-022](../planning/implementation-plan.md#ml-001) has no dependency on ML-002/003 live investigations. All prerequisites are still unticked. Preserve those gates and demonstrate two sellers before operational tooling or a third source. See the reduced execution sequence below. |
| Expansion | **Sensible conditional order; do not implement it early.** [Future upgrades — Expansion order / Category assessment](../planning/future-upgrades.md#expansion-order) evaluates calculators and paper separately, then toners/printers/UPS, SSDs/RAM/processors, phones/laptops and broader categories. Permission, manageable source count, overlap, complete identifiers and review workload determine readiness. R-12 qualifies the change surface. |

### Requirement-to-delivery trace

| Requirement group | Design and decision | API / screen | Tests and backlog | Review result |
| --- | --- | --- | --- | --- |
| US-01, FR-03/05: identity and search | Matching; ADRs 0003/0005/0008 | Search and variant routes; grouped results | MC-01–16, AT-01–04; ML-013/014/018 | Static fixture rules are coherent. |
| US-02/03, FR-04/06/09: honest comparison | Prices; ADR 0005; source publication | Variant summary, offer cards and source attribution | AT-01/06/08/10; ML-017/019/020 | R-03/04/10 need resolution. |
| US-04, FR-07/08: history and time | Schema, prices; ADR 0006 | Price-history series, chart and table | AT-05–07; ML-015/017 | R-01/02 plus open-ended gap definition. |
| US-06/07, FR-02/10: review and correction | Claims/decisions, module ownership; ADR 0003 | Internal review and decision commands | AT-09; ML-021/033/042 | Simple correction works on paper; R-02/09 remain. |
| FR-01, US-08, NFR-03/05/09: collection | Ingestion; ADRs 0002/0007/0013 | Sources/jobs administration | AT-11/12; ML-030–032/036–044 | R-05/07/08 and actual onboarding/drills outstanding. |
| US-09, FR-11: removal | Source publication, removal lifecycle | Coverage contact, unpublish, all public routes | AT-10; ML-052/054 | R-04; settle Q-07 and define deletion execution under restricted FKs/backups. |
| NFR-01/02/06/07/08: speed, recovery, availability, access | Operations/frontend; ADRs 0009/0011/0012 | All public pages, health check, private admin | ML-034/035/050/051/053/054 | Targets and planned checks only; no measured results. |

### Source evidence that remains unverified

The only documented quantities are **23 + 19 + 12 = 54 reported listings**, **25–35 estimated distinct products**, and **15 reported overlaps** between the first two candidates. They are not current inventory, a count of eligible variants, proof of independent sellers, or permission. The source research labels this correctly. The five-variant release threshold is a proposal derived from that uncertain overlap, not a validated business requirement.

For each source, access terms, robots guidance, permitted method, permission where required, price/tax/delivery meaning, stock wording, stable identifiers, page options, parser stability and current overlap remain unverified. No supervised dry run or source-health record exists. HP regional-identifier equivalence is open under Q-04; missing manufacturer volumes are open under Q-10. Manufacturer claims cited by the prior documentation were not re-read here.

Similarly, operations' version/security assertions and published prices remain prior documentation claims. Recheck them at ML-010/034 before pinning or buying anything. The $17/$29 monthly figures are planning totals, with tax, domain, monitoring and labor excluded; they are not quotes obtained by this review. The 63-request estimate is a normal-day model excluding retries, not a hard worst-case ceiling. The configured per-source daily budgets are the operational limits.

## Minimal recommended architecture

Keep the proposed architecture, with a smaller first delivery slice. Retain accepted ADR 0009's Next.js/TypeScript/Tailwind choice. Python-rendered pages would remove a runtime, but changing the owner's accepted choice requires a new decision and is unnecessary for this review's corrections.

| Component | Minimum role and decision |
| --- | --- |
| Next.js frontend | One renderer consuming generated public API types. Keep category, price, freshness and identity decisions in the backend. No product image pipeline, remote fonts or chart library. Use a simple table before polishing the server SVG chart. |
| FastAPI modular monolith | Catalogue, observations, matching, pricing, search and internal operations share the Python codebase and transactions. Avoid direct writes across module ownership. Put temporal-assignment resolution behind an explicit owner/function; pricing must not duplicate the decision resolver. |
| PostgreSQL | Retain constraints, exact decimal values, history and locks. The 16 documented tables have identifiable purposes; collapsing claims, checks or sellers would remove required distinctions. No separate queue or cache database. |
| Ingestion command | A fixture runner first. Later, one short-lived scheduled command, one guarded client, source locks and persistent job state. No collection browser, Scrapy framework or always-on worker for this pilot. Browser automation remains appropriate only for offline UI tests. |
| nginx | Add for the private host: TLS, routing, limits and private administrative listener. It need not be another local-development prerequisite. Public API caching is optional complexity; initially omitting it is reasonable if the rate-limited measured load passes. If retained, prove unpublish and freshness behavior through the cache. |
| Operations | Before live operation, add bounded retries, alerts, off-site backups and restore evidence. Do not buy or deploy these during offline development. Keep one outside heartbeat monitor because a stopped server cannot report itself. |

No Redis, Celery, microservices, vector database, search engine, fuzzy identity scoring or AI identity component is justified. Exact catalogue search and separately labelled typo suggestions are enough. Model suggestions belong only to a later, explicitly evaluated human review workflow, as the existing direction states.

For an early demonstration, use one family and the required fictional variants, two sellers, CLI confirmation, a search page, comparison and history table. Expand to the full 60-case matcher set and required UI states before Gate A is declared complete. This is sequencing within the authorized tasks, not a reduction of their acceptance criteria.

ML-023 foundation work can be delivered alongside ML-020's first page slice, and ML-017/019 can be developed against one contract fixture together; retain their IDs and separate completion evidence. Keep ML-033's richer review screens, full merge/split commands and third-source onboarding after the first comparison. Do not remove confirmation, correction history, transactional recording, offline tests or recovery work to accelerate the demonstration. Provisioning may be prepared alongside the first adapter, but any scheduled live collection must have its host, safe client and appropriate controls in place. The milestone diagram is a summary, not permission to skip task-level prerequisites.

## First five prioritized corrections or tasks

1. **Resolve R-01 and R-03 in the observation contract.** Add the exact supplied seven-step trace, stock-only success, explicit price withdrawal and held → failure cases to the planned fixture/recorder/pricing tests. Settle the price-confirmation and gap semantics before ML-012/015/017 implementation.
2. **Resolve R-02 in the temporal assignment contract.** Define correction periods and boundary price points; plan the multi-period, equal-price and unaffected-seller checks in ML-021. Keep price rows immutable.
3. **Complete the remaining offline contract revisions and ML-001.** Align the screen/API fields in R-10, clarify the open-ended gap rule and milestone labels, and have the owner decide the proposals affecting Milestone 1. Accept no ADR automatically. Record R-04/R-06 as mandatory public-release checks and R-07–09/R-11 as live-ingestion work.
4. **Carry out ML-004/005 and ML-010, then build the narrow offline comparison through ML-022.** Use fictional evidence, generated API types, exact money and real PostgreSQL tests. Demonstrate two sellers and a subsequent price change; report actual matching counts when software exists.
5. **After separate authorization, close ML-002/003 and onboard the first pair through Gate B.** Verify seller identity and overlap, resolve the live-ingestion findings, then run the two-source trial before adding the third. Before public release, settle Q-07/Q-08, complete restoration/security/accessibility/removal evidence, close the high-severity findings and pass Gate C without waiving identity safeguards.

## Stop condition

The review is complete. The next recommended action is an owner-reviewed documentation correction for the observation and history contracts, followed by ML-001. The supplied request authorizes this report only; no implementation, design edits, source approval, collection or release action was performed.
