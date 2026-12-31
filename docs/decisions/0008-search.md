# 0008 · Search with parsed tokens and indexed lookups

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

Buyers search by brand, code and colour. The catalogue is a few dozen variants. Codes need exact handling.

## Recommendation

Parse the query into brand, code, colour and volume. Look each up with ordinary unique indexes. Require every recognized part to match. Suggest known codes one edit away when a code is unknown.

## Strongest alternative

**PostgreSQL trigram search** ([pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)). It tolerates misspelling and needs no extra service. For short codes it is a poor fit: "GT52" and "GT53" share most of their characters but are different products.

Full-text search was also considered. It is built for language and word forms, not for part numbers.

## Trade-offs and cost

- Long natural-language queries are handled only through their recognized words.
- The colour and brand word lists must be maintained.

## Reconsider when

At least 10% of real searches, from a sample of 200 or more, return nothing although the bottle exists in the catalogue. Or when a new category is searched mainly by descriptive names.

## Migration path

Add a trigram index on display names for the "no result" case only, and keep exact lookup first. A separate search engine is considered only if PostgreSQL misses the [response target](../product/brief.md#non-functional-requirements) after tuning. Identity decisions never use search.
