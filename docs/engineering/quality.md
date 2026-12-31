# Engineering quality

**Status:** Proposed · **Authoritative for:** conventions, Git workflow, tests, data quality and the definition of done · **Last reviewed:** 2026-12-31

## Coding conventions

### Everywhere

- Name things with the project's words: *product family*, *variant*, *listing*, *seller*, *source*, *observation*. Do not write "product" when you mean "listing".
- Comments explain why, not what.
- Add a dependency only when it removes more work than it brings, and say so in the pull request. Be stricter in the frontend, where dependency trees grow fastest.

### Backend

- Python with type hints everywhere, one formatter and linter, and strict type checking for `matching`, `observations` and `pricing`.
- Keep decisions pure. Normalizing, matching, eligibility, freshness and statistics take values and return values. They do not read the clock, the network or the database. The current time is passed in.
- Money is `Decimal`. Times are timezone-aware UTC. Convert to Asia/Colombo only when displaying.
- Modules follow the [dependency rule](../architecture/overview.md#logical-modules). A test enforces it.
- Each matching rule cites its reason code.

### Frontend

- TypeScript in strict mode. Avoid `any`. API types are generated, never hand-written.
- Follow the [Next.js rules](../frontend/design.md#building-it-with-nextjs) and the [features not used](../decisions/0009-frontend.md#features-deliberately-not-used). A lint rule or test should catch their use.
- No decisions about price, freshness, eligibility or identity. If a page needs one, add it to the API.
- Server components by default. Mark a component as client-side only when it needs interaction, and keep it small.
- Use theme values from the design table, not raw colours.

## Git workflow

1. One branch per task, named `ml-014-matcher`.
2. Small commits that start with the task ID: `ML-014 Block match on volume conflict`.
3. Open a pull request even when working alone. The description lists what changed, how it was tested and which documents changed.
4. CI must pass. Read your own diff after a break before merging.
5. Squash into `main`, which stays releasable.
6. Never commit secrets, private correspondence, database dumps or page samples without permission.

A change to matching rules includes the evaluation counts before and after. A change to a consequential decision includes an ADR update.

## Test strategy

All automated tests run **offline**. Only a supervised dry run or a scheduled job touches an approved source.

| Layer | What it proves | How |
| --- | --- | --- |
| Unit | Normalizing, rules, freshness limits, statistics | Plain values, including exact boundaries such as 36 h and 7 days |
| Matching regression | MC-01 to MC-16 and the 60-case evaluation set | Table-driven. Any changed outcome fails until reviewed. |
| Adapter | Each saved page gives the expected raw observation | Permitted or fictional samples, including broken layouts |
| Database integration | Constraints, idempotency, locking, transactions | Real PostgreSQL, never a substitute |
| Migration | Upgrade from empty, and from the previous release with data | Real PostgreSQL |
| API contract | Shapes, validation, errors, no internal fields in public | Compared with the stored OpenAPI file, from which the frontend types are generated |
| Frontend components | Formatting of prices and times, and every state in the [wording table](../frontend/design.md#states-and-wording) | Component tests with the documented example response |
| UI flow | The buyer and operator journeys through frontend, API and database | A few browser tests, with automated accessibility checks |
| Failure and recovery | Timeouts, blocks, crashes, restore | Fixtures and drills |

Tests that need time pass it in. No test sleeps to wait for a threshold.

### Boundary and integrity cases that must exist

- Freshness at 36 h exactly (fresh) and one second later (stale); 7 days exactly (stale) and one second later (expired).
- A price change of exactly 50% (accepted) and slightly over (held).
- Two processes try to start the same source: one works, the other exits cleanly.
- An older observation, or one with an equal time, arrives after a newer one: current state does not move. An older failure moves nothing either, including `last_attempted_at`.
- An out-of-stock page with no price updates stock and leaves the price at its own older date. An in-stock page with no price is a parse failure. "Call for price" writes a price row.
- An out-of-stock page that still shows a price updates both, and the offer stays out of the range.
- A held price, then a timeout an hour later: the offer is still not eligible. The same value in the next daily slot is accepted; in a manual check it is not. A third, different value is held again.
- A source that is still failing has an open gap that reaches the end of the chart. A later check at the same price closes it without a price row.
- One page offers cyan and magenta under one product ID and one URL: two listings, before and after tracking parameters are added. A price change on one does not touch the other.
- A page that has never parsed stays listed as unread after a restart, and after it leaves the product list.
- Only the price text changes, then only the stock text, then the parser version: each history row still shows the wording and parser that produced it.
- A page is reused for another bottle at the same price: the second bottle's history starts on that date and shows no price change. If the reused page is sold out and shows no price, the first bottle's price does not appear.
- The database refuses: zero or negative prices, `matched` without a variant, a duplicate source key, and a second product with the same code in one brand. It allows the same code at two different brands.
- Epson "003" keeps its zeros from file to page.
- Hostile titles containing HTML, script or very long text display as harmless text.
- With JavaScript turned off, a buyer can still search, compare, read the history and open a seller.
- Around midnight in Colombo, "today" and "yesterday" are correct although the server runs in UTC.
- An unknown bottle returns a real 404 status, not a page that only says so.
- If the API is stopped, pages show the error message, and no old price appears from a cache.
- `/internal` and `/_next/image` return 404 on the public address.
- An outbound request to a private address, or a redirect to another host, is refused.

## Acceptance tests

These use the same fictional example as every other document. AT-01 to AT-10 form [Gate A](../product/brief.md#three-gates-kept-separate).

| ID | Scenario | Passes when |
| --- | --- | --- |
| AT-01 | Search "HP GT52 cyan" with MC-01 and MC-02 loaded and confirmed | One variant. Two distinct sellers. Range LKR 2,450.00–2,600.00. Each link opens the right seller page. Stock and observation time are visible. |
| AT-02 | A magenta bottle is loaded (MC-03) | It never appears in the cyan comparison, range or history |
| AT-03 | Aftermarket bottles are loaded (MC-04, MC-16) | Excluded, and in no public response |
| AT-04 | A four-colour set is loaded (MC-05) | Excluded, and in no public response |
| AT-05 | The [worked trace](../analytics/prices.md#worked-trace) runs, including the out-of-stock day with no price | Exactly rows P1, P2, P3 and S1, S2, S3. `last_price_observed_at` does not move on 4 March. The page shows the latest change with its date, and a price gap from 2 to 5 March. |
| AT-06 | A fetch fails, or a price is held | Price, stock and `last_observed_at` do not move. After a failure the offer turns stale after 36 hours and loses its badge. After a hold it loses eligibility **at once**, and a later failure does not restore it. |
| AT-07 | The same observation is processed twice | No additional history, claims or decision row |
| AT-08 | Beta goes out of stock with no price shown, then Alpha with its price still shown | First the single-seller state with no range or badge, then the no-offer state. Beta's last price keeps its older date. |
| AT-09 | A wrong match is corrected (MC-10). Then, on a page that was reused, only the first period is corrected. | The offer and the wrong period's history move. The later period, the other seller and every price row are unchanged. All decisions remain. |
| AT-10 | A match is unconfirmed, on manual hold or reassigned, a listing is removed, or a source is unpublished | It is absent from every public page and API response, including direct history addresses. Pages change at the next request, and the cached API within 60 seconds. Expired and delisted offers of a published source still appear in history, and only there. |
| AT-11 | A job crashes between two listings, and a second process starts | It resumes under the lock and skips resolved listings. Attempts stop at 3. |
| AT-12 | A source answers with a block page | No retry. The source is paused and the operator is alerted. |

AT-11 and AT-12 belong to Milestone 2 of the plan, because they need the job runner.

## Tracing one example end to end

| Stage | HP GT52 cyan | Defined in | Proven by |
| --- | --- | --- | --- |
| Source | `alpha.example`, `beta.example` | [Ingestion](../data-pipeline/ingestion.md) | Adapter tests |
| Raw claims | MC-01, MC-02 titles | [Matching](../data-pipeline/matching.md#worked-cases) | Matching regression |
| Identity | Variant 101; `M_MPN_EXACT`, `M_FULL_ATTRIBUTES` | [Matching](../data-pipeline/matching.md#reason-codes) | AT-01 to AT-04 |
| Storage | Listings 501 and 502 | [Schema](../database/schema.md#listings) | Integration tests |
| History | P1, P2, P3; S1, S2, S3 | [Prices](../analytics/prices.md#worked-trace) | AT-05 to AT-07 |
| Comparison | 2,450.00–2,600.00; spread 150.00, 6.1% | [Prices](../analytics/prices.md#statistics) | AT-01, AT-08 |
| API | `/api/v1/variants/hp-gt52-cyan-70ml` | [API](../backend/api.md#example-response) | Contract tests |
| Screen | Two-seller layout | [Frontend](../frontend/design.md#variant-page) | UI flow |

## Data quality

| Check | When | Owner action |
| --- | --- | --- |
| [Integrity checks](../database/schema.md#daily-integrity-checks) | Daily | Fix the cause, then the data |
| [Matching measures](../data-pipeline/matching.md#measures) | Every rule change; weekly during the pilot | Report counts |
| Observation audit | Before release: open 20 public offers and compare them with the seller's page and the stored row | Record matches, differences and the time of each check |
| Freshness | Continuously | Investigate the source |

During the audit, a price that differs from the seller's page is not automatically an error. It may have changed since the last check. Compare it with the recorded observation.

## Definition of done

A task is done when:

- its acceptance criteria are met and observable by someone else;
- tests cover the behaviour and its main failure;
- CI passes;
- affected documents and any ADR are updated in the same pull request;
- no secret, personal data or unapproved source content was added;
- its checkbox in the [implementation plan](../planning/implementation-plan.md) is ticked in that pull request.

If something could not be verified, say so in the pull request instead of ticking the box.
