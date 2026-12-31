# Prices, freshness and statistics

**Status:** Proposed · **Authoritative for:** price meaning, eligibility, freshness, history and statistics · **Last reviewed:** 2026-12-31

All prices and sellers in the examples are fictional.

## What "price" means

The compared price is the amount any buyer can pay **now, in full, for one bottle**, as shown by the seller, before delivery.

| Basis | Meaning | Compared? |
| --- | --- | --- |
| `cash` | Ordinary full-payment price | Yes |
| `promotional` | Reduced price open to every buyer without conditions | Yes, labelled "Promotional price" |
| `conditional` | Needs a coupon, a particular card or bank, membership, or a minimum quantity | No |
| `installment` | Monthly amount or installment total | No |
| `unknown` | The page is unclear, or says "call for price" | No |

- If a page shows both a cash and a conditional price, the adapter records the cash price. The seller's full price wording is kept with the price row.
- A crossed-out "was" price is a seller's claim. It is not stored as history and not shown as a saving.
- Tax is taken as displayed. If a seller says tax is extra, the basis is `unknown` until a person reviews it.

**Delivery** is never added to the price. The seller's own words are shown when available. Otherwise the page says "Delivery cost not stated. Check with the seller." The label is always "before delivery".

### A page that shows no price

A shop may hide the price when an item is sold out. How each source behaves is checked during [onboarding](../data-pipeline/ingestion.md#onboarding-a-source). "No price shown" is not the same as "price unchanged", and it is not the same as "call for price".

| What the page shows | Price evidence | Effect on price | Effect on stock |
| --- | --- | --- | --- |
| An amount | `shown` | Compared with the current price | Recorded |
| "Call for price", or similar words | `withdrawn` | New price row with an empty amount and basis `unknown`, if that differs | Recorded |
| No price, and the page clearly says out of stock | `absent` | **None.** The last known price keeps its own date. | Recorded |
| No price, and anything else | – | The check is a [parse failure](../data-pipeline/ingestion.md#what-counts-as-a-failure), because the layout may have changed | None |

<a id="four-different-times"></a>
## Five different times

| Field | Answers | Changes when |
| --- | --- | --- |
| `last_attempted_at` | When did we last try? | Every attempt, including failures. It never moves backwards. |
| `last_observed_at` | When did we last read the page, including its stock? | Success only |
| `last_price_observed_at` | When did the page last tell us about the price? | Success with price evidence `shown` or `withdrawn` |
| `last_price_changed_at` | When did we first see the current price replace another? | Price or basis change only |
| `next_check_at` | When is the next scheduled try? | A daily slot finishes |

## Freshness

Age is measured from `last_observed_at`, never from the last attempt. A price that was not seen at that time is shown with its own, older date.

| Label | Age | Shown? | Can be "lowest"? |
| --- | --- | --- | --- |
| Fresh | ≤ 36 hours | Yes | Yes |
| Stale | > 36 hours and ≤ 7 days | Yes, labelled "Not confirmed since …" | No |
| Expired | > 7 days | Only in history | No |

Thirty-six hours lets a daily check run late or fail its first attempts without a warning, while one fully missed day does show. Both thresholds are proposals.

## Eligibility

An offer is **visible** when all of these are true:

1. The listing is `matched` and confirmed by a person.
2. The source has publication enabled.
3. The listing is `active` and not expired.

It is also **eligible** for the range and the lowest badge when:

4. the basis is `cash` or `promotional`, and a price exists;
5. stock is `in_stock`;
6. it is fresh, and that latest observation showed the price (`last_price_observed_at` equals `last_observed_at`);
7. it has no [open price hold](../data-pipeline/ingestion.md#held-prices). A failed check does not end a hold.

A visible offer that is not eligible is still listed, below the eligible ones, with the reason in words.

### Zero, one and several sellers

Sellers are counted, not listings. If one seller has two eligible listings, only the lower price counts.

| Distinct eligible sellers | State | What the page says |
| --- | --- | --- |
| 0 | `no_eligible_offers` | "No current in-stock offer among the sources we check." Visible offers follow with their reasons. |
| 1 | `single_seller` | "Only one seller currently has an eligible offer." Price shown. No range, no badge. |
| 2 or more | `comparison` | Range, difference and the badge "Lowest observed price" |

If two sellers tie, both get "Joint lowest observed price". The page always adds "among the *N* sources MarketLens checks" and never claims a market-wide lowest price.

## Price events

A price row is written for:

- the **first** observation that has price evidence, and
- each later one where the amount or the basis differs from the current one. A page that switches to "call for price" is recorded with an empty amount and basis `unknown`, never as zero. An out-of-stock page that shows no price writes no price row.

A return to an earlier price is a new event, because it happened at a new time. Unchanged prices write nothing. Stock follows the same rule in its own table.

```mermaid
flowchart TD
    a["Check a listing"] --> b{"Successful and<br/>newer than the last?"}
    b -- "no" --> c["Record the attempt.<br/>Nothing else changes"]
    b -- "yes" --> p{"Price evidence?"}
    p -- "absent" --> i{"Stock different?"}
    p -- "shown or withdrawn" --> d{"Must the value<br/>be held?"}
    d -- "yes" --> e["Open or renew the hold.<br/>Nothing else changes"]
    d -- "no" --> f{"Amount or basis<br/>different?"}
    f -- "yes" --> g["Add a price row.<br/>Update current price<br/>and last price change"]
    f -- "no" --> h["Add no price row"]
    g --> m["Update last price<br/>observed time"]
    h --> m
    m --> i
    i -- "yes" --> j["Add a stock row.<br/>Update current stock"]
    i -- "no" --> k["Add no stock row"]
    j --> l["Update last observed time"]
    k --> l
```

## Worked trace

Listing 501, Alpha Ink Store, HP GT52 cyan. Its daily slot is 00:30 UTC, which is 06:00 in Asia/Colombo.

| Step | What happens |
| --- | --- |
| 1 · Mon 1 Mar 2027 | First observation: LKR 2,450.00, in stock |
| 2 · Tue 2 Mar | Checked. Nothing changed. |
| 3 · Wed 3 Mar | All three attempts time out: 00:30, 00:45 and 01:45 |
| 4 · Thu 4 Mar | Checked. Out of stock, and the page shows **no price**. |
| 5 · Fri 5 Mar | Back in stock at LKR 2,690.00. The process crashes after saving this listing. |
| 6 · Fri 5 Mar, retry | The job resumes at 00:45. Listing 501 is already resolved, so it is skipped. |
| 7 · Sat 6 Mar | Price returns to LKR 2,450.00 |

### Rows and state after each step

Times are UTC. "–" means no new row.

| Step | New price row | New stock row | Check outcome, price evidence | last_attempted_at | last_observed_at | last_price_observed_at | last_price_changed_at |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **P1** 2,450.00 | **S1** in_stock | observed, shown | 03-01 00:31 | 03-01 00:31 | 03-01 00:31 | null |
| 2 | – | – | observed, shown | 03-02 00:31 | 03-02 00:31 | 03-02 00:31 | null |
| 3 | – | – | fetch_failed | 03-03 01:45 | **03-02 00:31** | 03-02 00:31 | null |
| 4 | – | **S2** out_of_stock | observed, **absent** | 03-04 00:31 | 03-04 00:31 | **03-02 00:31** | null |
| 5 | **P2** 2,690.00 | **S3** in_stock | observed, shown | 03-05 00:31 | 03-05 00:31 | 03-05 00:31 | 03-05 00:31 |
| 6 | – | – | unchanged row from step 5 | 03-05 00:31 | 03-05 00:31 | 03-05 00:31 | 03-05 00:31 |
| 7 | **P3** 2,450.00 | – | observed, shown | 03-06 00:31 | 03-06 00:31 | 03-06 00:31 | 03-06 00:31 |

### Exact history after step 7

| Row | price_lkr | basis | observed_at | previous_observed_at |
| --- | ---: | --- | --- | --- |
| P1 | 2450.00 | cash | 2027-03-01 00:31Z | null |
| P2 | 2690.00 | cash | 2027-03-05 00:31Z | **2027-03-02 00:31Z** |
| P3 | 2450.00 | cash | 2027-03-06 00:31Z | 2027-03-05 00:31Z |

| Row | stock_state | observed_at | previous_observed_at |
| --- | --- | --- | --- |
| S1 | in_stock | 2027-03-01 00:31Z | null |
| S2 | out_of_stock | 2027-03-04 00:31Z | 2027-03-02 00:31Z |
| S3 | in_stock | 2027-03-05 00:31Z | 2027-03-04 00:31Z |

Six days and seven steps produce three price rows and three stock rows. P2 points back to 2 March, not 4 March, because the page showed no price on 4 March. The price changed at some time between 2 and 5 March, and that is all we know.

### What the buyer sees

Times are Asia/Colombo.

| Step | Freshness | Visible result |
| --- | --- | --- |
| 1 | Fresh | LKR 2,450.00 · In stock · Checked 1 Mar, 06:01 |
| 2 | Fresh | LKR 2,450.00 · In stock · Checked 2 Mar, 06:01 |
| 3 | Fresh until 18:01 on 3 Mar, then **stale** | The same price, still "Checked 2 Mar, 06:01". After 18:01: "Not confirmed since 2 Mar, 06:01", and it cannot be lowest. |
| 4 | Fresh | Out of stock · Last listed at LKR 2,450.00 on 2 Mar · Checked 4 Mar, 06:01. Not in the range. |
| 5 | Fresh | LKR 2,690.00 · In stock · Up LKR 240.00 (9.8%) from LKR 2,450.00 |
| 6 | Fresh | No visible change |
| 7 | Fresh | LKR 2,450.00 · In stock · Down LKR 240.00 (8.9%) from LKR 2,690.00 |

The two percentages differ because each uses the **previous** price as its denominator: 240 ÷ 2,450 = 9.8% and 240 ÷ 2,690 = 8.9%.

## Reconstructing history

**The price at time *t*** is the latest price row with `observed_at` ≤ *t*. It is *confirmed* up to the last time a price was seen before the next row, which that next row stores as `previous_observed_at`. For the newest row it is confirmed up to `last_price_observed_at`.

**Gaps** come from `listing_checks`. Price and stock have separate gaps, because one can be confirmed without the other.

| Gap | Two consecutive checks more than 36 hours apart, counting only | In the trace |
| --- | --- | --- |
| Stock | `observed` checks | 2 March 00:31 to 4 March 00:31, 48 hours |
| Price | `observed` checks with price evidence `shown` or `withdrawn` | 2 March 00:31 to 5 March 00:31, 72 hours |

- **A gap can be open.** If the last confirmation is more than 36 hours before the response is generated, the gap has a start and no end. A confirmed line is never drawn past its last confirmation.
- When a later check finds the same price, the gap closes and no price row is added.
- A series ends at its last confirmation when the listing is delisted or its [assignment period](../database/schema.md#assignment-periods) is over. It has no open gap.
- Gaps are cut to the requested window and to the assignment period.

This keeps five situations distinct without repeating a price every day:

| Situation | How it is recognized |
| --- | --- |
| Checked, unchanged | An `observed` check; no new price or stock row |
| Checked, stock changed | An `observed` check and a stock row; no price row |
| Checked, no price shown | An `observed` check with price evidence `absent`; `last_price_observed_at` does not move |
| Not checked successfully | A failed check, or none; `last_observed_at` does not move |
| Page gone | `not_found` checks; `delisted` only after three consecutive daily slots |

On a chart, price is drawn as steps, because it holds until it changes. Gaps are dashed and labelled "price not confirmed". They are never interpolated or drawn as zero.

### History and identity

A variant's history includes a listing only for the [periods it was assigned to that variant](../database/schema.md#assignment-periods). A series can therefore begin in the middle of a listing's life. Each point says what kind it is:

| Kind | Meaning | Counted as a price change? |
| --- | --- | --- |
| `first` | First price seen in this period. It may have no price row of its own, if the page was reused at an unchanged price. | No |
| `change` | A price row inside the period | Yes |
| `carried` | The price already in force when the requested window starts | No |

So if a page is reused for another bottle, the difference between the two bottles' prices is never shown as a price rise or fall. If the page has given no price since the current period began, the offer has **no** price. The earlier bottle's price is never carried over to it.

### Which history is public

Current offers and history have different rules. Old, stale and out-of-stock prices belong in history. Unconfirmed, unpublished and removed ones do not. A point, gap or date is public only when all of these are true **now**:

1. The source has publication enabled.
2. The listing is `active` or `delisted`. It is not `duplicate` or `removed_on_request`.
3. The listing is not waiting for review. A manual hold or changed claims hide its whole history until a person decides.
4. The time falls in a period assigned to this variant by a decision a person has confirmed.

Freshness, stock state and delisting never hide history. They are labelled. A held value never appears, because it is not in the history. One function applies this rule to every public response that contains history, including the last price change on an offer.

## Statistics

Suppose three distinct sellers have eligible offers of LKR 2,450.00, 2,600.00 and 2,990.00.

| Statistic | Calculation | Result | Shown in the pilot? |
| --- | --- | ---: | --- |
| Minimum | Smallest | 2,450.00 | **Yes** |
| Maximum | Largest | 2,990.00 | **Yes** |
| Spread | 2,990 − 2,450 | 540.00 | **Yes**, as "difference" |
| Spread % | 540 ÷ 2,450, the **lowest** eligible price | 22.0% | **Yes**, with "above the lowest" |
| Median | Middle value | 2,600.00 | No |
| Mean | 8,040 ÷ 3 | 2,680.00 | No |

For the two-seller example (2,450.00 and 2,600.00) the spread is LKR 150.00, or 6.1% above the lowest. The median and mean are both 2,525.00, a price nobody offers.

**Decision:** show minimum, maximum and spread only. With two or three sellers the median and mean suggest a "typical market price" the data cannot support. Reconsider the median once a variant regularly has five or more distinct eligible sellers. Do not add averages over time, "good deal" scores or predictions.

### Rules for every percentage

- Name the denominator next to the number or in its label.
- Price change: the previous price. Spread: the lowest eligible price. Coverage: all active listings on approved sources, except excluded ones.
- Show one decimal place, and the count when the base is under 100: "52 of 54 (96.3%)".
- Calculate from exact decimals and round only for display.
