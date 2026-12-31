# Architecture overview

**Status:** Proposed · **Authoritative for:** system boundaries, modules, processes, repository structure and failure modes · **Last reviewed:** 2026-12-31

MarketLens has a **modular monolith** backend: one Python codebase and one PostgreSQL database, run as an API process and a short-lived ingestion process. A Next.js frontend, [chosen by the owner](../decisions/0009-frontend.md), displays what the API decides. Everything runs on one server. The choices are recorded in the [decision index](../decisions/README.md).

## System context

```mermaid
flowchart LR
    buyer["Buyer<br/>(phone or desktop browser)"]
    operator["Operator<br/>(the owner)"]
    ml["MarketLens"]
    sources["Approved source sites<br/>or seller feeds"]
    makers["Manufacturer pages<br/>(read by a person)"]
    monitor["External uptime and<br/>heartbeat monitor"]

    buyer -->|"searches, compares"| ml
    buyer -->|"opens seller link"| sources
    operator -->|"reviews, corrects, pauses<br/>(private access)"| ml
    ml -->|"one polite daily check"| sources
    operator -->|"checks codes and volumes"| makers
    ml -->|"heartbeat, no personal data"| monitor
    monitor -->|"alert"| operator
```

**Inside the boundary:** collection, matching, storage, comparison, search, public pages and private review.
**Outside:** purchase, payment, delivery, product authentication, and anything a buyer does on a seller's site.

## Processes at runtime

```mermaid
flowchart TB
    net(("Internet"))
    subgraph vm["One Linux server"]
        nginx["nginx<br/>TLS, rate limit, routing"]
        frontend["frontend<br/>Next.js: pages"]
        api["api<br/>FastAPI: JSON API"]
        db[("PostgreSQL")]
        ingest["ingest<br/>runs, then exits"]
        timer["systemd timer<br/>every 15 minutes"]
        samples["Saved page samples<br/>(short retention)"]
    end
    offsite[("Off-site encrypted backups")]
    src["Approved sources"]

    net --> nginx
    nginx -->|"pages"| frontend
    nginx -->|"/api/v1"| api
    frontend -->|"JSON, private network"| api
    api --> db
    timer -->|"starts"| ingest
    ingest --> db
    ingest --> samples
    ingest -->|"allow-listed hosts only"| src
    db -->|"daily dump"| offsite
```

