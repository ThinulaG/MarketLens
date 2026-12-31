# 0006 · Store price changes, not daily copies

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

Show real changes. Tell "unchanged" from "not checked". Keep stock separate. Avoid redundant rows.

## Recommendation

- `price_history`: the first price, then a row for each change of amount or basis.
- `stock_history`: the same rule for stock.
- `listing_checks`: one outcome per listing per job, and whether it saw a price, but not the price.
- Every history row stores the last time that fact was seen before, so the period of uncertainty is explicit. Price and stock are confirmed separately, because a sold-out page may show no price.
- Every history row keeps the seller's wording and the parser version, so it can be explained later.
- `listings` keeps the current values, written in the same transaction.

## Strongest alternative

**One row per listing per day with price, stock and status.** It is simpler to write and query, and 54 rows a day is trivial. It repeats unchanged prices, invites failed days to be filled with old values, and makes a price event something to be calculated rather than recorded.

## Trade-offs and cost

- Reconstruction logic is needed, and must be tested against the [worked trace](../analytics/prices.md#worked-trace).
- Current values are duplicated and need an integrity check.
- `listing_checks` still adds a daily row. It is the smallest record that makes gaps provable.

## Reconsider when

`listing_checks` becomes a storage or query problem. By estimate, that is far beyond the pilot.

## Migration path

Summarize checks into gap intervals, verify them against the originals, then remove old check rows. A daily view can be generated from change rows at any time.
