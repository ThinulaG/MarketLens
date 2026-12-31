# Future upgrades

**Status:** Direction only, not approved work · **Authoritative for:** expansion order, scaling triggers and migration paths · **Last reviewed:** 2026-12-31

Nothing on this page belongs in the pilot backlog. It exists so that today's choices do not block tomorrow's.

## Expansion order

Each step needs a fresh [assessment](#category-assessment). An earlier success does not approve the next step.

1. Original ink bottles.
2. Calculators and photocopy paper, evaluated independently.
3. Toners, printers and UPS units.
4. SSDs, RAM and processors.
5. Phones and laptops.
6. Broader product categories.

The order moves from few identity attributes to many. Later categories also involve warranty, regional models and larger price differences.

## Category assessment

Copy this table for each candidate. Sample about 50 listings by hand, and record dates and counts.

| Question | Measure | Proposed "go" level | Why this level |
| --- | --- | --- | --- |
| **Permission** | Sources with a recorded basis | At least 2 approved, plus 1 more candidate | One source is not a comparison. The third protects against loss. |
| **Sources for useful coverage** | Sources needed before most sampled variants have two sellers | 5 or fewer | Each source adds an adapter to maintain |
| **Listings per source** | Eligible listings | At least 10 on each of 2 sources | Below this, an adapter costs more than it returns |
| **Overlap** | Variants with two or more distinct sellers | At least 10 | Double the ink threshold of 5, because a second category must repay new rules and data |
| **Identifier quality** | Sampled listings with a manufacturer code or every identity attribute | At least 70% | Below this, manual review dominates |
| **Variant complexity** | Attributes needed to separate variants | 6 or fewer | More attributes mean more missing data and conflicts |
| **Price comparability** | Sampled listings with a clear full-payment price for the same thing | At least 80% | Otherwise most offers are ineligible |
| **Update frequency** | How often prices change in a two-week sample | A daily check is enough | Faster checks need terms or permission that cover them, and capacity |
| **Maintenance** | Expected weekly review and adapter work, based on ink results | 2 hours or less for all categories together | One person runs this |
| **Matching safety** | Wrong automatic matches on the labelled sample | 0, reported with the sample size | The product's main promise |

**Go** when all levels are met. **No-go** if permission or matching safety fails, whatever the rest shows. For any other single miss, the owner may approve a time-limited trial with a written reason. All levels are proposals to be adjusted with ink pilot results.

## What changes for the next categories

**Stay the same:** the core tables, jobs, price events, history, corrections and the way decisions are recorded. Existing ink matches do not change.

**Added for each category:** a rules folder, an attribute table, reference data and an evaluation set.

**Changed on purpose, with its own design:** the words and filters that search understands, the attribute fields in the API, and the labels on screen. They are ink-specific today. Paper also adds a statistic. If existing API fields would change meaning, that needs a new API version.

**Settle when the second category is designed:** codes are unique by brand and category, but aliases by brand alone. That is safe with one category and must be aligned before a second.

Do not build a general category framework before then.

### Calculators

- The **model number** is close to the whole identity. Suffixes and edition words matter, so "fx-100" and "fx-100 PLUS" (illustrative) would be different products. The whole-token rule applies unchanged.
- Colour may be a variant or may not affect price. Decide from data.
- There is no volume, and pack count is normally 1.
- Sellers' claims about genuineness need the same attributed wording.
- Attribute table: edition, colour, power source.

### Photocopy paper

- Identity is brand, product line, **size** (such as A4), **GSM**, **sheets per ream** and **reams per pack**. There is often no useful manufacturer code, so matching depends on complete attributes.
- A ream and a carton are different variants. They are never merged, even when sold on one page.
- **Unit price becomes useful.** It would be a new, separate statistic: price per 100 sheets. For example, a fictional 500-sheet ream at LKR 1,500.00 is LKR 300.00 per 100 sheets. A five-ream carton at LKR 7,250.00 is LKR 290.00 per 100 sheets.
- Compare unit prices only within the same size and GSM.
- Delivery matters more, because paper is heavy and cheap. "Before delivery" may not be enough, and this could be a reason for no-go.

## Workload model

**Assumptions:** one check per listing per day, one request per check, 300 KB per page, two price changes per listing per month, 150 bytes per check row and 200 per price row including indexes, a 5-second gap per source, and one minute to confirm a match. These are planning figures, not measurements.

| | 10k listings | 100k | 1M | 10M |
| --- | ---: | ---: | ---: | ---: |
| Average requests per second | 0.12 | 1.2 | 11.6 | 116 |
| Download per day | 3 GB | 30 GB | 300 GB | 3 TB |
| Price rows per year | 240,000 | 2.4 million | 24 million | 240 million |
| Price storage per year | 48 MB | 480 MB | 4.8 GB | 48 GB |
| Check rows per year | 3.65 million | 36.5 million | 365 million | 3.65 billion |
| Check storage per year | 0.55 GB | 5.5 GB | 55 GB | 548 GB |
| Fewest sources at a 5 s gap, all day | 1 | 6 | 58 | 579 |
| Hours to confirm every match once | 167 | 1,667 | 16,667 | 166,667 |

**What this shows:**

- **Human review is the first limit, not the database.** Confirming 10,000 matches takes about a month of full-time work.
- Page-by-page collection stops making sense around 100k listings. From there, growth depends on authorized feeds.
- `listing_checks` is the first table that needs summarizing.
- 10M listings would be a different company with seller partnerships. It is included to test the design, not as a plan.

## Upgrades and their triggers

Row counts alone never trigger a change. Each needs a measured problem that lasted, and a simpler fix that was tried first.

| Upgrade | Trigger (measured) | Try first | Migration | Rollback | Cost direction |
| --- | --- | --- | --- | --- | --- |
| Sampled confirmation | At least 300 consecutive correct decisions for one rule | Better aliases and reference data | Switch one reason code at a time; keep random audits | Turn full confirmation back on | Saves time |
| Per-listing or adaptive schedule | Daily checks waste most requests, or a source asks for fewer | Adjust the source interval | Move `next_check_at` to listings; start from equal intervals | Return to the source schedule | Lower traffic |
| Several workers | A daily cycle misses its window for 7 days | Start slots earlier; use feeds | Workers claim job rows with row locks | Run one worker | A larger server |
| Message broker | Row-claimed jobs still lag or block the database | Tune queries and batches | Publish jobs beside the table, compare, then switch | Read from the table again | One more service |
| Summarized checks | Check queries miss targets or backups exceed their window | Index and query tuning | Build gap intervals, compare, then purge | Restore from backup | Lower storage |
| Partitioned history | Maintenance or deletes on history affect users | Summarize checks | Partition by month on a copy, then swap | Swap back | Neutral |
| Larger or managed database | p95 over 300 ms for 7 days with tuned queries, or a failed restore target | Tune, then a larger server | Dump and restore, or replicate, then switch | Keep the old server for 7 days | From $15.15 a month at today's [listed price](../operations/deployment.md#costs) |
| Trigram search | [ADR 0008](../decisions/0008-search.md) trigger | Better word lists | Add for "no result" only | Drop the index | None |
| Search engine | PostgreSQL misses the target after tuning, across many categories | Trigram, read replica | Build from the database, compare results in parallel | Route back to PostgreSQL | One more service |
| Next.js page or data caching | Page p95 over 300 ms for 7 days, with rendering or API calls as the cause | Faster queries; the existing API cache | New decision record; one page at a time; prove that a removal still clears within 60 seconds | Turn caching off | Security review time |
| Model-suggested matches | Review over 2 hours a week after rule fixes | Better rules | Suggestions only inside review, measured against people | Turn off suggestions | Model and labelling cost |
| Accounts and alerts | Buyers ask for them, and the return rate supports it | A bookmarkable page | Separate module, privacy review first | Turn off and delete the data | Email, privacy duties |

A possible later shape, shown only to separate it from the pilot:

```mermaid
flowchart LR
    feeds["Seller feeds"] --> intake["Feed intake<br/>(future)"]
    pages["Permitted pages"] --> workers["Several workers<br/>(future)"]
    intake --> primary[("PostgreSQL")]
    workers --> primary
    primary --> replica[("Read replica<br/>(future)")]
    primary --> searchx["Search index<br/>(future, only if needed)"]
    replica --> webx["Web"]
    searchx --> webx
```

## Making the decision

1. State the measured problem, for how long, and its effect on buyers or the operator.
2. Record what simpler fix was tried and its result.
3. Write an ADR with costs, migration, rollback and the signal for turning back.
4. Run old and new side by side and compare results before switching.
5. Remove the old path only after the rollback period ends.