| Process | Why it exists | Why it is not something bigger |
| --- | --- | --- |
| `nginx` | TLS, request limiting and routing without application code | No CDN or gateway is needed at pilot traffic |
| `frontend` | Renders pages from the JSON API. No database access, credentials or business rules. | One small Next.js server, with its [riskier features left out](../decisions/0009-frontend.md#features-deliberately-not-used) |
| `api` | Answers every question about products, offers and history, and accepts the operator's decisions | One process holds all modules, so they share one transaction |
| `ingest` | Checks due sources, then exits. A crash cannot take the site down. | A permanent worker and broker would sit idle for all but a few minutes a day |
| PostgreSQL | Constraints, transactions and locks carry most of the correctness | One database also provides the job lock, so no Redis |

## Logical modules

Each module owns its tables. Other modules read through its functions and do not write to its tables.

| Module | Responsibility | Owns (writes) |
| --- | --- | --- |
| `catalogue` | Categories, brands, products, variants, approved identifiers, reference-data loading, and the shared text normalizer | `categories`, `brands`, `products`, `product_aliases`, `variants`, `ink_bottle_variants`, `variant_identifiers` |
| `ingestion` | Source rules, adapters, HTTP client, jobs, retries, source health | `sellers`, `sources`, `crawl_jobs`, `unread_pages` |
| `observations` | Turns one parsed observation, or one failed check, into current state and history, idempotently | `listings` (except match columns), `listing_claims`, `listing_checks`, `price_history`, `stock_history` |
| `matching` | Normalization, decisions, corrections, and the one function that works out [assignment periods](../database/schema.md#assignment-periods). Ink rules live in `matching/ink`. | `match_decisions` and the match columns of `listings` |
| `pricing` | Eligibility, freshness, statistics, history reconstruction, and the [public history rule](../analytics/prices.md#which-history-is-public). Read-only. | None |
| `search` | Parses a query and finds variants. Read-only. | None |
| `api` | Public and internal JSON endpoints, input validation, operator password check | None directly |

These are backend modules. The frontend is outside this list and reaches them only through `api`.

Allowed dependencies point downwards only:

```mermaid
flowchart TD
    frontend["frontend (over HTTP)"] -.-> api
    api --> search
    api --> pricing
    api --> matching
    api --> ingestion
    ingestion --> matching
    ingestion --> observations
    search --> pricing
    search --> catalogue
    pricing --> ingestion
    pricing --> matching
    pricing --> observations
    pricing --> catalogue
    matching --> observations
    matching --> catalogue
```

`pricing` reads a source's publication state from `ingestion`, and which variant a listing had at each time from `matching`. `search` asks `pricing` for offer summaries so it can filter and sort by them. There are no cycles.

Two boundaries matter most:

- **`search` never decides identity.** A search suggestion can be fuzzy. A match cannot. They share the text normalizer in `catalogue` and nothing else.
- **`matching/ink` is the only place with ink identity rules.** Some other parts are ink-specific too: the attribute table, the reference data, the colour and volume words in search, some API fields and the screens. A new category extends those on purpose. See [future upgrades](../planning/future-upgrades.md#what-changes-for-the-next-categories).

## Data flow for one listing

```mermaid
flowchart TD
    a["Fetch permitted page or feed"] --> b{"Successful<br/>and parseable?"}
    b -- "no" --> c["Record failed check, or an unread page.<br/>Price, stock and last observed time unchanged"]
    b -- "yes" --> d["Store raw claims<br/>if they changed"]
    d --> e["Normalize with ink rules"]
    e --> f{"Matcher outcome"}
    f -- "excluded" --> g["Record reason.<br/>Never public, not checked daily"]
    f -- "needs review" --> h["Review queue.<br/>Not public"]
    f -- "matched" --> i{"Confirmed by a person?"}
    h --> i
    i -- "no" --> h2["Waits for confirmation.<br/>Not public"]
    i -- "yes" --> j["Eligible for display,<br/>subject to source approval"]
    d --> k["Compare price and stock<br/>with current values"]
    k -- "changed" --> l["Append history row"]
    k -- "same, or no price shown" --> m["Update only the times of<br/>what was actually seen"]
```

Everything after the fetch, for one listing, happens in **one database transaction**. A crash leaves a listing either fully updated or untouched.

### The running example

The same fictional example appears in every document, so a change in one place can be traced to the others.

| Stage | Example | Document |
| --- | --- | --- |
| Source | Alpha Ink Store (`alpha.example`) and Beta Office Supplies (`beta.example`), both fictional | [Ingestion](../data-pipeline/ingestion.md) |
| Raw claim | "HP GT52 Cyan Original Ink Bottle 70ml (M0H54AA)" and "Original Ink Bottle - GT-52 CYAN 70 ML Genuine HP" | [Matching](../data-pipeline/matching.md#worked-cases) |
| Identity | Variant 101, `hp-gt52-cyan-70ml` | [Matching](../data-pipeline/matching.md) |
| Storage | Listings 501 (Alpha) and 502 (Beta) | [Schema](../database/schema.md) |
| Price history | Listing 501: LKR 2,450.00 → 2,690.00 → 2,450.00 | [Prices](../analytics/prices.md#worked-trace) |
| API | `GET /api/v1/variants/hp-gt52-cyan-70ml` | [API](../backend/api.md#example-response) |
| Screen | Two-seller comparison | [Frontend](../frontend/design.md#variant-page) |
| Proof | AT-01 to AT-10 | [Quality](../engineering/quality.md#acceptance-tests) |

## Proposed repository structure

Nothing below exists yet except the documentation. It is created by [ML-010](../planning/implementation-plan.md#ml-010) onwards.

```text
MarketLens/
├── README.md  AGENTS.md  CLAUDE.md
├── docs/
├── backend/
│   ├── src/marketlens/
│   │   ├── catalogue/
│   │   ├── ingestion/      adapters/ has one file per source
│   │   ├── observations/
│   │   ├── matching/       ink/ holds the only ink identity rules
│   │   ├── pricing/
│   │   ├── search/
│   │   ├── api/            public/, internal/
│   │   ├── db/             session, table definitions
│   │   └── cli.py          seed, ingest, review, correct, check-integrity
│   ├── migrations/
│   ├── openapi.json        generated contract, checked in CI
│   └── tests/              unit/, integration/, contract/
├── frontend/
│   ├── app/                public pages, and internal/ for review
│   ├── components/
│   ├── lib/                API client, generated types, formatting
│   └── tests/
├── data/reference/         versioned catalogue data with evidence links
├── tests/
│   ├── fixtures/           fictional listings and saved, permitted samples
│   └── e2e/                journeys through frontend, API and database
└── deploy/                 Compose files, nginx, timers, runbooks
```

## Security boundaries

| Boundary | What crosses it | Control |
| --- | --- | --- |
| Internet → `nginx` | Search text, page requests | TLS, rate limit, size limits, public routes only |
| `frontend` → `api` | Search text, public data | Private network, public endpoints only. The frontend holds no secret and cannot reach the database or the internet. |
| `api` → database | Validated parameters | Bound parameters only; the public routes use a read-only database role |
| Source → `ingest` | **Untrusted** HTML, titles and links | Size and time limits, plain-text extraction, escaping on output, link host check |
| `ingest` → internet | Outbound requests | Host allow list per source, HTTPS only, no redirects to other hosts, no private addresses |
| Operator → internal routes | Decisions, source control | Reachable only through an SSH tunnel to the server's loopback address, with a password that the API checks |

Controls are specified in [deployment and security](../operations/deployment.md#security).

## Failure modes

| Failure | What buyers see | What the system does |
| --- | --- | --- |
| One listing fails to load | Last confirmed price with its real observation time | Records the failed check; retries within the job's limit |
| A source is down for days | Offers become stale and leave the price range after 36 hours, and are hidden after 7 days | Alerts the operator. Never writes a zero price or a removal. |
| A page layout changes | Same as above | Missing required fields count as parse failures; health rules raise an alert |
| A price looks implausible | The previous price, with its real time | Holds the new value for a second observation or a person |
| A seller edits a page to a different product | The offer is withdrawn | Identity evidence changed, so the listing returns to review |
| Two ingest runs overlap | Nothing | The per-source database lock lets only one proceed |
| The process dies mid-job | Nothing | Committed listings stay; the next run resumes the rest |
| The database or API is down | A plain error page with a 5xx status | External monitor alerts |
| The frontend is down | Site unavailable. Collection continues. | External monitor alerts; the container restarts |
| The server is lost | Site unavailable | Rebuild from the image and the latest backup, within the RTO |
| A wrong match is published | A wrong offer until corrected | Correction moves the offer and its history, and keeps the audit trail |

## What the architecture leaves out on purpose

Redis, Celery, a search cluster, a vector database, machine learning, Kubernetes, microservices, and the Next.js features listed in [ADR 0009](../decisions/0009-frontend.md#features-deliberately-not-used). None is a pilot prerequisite. Where one might later be justified, the trigger is in [future upgrades](../planning/future-upgrades.md).
