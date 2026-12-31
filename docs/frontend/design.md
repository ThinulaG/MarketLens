# Frontend design

**Status:** Proposed · **Authoritative for:** screens, layouts, wording, visual tokens and accessibility · **Last reviewed:** 2026-12-31

Mobile first. Built with Next.js, TypeScript and Tailwind, as the owner decided in [ADR 0009](../decisions/0009-frontend.md). Public pages are rendered on the server and work without JavaScript.

## Design principles

1. **The comparison comes first.** A buyer sees price, stock and observation time without scrolling past explanations.
2. **State uncertainty in words.** "Not confirmed since 2 Mar" is clearer than a grey price.
3. **Never overclaim.** Say "Seller states: original" and "among the 2 sources MarketLens checks".
4. **Colour is never the only signal.** This matters twice here, because ink colours are also data.

## Screens and flow

```mermaid
flowchart LR
    home["Home / search"] --> results["Grouped results"]
    results --> variant["Variant page:<br/>offers + history"]
    variant --> seller["Seller's own site"]
    home --> coverage["Coverage and method"]
    variant --> coverage
    subgraph private["Private"]
        queue["Review queue"] --> item["Review one listing"]
        sources["Sources and jobs"]
    end
```

The endpoint and fields behind each screen are in the [API map](../backend/api.md#routes-at-a-glance).

## Home and search

One search field, brand and colour filters, and a sentence on coverage. No carousel, no promoted sellers.

```text
┌──────────────────────────────────────┐
│ MarketLens                 Coverage  │
│                                      │
│ Compare original ink bottles         │
│ Epson, Canon and HP · Sri Lanka      │
│ ┌─────────────────────────┐ ┌──────┐ │
│ │ HP GT52 cyan            │ │Search│ │
│ └─────────────────────────┘ └──────┘ │
│ Try: GT52 cyan · Epson 003 black     │
│                                      │
│ Brand   [Epson] [Canon] [HP]         │
│ Colour  [Black] [Cyan] [Magenta]     │
│         [Yellow]                     │
│                                      │
│ We check 2 sources once a day.       │
│ Compatible ink, refills and          │
│ multipacks are not included.         │
└──────────────────────────────────────┘
```

## Grouped results

One card per variant, never one per listing.

```text
┌──────────────────────────────────────┐
│ 1 result for "HP GT52 cyan"          │
│ Understood as: HP · GT52 · cyan      │
│                                      │
│ ┌──────────────────────────────────┐ │
│ │ ◐ HP GT52 Cyan                   │ │
│ │ 70 mL · single bottle            │ │
│ │ LKR 2,450.00 – 2,600.00          │ │
│ │ 2 sellers in stock               │ │
│ │ before delivery                  │ │
│ │ Checked today, 06:01–06:31     › │ │
│ └──────────────────────────────────┘ │
└──────────────────────────────────────┘
```

The ◐ is a colour swatch. The colour's name is always beside it. The checked times come from `observed_range`, and the source count from `coverage`.

## Variant page

The compact two-seller layout, using the [example response](../backend/api.md#example-response) at 08:30 on 6 March 2027, Asia/Colombo.

```text
┌──────────────────────────────────────┐
│ ‹ Results                            │
│ HP GT52 Cyan                         │
│ 70 mL · single bottle · M0H54AA      │
│                                      │
│ LKR 2,450.00 – 2,600.00              │
│ Difference LKR 150.00                │
│ (6.1% above the lowest)              │
│ 2 sellers in stock, among the        │
│ 2 sources MarketLens checks          │
│                                      │
│ ┌──────────────────────────────────┐ │
│ │ ✓ Lowest observed price          │ │
│ │ Alpha Ink Store                  │ │
│ │ LKR 2,450.00       cash price    │ │
│ │ ▼ Down LKR 240.00 since 5 Mar    │ │
│ │ ● In stock                       │ │
│ │ Checked today, 06:01             │ │
│ │ Seller states: original          │ │
│ │ Delivery cost not stated         │ │
│ │ [ Open Alpha Ink Store ↗ ]       │ │
│ └──────────────────────────────────┘ │
│ ┌──────────────────────────────────┐ │
│ │ Beta Office Supplies             │ │
│ │ LKR 2,600.00       cash price    │ │
│ │ No price change since 1 Mar      │ │
│ │ ● In stock                       │ │
│ │ Checked today, 06:31             │ │
│ │ Seller states: original          │ │
│ │ Delivery: "Delivery charges      │ │
│ │ apply outside Colombo"           │ │
│ │ [ Open Beta Office Supplies ↗ ]  │ │
│ └──────────────────────────────────┘ │
│                                      │
│ Price history        [90 days ▾]     │
│ 2,690 ┤          ┌─┐                 │
│ 2,600 ┤ ━━━━━━━━━━━━  Beta           │
│ 2,450 ┤ ──┄┄┄┄┄┄┄┘ └  Alpha          │
│       └─────────────────             │
│        1 Mar        6 Mar            │
│ ┄ price not confirmed                │
│ ▸ View as table                      │
│                                      │
│ About this comparison                │
│ MarketLens has not verified that     │
│ any product is original.             │
└──────────────────────────────────────┘
```

From 768 px wide the offers become a table with the same fields: seller, price and basis, stock, last checked, seller's claim, delivery, link. History sits below at full width.

### Price history

- A step chart drawn on the server as SVG. Series differ by line style and a direct label, not only by colour.
- Gaps are dashed and named. An open gap is dashed to the edge of the chart. A solid line never continues past the last confirmed price. Nothing is drawn at zero.
- Only `change` points are described as a rise or fall. A `first` point says "First observed".
- The same data is always available as a table: date, seller, event, old price, new price.
- With one observation the section says "First observed on 1 Mar. No change recorded yet." and shows no chart.

## Internal review

Plain, fast and keyboard friendly. It has two views: the queue, and one listing.

```text
┌───────────────────────────────────────────────────────────────┐
│ Review · 3 waiting                [Reason ▾] [Source ▾]       │
├───────────────────────────────────────────────────────────────┤
│ Listing 503 · Gamma · needs review: colour missing            │
│ Seller's text                      What we understood         │
│ "HP GT52 Original Ink              Brand      HP              │
│  Bottle 70ml"                      Family     GT52            │
│ SKU: –                             Colour     ? missing       │
│ [Open seller page ↗]               Volume     70 mL           │
│                                    Pack       1               │
│                                    Claim      original        │
│ Possible variants                                             │
│ ( ) HP GT52 Cyan 70 mL    ( ) HP GT52 Magenta 70 mL           │
│ Note (required) [__________________________________________]  │
│ [Match]  [Exclude]  [Keep on hold]                            │
│ Earlier decisions: none                                       │
└───────────────────────────────────────────────────────────────┘
```

- No variant is preselected. The operator must choose.
- Automatic matches waiting for confirmation show one **Confirm** button and the rule that matched them.
- If a listing has more than one [assignment period](../database/schema.md#assignment-periods), the screen lists them with their dates. The current one is selected, and the operator can choose another to correct. **Whole history** needs a second confirmation.
- After a decision the next item opens. A version conflict reloads the item with a message.
- The sources view shows access status, publication, last success, last error and next check, with **Pause** and **Unpublish**. It also lists pages that were found but never read, with **Dismiss**, which needs a reason.

## States and wording

| State | Message |
| --- | --- |
| No results | "No bottle in our catalogue matches 'GT99'." Then suggestions, if any, and the scope sentence. |
| Unknown word ignored | "We ignored: 'cheap'." |
| Out-of-scope query | "MarketLens compares single original bottles only. Compatible ink, refills and multipacks are not included." |
| Variant with no offers | "No current in-stock offer among the sources we check." |
| One eligible seller | "Only one seller currently has an eligible offer." No range or badge. |
| Stale offer | "Not confirmed since 2 Mar, 06:01. The price may have changed." |
| Out of stock | "Out of stock. Last listed at LKR 2,450.00 on 2 Mar." The date is `price_observed_at`. |
| Out of stock, price never seen | "Out of stock. No price shown." |
| Pre-order | "Pre-order only. Not compared." |
| Stock unknown | "The seller does not state stock." |
| Conditional price only | "The seller shows only a conditional price: 'Rs 2,300 with X Bank card'. Not compared." |
| Installment price only | "The seller shows only an installment price: 'Rs 500 per month'. Not compared." The amount never appears alone or in the price position. |
| "Call for price" | "The seller asks buyers to call for the price. Not compared." |
| Price unclear | "The seller's price is unclear: 'Rs 2,450 + tax'. Not compared." |
| Price held | "The seller's page now shows a very different price. We are checking it. Last confirmed at LKR 2,450.00 on 5 Mar." |
| No longer listed (history only) | "No longer listed by this seller." |
| Partial data | "1 of 2 sources could not be fully checked last time. Older results are labelled." |
| Server error | "Something went wrong on our side. Please try again." With a request ID. |

"Partial data" appears when the API's `coverage.sources_incomplete` is above zero. Quoted price wording comes from `price_text`, and is always shown as plain text in quotation marks.

**Times.** Show "today" or "yesterday" with the time, otherwise the date, always in Asia/Colombo. The exact time and zone are in the `<time>` element. **Prices.** `LKR 2,450.00`, with thousands separators and two decimals.

## Design system

Small and defined once. The values below become Tailwind theme variables, so utility classes such as `text-muted` come from this table. Do not use raw colour values or Tailwind's default palette in components. Light theme only in the MVP.

| Token | Value | Use | Contrast |
| --- | --- | --- | --- |
| `text` | `#1A1D21` | Main text | 16.9:1 on white |
| `text-muted` | `#545B66` | Secondary text | 6.8:1 on white, 6.2:1 on surface |
| `surface` | `#F4F5F7` | Page background | – |
| `border` | `#7A828E` | Inputs and cards | 3.8:1 on white |
| `accent` | `#0B5A9C` | Links, buttons, focus | 7.1:1 with white |
| `positive` | `#1B6B3A` | In stock, lowest | 6.5:1 on white |
| `caution` | `#8A4600` | Stale, held | 7.1:1 on white |
| `negative` | `#A3261B` | Errors | 7.3:1 on white |

- **Type:** the system font stack. Body 16 px, price 20 px semibold, headings 20 and 24 px. Prices use tabular figures.
- **Spacing:** steps of 4 px. Cards have 16 px padding.
- **Components:** search form, filter chip, result card, offer card or row, badge, status line, notice, history chart, history table, pagination, review panel.
- **Ink swatches** have a border, because yellow and light cyan disappear on white. They are decorative and hidden from assistive technology, since the name is in the text.

## Building it with Next.js

| Topic | Rule |
| --- | --- |
| Server and client components | Server components by default. The public pages need none on the client. The review screens use them for loading, keyboard shortcuts and saving. |
| Data | One small API client in `lib/`. Pages request data once per render, with caching off. |
| Types | Generated from the API's OpenAPI file. Never written by hand. |
| Search and filters | A normal form using GET, and links. The address holds the whole state, so results can be shared and the back button works. |
| Links to results | Turn prefetching off for result lists. Otherwise one page of 20 cards could trigger 20 requests and reach the rate limit. |
| Prices | Arrive as decimal strings. Add separators for display and never convert them to numbers for calculation. |
| Times | Format on the server with Asia/Colombo set explicitly. This keeps "today" correct wherever the server or buyer is, and avoids a mismatch when the page loads. |
| Chart | A server component that draws SVG. No chart library. |
| Loading states | None on public pages, because a page that has started sending cannot become a 404. Review screens show one. |
| Errors | The framework's not-found and error pages, using the wording above |
| Seller text | Always rendered as text. Never insert HTML. |
| Images and fonts | No product photos and no remote fonts |

## Responsive behaviour

| Width | Layout |
| --- | --- |
| 320–767 px | One column. Offer cards. Filters wrap. No horizontal page scroll. |
| 768–1023 px | Offers as a table. Filters on one row. |
| ≥ 1024 px | Content limited to about 1,040 px. Review shows both columns side by side. |

## Accessibility

The target is WCAG 2.2 AA.

- Everything works by keyboard, in reading order, with a visible 2 px focus outline.
- A "Skip to results" link comes first on search pages.
- One `h1` per page. Results and offers are lists. The desktop comparison is a real table with headers.
- Interactive targets are at least 44 px high on mobile. That is stricter than the AA minimum.
- Stock, badges and price direction always use text, with an icon as support.
- External links include "opens the seller's website" in their accessible name.
- Form errors are linked to their fields and announced.
- Text can be enlarged to 200% without loss. Reduced-motion settings are respected.
- The chart has a text summary, and its table is the accessible equivalent.

Review shortcuts, such as `j` and `k` for next and previous, are optional and never the only way to act.
