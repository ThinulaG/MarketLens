# 0003 · Separate family, variant, listing, seller and source

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

Compare only identical bottles. Count distinct sellers honestly. Correct mistakes without damaging price history.

## Recommendation

- A **product** is a family (HP GT52). A **variant** is one sellable bottle (cyan, 70 mL, single). A **listing** is one seller's offer on one source.
- Price and stock history belong to the listing.
- Match decisions are append-only and state the [period they cover](../database/schema.md#assignment-periods), with a start and an optional end.
- Sellers are separate from sources.
- Manufacturer identifiers are separate rows with their own evidence and approval state.

## Strongest alternative

**Group listings by a generated text key** such as `hp-gt52-cyan-70`. It needs far fewer tables. It cannot represent unverified or conflicting evidence, regional part numbers, or a correction with history.

**A new listing whenever a page is reused.** This would avoid assignment periods. It needs a clear rule for when a page stops being the same listing, and the page's own ID would no longer be unique. Periods keep one row per offer.

## Trade-offs and cost

Seventeen tables is a lot for a few dozen listings. Each added table is justified in the [schema](../database/schema.md#evaluating-the-starting-eight-tables). The cost is mostly in the first migrations and seed data.

`sellers` will look redundant while every source is a single shop. It is kept because splitting it out later would touch every listing and every seller count.

## Reconsider when

A table is still unused at the end of the pilot. Remove it then.

## Migration path

Merges, splits and reassignments are [defined operations](../database/schema.md#corrections-without-losing-price-history). A marketplace source uses the same model, with several sellers on one source.
