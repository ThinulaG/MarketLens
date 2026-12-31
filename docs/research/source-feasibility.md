# Source feasibility

**Status:** Research in progress · **Authoritative for:** evidence about sources, categories and competitors · **Last reviewed:** 2026-12-31

No store was visited, crawled or contacted while writing this page. Every statement below carries one of these labels.

| Label | Meaning |
| --- | --- |
| **Earlier observation** | Reported by the owner's previous research. Not rechecked. |
| **Estimate** | A figure derived from earlier observations. |
| **Verified** | Read on an official page on the stated date. |
| **Self-described** | A company's claim about itself, seen in a search result. |
| **Judgement** | The author's reasoning, open to challenge. |

## Prior evidence

| Candidate source | Previously observed listings | Label |
| --- | ---: | --- |
| CartridgeHouse.lk | 23 | Earlier observation |
| TheLaptopAccessories.lk | 19 | Earlier observation |
| Techin.lk | 12 | Earlier observation |
| **Total** | **54** | Sum of the three |

The same research estimated 25–35 distinct products (Estimate) and reported 15 overlapping products between the first two sources (Earlier observation).

These are leads. They do **not** establish current inventory, how many listings are eligible single original bottles, whether two "overlapping products" are the same colour and volume, or permission to collect. The date and method of the research were not recorded in the brief, so its age is unknown.

One simple check: if all 15 overlaps are real, each uses one listing at each of the first two sources. That accounts for 30 of their 42 listings and leaves 12 others. This is consistent with 25–35 distinct products overall, but consistency is not confirmation.

## Candidate assessment

| | CartridgeHouse.lk | TheLaptopAccessories.lk | Techin.lk |
| --- | --- | --- | --- |
| Proposed role | First comparison pair | First comparison pair | Third source, after the pair works |
| Reason | Most listings, reported overlap | Reported overlap with the first | Tests whether a new source is cheap to add |
| Terms reviewed | **Missing** | **Missing** | **Missing** |
| Robots guidance reviewed | **Missing** | **Missing** | **Missing** |
| Terms allow, restrict or say nothing about collection and reuse | **Unknown** | **Unknown** | **Unknown** |
| Written permission, if the terms restrict it or are unclear | **Unknown** | **Unknown** | **Unknown** |
| Who the seller is, and whether independent of the others | **Unknown** | **Unknown** | **Unknown** |
| Feed or API available | **Unknown** | **Unknown** | **Unknown** |
| Stable product identifiers | **Unknown** | **Unknown** | **Unknown** |
| Eligible listing count | **Unknown** | **Unknown** | **Unknown** |
| Verified two-seller variants | **Unknown** | **Unknown** | **Unknown** |

