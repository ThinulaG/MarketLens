# Ingestion

**Status:** Proposed · **Authoritative for:** source onboarding, the adapter contract, scheduling, retries and source health · **Last reviewed:** 2026-12-31

Ingestion observes approved sources once a day and records what it saw. It never bypasses access controls, and it never turns a failure into data. No live source may be collected from until the owner has approved its access record. Scheduled collection starts only after it passes [Gate B](../product/brief.md#three-gates-kept-separate).

## Preferred ways to collect

1. A feed, export or API the seller authorizes.
2. A price list the seller sends directly.
3. Simple HTML pages, where the source has a [basis for collecting](#permission-to-collect).

Not used: logins, CAPTCHA solving, proxy rotation, disguised user agents, private endpoints found by inspecting traffic, or a browser that imitates a person. If a source needs any of these, it is not suitable.

## Onboarding a source

A source moves through these states. Only `approved` allows collection.

```mermaid
stateDiagram-v2
    [*] --> candidate
    candidate --> approved: owner accepts access record
    candidate --> rejected: not allowed, refused or unsuitable
    approved --> paused: block, complaint, terms change or operator
    paused --> approved: reviewed again
    approved --> removed: removal request
    paused --> removed: removal request
    rejected --> [*]
    removed --> [*]
```

Approval, scheduling and publication are three separate steps:

1. **Approved.** The access record is complete and the owner accepts it. Only manual runs are possible, because `next_check_at` is still empty.
2. **Scheduled.** The supervised dry run and the other Gate B checks pass. The operator then sets the first daily slot.
3. **Published.** The operator turns on `publish_enabled`, which starts off. Before public release this affects only the private host.

**Onboarding checklist.** Record answers with dates in [source feasibility](../research/source-feasibility.md#candidate-assessment).

| Topic | What to record |
| --- | --- |
| Terms | Address, date read, and what they say about automated access and about reusing prices, in one line each |
| Basis for collecting | `terms_allow`, `terms_silent` or `written_permission`, with any conditions. For written permission, add who was asked and when. Keep correspondence and full copies of terms outside the repository. |
| Robots guidance | Date read, relevant rules, any crawl delay |
| Method | Feed, API, price list or HTML |
| Limits | The seller's own limit if given; otherwise the defaults below |
| Seller identity | The business behind the shop, from its public contact details, and whether it also runs another source. One business is one seller, however many sites it has. |
| Attribution | The name and link the seller wants shown |
| Page structure | Product list pages, pagination, multi-option products, identifiers, which URL parameters choose an option, and what a sold-out page shows |
| Eligible listings | Count by hand: single, original, Epson/Canon/HP |
| Price meaning | Cash price, card price, tax wording, delivery wording |
| Contact | Public contact for problems and removal |

### Permission to collect

The owner decided on 2026-12-31 that a store's terms must allow collection ([Q-01](../planning/open-questions.md#q-01)), and that terms which say nothing count as allowed ([Q-15](../planning/open-questions.md#q-15)). These are the first two rows of the table. The other rows are Proposed.

| What is found | Result |
| --- | --- |
| The terms allow automated access **and** reuse of prices | Basis is `terms_allow` |
| The terms say nothing about automated access, about reuse, or about both, and restrict neither. Or the store publishes no terms. | Treated as allowed. Basis is `terms_silent`. |
| The terms restrict automated access, copying or reuse, or are unclear | Do not collect, unless the seller gives written permission |
| The seller gives written permission | Basis is `written_permission`, within its conditions |
| Robots guidance disallows the pages needed | Do not collect those pages, whatever the terms say |
| The seller objects, refuses or blocks MarketLens | Stop, whatever the terms say |

Elsewhere in these documents, a *permitted* source is one with any of the three bases.

**Silence is not the seller's agreement.** It is a risk the owner accepted, so it is handled openly:

- It has its own value, so these sources can be listed, reviewed or paused together.
- Never tell buyers or sellers that such a store agreed to be included.
- It covers collecting and showing prices, with a link to the store. It does not cover publishing copies of the store's pages. Test samples from these stores stay outside the repository, and the repository holds fictional pages with the same structure.

Terms can change without notice. Read them again just before the first live run, and then every 90 days. If they now restrict collection, pause the source the same day.

Reading the terms is a job for a person. Accepting a source is a decision for the owner, not for code or an AI assistant.

## Default limits

A source's own limit always wins if it is stricter.

| Limit | Default | Reason |
| --- | --- | --- |
| Check interval | 24 hours | Ink prices are not expected to need more; confirm in the pilot |
| Concurrency | 1 request per source | Simple and gentle |
| Gap between requests | ≥ 5 seconds | A 23-listing source finishes in a few minutes |
| Daily budget | 200 requests per source, including retries | Stops a runaway job |
| Timeouts | 5 s to connect, 20 s to read | Bounded waiting |
| Maximum response | 3 MB | Protects memory |
| User agent | `MarketLensBot/<version> (+<public contact page>)` | Honest identification |

Robots guidance is fetched before each job and may be cached for up to 24 hours. A server or network error on robots.txt means **do not crawl** in this attempt, following [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html). RFC 9309 does not define a crawl delay, but MarketLens honours one if it is stricter than 5 seconds. Following robots guidance does not replace permission.

## Adapter contract

One adapter per source. It has two parts, so parsing can be tested without a network.

| Part | Input | Output | Rule |
| --- | --- | --- | --- |
| `discover` | Source settings | List of page or listing references: key, key kind, URL, option when known, and title when shown | Follows pagination up to a fixed page limit. Reports how many it expected. |
| `parse` | A saved response | One raw observation per listing option, or a parse failure | Pure function. No network, database or clock. |

**Raw observation fields**

| Field | Required | Notes |
| --- | --- | --- |
| source_listing_key, key_kind, url, option_key | yes | [One key per offer](../database/schema.md#stable-identifiers-and-duplicates), not per page |
| raw_title | yes | Exactly as published |
| price_evidence | yes | `shown`, `withdrawn` ("call for price") or `absent`. `absent` is allowed only when the page clearly says out of stock. [Why this matters](../analytics/prices.md#a-page-that-shows-no-price). |
| price_lkr, price_basis, raw_price_text | when `shown` or `withdrawn` | For `withdrawn` the amount is empty and the basis `unknown`. The raw text includes any qualification, such as "per month". |
| stock_state, raw_stock_text | yes | `unknown` if the page does not say |
| raw_brand, raw_sku, raw_description_excerpt, raw_attributes, delivery_note | no | Kept raw |

The adapter reports what the page says. It does **not** decide identity, eligibility or originality. The observation time is set by the runner when the response completes.

Do not copy product images or full descriptions. MarketLens needs facts and a link.

## Scheduling and jobs

A systemd timer starts the ingestion command every 15 minutes. Most runs find nothing due and exit. The alternatives are compared in [ADR 0007](../decisions/0007-scheduling.md).

| Fictional source | Daily slot (UTC) | Asia/Colombo |
| --- | --- | --- |
| Alpha | 00:30 | 06:00 |
| Beta | 01:00 | 06:30 |
| Gamma | 01:30 | 07:00 |

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running: lock acquired
    running --> retry_wait: work remains
    retry_wait --> running: backoff over
    running --> succeeded: all resolved
    running --> partial: some observed
    running --> failed: none observed
    succeeded --> [*]
    partial --> [*]
    failed --> [*]
```

`partial` and `failed` are used only when no attempts remain, or when a block stops the job. A job left `running` by a crash is picked up again as its next attempt.

**A run does this:**

1. For each approved source whose `next_check_at` has passed, create the job for that slot. The unique rule on source and slot makes this safe to repeat.
2. Pick jobs that are pending, due for retry, or left `running` by a crash.
3. Try to take the source's advisory lock on a dedicated connection. If another process holds it, skip the source. PostgreSQL releases the lock if the process dies, which is how a crashed job is recognized.
4. Process the listings this job covers: every active listing that is not `excluded`, every newly discovered page, and any excluded or delisted listing whose title has changed or that has reappeared in the product list. Known excluded listings are otherwise skipped, to avoid needless requests. Within a job, skip listings already resolved. "Resolved" means the outcome is `observed`, `not_found` or `held`. Known active listings are checked directly even if discovery fails. If the run cannot try a listing at all, for example because robots.txt is unreachable, that listing is still recorded as `fetch_failed` with the reason.
5. Finish the job, and set `next_check_at` to the next daily slot. Missed days are not replayed, because a past price cannot be observed.

A manual run uses the same path with `trigger = manual`.

## Retries and backoff

| Level | Applies to | Limit |
| --- | --- | --- |
| Request | Timeouts, connection errors, 429, 502, 503, 504 | 2 retries, after 5 s and 20 s plus jitter |
| Job | Listings still unresolved | 3 attempts in total: the first, then after 15 and 60 minutes |

- `Retry-After` is honoured. If it asks for more than 60 seconds, the attempt stops and the job waits at least that long.
- 401, 403, a CAPTCHA page or a block page is **not** retried. The job ends as `partial` or `failed` without further attempts, the source becomes `paused`, and the operator is alerted.
- 404 and 410 are recorded as `not_found`. A listing becomes `delisted` only after **three consecutive daily slots** with that result, and only if discovery also no longer finds it.
- A listing missing from the product list but whose page still loads stays active.
- A delisted listing that loads successfully again becomes active, and its history continues. The time between is a gap.

## Idempotency

Processing the same observation twice must change nothing the second time.

- The job is unique per source and slot. The check is unique per job and listing.
- A retry skips listings already resolved in that job.
- Price and stock rows are written only when the value differs from the current one.
- An observation that is not **newer** than `last_observed_at` is ignored for current state. An equal time counts as not newer.
- A late result, success or failure, is still recorded as a check. It changes no price, stock, match, counter or time. `last_attempted_at` only ever moves forward.
- Each listing commits in its own transaction, so a crash loses at most one listing's work.

## What counts as a failure

| Situation | Outcome | Price, stock, last observed time |
| --- | --- | --- |
| Timeout, DNS, TLS, 5xx | `fetch_failed` | Unchanged |
| Page loads but a required field is missing, including a missing price on a page that does not say out of stock | `parse_failed` | Unchanged |
| 404 or 410 | `not_found` | Unchanged |
| Block or challenge page | `blocked` | Unchanged |
| Price moves by more than 50% in either direction, for the same item | `held` | Unchanged, and a [hold](#held-prices) opens |
| Everything required is present | `observed` | Updated. The price and its time only if the page [gave price evidence](../analytics/prices.md#a-page-that-shows-no-price). |

### Pages that have never been read

A newly discovered page that fails to load or parse has no listing row, because nothing was observed. It is saved in [`unread_pages`](../database/schema.md#unread_pages) with the reason, and counted in the job's `listings_failed`.

- It is tried again in every daily job, even if the product list no longer shows it.
- It is settled when a read succeeds, or when the operator dismisses it with a reason.
- It never has a price, an observation time or a public page.

[Gate B](../product/brief.md#three-gates-kept-separate) needs every discovered page to be accounted for, and a count of failures cannot do that.

### Held prices

A sudden jump is often a missing digit or a changed layout. The new value is kept in the check's detail, not in history. The offer cannot be eligible while a hold is open.

**A hold is open when the latest check that read a price ended in `held`.** Timeouts, parse failures, 404s, blocks and stock-only observations read no price, so they neither end a hold nor confirm its value.

| Next price that is read | Result |
| --- | --- |
| The held value again, in a **later scheduled daily slot** | Accepted, with the later observation time. The hold ends. |
| The held value again, in a manual check | Still held. A layout fault would simply repeat. |
| Within 50% of the accepted price | Accepted. The hold ends. |
| A different value, also more than 50% away | Held again with the new value. It needs its own confirmation. |
| "Call for price" | Recorded as withdrawn. The hold ends. |

- The comparison is always with the last **accepted** price. With no accepted amount, nothing is held.
- If the seller changed the item on the page, the rule does not apply, because a different bottle can have a different price. The changed claims send the listing to review instead.
- To stop a held value from being accepted, the operator puts the listing on hold (`R_MANUAL_HOLD`), which withdraws it.

The 50% limit is a proposal to revisit with real data.

## Source health

| Signal | Rule | Action |
| --- | --- | --- |
| Final job failure | Status `failed` | Alert within 2 hours |
| Partial job | Status `partial` | Alert if repeated on 2 consecutive days |
| Parser change | Required fields present on fewer than 90% of fetched pages. A price that is `absent` on an out-of-stock page is not missing. | Alert; treat as a likely layout change |
| Page never read | Any row in `unread_pages` unsettled for 3 days | Alert |
| Listing count drop | Discovery finds over 30% fewer than the median of the last 7 successful jobs | Alert; do not delist |
| Silence | No completed run of any source for 26 hours | External heartbeat alert |
| Blocked | Any block or refusal | Pause the source and alert |
| Budget reached | Daily request budget used | Stop the job and alert |
| Terms review due | More than 90 days since `access_reviewed_at` | Alert; read the terms again |

Percentages are always shown with counts. On a 12-listing source one failure is 11 of 12 (92%) and passes; two failures are 10 of 12 (83%) and alert.

## Removal requests

1. Set `publish_enabled` to false. The offers disappear from pages at the next request, and from the public JSON API within 60 seconds.
2. Set the source to `removed`, or one listing to `removed_on_request`.
3. Collection stops at once. A running job checks the state before each request.
4. Reply to the seller, and record the date and outcome.
5. Apply the owner's decision on stored history ([Q-07](../planning/open-questions.md#q-07)). Deletion follows the [schema rules](../database/schema.md#lifecycle-retention-and-growth).
6. Add the source or listing, the date and what was done to the **removal log**, which is kept outside the server. After a restore it is applied again [before anything is published](../operations/deployment.md#backup-and-recovery).

Target: same day for the first three steps.

## Offline development

Fictional pages for Alpha, Beta and Gamma live in the test fixtures and use `.example` domains, which cannot resolve to a real shop. The fixture runner feeds saved files to the same `parse` function and recorder used in production. Failure fixtures include a timeout, a changed layout, a block page, a 404, an implausible price and a crash between two listings.
