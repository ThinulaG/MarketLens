# 0005 · Match with deterministic rules and human confirmation

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

A wrong colour or an aftermarket bottle in a comparison is worse than a missing offer. The volume is small enough to check everything.

## Recommendation

- Match only on explicit evidence: an active manufacturer identifier, or brand, family, colour and volume together.
- Exclusions run first. Any conflict or missing fact stops automatic matching.
- The originality claim must come from the seller's words.
- A person confirms every match before it is public.
- Rules record a version and a reason code.

## Strongest alternative

**Text similarity with a threshold**, possibly using a language model or embeddings. It handles unusual wording better. However, "GT52 cyan" and "GT52 magenta" are nearly identical as text, so similarity is weakest exactly where identity matters most. It would also need labelled data that does not exist.

## Trade-offs and cost

- More items in the review queue, and curated codes to maintain.
- Human confirmation does not scale. That is accepted for the pilot and measured.

## Reconsider when

At least 300 consecutive confirmed decisions contain no error. Confirmation could then become sampled for `M_MPN_EXACT` only. If review takes more than about two hours a week, improve the rules or aliases first.

## Migration path

A future model may **suggest** candidates inside the review screen. It must not write matches. The decision table already records who or what decided. Rules are in [matching](../data-pipeline/matching.md).
