# Backend and API

**Status:** Proposed · **Authoritative for:** endpoints, response contracts, transactions, jobs and errors · **Last reviewed:** 2026-12-31

Module responsibilities and boundaries are in the [architecture overview](../architecture/overview.md#logical-modules). This page covers how they are exposed.

## Principles

- The JSON API is the **only** way to reach the data. The Next.js frontend reads the same public endpoints as anyone else, over the server's private network, so a page and the API cannot disagree.
- The public API is read-only.
- Money is a decimal **string** with a currency. Times are UTC in ISO 8601. The page layer converts to Asia/Colombo.
- The server decides eligibility, badges and reasons. Clients display them and never recalculate. The frontend must not do arithmetic on prices.

## Routes at a glance

| Screen | Page (Next.js) | JSON endpoint (FastAPI) | Main fields used |
| --- | --- | --- | --- |
| Home and search | `GET /`, `GET /search` | `GET /api/v1/search` | `products.code_normalized`, `variant_identifiers.value_normalized`, `ink_bottle_variants.colour`, `.volume_ml` |
| Variant page | `GET /v/{slug}` | `GET /api/v1/variants/{slug}` | `variants`, `listings`, `sellers`, `sources`, current `match_decisions.evidence` |
| Price history (section of the variant page) | `GET /v/{slug}#history` | `GET /api/v1/variants/{slug}/price-history` | `price_history`, `stock_history`, `listing_checks` |
| Coverage and method | `GET /coverage` | `GET /api/v1/sources` | `sources`, latest finished `crawl_jobs` |
| Review queue | `GET /internal/review` | `GET /internal/v1/review-items` | `listings.match_state`, latest `match_decisions` |
| Review one listing | `GET /internal/review/{id}` | `GET /internal/v1/listings/{id}`, `POST …/decisions` | `listing_claims`, `match_decisions`, `listings.version` |
| Sources and jobs | `GET /internal/sources` | `GET`/`PATCH /internal/v1/sources`, `GET`/`POST /internal/v1/crawl-jobs`, `GET`/`PATCH /internal/v1/unread-pages` | `sources`, `crawl_jobs`, `unread_pages` |

## Public endpoints

### `GET /api/v1/search`

| Parameter | Type | Default | Validation |
| --- | --- | --- | --- |
| `q` | string | empty | ≤ 100 characters after trimming; control characters rejected |
| `brand` | `epson`, `canon`, `hp` | none | Repeatable |
| `colour` | `black`, `cyan`, `magenta`, `yellow` | none | Repeatable |
| `availability` | `any`, `eligible` | `any` | `eligible` keeps variants with at least one eligible offer |
| `sort` | `relevance`, `price_asc`, `name` | `relevance` | `price_asc` uses the lowest eligible price. Variants without one come last. |
| `page` | integer | 1 | 1–100 |
| `page_size` | integer | 20 | 1–50 |

Results are **variants**, each with an offer summary. Every active variant can be found, even with no current offer, so a buyer learns that it exists. An empty `q` lists variants filtered by the other parameters.

### `GET /api/v1/variants/{slug}`

Returns the variant, its summary and all visible offers. Eligible offers come first by price, then the rest. Ties sort by seller name. There is no pagination: a variant has a handful of offers. If any variant exceeds 50, add it.

A merged variant returns 308 with the new location. Unknown and draft variants return 404.

### `GET /api/v1/variants/{slug}/price-history`

| Parameter | Type | Default | Validation |
| --- | --- | --- | --- |
| `days` | integer | 90 | 7–365 |

Returns `generated_at` and one series per listing and [assignment period](../database/schema.md#assignment-periods):

| Field | Meaning |
| --- | --- |
| `seller`, `source`, `listing_state` | Delisted listings are included and labelled |
| `price_points` | `at`, `price`, `price_basis`, and `kind`: `first`, `change` or `carried` ([meanings](../analytics/prices.md#history-and-identity)) |
| `stock_points` | `at`, `stock_state`, `kind` |
| `price_gaps`, `stock_gaps` | `from` and `to`. `to` is null while the [gap is open](../analytics/prices.md#reconstructing-history). |
| `price_confirmed_until`, `stock_confirmed_until` | Last time each was actually seen |

The price in force at the start of the window is included as `carried`, so a line never starts empty by accident. Only `change` points are price changes.

Every point, gap and date passes the [public history rule](../analytics/prices.md#which-history-is-public), which is not the same as the rule for current offers. If nothing passes, the response is 200 with no series. Unknown, draft and merged variants behave as in the variant endpoint.

### `GET /api/v1/sources`

For each published source: public name, link, attribution, `last_completed_check_at`, and `latest_check_complete`. The last one is false when the latest finished job was `partial` or `failed`. The endpoint exposes no contact notes, permission notes or error detail.

### Example response

`GET /api/v1/variants/hp-gt52-cyan-70ml`, for the first milestone. Everything is fictional except the part number.

```json
{
  "variant": {
    "slug": "hp-gt52-cyan-70ml",
    "name": "HP GT52 Cyan 70 mL",
    "brand": "HP",
    "family_code": "GT52",
    "colour": "cyan",
    "volume_ml": "70.0",
    "pack_count": 1,
    "identifiers": [{ "kind": "mpn", "value": "M0H54AA" }]
  },
  "summary": {
    "comparison_state": "comparison",
    "visible_offer_count": 2,
    "eligible_offer_count": 2,
    "eligible_seller_count": 2,
    "lowest_price": { "amount": "2450.00", "currency": "LKR" },
    "highest_price": { "amount": "2600.00", "currency": "LKR" },
    "spread": { "amount": "150.00", "currency": "LKR", "percent_of_lowest": "6.1" },
    "price_note": "before_delivery",
    "observed_range": { "oldest": "2027-03-06T00:31:00Z", "newest": "2027-03-06T01:01:00Z" }
  },
  "coverage": { "sources_checked": 2, "sources_incomplete": 0 },
  "offers": [
    {
      "listing_id": 501,
      "seller": { "slug": "alpha-ink-store", "name": "Alpha Ink Store" },
      "source": { "slug": "alpha", "name": "Alpha Ink Store website" },
      "url": "https://alpha.example/product/gt52-cyan",
      "price": { "amount": "2450.00", "currency": "LKR" },
      "price_basis": "cash",
      "price_text": null,
      "price_since": "2027-03-06T00:31:00Z",
      "price_observed_at": "2027-03-06T00:31:00Z",
      "stock_state": "in_stock",
      "freshness": "fresh",
      "last_observed_at": "2027-03-06T00:31:00Z",
      "last_attempted_at": "2027-03-06T00:31:00Z",
      "next_check_at": "2027-03-07T00:30:00Z",
      "last_price_change": {
        "at": "2027-03-06T00:31:00Z",
        "direction": "down",
        "previous": { "amount": "2690.00", "currency": "LKR" },
        "difference": { "amount": "240.00", "currency": "LKR" },
        "percent_of_previous": "8.9"
      },
      "originality": { "claim": "original", "claimed_by": "seller", "text": "Original" },
      "delivery_note": null,
      "eligible": true,
      "ineligible_reasons": [],
      "badge": "lowest_observed"
    },
    {
      "listing_id": 502,
      "seller": { "slug": "beta-office-supplies", "name": "Beta Office Supplies" },
      "source": { "slug": "beta", "name": "Beta Office Supplies website" },
      "url": "https://beta.example/p/gt-52-cyan",
      "price": { "amount": "2600.00", "currency": "LKR" },
      "price_basis": "cash",
      "price_text": null,
      "price_since": "2027-03-01T01:01:00Z",
      "price_observed_at": "2027-03-06T01:01:00Z",
      "stock_state": "in_stock",
      "freshness": "fresh",
      "last_observed_at": "2027-03-06T01:01:00Z",
      "last_attempted_at": "2027-03-06T01:01:00Z",
      "next_check_at": "2027-03-07T01:00:00Z",
      "last_price_change": null,
      "originality": { "claim": "original", "claimed_by": "seller", "text": "Genuine" },
      "delivery_note": "Delivery charges apply outside Colombo",
      "eligible": true,
      "ineligible_reasons": [],
      "badge": null
    }
  ],
  "generated_at": "2027-03-06T03:00:00Z"
}
```

| Field | Allowed values |
| --- | --- |
| `comparison_state` | `comparison`, `single_seller`, `no_eligible_offers` |
| `badge` | `lowest_observed`, `joint_lowest_observed`, null |
| `ineligible_reasons` | `out_of_stock`, `stock_unknown`, `preorder`, `stale`, `price_conditional`, `price_installment`, `price_unknown`, `price_held`, `price_not_confirmed` |

`highest_price` and `spread` are null unless the state is `comparison`. `lowest_price` is null when no offer is eligible.

**Fields the screens rely on.** The server calculates all of them, so the frontend never has to work anything out.

| Field | Meaning |
| --- | --- |
| `summary.observed_range` | Oldest and newest `last_observed_at` among the eligible offers, or among the visible ones if none is eligible. Null with no visible offer. |
| `coverage.sources_checked` | Number of published sources |
| `coverage.sources_incomplete` | How many of them have `latest_check_complete` false. Above zero, the page shows the partial-data notice. |
| `price_since` | When the current price was first seen for this item. It supports "No price change since 1 Mar". |
| `price_observed_at` | When the page last gave price evidence. It is older than `last_observed_at` when an out-of-stock page shows no price. |
| `price_text` | The seller's price wording, only when the basis is `conditional`, `installment` or `unknown`. Null otherwise. |
| `last_price_change` | The latest `change` point in the current period; null if there is none |
| `price`, `price_since`, `price_observed_at` | All null if the page has given no price since the current [assignment period](../database/schema.md#assignment-periods) began |

`price_not_confirmed` means the latest observation showed no price.

## Search behaviour

Matching and searching are different jobs.

| | Matching an item | Ranking search results |
| --- | --- | --- |
| Question | Is this listing exactly this variant? | Which variants might this person want? |
| Input | A seller's listing | A buyer's words |
| Mistakes | Mislead buyers, so uncertainty stops the process | Cost a second look, so suggestions are fine |
| Method | Exact evidence and curated codes | Exact lookup first, then order |
| Writes data? | Yes, an audited decision | Never |

**How a query is read:**

1. Normalize it with the same text rules as matching.
2. Recognize brand, code or part number, colour and volume as whole tokens.
3. Drop generic words such as "ink", "bottle", "original" and "price".
4. Return active variants that satisfy **every** recognized part. "HP GT52 cyan" returns one variant, and "GT52" returns every GT52 colour in the catalogue.
5. If a token looks like a code but is unknown, return no results and up to three suggestions of known codes one character away or with two characters swapped. Do not silently ignore it.
6. Report other unknown words in `ignored_terms`, and show them to the buyer.
7. If the query contains "compatible", "refill", "combo" or "set", show results plus the notice that these are not covered.

```mermaid
sequenceDiagram
    actor Buyer
    participant N as nginx
    participant F as frontend (Next.js)
    participant A as api (FastAPI)
    participant S as search
    participant P as pricing
    participant D as PostgreSQL
    Buyer->>N: GET /search?q=HP GT52 cyan
    N->>F: Forward within the rate limit
    F->>A: GET /api/v1/search, private network
    A->>S: Validated query
    S->>S: Read as brand HP, code GT52, colour cyan
    S->>D: Exact indexed lookup
    D-->>S: Variant 101
    S->>P: Summarize offers for variant 101
    P->>D: Confirmed listings and source state
    D-->>P: Listings 501 and 502
    P-->>S: Two sellers, LKR 2,450.00 to 2,600.00
    S-->>A: One result
    A-->>F: JSON
    F-->>Buyer: Rendered page, through nginx
```

**Relevance order:** exact part number, then exact code, then brand and colour matches; then variants with an eligible offer; then name. No popularity signal exists.

A search response has `query` (raw text, what was understood, `ignored_terms`), `results` (each with `variant` and `summary` as above), `coverage` as above, `suggestions`, `notice`, `page` (`number`, `size`, `total`) and `generated_at`. `coverage` is present even when there are no results.

This needs only indexed lookups on a small table. Full-text and trigram search are deferred by [ADR 0008](../decisions/0008-search.md).

## Internal endpoints

Neither the internal pages nor these endpoints are served on the public address. The operator reaches both through an SSH tunnel; see [administrator access](../operations/deployment.md#administrator-access).

The internal pages contain no data when they load. The operator's browser then calls these endpoints directly. The Next.js server never calls them, so a fault in the frontend cannot expose or change review data. The API checks the operator's password itself and does not rely on nginx or Next.js to have done so.

| Method and path | Purpose | Main inputs |
| --- | --- | --- |
| `GET /internal/v1/review-items` | Queue, oldest first | `state`, `reason`, `source`, `page`, `page_size` |
| `GET /internal/v1/listings/{id}` | Raw claims, evidence, candidate variants, assignment periods, open price hold, decision history | – |
| `POST /internal/v1/listings/{id}/decisions` | Record one decision | `action`, `variant_id`, `applies_to`, `period_start`, `note`, `expected_version` |
| `GET /internal/v1/sources` | Source state and health | – |
| `PATCH /internal/v1/sources/{id}` | Approve, pause, remove or publish | `access_status`, `access_basis`, `publish_enabled`, `check_interval_hours` |
| `GET /internal/v1/crawl-jobs` | Recent jobs | `source`, `status`, `page`, `page_size` |
| `POST /internal/v1/crawl-jobs` | Request a manual check; returns 202 | `source_id` |
| `GET /internal/v1/unread-pages` | Pages found but never read | `source`, `state`, `page`, `page_size` |
| `PATCH /internal/v1/unread-pages/{id}` | Dismiss one with a reason | `state`, `note` |

**Decision actions**

| `action` | Requires | Effect |
| --- | --- | --- |
| `confirm` | The period's decision is `matched` | Fills the confirmation on that decision |
| `match` | `variant_id`, `note` | New `M_MANUAL` decision, confirmed at once |
| `exclude` | `note` | New `X_MANUAL` decision |
| `hold` | `note` | New `R_MANUAL_HOLD` decision. The listing is, or returns to, `needs_review`. |

Every action works on one [assignment period](../database/schema.md#assignment-periods):

| `applies_to` | `period_start` | The decision covers |
| --- | --- | --- |
| `period` (default) | Start of an existing period; the current one if omitted | Exactly that period, with the same start and end |
| `new_period` | Time of a recorded observation inside the current period | From then on. For a page that was reused without its text changing. |
| `whole_history` | Not allowed | From the first observation, with an open end. It replaces every period, so the screen lists them first. |

For a listing with only one period, `period` and `whole_history` mean the same. The API returns 422 if `period_start` matches nothing. Merging and splitting variants are command-line operations, because they are rare and affect several listings.

A manual check only creates a `pending` job. The next timer run performs it, within the same lock, budget and permission rules.

## Transaction boundaries

| Operation | One transaction contains |
| --- | --- |
| Record one observation | Lock listing → claims → match decision → price and stock rows → listing state → check outcome; settle its unread page, if any |
| Record a failed check | Check outcome and `last_attempted_at`, or the `unread_pages` row if the page has never been read |
| Review decision | Lock listing → compare version → decision → match columns → version + 1 |
| Merge or split | Variant changes and every affected decision |
| Finish a job | Job status, counts and the source's `next_check_at` |

No network request happens inside a transaction. The per-source lock is held on its own connection for the length of the run. It must be a direct connection, because session locks do not work through a transaction-level pooler.

## Errors

Errors use `application/problem+json` ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)).

```json
{
  "type": "https://marketlens.example/problems/invalid-parameter",
  "title": "Invalid parameter",
  "status": 422,
  "detail": "page_size must be between 1 and 50.",
  "instance": "/api/v1/search",
  "request_id": "req-7f3a"
}
```

| Status | When |
| --- | --- |
| 404 | Unknown or draft variant; any internal route on the public address |
| 409 | The listing changed since it was loaded (`expected_version`), or the source already has an unfinished job |
| 422 | Invalid parameter or decision input |
| 429 | Rate limit exceeded; includes `Retry-After` |
| 500 | Unexpected error; no internal detail is exposed |
| 503 | Database unavailable |

Searches with no results return 200 with an empty list. Pages show a readable message. An unknown or draft variant is a real 404 and a merged variant a real 308, so the frontend looks the variant up **before** it starts sending the page. If the API cannot be reached, the page returns a 5xx status with the general error message.

## Caching

| Route | Policy | Reason |
| --- | --- | --- |
| Public pages | `no-store`. Rendered for each request, and not cached by nginx or Next.js. | Removals and freshness labels take effect at once. The [security policy](../operations/deployment.md#controls) also needs a fresh value per page. |
| Public JSON API, from the internet | `public, max-age=60` and a 60-second nginx cache | Protects the database from repeated outside calls |
| Public JSON API, from the frontend | Not cached | Private network; a few indexed queries |
| Static files | One year, with hashed file names | Safe because names change |
| Errors | `no-store` | Do not keep a failure |
| Internal routes | `no-store` | Private |

Freshness is calculated for each uncached response from the stored times, so it needs no background job.

## Versioning

The path carries `v1`. Adding fields is allowed. Removing or changing the meaning of one needs `v2`. The generated OpenAPI file is stored in the repository and compared in CI, so a contract change is always deliberate. The frontend's TypeScript types are generated from that file. A change that breaks a page therefore fails type checking before release.

A release updates the API first and the frontend second. The new API must work with the previous frontend for that short time, which the rule on adding fields guarantees.
