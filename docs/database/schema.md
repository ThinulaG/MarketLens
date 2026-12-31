# Database schema

**Status:** Proposed · **Authoritative for:** tables, fields, constraints, indexes, lifecycle, retention and migrations · **Last reviewed:** 2026-12-31

PostgreSQL. All rows shown are fictional except the HP part number, which is [verified](../research/source-feasibility.md#what-manufacturers-publish). No SQL here is meant to be executed.

## Three words that must not be mixed up

| Term | Meaning | Example |
| --- | --- | --- |
| **Product family** (`products`) | A manufacturer's ink line. You cannot buy "a GT52" without choosing a colour. | HP GT52 |
| **Sellable variant** (`variants`) | One exact thing a buyer can order. Offers are compared only within a variant. | HP GT52, cyan, 70 mL, one bottle |
| **Retailer listing** (`listings`) | One seller's offer for one thing on one source. It has the price and stock. | Alpha Ink Store's page for that bottle |

One family has several variants. One variant has many listings. A listing points to at most one variant.

## Evaluating the starting eight tables

The brief suggested categories, brands, products, variants, sources, listings, price_history and crawl_jobs. All eight are kept. Nine more are proposed, each because a requirement fails without it.

| Added table | Why it is needed |
| --- | --- |
| `sellers` | "Two distinct sellers" must be countable. A marketplace source would hold many sellers, and one seller may run two sites. |
| `product_aliases` | Curated spellings such as "GT-52" need an owner and a uniqueness rule. |
| `variant_identifiers` | One bottle can have several manufacturer numbers, and each needs separate evidence and approval. |
| `ink_bottle_variants` | Colour and volume get real types and constraints without putting ink columns on every future product. |
| `listing_claims` | Raw seller text must survive separately from what we concluded from it. |
| `match_decisions` | Corrections must not erase history, and every public match needs an auditable reason. |
| `stock_history` | Stock can change while price does not. Mixing them would create false price rows. |
| `listing_checks` | Distinguishes "checked, unchanged" from "check failed" without repeating the price. |
| `unread_pages` | A page that was found but never read has no listing. Without a row of its own it could be forgotten. |

**Considered and rejected for the pilot:** a separate review table (the queue is a filter on `listings.match_state`), a table of old URLs (raw claims keep them), and a printer compatibility table (compatibility never proves identity).

## Relationships

```mermaid
erDiagram
    categories ||--o{ products : groups
    brands ||--o{ products : makes
    products ||--o{ product_aliases : "also written as"
    products ||--o{ variants : "sold as"
    variants ||--o| ink_bottle_variants : "ink details"
    variants ||--o{ variant_identifiers : "identified by"
    sellers ||--o{ listings : offers
    sources ||--o{ listings : "observed on"
    sources ||--o{ crawl_jobs : "checked by"
    sources ||--o{ unread_pages : "could not read"
    variants |o--o{ listings : "currently matched to"
    listings ||--o{ listing_claims : "said"
    listings ||--o{ price_history : "price changes"
    listings ||--o{ stock_history : "stock changes"
    listings ||--o{ match_decisions : "decided by"
    listings ||--o{ listing_checks : "checked in"
    crawl_jobs ||--o{ listing_checks : contains
    listing_claims ||--o{ match_decisions : "evidence for"
    variants |o--o{ match_decisions : "assigned to"
```

## The pattern behind the design

`listings` holds **current state**. `price_history`, `stock_history`, `listing_claims` and `match_decisions` are **append-only**. Both are written in one transaction, and a daily integrity check compares them. If they ever disagree, history is right and current state is rebuilt from it.

## Conventions

- Primary keys are `bigint` identity columns. Public URLs use slugs.
- Times are `timestamptz`, written in UTC. Money is `numeric(12,2)`, never floating point.
- State fields are `text` with a `CHECK` list. Adding a value is then a small migration.
- Every table has `created_at timestamptz not null default now()`. It is omitted below.
- "PK", "FK" and "UQ" mean primary key, foreign key and unique. Foreign keys use `ON DELETE RESTRICT` unless stated.

## Data dictionary

### categories

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| slug | text | no | – | UQ |
| name | text | no | – | |

Example: `1, original-ink-bottles, Original ink bottles`

### brands

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| slug | text | no | – | UQ |
| name | text | no | – | |
| aliases | text[] | no | `{}` | Curated, normalized spellings |

Example: `2, hp, HP, {HEWLETT PACKARD}`

### products

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| category_id | bigint | no | – | FK categories |
| brand_id | bigint | no | – | FK brands |
| code | text | no | – | As the manufacturer writes it |
| code_normalized | text | no | – | UQ with brand_id, category_id |
| slug | text | no | – | UQ |
| name | text | no | – | |

Example: `11, category 1, brand 2, GT52, GT52, hp-gt52, HP GT52 ink bottle`

Codes are text, so Epson `003` keeps its zeros. The unique rule includes the brand because two brands may use the same code.

### product_aliases

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| product_id | bigint | no | – | FK products |
| brand_id | bigint | no | – | FK brands; must equal the product's brand (integrity check) |
| alias_normalized | text | no | – | UQ with brand_id |
| evidence_note | text | no | – | Why this alias is safe |

Example: `21, product 11, brand 2, HPGT52, "Brand and code written together"`

Spacing and hyphens are handled by the normalizer, so "GT-52" needs no alias row.

### variants

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| product_id | bigint | no | – | FK products |
| slug | text | no | – | UQ; never reused |
| variant_key | text | yes | – | UQ with product_id. Built by the category module, e.g. `cyan\|70.0\|1` |
| display_name | text | no | – | |
| pack_count | smallint | no | 1 | ≥ 1. Only 1 is allowed in the pilot catalogue. |
| status | text | no | `draft` | `draft`, `active`, `merged`, `retired` |
| merged_into_variant_id | bigint | yes | – | FK variants; required when, and only when, status is `merged` |
| evidence_kind | text | yes | – | [Kind of evidence](#catalogue-evidence). Required before `active` |
| evidence_ref | text | yes | – | Where it is. Required before `active` |
| verified_at | timestamptz | yes | – | When a person read it. Required before `active` |

Rule: `variant_key` and `verified_at` are required unless status is `draft`.

Example: `101, product 11, hp-gt52-cyan-70ml, cyan|70.0|1, HP GT52 Cyan 70 mL, 1, active, –, manufacturer_page, (HP Sri Lanka page), 2026-12-31`

<a id="catalogue-evidence"></a>
**Catalogue evidence.** The same kinds apply to variants and identifiers. The owner decided on 2027-01-01 that only the manufacturer's own publications count ([Q-10](../planning/open-questions.md#q-10)).

| `evidence_kind` | `evidence_ref` | Accepted? |
| --- | --- | --- |
| `manufacturer_page` | HTTPS address of the manufacturer's page, including a regional site | Yes |
| `manufacturer_document` | HTTPS address of a data sheet or manual | Yes |
| `fixture` | Name of the fixture | Only in test data. The normal loader refuses it, so invented evidence cannot reach a real catalogue. |

Seller text and photos of packaging are never evidence. Without a publication that states the volume, the variant stays `draft`.

### ink_bottle_variants

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| variant_id | bigint | no | – | PK, FK variants |
| colour | text | no | – | `black`, `cyan`, `magenta`, `yellow`; others added as verified |
| volume_ml | numeric(6,1) | no | – | > 0 |

Example: `101, cyan, 70.0`

A draft variant may have no row here yet. An `active` one must (integrity check). This keeps "volume not verified" out of the comparison without storing a guess.

### variant_identifiers

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| variant_id | bigint | no | – | FK variants |
| brand_id | bigint | no | – | FK brands; must equal the product's brand (integrity check) |
| kind | text | no | – | `mpn`, `gtin` |
| value_display | text | no | – | |
| value_normalized | text | no | – | UQ with brand_id and kind |
| status | text | no | `pending` | `pending`, `active`, `retired` |
| region_note | text | yes | – | |
| evidence_kind, evidence_ref | text | yes | – | As for [variants](#catalogue-evidence). Required for `active` |

| id | variant | kind | value | status | region_note |
| --- | --- | --- | --- | --- | --- |
| 31 | 101 | mpn | M0H54AA | active | Listed on HP Sri Lanka site |
| 32 | 101 | mpn | M0H54AE | pending | Listed on HP Middle East site; awaits [Q-04](../planning/open-questions.md#q-04) |

Only `active` identifiers can match automatically. A `pending` one sends the listing to review.

### sellers

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| slug | text | no | – | UQ |
| name | text | no | – | |
| website_url | text | yes | – | |
| contact_note | text | yes | – | Role or public contact only; no private correspondence |

Example: `201, alpha-ink-store, Alpha Ink Store`

### sources

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| slug | text | no | – | UQ |
| name | text | no | – | |
| base_url | text | no | – | HTTPS |
| allowed_hosts | text[] | no | – | At least one; exact host names |
| adapter | text | no | – | Name of the adapter module |
| default_seller_id | bigint | yes | – | FK sellers; set for single-shop sources |
| access_status | text | no | `candidate` | `candidate`, `approved`, `paused`, `rejected`, `removed` |
| access_basis | text | yes | – | `terms_allow`, `terms_silent` or `written_permission`; required when approved |
| access_reviewed_at | timestamptz | yes | – | Required when approved. The last time a person read the terms. |
| publish_enabled | boolean | no | false | Can be true only when `approved` or `paused` |
| check_interval_hours | smallint | no | 24 | ≥ 24 in the pilot |
| min_request_gap_seconds | smallint | no | 5 | ≥ 5 |
| daily_request_budget | integer | no | 200 | > 0 |
| next_check_at | timestamptz | yes | – | The next scheduled check |

Example: `301, alpha, Alpha Ink Store website, https://alpha.example, {alpha.example}, alpha, 201, approved, terms_allow, …, true, 24, 5, 200, 2027-03-07 00:30Z`

`next_check_at` sits on the source because the pilot checks a whole source together. Per-listing scheduling would move it to `listings`; that is a [future option](../planning/future-upgrades.md).

### listings

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| source_id | bigint | no | – | FK sources |
| seller_id | bigint | no | – | FK sellers |
| source_listing_key | text | no | – | UQ with source_id. Identifies one **offer**, including its option. See [stable identifiers](#stable-identifiers-and-duplicates). |
| key_kind | text | no | – | `platform_id`, `seller_sku`, `url` |
| url | text | no | – | Canonical; host must be in `allowed_hosts` |
| option_key | text | no | `''` | Option on a multi-option page; empty only if the page has one offer. UQ with source_id, url |
| listing_state | text | no | `active` | `active`, `delisted`, `duplicate`, `removed_on_request` |
| duplicate_of_listing_id | bigint | yes | – | FK listings; required when, and only when, state is `duplicate` |
| match_state | text | no | `pending` | `pending`, `matched`, `needs_review`, `excluded` |
| variant_id | bigint | yes | – | FK variants; set when, and only when, `matched` |
| match_confirmed_at | timestamptz | yes | – | Set when a person confirms; only valid when `matched` |
| price_lkr | numeric(12,2) | yes | – | > 0. Last known price; null only when the basis is `unknown` |
| price_basis | text | no | `unknown` | `cash`, `promotional`, `conditional`, `installment`, `unknown` |
| stock_state | text | no | `unknown` | `in_stock`, `out_of_stock`, `preorder`, `unknown` |
| delivery_note | text | yes | – | Seller's words, shortened |
| first_observed_at | timestamptz | no | – | First success |
| last_attempted_at | timestamptz | no | – | Any attempt, including failures. Never moves backwards. |
| last_observed_at | timestamptz | no | – | Last success; ≤ last_attempted_at |
| last_price_observed_at | timestamptz | yes | – | Last success that [gave price evidence](../analytics/prices.md#a-page-that-shows-no-price); ≤ last_observed_at. Null if a price was never seen. |
| last_price_changed_at | timestamptz | yes | – | Null until the price first changes |
| consecutive_not_found | smallint | no | 0 | |
| version | integer | no | 1 | Increases on every match or state change; used to detect conflicting edits |

Example, after the [worked trace](../analytics/prices.md#worked-trace):

| Field | Listing 501 | Listing 502 |
| --- | --- | --- |
| source / seller | 301 / 201 (Alpha) | 302 / 202 (Beta) |
| source_listing_key | `8841` (platform_id) | `https://beta.example/p/gt-52-cyan` (url) |
| match_state / variant_id | matched / 101 | matched / 101 |
| price_lkr, basis | 2450.00, cash | 2600.00, cash |
| stock_state | in_stock | in_stock |
| last_attempted_at | 2027-03-06 00:31Z | 2027-03-06 01:01Z |
| last_observed_at | 2027-03-06 00:31Z | 2027-03-06 01:01Z |
| last_price_observed_at | 2027-03-06 00:31Z | 2027-03-06 01:01Z |
| last_price_changed_at | 2027-03-06 00:31Z | null |

### listing_claims

One row when the text used for identity first appears or changes.

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| listing_id | bigint | no | – | FK listings |
| observed_at | timestamptz | no | – | UQ with listing_id |
| content_hash | text | no | – | Compared with the latest row to decide whether to insert |
| raw_title | text | no | – | Exactly as published |
| raw_brand, raw_sku | text | yes | – | Exactly as published |
| raw_description_excerpt | text | yes | – | Short excerpt needed for identity only |
| raw_attributes | jsonb | no | `{}` | Other label/value pairs from the page |
| adapter_version | text | no | – | |

Price and stock text are not stored here. They are kept with the price or stock row they explain, so a price change does not create a claims row and its evidence is not lost.

Example: `701, listing 501, 2027-03-01 00:31Z, …, "HP GT52 Cyan Original Ink Bottle 70ml (M0H54AA)", …`

### price_history

The first observed price, then one row per change of amount or basis. A page that [shows no price](../analytics/prices.md#a-page-that-shows-no-price) writes nothing here.

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| listing_id | bigint | no | – | FK listings; UQ with observed_at |
| price_lkr | numeric(12,2) | yes | – | > 0. Null only when the basis is `unknown`, for example "call for price" |
| currency | char(3) | no | `LKR` | Must be `LKR` |
| price_basis | text | no | – | Same list as listings |
| observed_at | timestamptz | no | – | When the new price was first seen |
| previous_observed_at | timestamptz | yes | – | The last time a price was seen before this one; null for the first row |
| raw_price_text | text | no | – | The seller's price wording, as published, including any qualification |
| adapter_version | text | no | – | The parser that read it |
| crawl_job_id | bigint | yes | – | FK crawl_jobs |

`previous_observed_at` records what is actually known: the price changed at some point between the two times.

`raw_price_text` and `adapter_version` let an audit explain a price after the saved page has expired. For example, they show whether "500" was read from "Rs 500 per month". If only the wording changes and the amount and basis do not, no row is written.

### stock_history

Same shape as `price_history`, with `stock_state` in place of the price fields. Example rows are in the [worked trace](../analytics/prices.md#worked-trace).

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| listing_id | bigint | no | – | FK listings; UQ with observed_at |
| stock_state | text | no | – | Same list as listings |
| observed_at | timestamptz | no | – | |
| previous_observed_at | timestamptz | yes | – | The last success before this one |
| raw_stock_text | text | yes | – | The seller's stock wording; null if the page says nothing |
| adapter_version | text | no | – | |
| crawl_job_id | bigint | yes | – | FK crawl_jobs |

### match_decisions

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| listing_id | bigint | no | – | FK listings |
| listing_claims_id | bigint | no | – | FK listing_claims; the text that was judged |
| outcome | text | no | – | `matched`, `needs_review`, `excluded` |
| variant_id | bigint | yes | – | FK variants; set when, and only when, `matched` |
| reason_code | text | no | – | From the [reason list](../data-pipeline/matching.md#reason-codes) |
| evidence | jsonb | no | – | Normalized attributes and which text produced each |
| rules_version | text | no | – | |
| decided_by | text | no | – | `rule` or an operator name |
| decided_at | timestamptz | no | now() | When we decided |
| effective_from | timestamptz | no | – | Start of the period this decision covers |
| effective_until | timestamptz | yes | – | End of the period, not included; later than `effective_from`. Null means open. See [assignment periods](#assignment-periods). |
| confirmed_by, confirmed_at | text, timestamptz | yes | – | Set together |
| note | text | yes | – | |

Example: `801, listing 501, claims 701, matched, 101, M_MPN_EXACT, {"brand":"HP","family":"GT52","colour":"cyan","volume_ml":70,"pack_count":1,"originality":"original","mpn":"M0H54AA"}, ink-1, rule, 2027-03-01 00:31Z, 2027-03-01 00:31Z, –, owner, 2027-03-01 03:10Z`

Rows are not edited, with one exception: confirmation fields may be filled once.

### crawl_jobs

One row per source per scheduled slot. Retries update the same row.

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| source_id | bigint | no | – | FK sources |
| scheduled_for | timestamptz | no | – | UQ with source_id |
| trigger | text | no | `schedule` | `schedule`, `manual` |
| status | text | no | `pending` | `pending`, `running`, `retry_wait`, `succeeded`, `partial`, `failed` |
| attempt | smallint | no | 0 | 0 to 3 |
| next_attempt_at | timestamptz | yes | – | Set when `pending` or `retry_wait` |
| started_at, finished_at | timestamptz | yes | – | |
| listings_expected, listings_observed, listings_failed | integer | no | 0 | |
| requests_made | integer | no | 0 | Counts towards the daily budget |
| error_code | text | yes | – | |

Example: `905, source 301, 2027-03-05 00:30Z, schedule, succeeded, attempt 2, …`

### listing_checks

One row per listing per job: the outcome of the check, and whether it saw a price. It never repeats an accepted price.

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| crawl_job_id | bigint | no | – | FK crawl_jobs; UQ with listing_id |
| listing_id | bigint | no | – | FK listings |
| outcome | text | no | – | `observed`, `fetch_failed`, `parse_failed`, `not_found`, `blocked`, `held` |
| price_evidence | text | yes | – | `shown`, `withdrawn`, `absent`; set when, and only when, the outcome is `observed` |
| checked_at | timestamptz | no | – | Latest attempt in this job |
| detail | jsonb | no | `{}` | HTTP status, error code, or the held value |

Examples: `job 903, listing 501, fetch_failed, –, 2027-03-03 01:45Z, {"error":"timeout"}` and `job 904, listing 501, observed, absent, 2027-03-04 00:31Z, {}`

### unread_pages

One row for each discovered page that has never been read successfully. The rules are in [ingestion](../data-pipeline/ingestion.md#pages-that-have-never-been-read).

| Field | Type | Null | Default | Rules |
| --- | --- | --- | --- | --- |
| id | bigint | no | identity | PK |
| source_id | bigint | no | – | FK sources |
| page_key | text | no | – | UQ with source_id. The key from discovery; the page may turn out to hold several offers. |
| url | text | no | – | Canonical; host must be in `allowed_hosts` |
| title_seen | text | yes | – | Title in the product list, if shown |
| first_discovered_at, last_attempted_at | timestamptz | no | – | Neither is an observation time |
| last_outcome | text | no | – | `fetch_failed`, `parse_failed`, `not_found`, `blocked` |
| detail | jsonb | no | `{}` | HTTP status or error code |
| state | text | no | `unsettled` | `unsettled`, `read`, `dismissed` |
| settled_at, settled_by, note | timestamptz, text, text | yes | – | Set together, except that `note` is required only for `dismissed` |

Example: `61, source 302, https://beta.example/p/gt-52-black, …, parse_failed, {"missing":"title"}, unsettled`

## Stable identifiers and duplicates

**One key identifies one offer, not one page.** An adapter chooses the base key in this order and records which kind it used:

1. The platform's own product or variation ID, when the page or feed exposes one.
2. The seller's SKU, if checks during onboarding show it is unique and stable.
3. The canonical URL: lower-case host, tracking parameters and fragments removed, page's declared canonical link respected when it stays on an allowed host.

**Pages with several options.** If one page offers cyan and magenta, they are two listings. The adapter fills `option_key` for each and adds it to the base key, whatever the kind:

| | Cyan option | Magenta option |
| --- | --- | --- |
| url | `https://alpha.example/product/gt52` | The same |
| option_key | `cyan` | `magenta` |
| source_listing_key | `8850#cyan` | `8850#magenta` |

- Use the platform's own variation ID as the option key when there is one, otherwise the option's normalized label.
- Each adapter lists which URL parameters choose an option and which only track visitors. The first kind becomes `option_key`; the second is removed. An unlisted parameter is kept and reported, because removing it could merge two offers.
- If an adapter cannot tell the options apart reliably, it reports a parse failure instead of guessing.

If the key is an ID and the URL changes, the URL is updated on the same listing. If the key is a URL and the URL changes, the page looks new. The operator then links the two by marking one a `duplicate`.

When two rows turn out to be one offer, the **older** row stays active and the newer becomes `duplicate`. Both keep their history. Only the older one is displayed, so one seller cannot be counted twice.

## Corrections without losing price history

Price history belongs to the **listing**, never to the variant. Correcting identity therefore never rewrites a price.

| Situation | What is written | Result |
| --- | --- | --- |
| **Reassign**: a match was always wrong | New decision covering exactly the wrong [period](#assignment-periods) | That period's history moves to the correct variant. Other periods stay. |
| **Page reused**: the seller changed the product on the same page | New decision from the observation where the claims changed, with an open end | Earlier prices stay with the old variant, later ones go to the new |
| **Merge**: two variants are the same | Variant marked `merged` with its target; new decision for each affected period, with the same bounds | Old slug redirects permanently to the target |
| **Split**: one variant was really two | New variant created; new decision for each period that moves, with the same bounds | Remaining periods are untouched |

### Assignment periods

A decision covers a period: from `effective_from`, up to but not including `effective_until`. **At time *t*, the decision that applies is the most recent one whose period contains *t*.** "Most recent" means the latest `decided_at`, then the highest `id`.

Why the end matters, with a fictional listing whose page was reused:

| Decision | Decided | Covers | Variant |
| --- | --- | --- | --- |
| D1 | 1 Apr | 1 Apr onwards | Cyan |
| D2 | 10 Apr, page reused | 10 Apr onwards | Magenta |
| D3 | 20 Apr, correcting the first period | 1 Apr **until 10 Apr** | Yellow |

The result is yellow until 10 April and magenta after it. Without an end date, D3 would also have taken over the magenta period, because it was decided last.

- A correction names the period it replaces and copies its bounds. It reaches beyond them only if the operator chooses the whole history.
- When the [identity evidence changes](../data-pipeline/matching.md#human-confirmation), a new decision always starts at that observation, even if its outcome is `needs_review`. This is what creates a new period.
- A period belongs to a variant in public only if its decision is `matched` and confirmed.
- `matching` owns the one function that works out periods. `pricing` calls it and does not repeat the rule.
- Correcting one listing never touches another listing's rows.

## Concurrent updates

- **Ingestion:** a session-level advisory lock per source allows one job at a time. Each listing row is then locked while it is updated. An observation that is [not newer](../data-pipeline/ingestion.md#idempotency) than `last_observed_at` cannot change current state.
- **Review:** the operator's form carries `version`. If the row has moved on, the API returns 409 and shows the new state.
- **Manual decisions are sticky.** A rule never overwrites a person's decision. If identity evidence changes later, the listing goes to review and is withdrawn meanwhile.

## Access patterns and indexes

Unique constraints above already create most of the indexes needed.

| Question | Served by |
| --- | --- |
| Which variants have this brand and code? | UQ `products(brand_id, category_id, code_normalized)` |
| Which variant has this part number? | UQ `variant_identifiers(brand_id, kind, value_normalized)` |
| What are the offers for this variant? | Index `listings(variant_id)` where `match_state = 'matched'` |
| What is this listing's price history? | UQ `price_history(listing_id, observed_at)` |
| What needs review? | Index `listings(match_state, first_observed_at)` where `match_state` is `pending` or `needs_review` |
| Which decision applies to this listing at a time? | Index `match_decisions(listing_id, decided_at desc, id desc)` |
| Which pages have never been read? | UQ `unread_pages(source_id, page_key)` |
| Which jobs are due? | Index `crawl_jobs(next_attempt_at)` where status is `pending` or `retry_wait` |
| Was this listing checked in this job? | UQ `listing_checks(crawl_job_id, listing_id)` and index `(listing_id, checked_at desc)` |

At a few dozen rows PostgreSQL may ignore these and scan the table, which is fine. They exist for correctness and for predictable growth.

## Relational attributes or JSONB

The test is the next category. The question is what calculators and photocopy paper would need.

| Option | Calculators | Photocopy paper | Trade-off |
| --- | --- | --- | --- |
| **Typed table per category (recommended)** | Add `calculator_variants`: colour, power source | Add `paper_variants`: size, GSM, sheets per ream, reams per pack | One small migration per category. The database rejects invalid values. |
| `variants.attributes` as JSONB | No migration | No migration | A typo such as `"gsm": "80g"` is accepted. Constraints move to application code. |
| Columns on `variants` | Nullable colour shared with ink | Four more nullable columns | Simple for one category, unclear after three |

Core tables do not change in the recommended option, so it passes. JSONB is still used where the shape is genuinely unpredictable: raw page attributes, decision evidence and check details. The decision is [ADR 0004](../decisions/0004-category-attributes.md).

## Lifecycle, retention and growth

| Data | Keep | Reason |
| --- | --- | --- |
| Price, stock, claims, decisions | Indefinitely | This is the product and its audit trail |
| `crawl_jobs`, `listing_checks`, `unread_pages` | Indefinitely during the pilot | Small, and needed to show gaps. Before any later purge, gaps must be summarized. |
| Saved page samples | 7 days; 30 days for failures | Debugging only. Deleted sooner if a source asks. |
| Permitted test samples in the repository | While the adapter exists | Trimmed to the needed markup; only when the source's terms or written permission expressly cover republishing. Silent terms do not. |

**Growth estimate.** Assumptions: all 54 listings checked once a day (an upper bound, because [excluded listings are skipped](../data-pipeline/ingestion.md#scheduling-and-jobs)), two price changes and two stock changes per listing per month.

| Table | First-year rows | Calculation |
| --- | ---: | --- |
| listing_checks | 19,710 | 54 × 365 |
| price_history | 1,350 | 54 + 54 × 2 × 12 |
| stock_history | 1,350 | Same |
| crawl_jobs | 1,095 | 3 × 365 |

Even at a generous 500 bytes per row including indexes, this is about 12 MB a year. Storage is not a pilot concern.

If a seller asks for removal, the listing or source is unpublished immediately. Whether stored history is also deleted is [Q-07](../planning/open-questions.md#q-07). If it is, a command does it in one transaction, children first because deletes are restricted: checks, price and stock rows, decisions, claims, unread pages, then listings. The source row stays, with status `removed`. This is the only operation that deletes history. [Backups](../operations/deployment.md#backup-and-recovery) need their own step.

## Migration strategy

1. One migration per change, reviewed with the matching update to this page.
2. Test on an empty database and on a restored copy of production.
3. Take a backup before every production migration.
4. Use expand, backfill, then contract for renames and type changes, so the previous release keeps working in between.
5. Production moves forward only. To undo a bad migration, ship a corrective one, or restore if data was damaged.

## Daily integrity checks

Run by a command and reported to the operator. Each should return zero rows.

- Current price or stock differs from the latest history row, or a price exists without one.
- Current match differs from the decision that applies now.
- An active variant lacks its ink details, evidence or verification date.
- An identifier or alias brand differs from its product's brand.
- A public listing lacks human confirmation or an approved source.
- A listing points to a draft, merged or retired variant.
- Two active listings from the same source and seller are matched to one variant (a possible duplicate; the operator confirms or marks it).
- `last_observed_at` is later than `last_attempted_at`, or `last_price_observed_at` is later than `last_observed_at`.
- An identifier or variant is active with evidence of a kind that is not accepted.
- A page has several listings, and one of them has an empty `option_key`.
