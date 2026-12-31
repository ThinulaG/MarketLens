# Matching

**Status:** Proposed · **Authoritative for:** normalization, identity rules, exclusions, corrections and match quality · **Last reviewed:** 2026-12-31

Matching answers one question: *is this listing exactly this sellable variant?* It uses explicit evidence and curated data. It never guesses, scores or ranks. When evidence is missing or disagrees, a person decides.

## What must be known

A listing matches automatically only when all six facts are settled and nothing contradicts them.

| Fact | Can come from | If missing |
| --- | --- | --- |
| Brand | Seller's text, or an active manufacturer part number | Review |
| Family code | Seller's text, looked up in curated codes and aliases, or an active part number | Review |
| Colour | Seller's text, or an active part number | Review |
| Volume | Seller's text, or an active part number | Review |
| Pack count | "Single" or no multi-item wording; or an active part number | Treated as 1 only if there is no sign of a set, combo, pack or multiplier |
| Originality claim | **Only** the seller's own words | Review. Nothing else can supply it. |

### When a part number is enough

An exact match to an **active** manufacturer part number or barcode settles brand, family, colour, volume and pack count, because the reference catalogue says what that number means. It does not:

- supply the originality claim, since aftermarket sellers quote original part numbers too;
- override contradictory text, which causes a conflict and goes to review;
- work when the number is only `pending`, belongs to another brand, or appears after "compatible with" or "replaces".

## Reference catalogue rules

