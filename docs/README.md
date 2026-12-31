# Documentation map

**Last reviewed:** 2026-12-31

Each subject has one authoritative page. Other pages link to it and do not repeat it. If two pages disagree, the authoritative one wins, and the other should be fixed.

## Reading order

**First visit, about the product:** 1 → 2 → 3.
**Before writing code:** add 4 to 9, then the task you are working on.

| # | Document | Authoritative for | Status |
| ---: | --- | --- | --- |
| 1 | [Product brief](product/brief.md) | Vision, scope, requirements, milestones, gates | Proposed |
| 2 | [Implementation plan](planning/implementation-plan.md) | Tasks, order, risks, progress | Proposed |
| 3 | [Decision records](decisions/README.md) | Why each choice was made | 13 records: 1 Accepted, 12 Proposed |
| 4 | [Architecture overview](architecture/overview.md) | Boundaries, modules, processes, failure modes | Proposed |
| 5 | [Database schema](database/schema.md) | Tables, constraints, corrections, retention | Proposed |
| 6 | [Matching](data-pipeline/matching.md) | Identity rules, exclusions, worked cases, quality | Proposed |
| 7 | [Ingestion](data-pipeline/ingestion.md) | Sources, adapters, jobs, retries, health | Proposed |
| 8 | [Prices](analytics/prices.md) | Price meaning, freshness, history, statistics | Proposed |
| 9 | [Engineering quality](engineering/quality.md) | Conventions, Git, tests, definition of done | Proposed |
| 10 | [Backend and API](backend/api.md) | Endpoints, contracts, transactions, errors | Proposed |
| 11 | [Frontend design](frontend/design.md) | Screens, wording, tokens, Next.js rules, accessibility | Proposed; framework Accepted |
| 12 | [Deployment and operations](operations/deployment.md) | Environments, security, recovery, costs | Proposed |
| 13 | [Source feasibility](research/source-feasibility.md) | Evidence about sources and competitors | Research in progress |
| 14 | [Open questions](planning/open-questions.md) | Unknowns and defaults | 11 open, 4 answered |
| 15 | [Future upgrades](planning/future-upgrades.md) | Expansion and scaling | Direction only |
| 16 | [Architecture review](reviews/initial-architecture-review.md) and [response](reviews/initial-architecture-review-response.md) | An independent review before implementation, and what was done about it | Review of 2026-12-31; records, not design |

The owner is responsible for approving every page. Contributor guidance, including for AI assistants, is in [AGENTS.md](../AGENTS.md).

## Labels used here

| Label | Meaning |
| --- | --- |
| **Proposed** | A recommendation the owner has not approved |
| **Accepted** | Approved by the owner, with a date |
| **Verified** | Read on an official page on the stated date |
| **Earlier observation** | From the owner's previous research, not rechecked |
| **Estimate** | Calculated from stated assumptions |
| **Fictional** | Invented for an example. Fictional shops use `.example` domains. |

No figure in this documentation is a measured MarketLens result, because nothing has been built.

## Identifiers

| Prefix | Meaning | Defined in |
| --- | --- | --- |
| US, FR, NFR | User stories and requirements | [Brief](product/brief.md) |
| MC | Matching cases | [Matching](data-pipeline/matching.md#worked-cases) |
| M_, R_, X_ | Match, review and exclusion reasons | [Matching](data-pipeline/matching.md#reason-codes) |
| AT | Acceptance tests | [Quality](engineering/quality.md#acceptance-tests) |
| ML | Tasks | [Plan](planning/implementation-plan.md) |
| Q | Open questions | [Open questions](planning/open-questions.md) |
| R-01 to R-12 | Review findings, not the `R_` review reasons above | [Architecture review](reviews/initial-architecture-review.md) |

## Keeping it current

- Change the authoritative page in the same pull request as the code.
- Update "Last reviewed" only after reading the whole page.
- Recheck dated prices and support dates before relying on them.
- Consequential changes need a [decision record](decisions/README.md#how-records-work).
