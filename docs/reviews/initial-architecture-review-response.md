# Response to the architecture review

**Date:** 2026-12-31 · **Answers:** the [independent review](initial-architecture-review.md) of the same date, which is kept unchanged.

All twelve findings were checked against the documents and confirmed. Eleven were corrected in the design. R-05 needs evidence that only real research can provide.

"Corrected" means the documents now say what should happen. **Nothing has been built or tested.** Each correction is proven only when the task in the last column passes its tests. The corrections are Proposed, and no decision record was accepted.

## Findings

| ID | Result | What changed | Proven by |
| --- | --- | --- | --- |
| R-01 | Corrected | A sold-out page may [show no price](../analytics/prices.md#a-page-that-shows-no-price). Stock is updated and the price keeps its own older date. Price and stock have separate times and gaps. The [worked trace](../analytics/prices.md#worked-trace) now includes this case. | ML-004, ML-015, ML-017; AT-05, AT-06, AT-08 |
| R-02 | Corrected | Every decision covers an [assignment period](../database/schema.md#assignment-periods) with a start and an optional end. A correction replaces one period and leaves later ones alone. A reused page never shows a false price change. | ML-017, ML-021; AT-09 |
| R-03 | Corrected | A [price hold](../data-pipeline/ingestion.md#held-prices) stays open until another price is read. A failed check cannot end it. A table states what ends it. | ML-015, ML-017; AT-06 |
| R-04 | Corrected | [Public history](../analytics/prices.md#which-history-is-public) has its own rule, separate from current offers, applied by one function. ML-052 now uses the 60-second limit. | ML-017, ML-019, ML-052; AT-10 |
| R-05 | **Open** | Seller identity was added to the [onboarding checklist](../data-pipeline/ingestion.md#onboarding-a-source) and the evidence tables. The evidence itself is still missing for all three shops. | ML-002, ML-003, ML-036 to ML-038, ML-040, ML-041 |
| R-06 | Corrected | An exception may cover freshness only. A known wrong or unconfirmed public match fails [Gate C](../product/brief.md#three-gates-kept-separate), whatever else is signed. | ML-044, ML-054 |
| R-07 | Corrected | [One key identifies one offer](../database/schema.md#stable-identifiers-and-duplicates), not one page. The option is part of the key for every kind of key. | ML-012, ML-016 |
| R-08 | Corrected | A new table, [`unread_pages`](../database/schema.md#unread_pages), keeps every page that was found but never read until it is settled. | ML-012, ML-016, ML-030, ML-036 |
| R-09 | Corrected | Each price and stock row keeps the seller's wording and the parser version. | ML-012, ML-015 |
| R-10 | Corrected | The [API](../backend/api.md#example-response) supplies observation ranges, source coverage, price dates and seller's wording. Missing screen messages were [added](../frontend/design.md#states-and-wording). | ML-019, ML-020, ML-023 |
| R-11 | Corrected | [Catalogue evidence](../database/schema.md#catalogue-evidence) records its kind, reference and date. The owner answered [Q-10](../planning/open-questions.md#q-10) on 2027-01-01: only the manufacturer's own publications count. | ML-003, ML-011 |
| R-12 | Corrected | [Future upgrades](../planning/future-upgrades.md#what-changes-for-the-next-categories) and the architecture now say which parts are ink-specific. Nothing general is built early. | The next category's assessment |

## Smaller points in the review

| Point | Where it was handled |
| --- | --- |
| A source that is still failing has no end to its gap | [Open gaps](../analytics/prices.md#reconstructing-history) |
| Which reason wins when colour and volume are both missing | [Order of reasons](../data-pipeline/matching.md#when-several-reasons-apply) |
| Equal times and late failures | [Idempotency](../data-pipeline/ingestion.md#idempotency) |
| "Milestone 2" meant different things in the brief and the plan | The brief now uses the plan's numbers |
| Deleting history despite restricted keys and old backups | [Schema](../database/schema.md#lifecycle-retention-and-growth) and [recovery](../operations/deployment.md#backup-and-recovery). Whether to delete is still [Q-07](../planning/open-questions.md#q-07). |
| The request estimate is not a worst case | [Capacity](../operations/deployment.md#capacity) |
| A thin first slice | [Implementation plan](../planning/implementation-plan.md#path-at-a-glance) |

## Choices made where the review left room

- **The worked trace was changed instead of adding a second one.** Its seven steps now match the review's steps, with this project's own amounts. One trace is easier to keep correct.
- **A price hold is worked out from the checks.** No extra field is stored, so it cannot disagree with the record.
- **A manual check cannot confirm a held price.** Repeating the read an hour later would repeat a layout fault.
- **An in-stock page with no price is a failure.** Otherwise a layout change could quietly remove every price.
- **History is hidden while a listing waits for review.** This is stricter than necessary, and safer.

## Found while making the corrections

- A page reused for a different bottle would have shown the difference between two products as a price rise or fall. Only changes inside one period now count. If the new bottle arrives sold out with no price, the old bottle's price is not shown for it.
- The price limit would have held the first price of a reused page and hidden the changed identity. The limit now applies only to the same item.
- Restoring an old backup could have republished a removed source. Sources now stay unpublished until the removal log is applied again.
- A code without a brand had no reason code. It is now `R_CODE_AMBIGUOUS`.