- Every active variant has manufacturer evidence of an [accepted kind](../database/schema.md#catalogue-evidence), with its reference and the date it was read. Seller pages and photos of packaging are not evidence for the catalogue.
- Variants without a verified colour and volume stay `draft` and cannot be matched.
- The catalogue is a versioned data file in the repository, loaded by a command. This gives review, history and rollback without an editing screen.
- Codes are unique **within a brand** in the pilot's one category. The same code at two brands is two products.
- A listing with a valid brand and an unknown code goes to review as `R_UNKNOWN_VARIANT`. The system never creates a variant from a seller's text.

## Normalization

Raw text is never changed. Normalized values are stored as decision evidence, with the text that produced them.

1. Apply Unicode NFKC, upper-case, and collapse whitespace.
2. Split into tokens and keep their order, so the words around a code can be inspected.
3. Join a known letter prefix to its number: `GT 52`, `GT-52` and `GT52` become `GT52`; `GI 790` and `GI-790` become `GI790`.
4. Read volume only when a number is attached to `ML` or `MILLILITRE(S)`. Read pack count only from pack words or multipliers such as `X4`.
5. Map colour words through a short list: `C`, `CYAN` → cyan; `BK`, `BLACK` → black; and so on. A single letter counts only inside a labelled colour field.
6. Look up brand aliases, codes and part numbers as **whole tokens**.

### Avoiding substring mistakes

| Text | Wrong reading | Rule that prevents it |
| --- | --- | --- |
| "HP Smart Tank 515" | Ink code 515 or 51 | Whole tokens only, and the code must be in the curated list for that brand |
| "Epson L3110" | Contains 003 or 110 | Same |
| "HP 52" | GT52 | A prefix is part of the code. "52" alone is ambiguous. |
| "003 ink, 65ml" without a brand | Epson 003 | Number-only codes need the brand stated |
| "0032" or "3" | 003 | Codes are text with exact length |

### Printer lists

"Compatible with HP Smart Tank 515" on an original bottle is a compatibility list. "Compatible with HP GT52" describes an aftermarket bottle. The difference is what follows the phrase:

- followed by an **ink code or part number** → aftermarket, excluded;
- followed by a **printer model**, with an explicit originality claim elsewhere → ignored for identity;
- anything unclear → review.

Printer models are kept as raw text. They never identify a bottle.

## Decision order

```mermaid
flowchart TD
    start["Normalized listing"] --> x{"Clear exclusion?<br/>aftermarket, refill, set,<br/>cartridge, other brand"}
    x -- "yes" --> ex["excluded"]
    x -- "no" --> c{"Any conflict?<br/>two codes, two colours,<br/>volume or number disagrees"}
    c -- "yes" --> rv["needs_review"]
    c -- "no" --> o{"Seller explicitly<br/>claims original?"}
    o -- "no" --> rv
    o -- "yes" --> m{"Active part number?"}
    m -- "yes" --> ok["matched"]
    m -- "no" --> f{"Brand, family, colour and<br/>volume all stated, and<br/>one active variant fits?"}
    f -- "yes" --> ok
    f -- "no" --> rv
    ok --> h["Waits for human confirmation"]
```

Exclusions come first, so an aftermarket bottle that quotes a genuine part number can never match.

## Reason codes

| Code | Outcome | Meaning |
| --- | --- | --- |
| `M_MPN_EXACT` | matched | Active manufacturer identifier, no conflict |
| `M_FULL_ATTRIBUTES` | matched | Brand, family, colour and volume all explicit |
| `M_MANUAL` | matched | A person decided, with a note |
| `M_VARIANT_MERGED` | matched | Moved because two variants were merged |
| `R_COLOUR_MISSING` | needs_review | No colour and no resolving identifier |
| `R_VOLUME_MISSING` | needs_review | No volume and no resolving identifier |
| `R_VOLUME_CONFLICT` | needs_review | Stated volume differs from every active variant of that family and colour |
| `R_CODE_MISSING` | needs_review | No recognized ink code |
| `R_CODE_AMBIGUOUS` | needs_review | Partial code, more than one code, or a code without a stated brand |
| `R_IDENTIFIER_CONFLICT` | needs_review | Part number disagrees with the text |
| `R_IDENTIFIER_PENDING` | needs_review | Part number is known but not approved |
| `R_ORIGINALITY_MISSING` | needs_review | No explicit original claim |
| `R_PACK_AMBIGUOUS` | needs_review | Possible set or multiplier |
| `R_UNKNOWN_VARIANT` | needs_review | Not in the reference catalogue |
| `R_CLAIMS_CHANGED` | needs_review | Identity evidence changed after a person decided |
| `R_MANUAL_HOLD` | needs_review | A person needs more information, with a note |
| `X_AFTERMARKET` | excluded | Compatible or third-party ink |
| `X_REFILL` | excluded | Refilled or remanufactured |
| `X_MULTIPACK` | excluded | Set, combo, bundle or multipack |
| `X_NOT_INK_BOTTLE` | excluded | Cartridge, toner, printer or other item |
| `X_OTHER_BRAND` | excluded | Not Epson, Canon or HP |
| `X_MANUAL` | excluded | A person decided, with a note |

### When several reasons apply

The evidence lists every missing or conflicting fact. The single reason code is the **first** that applies in this order, so results are repeatable:

1. `R_IDENTIFIER_CONFLICT`, `R_VOLUME_CONFLICT`, `R_CODE_AMBIGUOUS`, `R_PACK_AMBIGUOUS`
2. `R_ORIGINALITY_MISSING`
3. `R_IDENTIFIER_PENDING`
4. `R_CODE_MISSING`, `R_UNKNOWN_VARIANT`, `R_COLOUR_MISSING`, `R_VOLUME_MISSING`

This follows the decision order above. A listing with neither colour nor volume is `R_COLOUR_MISSING`, with both facts in its evidence. `R_CLAIMS_CHANGED` and `R_MANUAL_HOLD` are set by their own events, not by this list.

## Worked cases

All listings are fictional. The fixture catalogue has active variants for HP GT52 cyan 70 mL (part number M0H54AA) and HP GT52 magenta 70 mL. "Range" means the displayed price range for **HP GT52 cyan**, once the match is confirmed and the offer is [eligible](../analytics/prices.md#eligibility).

| Case | Raw title | Normalized: brand · family · colour · mL · pack · claim · number | Outcome and reason | Affects the cyan range? |
| --- | --- | --- | --- | --- |
| MC-01 | HP GT52 Cyan Original Ink Bottle 70ml (M0H54AA) | HP · GT52 · cyan · 70 · 1 · original · M0H54AA | matched, `M_MPN_EXACT` | **Yes**, Alpha, LKR 2,450.00 |
| MC-02 | Original Ink Bottle - GT-52 CYAN 70 ML Genuine HP | HP · GT52 · cyan · 70 · 1 · original · – | matched, `M_FULL_ATTRIBUTES` | **Yes**, Beta, LKR 2,600.00 |
| MC-03 | HP GT52 Magenta Original Ink Bottle 70ml | HP · GT52 · magenta · 70 · 1 · original · – | matched to the **magenta** variant | No. Different variant. |
| MC-04 | Cyan Ink 70ml compatible with HP GT52 | – · (GT52 as target) · cyan · 70 · 1 · aftermarket · – | excluded, `X_AFTERMARKET` | No |
| MC-05 | HP GT52 Original Ink Set - 4 Colours | HP · GT52 · several · – · 4 · original · – | excluded, `X_MULTIPACK` | No |
| MC-06 | HP GT52 Cyan Original Ink Bottle 100ml | HP · GT52 · cyan · **100** · 1 · original · – | needs_review, `R_VOLUME_CONFLICT` | No. The volume contradicts the catalogue. |
| MC-07 | HP GT52 Original Ink Bottle 70ml | HP · GT52 · **?** · 70 · 1 · original · – | needs_review, `R_COLOUR_MISSING` | No |
| MC-08 | HP 52 Cyan Ink Bottle Original 70ml | HP · **52?** · cyan · 70 · 1 · original · – | needs_review, `R_CODE_AMBIGUOUS` | No |
| MC-09 | Same page as MC-01, found again as `…/gt52-cyan?utm_source=fb` | Same listing after URL cleaning | No new listing or decision | No extra offer. Alpha still counts once. |
| MC-10 | HP GT52 Original Ink Bottle 70ml (Gamma) | As MC-07 at first | See the correction below | Yes while wrongly matched, then **no** |
| MC-11 | HP Smart Tank 515 Original Ink Bottle Cyan 70ml | HP · **none** · cyan · 70 · 1 · original · – | needs_review, `R_CODE_MISSING` | No. 515 is a printer. |
| MC-12 | HP M0H54AA Original Ink Bottle | HP · GT52\* · cyan\* · 70\* · 1\* · original · M0H54AA | matched, `M_MPN_EXACT` | **Yes**. \*Resolved by the number. |
| MC-13 | HP GT52 Magenta Original 70ml M0H54AA | HP · GT52 · magenta · 70 · 1 · original · M0H54AA | needs_review, `R_IDENTIFIER_CONFLICT` | No. The number means cyan. |
| MC-14 | HP GT52 Cyan Ink Bottle 70ml | HP · GT52 · cyan · 70 · 1 · **none** · – | needs_review, `R_ORIGINALITY_MISSING` | No |
| MC-15 | HP GT52 Cyan Original 70ml M0H54AE | HP · GT52 · cyan · 70 · 1 · original · M0H54AE | needs_review, `R_IDENTIFIER_PENDING` | No, until [Q-04](../planning/open-questions.md#q-04) is decided |
| MC-16 | Original quality cyan ink for HP GT52 70ml | – · (GT52 as target) · cyan · 70 · 1 · aftermarket · – | excluded, `X_AFTERMARKET` | No. "Original quality" is not a claim of an original product. |

### MC-10: correcting a wrong match

1. **2027-03-20.** Gamma has been added as a third source. Its title has no colour, so listing 503 goes to review. The operator reads "cyan" from the product photo, matches it to variant 101 (`M_MANUAL`) and confirms it.
2. **2027-03-26.** Gamma replies that the bottle is magenta.
3. The operator reassigns listing 503 to the magenta variant. The listing has one [assignment period](../database/schema.md#assignment-periods), so the new decision covers it from the first observation. It was never cyan.
4. Gamma's offer leaves the cyan range at once. Its **whole** price history now appears under magenta and no longer under cyan.
5. The first decision, its note and its dates remain on record. No price row was changed.

## Human confirmation

During the pilot, **no match is public until a person confirms it**, including automatic ones. The operator sees the raw title, the normalized fields, the variant and a link to the page.

Confirmation survives routine edits. If the seller changes the text but the normalized evidence is identical, the decision stands. If the evidence differs:

- a rule-made decision is evaluated again, and a changed result needs a new confirmation;
- a manual decision is never overwritten. The listing moves to review as `R_CLAIMS_CHANGED` and is withdrawn meanwhile, including its history.

Either way the new decision starts a new [assignment period](../database/schema.md#assignment-periods) at the changed observation. Earlier periods keep their confirmed variant.

## Search is separate

Search may offer "Did you mean GT52?" for "GT25". That is a ranking aid for a person. It is computed from catalogue codes, never writes a decision, and never feeds the matcher. See [search behaviour](../backend/api.md#search-behaviour).

## Measuring quality

### Labelled evaluation set, version 1

Sixty fictional listings, labelled by hand before the matcher is written. The size is a proposal: large enough to cover each rule about twice, small enough to check in one sitting.

| Group | Expected outcome | Count |
| --- | --- | ---: |
| Eligible, clearly identified; varied spelling and order; all three brands | matched | 24 |
| Missing, ambiguous or conflicting evidence | needs_review | 14 |
| Aftermarket, refill, multipack, cartridge, other brand | excluded | 22 |
| **Total** | | **60** |

At least 25 of the 60 must be hard negatives: listings that differ from a true match by one detail, such as MC-04, MC-06, MC-08, MC-11, MC-13 and MC-16.

When live sources exist, add a second set from real, permitted listings. Label it without looking at the matcher's output. Never move a case between sets to improve a result.

### Measures

| Measure | Definition | Proposed target |
| --- | --- | --- |
| Automatic precision | Correct automatic matches ÷ all automatic matches | No wrong matches |
| Automatic recall | Correct automatic matches ÷ listings labelled as matched | ≥ 22 of 24 |
| Exclusion precision | Correct exclusions ÷ all exclusions | No eligible listing excluded |
| Review rate | Listings sent to review ÷ all listings | Reported, no target yet |
| Decision coverage | Discovered listings that are matched and confirmed, or excluded ÷ all discovered listings, including [pages never read](ingestion.md#pages-that-have-never-been-read) | 100%, or on hold or dismissed with a written reason, before release |

Precision comes first because a missed match costs the operator a minute, while a wrong one misleads a buyer.

**Always report counts**: "24 of 24", not "100%". Small samples prove little. With 24 correct matches and no errors, the true error rate could still be about 12% (the "rule of three": 3 ÷ 24 at 95% confidence). Showing an error rate below 1% would need roughly 300 decisions without a mistake. That is why confirmation stays mandatory throughout the pilot.

**No results exist yet.** Nothing in this section is a measurement.
