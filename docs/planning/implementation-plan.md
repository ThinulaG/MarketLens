# Implementation plan

**Status:** Proposed · **Authoritative for:** tasks, dependencies, priorities, risks and progress · **Last reviewed:** 2026-12-31

Nothing here has been started. Tick a box only when the [definition of done](../engineering/quality.md#definition-of-done) is met. Task IDs are permanent: never renumber or reuse one. Tasks appear in dependency order, so a later addition such as ML-023 can come before a lower number. Gaps in the numbering leave room for additions.

**Priority:** P0 must be done in full. P1 is needed too, but a simpler version is acceptable if effort runs short. P2 can wait. No task is P2 today, because deferred ideas live in [future upgrades](future-upgrades.md).
**Size:** S is one focused change or document. M is several files with tests. L is several screens or modules, so consider splitting it. Sizes compare tasks with each other; they are not time estimates.

## Path at a glance

```mermaid
flowchart TB
    a["001<br/>Approve scope"] --> x["004, 005<br/>Fixtures and labels"]
    a --> f["010, 011, 012<br/>Repository and schema"]
    x --> f
    x --> m["013, 014<br/>Normalizer and matcher"]
    f --> m
    f --> u["023<br/>Frontend foundation"]
    f --> c["017, 018, 019<br/>Comparison, search, API"]
    c --> pg["020<br/>Public pages"]
    u --> pg
    m --> r["015, 016<br/>Recorder and fixture ingest"]
    m --> d["021<br/>Decisions"]
    r --> ga{{"022 · Gate A"}}
    pg --> ga
    d --> ga
    r --> j["030, 031, 032<br/>Jobs, safe client, alerts"]
    p["002, 003<br/>Permission and<br/>manufacturer data"] --> l["036, 037, 038<br/>Two live sources (Gate B)<br/>and overlap audit"]
    ga --> l
    j --> l
    ga --> h["033, 034, 035<br/>Review screens, host, backup"]
    l --> w["039<br/>7-day run"]
    h --> w
    w --> t["040, 041, 042, 043<br/>Third source, corrections,<br/>live evaluation"]
    t --> e["044<br/>14-day pilot"]
    e --> gc{{"054 · Gate C and launch"}}
    h --> k["050, 051, 052, 053<br/>Release checks"]
    k --> gc
```

Tasks are grouped here to keep the picture readable. The exact prerequisites are in each task.

**Critical path** (the longest chain of prerequisites, 16 tasks):
ML-001 → ML-010 → ML-011 → ML-012 → ML-017 → ML-019 → ML-020 → ML-022 → ML-036 → ML-037 → ML-038 → ML-039 → ML-041 → ML-043 → ML-044 → ML-054.
ML-004 can replace ML-010 at the same length, so both matter early.

**Waiting time that work cannot shorten:** seller replies where a store's terms restrict collection or are unclear (ML-002, ML-040), a 7-day run (ML-039) and a 14-day run (ML-044).

**Can run in parallel**

- ML-002 and ML-003 need no code and can start today, beside ML-001.
- After ML-010: the frontend foundation (ML-023), the outbound client (ML-031), and the normalizer (ML-013) once fixtures exist.
- After ML-012: the recorder (ML-015) and comparison (ML-017).
- After ML-022: private hosting (ML-034) beside the first adapter (ML-036).
- After ML-020: public information pages (ML-052).

**An early demonstration.** Within Milestone 1, build the thinnest working path first: one ink family, two sellers, confirmation by command, one search page, the comparison, and history as a table. Then add the remaining cases, states and the chart. This changes the order of work, not what each task must deliver.

**Independent review.** The [review of 2026-12-31](../reviews/initial-architecture-review.md) raised R-01 to R-12. The [response](../reviews/initial-architecture-review-response.md) shows where each one was handled and what still needs evidence.

## Milestone 0: decide and verify

<a id="ml-001"></a>
### ML-001 Approve scope and proposed decisions

- [ ] **P0 · S · Needs:** none
- **Outcome:** the owner has accepted, changed or rejected each proposal, so building can start on firm ground.
- **Deliverables:** statuses updated in the 12 ADRs still Proposed; the working rules in ADR 0009 confirmed; answers recorded for Q-05 and Q-06. The owner has already decided on Next.js and on what counts as permission (Q-01, Q-15).
- **Docs:** [brief](../product/brief.md), [decisions](../decisions/README.md), [open questions](open-questions.md)
- **Tests:** link check passes.
- **Accept when:** no ADR that affects Milestone 1 is still Proposed.

<a id="ml-002"></a>
### ML-002 Assess access for the first two sources

- [ ] **P0 · M · Needs:** none
- **Outcome:** we know whether CartridgeHouse.lk and TheLaptopAccessories.lk may be used, and how.
- **Deliverables:** the terms and robots guidance of each, read by hand first; a completed onboarding checklist for each; permission requests sent by the owner where the terms restrict collection or are unclear; dated outcomes; who the seller is and whether the two shops are independent; a hand count of eligible listings and shared variants.
- **Docs:** [source feasibility](../research/source-feasibility.md#candidate-assessment), [permission to collect](../data-pipeline/ingestion.md#permission-to-collect)
- **Tests:** none automated. Every "Missing" or "Unknown" cell for the two sources has an answer and a date.
- **Accept when:** each source is recorded as approved, rejected or waiting, and the fallback plan has been started for any rejection.

<a id="ml-003"></a>
### ML-003 Verify manufacturer reference data

- [ ] **P0 · M · Needs:** none
- **Outcome:** each planned variant has manufacturer evidence for brand, code, colour, volume and part number.
- **Deliverables:** a reference table with a link and date per row; unverified rows marked draft; a recommended answer for Q-04. For bottles whose product page gives no volume, such as Epson 003 and Canon GI-790, search the manufacturer's regional sites, data sheets and manuals. List any brand left with too few usable bottles.
- **Docs:** [manufacturer facts](../research/source-feasibility.md#what-manufacturers-publish), [catalogue rules](../data-pipeline/matching.md#reference-catalogue-rules)
- **Tests:** a second read of every row against its source.
- **Accept when:** every active row has evidence of an [accepted kind](../database/schema.md#catalogue-evidence), none relies on a seller's page or a photo, and the owner has decided what to do about any brand with too few.

<a id="ml-004"></a>
### ML-004 Create the fictional catalogue and listing fixtures

- [ ] **P0 · M · Needs:** ML-001
- **Outcome:** everyone tests against the same small, fictional world.
- **Deliverables:** fixture catalogue; Alpha and Beta pages for MC-01 to MC-09 and MC-11 to MC-16; a Gamma page for MC-10; later versions that produce the worked price trace, including the out-of-stock page with no price; a held price followed by a failure; a page reused for another bottle; one page with two colour options; a page that never parses; failure pages. Catalogue evidence is marked as `fixture`.
- **Docs:** [worked cases](../data-pipeline/matching.md#worked-cases), [worked trace](../analytics/prices.md#worked-trace)
- **Tests:** a check that every fixture uses a `.example` domain.
- **Accept when:** each MC case, each trace step and each [boundary case](../engineering/quality.md#boundary-and-integrity-cases-that-must-exist) that needs a page has a fixture that names it.

<a id="ml-005"></a>
### ML-005 Label the matching evaluation set

- [ ] **P0 · S · Needs:** ML-004
- **Outcome:** correct answers exist before the matcher does.
- **Deliverables:** 60 labelled cases: 24 matched, 14 needs_review, 22 excluded, including at least 25 hard negatives.
- **Docs:** [evaluation set](../data-pipeline/matching.md#labelled-evaluation-set-version-1)
- **Tests:** counts and labels are validated automatically once ML-010 exists.
- **Accept when:** the owner has checked every label, and each reason code used by a rule appears at least once.

## Milestone 1: two-seller comparison on fixtures

<a id="ml-010"></a>
### ML-010 Bootstrap the repository

- [ ] **P0 · M · Needs:** ML-001
- **Outcome:** a new checkout can run the tests and start an empty API and an empty frontend.
- **Deliverables:** `backend/` and `frontend/` layout, pinned dependencies for both, lint, types, tests, local PostgreSQL, CI, and setup steps in the README.
- **Docs:** [repository structure](../architecture/overview.md#proposed-repository-structure), [conventions](../engineering/quality.md#coding-conventions)
- **Tests:** CI runs one passing test per layer, and a production build of the frontend. A module-dependency test exists.
- **Accept when:** setup works from the README alone, and CI blocks outbound network access in tests.

<a id="ml-011"></a>
### ML-011 Build the catalogue schema and loader

- [ ] **P0 · M · Needs:** ML-004, ML-010
- **Outcome:** reviewed reference data loads repeatably.
- **Deliverables:** migration for the seven catalogue tables; a repeatable loader that reports changes.
- **Docs:** [schema](../database/schema.md)
- **Tests:** constraints; loading twice changes nothing; "003" keeps its zeros; an active variant without evidence, or with a kind that is not accepted, is refused; the normal loader refuses `fixture` evidence.
- **Accept when:** HP GT52 cyan loads as variant `hp-gt52-cyan-70ml` with an active M0H54AA and a pending M0H54AE.

<a id="ml-012"></a>
### ML-012 Build the listing, history and decision schema

- [ ] **P0 · M · Needs:** ML-011
- **Outcome:** offers, history and decisions have a safe home.
- **Deliverables:** migration for the other ten tables; the integrity-check command.
- **Docs:** [schema](../database/schema.md#data-dictionary)
- **Tests:** each constraint is shown to reject bad data; upgrade from the previous migration.
- **Accept when:** every rule in the data dictionary is enforced by the database or by a named integrity check.

<a id="ml-013"></a>
### ML-013 Build the ink normalizer

- [ ] **P0 · M · Needs:** ML-004, ML-010
- **Outcome:** seller text becomes explicit attributes, with the text that produced each.
- **Deliverables:** shared text rules; ink rules for codes, colour, volume, pack, originality and printer lists.
- **Docs:** [normalization](../data-pipeline/matching.md#normalization)
- **Tests:** the normalized fields of MC-01 to MC-16; the substring table; empty and very long input.
- **Accept when:** "515" and "L3110" are never read as ink codes.

<a id="ml-014"></a>
### ML-014 Build the deterministic matcher

- [ ] **P0 · M · Needs:** ML-005, ML-013
- **Outcome:** each listing gets one outcome and one reason code.
- **Deliverables:** pure decision function; rules version; evaluation report with counts.
- **Docs:** [decision order](../data-pipeline/matching.md#decision-order), [measures](../data-pipeline/matching.md#measures)
- **Tests:** MC-01 to MC-16; the full evaluation set as a regression test; the [order of reasons](../data-pipeline/matching.md#when-several-reasons-apply) when several apply.
- **Accept when:** there are no wrong automatic matches, no eligible listing is excluded, and at least 22 of 24 are matched.

<a id="ml-015"></a>
### ML-015 Build the observation recorder

- [ ] **P0 · M · Needs:** ML-012
- **Outcome:** an observation updates state and history exactly once.
- **Deliverables:** one transactional operation for success and one for failure; price evidence; price holds; seller's wording kept with each history row.
- **Docs:** [worked trace](../analytics/prices.md#worked-trace), [pages that show no price](../analytics/prices.md#a-page-that-shows-no-price), [held prices](../data-pipeline/ingestion.md#held-prices), [idempotency](../data-pipeline/ingestion.md#idempotency)
- **Tests:** the seven trace steps compared row by row; "call for price"; replay after a commit; older and equal-time results, both success and failure; the 50% boundary; every row of the hold table; concurrent writes.
- **Accept when:** the database holds exactly P1–P3 and S1–S3 after the trace, and step 4 did not move `last_price_observed_at`.

<a id="ml-016"></a>
### ML-016 Run fixture adapters end to end

- [ ] **P0 · M · Needs:** ML-014, ML-015
- **Outcome:** one offline command turns saved pages into matched listings with history.
- **Deliverables:** adapter contract; Alpha, Beta and Gamma fixture adapters; fixture runner. Gamma exists only for MC-10 at this stage.
- **Docs:** [adapter contract](../data-pipeline/ingestion.md#adapter-contract)
- **Tests:** discovery and parsing for each fixture; two options on one page become two listings, with and without tracking parameters; changed layout gives a parse failure; a page that never parses stays in `unread_pages`; AT-07.
- **Accept when:** every MC case ends in its documented first state without network access.

<a id="ml-017"></a>
### ML-017 Build comparison and eligibility

- [ ] **P0 · M · Needs:** ML-012
- **Outcome:** one place decides what is visible, eligible and lowest.
- **Deliverables:** freshness, eligibility reasons, seller counting, range, spread and badge; history reconstruction with separate price and stock gaps; the public history rule. The function for assignment periods is written here in `matching`, and ML-021 adds the operations that change them.
- **Docs:** [prices](../analytics/prices.md)
- **Tests:** boundary times; zero, one, two and three sellers; ties; two listings from one seller; unconfirmed and unpublished offers; hold then failure; an open gap; a gap closed at an unchanged price; first, changed and carried points; each condition of the [public history rule](../analytics/prices.md#which-history-is-public) on its own.
- **Accept when:** results equal the worked numbers: 150.00 and 6.1%; 540.00 and 22.0%.

<a id="ml-018"></a>
### ML-018 Build search

- [ ] **P0 · M · Needs:** ML-011, ML-013
- **Outcome:** a buyer's words lead to the right variant.
- **Deliverables:** query parser, lookup, order, suggestions and notices.
- **Docs:** [search behaviour](../backend/api.md#search-behaviour)
- **Tests:** three spellings of the main query; part number; colour only; unknown code; out-of-scope words; hostile input.
- **Accept when:** "HP GT52 cyan" returns exactly one variant, and "GT25" suggests GT52 without returning it as a result.

<a id="ml-019"></a>
### ML-019 Expose the public API

- [ ] **P0 · M · Needs:** ML-017, ML-018
- **Outcome:** the documented contract works.
- **Deliverables:** four public endpoints, problem responses, stored OpenAPI file.
- **Docs:** [API](../backend/api.md)
- **Tests:** contract; validation; no internal field in any public response; AT-10 on every public endpoint, including history addresses called directly.
- **Accept when:** the response for the main example matches the documented one in shape and values, and every state in the [wording table](../frontend/design.md#states-and-wording) can be shown from the response alone.

<a id="ml-023"></a>
### ML-023 Lay the frontend foundation

- [ ] **P0 · M · Needs:** ML-010
- **Outcome:** pages can be built quickly and safely on agreed foundations.
- **Deliverables:** page shell; theme values; API client with caching off; type generation from the OpenAPI file, using the documented example until ML-019 is ready; price and time formatting; security policy header; not-found and error pages; a check that rejects the features not used.
- **Docs:** [ADR 0009](../decisions/0009-frontend.md), [building it with Next.js](../frontend/design.md#building-it-with-nextjs), [design system](../frontend/design.md#design-system)
- **Tests:** formatting, including midnight in Colombo; the page loads with no security policy violation; an API failure shows the error page; the feature check fails on a sample violation.
- **Accept when:** a sample page shows the documented example response with JavaScript turned off.

<a id="ml-020"></a>
### ML-020 Build the public pages

- [ ] **P0 · L · Needs:** ML-019, ML-023
- **Outcome:** a buyer can complete the first journey on a phone.
- **Deliverables:** home and search, results, variant page, price history, all listed states.
- **Docs:** [frontend design](../frontend/design.md)
- **Tests:** UI flow; every state; no JavaScript; real 404 and 308 statuses; automated accessibility scan; hostile titles.
- **Accept when:** at 360 px wide both offers show every required field without horizontal scrolling.

<a id="ml-021"></a>
### ML-021 Record decisions and confirmations

- [ ] **P0 · M · Needs:** ML-012, ML-014
- **Outcome:** the operator can confirm, match, exclude, hold and correct from the command line.
- **Deliverables:** decision service with version check and [assignment periods](../database/schema.md#assignment-periods); simple commands. Screens come in ML-033.
- **Docs:** [corrections](../database/schema.md#corrections-without-losing-price-history), [decision actions](../backend/api.md#internal-endpoints)
- **Tests:** AT-09; stale version refused; a rule cannot overwrite a manual decision; page reuse splits history at the right time, also at an unchanged price; correcting only the first period leaves the later one alone; decisions with equal times resolve the same way every run.
- **Accept when:** correcting MC-10 moves its history and keeps both decisions, and a second seller's rows are identical before and after every correction.

<a id="ml-022"></a>
### ML-022 Pass Gate A

- [ ] **P0 · S · Needs:** ML-016, ML-020, ML-021
- **Outcome:** the first milestone is proven on fixtures.
- **Deliverables:** AT-01 to AT-10 automated; a short result note with evaluation counts.
- **Docs:** [acceptance tests](../engineering/quality.md#acceptance-tests)
- **Tests:** AT-01 to AT-10 in CI.
- **Accept when:** the owner completes the buyer journey by hand and agrees that it is clear.

## Milestone 2: repeatable collection from two permitted sources

<a id="ml-030"></a>
### ML-030 Add the job lifecycle

- [ ] **P0 · M · Needs:** ML-016
- **Outcome:** a daily run survives failures and restarts.
- **Deliverables:** due-source selection, job states, advisory lock, retries and resume.
- **Docs:** [scheduling and jobs](../data-pipeline/ingestion.md#scheduling-and-jobs)
- **Tests:** AT-11; third attempt is the last; unread pages are tried again after a restart, even when no longer in the product list; excluded listings are skipped unless changed; missed days are not replayed; two processes compete.
- **Accept when:** killing the process between two listings causes no loss and no duplicate.

<a id="ml-031"></a>
### ML-031 Build the guarded outbound client

- [ ] **P0 · M · Needs:** ML-010
- **Outcome:** ingestion can contact only what is approved, slowly and safely.
- **Deliverables:** host allow list, address checks, redirect rules, size and time limits, robots handling, request gap, daily budget.
- **Docs:** [outbound requests](../operations/deployment.md#outbound-requests), [default limits](../data-pipeline/ingestion.md#default-limits)
- **Tests:** against a local test server: private address, foreign redirect, oversized and slow responses, `Retry-After`, robots 4xx and 5xx.
- **Accept when:** no code path can send a request outside this client.

<a id="ml-032"></a>
### ML-032 Add source health and alerts

- [ ] **P1 · M · Needs:** ML-030
- **Outcome:** the operator learns of a failure without looking for it.
- **Deliverables:** health rules, one alert channel, external heartbeat.
- **Docs:** [source health](../data-pipeline/ingestion.md#source-health), [monitoring](../operations/deployment.md#monitoring)
- **Tests:** AT-12; a drill for each rule, including a stopped timer.
- **Accept when:** every drill alerts within the NFR-05 limits, and no alert contains personal data.

<a id="ml-033"></a>
### ML-033 Build the internal review and source screens

- [ ] **P1 · L · Needs:** ML-019, ML-021, ML-030
- **Outcome:** daily review is quick and private.
- **Deliverables:** internal API with its own password check; queue, single-listing view with its periods, and sources, jobs and unread pages view in the Next.js application.
- **Docs:** [internal review](../frontend/design.md#internal-review), [internal endpoints](../backend/api.md#internal-endpoints)
- **Tests:** each action; conflict message; keyboard only; pages and API return 404 on the public address; the API refuses a missing password and another origin; the pages contain no review data before the browser asks for it.
- **Accept when:** the operator can decide MC-07 using only the keyboard.

<a id="ml-034"></a>
### ML-034 Provision the private host

- [ ] **P0 · M · Needs:** ML-022
- **Outcome:** the application runs continuously and only the operator can reach it.
- **Deliverables:** server, both application containers, private networks, timer, TLS, release and rollback process, runbooks, and a memory measurement.
- **Docs:** [deployment](../operations/deployment.md)
- **Tests:** release and rollback rehearsal; port scan from outside; restart after a reboot; the frontend container cannot reach PostgreSQL or the internet.
- **Accept when:** a deliberately broken release is rolled back using the runbook, and at least 25% of memory is free in normal use or the larger server is chosen.

<a id="ml-035"></a>
### ML-035 Prove backup and restore

- [ ] **P0 · S · Needs:** ML-034
- **Outcome:** losing the server does not mean losing the history.
- **Deliverables:** daily encrypted off-site backup, retention, alert, first restore record.
- **Docs:** [backup and recovery](../operations/deployment.md#backup-and-recovery)
- **Tests:** full restore on another machine; integrity checks; row counts.
- **Accept when:** the restore finishes within 4 hours and the test page shows the same history.

<a id="ml-036"></a>
### ML-036 Onboard the first live source

- [ ] **P0 · M · Needs:** ML-002, ML-003, ML-022, ML-030, ML-031
- **Outcome:** one permitted source passes Gate B.
- **Deliverables:** adapter; samples, kept outside the repository if the store's terms are silent; supervised dry-run record; a decision for every listing.
- **Docs:** [Gate B](../product/brief.md#three-gates-kept-separate), [ingestion](../data-pipeline/ingestion.md)
- **Tests:** adapter tests on samples; request count within budget.
- **Accept when:** the terms were read again just before the first live run and the access record is current and names the seller, every discovered listing is decided or on hold, every unread page is settled or dismissed with a reason, and nothing is public.

<a id="ml-037"></a>
### ML-037 Onboard the second live source

- [ ] **P0 · M · Needs:** ML-036
- **Outcome:** a second permitted source passes Gate B.
- **Deliverables:** as ML-036, plus a note on what the second adapter could reuse.
- **Docs:** [Gate B](../product/brief.md#three-gates-kept-separate), [ingestion](../data-pipeline/ingestion.md)
- **Tests:** adapter tests on samples; request count within budget; the first source's tests are unchanged.
- **Accept when:** the ML-036 acceptance criteria hold for this source, with no change to core modules, or with each such change explained.

<a id="ml-038"></a>
### ML-038 Audit real overlap

- [ ] **P0 · M · Needs:** ML-033, ML-037
- **Outcome:** we know how many variants two sellers really share.
- **Deliverables:** a dated overlap report by variant with counts; every match confirmed.
- **Docs:** [source feasibility](../research/source-feasibility.md#verification-gaps)
- **Tests:** integrity checks return nothing.
- **Accept when:** the count is compared with the threshold of 5 and the owner decides to continue, replace a source or stop.

<a id="ml-039"></a>
### ML-039 Run two sources for 7 days

- [ ] **P0 · S · Needs:** ML-032, ML-035, ML-038
- **Outcome:** daily collection works without daily attention.
- **Deliverables:** 7 consecutive daily slots per source; log of failures, alerts and review time.
- **Docs:** [ingestion](../data-pipeline/ingestion.md)
- **Tests:** daily integrity checks.
- **Accept when:** every slot has a recorded result, every failure raised the right alert, and no failure changed a price.

## Milestone 3: auditable three-source pilot

<a id="ml-040"></a>
### ML-040 Assess access for the third source

- [ ] **P0 · S · Needs:** ML-002
- **Outcome:** we know whether Techin.lk may be used.
- **Deliverables:** a completed onboarding checklist, starting with the terms; a permission request by the owner if the terms restrict collection or are unclear, and its dated outcome; who the seller is and whether it is independent of the first two; a hand count of eligible listings and variants shared with them.
- **Docs:** [source feasibility](../research/source-feasibility.md#candidate-assessment), [onboarding](../data-pipeline/ingestion.md#onboarding-a-source)
- **Tests:** none automated. Every "Missing" or "Unknown" cell for this source has an answer and a date.
- **Accept when:** it is approved, or a replacement has been chosen through the fallback plan.

<a id="ml-041"></a>
### ML-041 Onboard the third source

- [ ] **P0 · M · Needs:** ML-039, ML-040
- **Outcome:** adding a source is shown to be routine.
- **Deliverables:** as ML-036, plus a record of the effort and of any rule changes.
- **Docs:** [ingestion](../data-pipeline/ingestion.md)
- **Tests:** as ML-036; evaluation counts unchanged or explained.
- **Accept when:** Gate B passes and the first two sources are unaffected.

<a id="ml-042"></a>
### ML-042 Add variant merge and split

- [ ] **P1 · M · Needs:** ML-021
- **Outcome:** catalogue mistakes can be corrected safely.
- **Deliverables:** merge and split commands with a preview; redirect for merged variants.
- **Docs:** [corrections](../database/schema.md#corrections-without-losing-price-history)
- **Tests:** history before and after; redirect; rehearsal on a restored copy.
- **Accept when:** a merge followed by a split returns every listing to its original variant.

<a id="ml-043"></a>
### ML-043 Evaluate matching on live listings

- [ ] **P0 · S · Needs:** ML-041
- **Outcome:** match quality is measured, not assumed.
- **Deliverables:** a second labelled set from permitted listings; counts for every measure.
- **Docs:** [measuring quality](../data-pipeline/matching.md#measuring-quality)
- **Tests:** the set becomes a regression test.
- **Accept when:** there are no wrong automatic matches, or each one led to a rule fix and a repeated evaluation.

<a id="ml-044"></a>
### ML-044 Run the 14-day pilot and audit

- [ ] **P0 · M · Needs:** ML-042, ML-043
- **Outcome:** the pilot milestone in the brief is proven.
- **Deliverables:** 14 consecutive daily slots; a 20-offer audit; freshness result; review time; pilot report.
- **Docs:** [Milestone 3](../product/brief.md#milestone-3-a-repeatable-auditable-pilot), [data quality](../engineering/quality.md#data-quality)
- **Tests:** NFR-03 and NFR-04 measured with counts.
- **Accept when:** NFR-04 is met with **no exception**: no known wrong match is public, and every public match is confirmed. Listings that cannot be settled are unpublished first and reported separately. NFR-03 is met, or the owner accepts a documented exception for freshness only.

## Milestone 4: public release

<a id="ml-050"></a>
### ML-050 Verify accessibility

- [ ] **P0 · M · Needs:** ML-020, ML-033
- **Outcome:** the pages are usable by keyboard and screen reader.
- **Deliverables:** test record and fixes.
- **Docs:** [accessibility](../frontend/design.md#accessibility)
- **Tests:** automated scan; keyboard; one screen reader; 200% text; 320 px width.
- **Accept when:** no known WCAG 2.2 AA failure remains on public pages.

<a id="ml-051"></a>
### ML-051 Review security

- [ ] **P0 · M · Needs:** ML-033, ML-034
- **Outcome:** the controls are tested, not only written.
- **Deliverables:** a checked list of every control, and fixes.
- **Docs:** [security](../operations/deployment.md#security)
- **Tests:** external scan; headers; injection; outbound limits; database roles; container isolation; blocked frontend addresses; an urgent-patch drill for Next.js; secret scan of history.
- **Accept when:** each control has evidence, and no high-severity finding is open.

<a id="ml-052"></a>
### ML-052 Publish coverage, method and contact pages

- [ ] **P0 · S · Needs:** ML-020
- **Outcome:** buyers and sellers understand what MarketLens does.
- **Deliverables:** coverage page: sources, method, exclusions, originality wording, privacy, removal contact.
- **Docs:** [states and wording](../frontend/design.md#states-and-wording), [removal requests](../data-pipeline/ingestion.md#removal-requests)
- **Tests:** a rehearsed removal request, including deletion of stored history if Q-07 is decided that way, and a restore of an older backup that must not bring the source back.
- **Accept when:** unpublishing a source clears it from every page at the next request and from the public API within 60 seconds, history included.

<a id="ml-053"></a>
### ML-053 Check performance

- [ ] **P1 · S · Needs:** ML-034
- **Outcome:** the response targets are measured.
- **Deliverables:** load and page-speed results with date and method.
- **Docs:** [non-functional requirements](../product/brief.md#non-functional-requirements)
- **Tests:** NFR-01 and NFR-02.
- **Accept when:** the targets are met, or a cause and decision are recorded.

<a id="ml-054"></a>
### ML-054 Pass Gate C and launch

- [ ] **P0 · S · Needs:** ML-044, ML-050, ML-051, ML-052, ML-053
- **Outcome:** the owner makes an informed release decision.
- **Deliverables:** a signed-off Gate C checklist; public access switched on.
- **Docs:** [Gate C](../product/brief.md#three-gates-kept-separate)
- **Tests:** smoke test from outside; first-day monitoring.
- **Accept when:** every Gate C condition has linked evidence and the owner approves. A known wrong or unconfirmed public match fails the gate, whatever else is signed.

## Risks

| Risk | Likelihood | Impact | Response | Early sign |
| --- | --- | --- | --- | --- |
| Store terms restrict collection, and sellers refuse or do not reply | Medium | High | Read the terms now (ML-002). Build on fixtures. Use the fallback plan. | Restrictive terms at either first source |
| Collecting under silent terms proves to be a legal problem | Unknown | High | Get local advice before the first such run (Q-08). These sources can be paused together. | Advice against it, or a formal complaint |
| A seller objects to being included, or changes its terms | Medium | Medium | Stop at once, removal route, terms read again every 90 days | A complaint, a block or edited terms |
| Two shops turn out to be one seller | Low | High | Record who sells at each shop (ML-002). One business is one row in `sellers`, so it counts once. | Shared address, phone number or company name |
| Real overlap is too small | Medium | High | Count by hand in ML-002, confirm in ML-038 | Shared codes but different volumes |
| A wrong match reaches buyers | Low | High | Conflict rules, confirmation, corrections, audit | A manual decision with a weak note |
| Sellers rarely state originality | Medium | Medium | Hold for review; ask the seller to clarify the page | Many `R_ORIGINALITY_MISSING` |
| Volumes cannot be verified, leaving few Epson or Canon bottles | Medium | High | Do ML-003 early. Search all of the manufacturer's publications. Keep the rest as drafts. The owner decides about the brand. | No publication with a volume for a main bottle |
| Page layouts change | Medium | Medium | Health rules, samples, last known values with their dates | Required-field rate falls |
| Frontend patching takes too much time | Medium | Medium | Features not used, container isolation, a [patching routine](../operations/deployment.md#patching) | More than 2 hours a month |
| Too much is built before value is proven | Medium | Medium | Gate A before any live source | Work starting on M3 tasks early |
| Low demand for ink comparison | Medium | Medium | Talk to buyers before expanding (Q-14) | No return visits |
| One-person dependency | High | Medium | Runbooks, small design, restorable backups | Alerts unanswered |

Likelihood and impact are judgements.