[ML-002](../planning/implementation-plan.md#ml-002) fills in the first two columns and [ML-040](../planning/implementation-plan.md#ml-040) the third. The questions to answer are in the [onboarding checklist](../data-pipeline/ingestion.md#onboarding-a-source).

## What manufacturers publish

These are the only product facts checked for this documentation set. They matter because the reference catalogue needs evidence that does not come from sellers.

| Fact | Label and source |
| --- | --- |
| HP's Sri Lanka site lists the GT52 cyan bottle as **M0H54AA**, 70 ml, with a stated yield of about 9,100 pages. | Verified 2026-12-31, [HP Sri Lanka][hp-lk] |
| HP's Middle East site lists a GT52 cyan bottle as **M0H54AE**, 70 ml, with a stated yield of about 8,000 pages. | Verified 2026-12-31, [HP Middle East][hp-me] |
| Epson Singapore lists ink code 003 with SKUs C13T00V100 (black), C13T00V200 (cyan) and C13T00V300 (magenta). The page text gives **no volume**. | Verified 2026-12-31, [Epson Singapore][epson-sg] |
| Canon Asia lists GI-790 in cyan, magenta, yellow and pigment black (PGBK). The page gives **no volume**. | Verified 2026-12-31, [Canon Asia][canon-asia] |

What this changes in the design:

- **One bottle can carry more than one manufacturer number.** Part numbers are therefore stored as separate, individually approved identifiers. The two HP pages agree on name, colour and volume but differ on yield, so treating them as the same variant is an owner decision: [Q-04](../planning/open-questions.md#q-04).
- **Volume is not always easy to verify.** A variant stays a draft until its volume has evidence. See [matching](../data-pipeline/matching.md#reference-catalogue-rules).
- **Family codes can be short numbers.** "003" must be kept as text with its leading zeros, and only counts when the brand is also stated.

## Why ink bottles before broader electronics

Every rating here is a Judgement. [Future upgrades](../planning/future-upgrades.md#category-assessment) turns the same questions into a reusable, measured assessment.

| Question | Original ink bottles | Phones, laptops, SSDs |
| --- | --- | --- |
| How is identity expressed? | Brand + family code + colour + volume | Many configuration options, regional models, bundled warranties |
| What does a wrong match look like? | Wrong colour or an aftermarket bottle; usually visible in the title | Subtle: different RAM, region or warranty at a similar title |
| How many attributes decide a variant? | About four | Often eight or more |
| How comparable are prices? | High, once cash price and pack size are fixed | Weaker: warranty, installments and trade-ins change the offer |
| Can one person audit everything? | Yes, at the reported scale | Unlikely |
| Main weakness | Small catalogue, modest savings per purchase, uncertain demand | Crowded with existing comparison sites |

Ink is a good test of matching discipline. It is not proof of demand. The pilot should measure usefulness before any expansion.

## Competitive context

A web search on 2026-12-31 returned several Sri Lankan comparison sites. All claims are Self-described and none was tested.

| Site | What it says about itself |
| --- | --- |
| [PriceSriLanka.lk](https://www.pricesrilanka.lk/) | Covers 200+ stores, mainly electronics |
| [PricePulse.lk](https://www.pricepulse.lk/) | Scans leading retailers every 24 hours |
| [PricePlease.lk](https://priceplease.lk/) | Scans 36 stores |
| [Phones Sri Lanka Deals](https://phones.srilankadeals.com/) | Compares mobile phones across 23+ stores |
| [AnyPrice.lk](https://anyprice.lk/) | Lists offers in fashion, beauty and other categories |

Implications (Judgement):

- Store count is not a realistic advantage for a one-person project.
- A credible difference is **exact variant matching, visible observation times and honest gaps**, in a category where a wrong colour or an aftermarket bottle is a real loss.
- Whether these sites already cover ink bottles is unknown. That is worth ten minutes of manual checking before the owner approves the category: [Q-09](../planning/open-questions.md#q-09).

## Legal and policy context

This is orientation for the owner, not legal advice.

- **Robots guidance is not permission.** RFC 9309 states that its rules are not a form of access authorization. It also says a crawler must assume complete disallow when robots.txt is unreachable because of a server or network error. ([RFC 9309][rfc9309], verified 2026-12-31)
- **Unauthorized access is a criminal matter in Sri Lanka** under the Computer Crime Act, No. 24 of 2007 ([official text][cca]). The search found nothing that settles how it applies to collecting public web pages. The owner has accepted that risk where a store's terms are silent ([Q-15](../planning/open-questions.md#q-15)). Local advice before the first such live run is recommended ([Q-08](../planning/open-questions.md#q-08)).
- **Personal data.** MarketLens needs no buyer data, but server logs hold IP addresses. A third-party tracker reports that the 2025 amendment to the Personal Data Protection Act moved commencement to ministerial orders, and that an order dated 22 July 2026 brings Parts I and III into operation on **1 January 2027** ([tracker][pdpa-tracker], last verified by its author 2026-09-01). An older page on the [Data Protection Authority's site][dpa] still describes the earlier dates. The Gazette itself was not read. See [Q-08](../planning/open-questions.md#q-08).

## Verification gaps

| Gap | Consequence if ignored | Closed by |
| --- | --- | --- |
| Terms, robots guidance and basis for collecting for each source | Collection might be unwelcome or unlawful | ML-002, ML-040 |
| Who runs each shop | Three websites do not prove three sellers. A comparison needs two. | ML-002, ML-040 |
| Current eligible listing count | Pilot could be too thin to compare anything | ML-002, ML-038 |
| Overlap measured at variant level | "15 overlaps" may shrink once colour and volume are required | ML-038 |
| Manufacturer evidence for volumes and part numbers | Variants cannot be activated | ML-003 |
| Page structure and stable identifiers | Duplicate or lost listings | ML-002 |
| Whether sellers state originality explicitly | Many listings could be held for review | ML-002 |

## Fallback plan

Development continues on fixtures while any of this is unresolved. If a candidate has no [basis for collecting](../data-pipeline/ingestion.md#permission-to-collect), refuses, blocks access, or has too little usable overlap:

1. Record the outcome and date in the candidate table above. Do not work around a refusal.
2. Build a shortlist of up to five replacements from the owner's knowledge or manufacturer reseller lists.
3. Score each on permission, eligible listings, overlap with an approved source, identifier quality and page simplicity. Permission is pass or fail.
4. A replacement for the first pair must share at least 5 variants with the other approved source, checked by hand.
5. If two approved sources with that overlap cannot be found, pause live work. The owner chooses between seller-supplied price lists, another category from the expansion list, or stopping.

## References

All accessed 2026-12-31.

[hp-lk]: https://www.hp.com/lk-en/products/ink-toner/product-details/8401581
[hp-me]: https://www.hp.com/emea_middle_east-en/products/ink-toner/product-details/product-specifications/12206750
[epson-sg]: https://www.epson.com.sg/i/003
[canon-asia]: https://asia.canon/en/business/pixma-g2010/product
[rfc9309]: https://www.rfc-editor.org/rfc/rfc9309.html
[cca]: https://documents.gov.lk/view/acts/2007/7/24-2007_E.pdf
[pdpa-tracker]: https://readme.lk/digital-policy-watch/personal-data-protection-amendment-act-no-22-of-2025/
[dpa]: https://www.dpa.gov.lk/est.php

- [HP GT52 cyan, Sri Lanka site][hp-lk] and [Middle East site][hp-me]
- [Epson 003 ink series, Singapore site][epson-sg]
- [Canon PIXMA G2010 related consumables][canon-asia]
- [RFC 9309, Robots Exclusion Protocol][rfc9309]
- [Computer Crime Act, No. 24 of 2007][cca] (located by search; full text not analysed)
- [Tracker page for the PDPA amendment][pdpa-tracker] and [Data Protection Authority announcement][dpa]
