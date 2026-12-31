# 0002 · Onboard two overlapping sources first, with permission

**Status:** Proposed. One part is decided: the owner answered on 2026-12-31 that a store's terms must allow collection, and that silent terms count as allowed. · **Date:** 2026-12-31

## Drivers

Cross-store matching is the main risk and needs two sources that sell the same bottles. Permission is unknown for all candidates.

## Recommendation

1. Build on fictional fixtures while permission is unresolved.
2. Assess CartridgeHouse.lk and TheLaptopAccessories.lk first, because earlier research reported 15 overlapping products between them.
3. Collect nothing until an access record exists. **The store's terms must allow collection, and terms that say nothing count as allowed** (owner's decisions). Where the terms restrict it, only the seller's written permission is enough. The full rule is under [permission to collect](../data-pipeline/ingestion.md#permission-to-collect).
4. Add Techin.lk only after the two-source workflow has run cleanly.

## Strongest alternative

**Onboard all three at once.** This gives more offers sooner. It also means debugging three adapters before knowing whether matching works.

**Permission standards.** The first draft proposed written permission from every seller. That is slower, but leaves less room for a later objection. The owner chose to rely on the store's terms ([Q-01](../planning/open-questions.md#q-01)). The second draft would still have asked sellers whose terms are silent. The owner chose to treat silence as allowed ([Q-15](../planning/open-questions.md#q-15)), which is faster and carries more legal and relationship risk.

## Trade-offs and cost

- A source whose terms allow collection, or say nothing about it, can start without waiting for a reply. Others still wait. The fixture milestone waits for neither.
- A seller may object, most likely where its terms are silent. MarketLens then stops.
- No local legal advice has been taken on collecting under silent terms ([Q-08](../planning/open-questions.md#q-08)).
- Terms can change without notice, so someone must read them again every 90 days.
- The order rests on earlier observations that may be out of date.

## Reconsider when

The terms of either first source restrict collection, legal advice goes against relying on silence, a source refuses or does not reply within the period the owner sets, or the two share fewer than five verified variants.

## Migration path

Follow the [fallback plan](../research/source-feasibility.md#fallback-plan). Each source is one adapter and one row, so replacing one does not affect the rest.
