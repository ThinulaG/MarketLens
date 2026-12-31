# 0012 · Test offline first, against real PostgreSQL

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

Tests must not depend on a store, or burden one. Matching must not regress quietly. Correctness relies on database behaviour.

## Recommendation

- Fictional fixtures for every rule and failure. Real page samples only with permission.
- A labelled evaluation set that blocks unreviewed outcome changes.
- Integration tests on real PostgreSQL.
- Frontend types generated from the API contract, so a mismatch fails before any browser test.
- A few component tests for price, time and state wording.
- A small number of browser tests for the main journeys, using Playwright **as a test tool only**.
- Restore drills on a schedule.

## Strongest alternative

**Automated tests against live sources.** They would notice layout changes at once. They would also be unreliable, add requests the seller did not agree to, and fail for reasons unrelated to the code.

## Trade-offs and cost

- Fixtures can drift from reality. Production [health rules](../data-pipeline/ingestion.md#source-health) detect that instead.
- CI needs a PostgreSQL service, Node.js and one browser.

## Reconsider when

CI regularly takes over 10 minutes, or a defect reaches production that fixtures could not have shown.

## Migration path

Add refreshed, permitted samples as sources change. Split slow browser tests into a nightly run if needed. The strategy is in the [quality guide](../engineering/quality.md#test-strategy).
