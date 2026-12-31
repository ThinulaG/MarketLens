# Open questions

**Status:** Open · **Authoritative for:** unresolved decisions and missing evidence · **Last reviewed:** 2026-12-31

Work continues on the recommended default until the owner decides, unless the table says it is blocked. When a question is answered, record the answer and date under [Answered](#answered) and update the documents it affects.

| ID | Question | Decide by | Blocks |
| --- | --- | --- | --- |
| [Q-03](#q-03) | Who contacts the sellers, and how long do we wait? | ML-002 | Stores that need written permission |
| [Q-04](#q-04) | Are HP M0H54AA and M0H54AE the same variant? | ML-003 | Listings quoting M0H54AE |
| [Q-05](#q-05) | Are 36 hours and 7 days the right freshness limits? | ML-001 | Nothing; default works |
| [Q-06](#q-06) | How much overlap is enough to publish? | ML-001 | ML-038 decision |
| [Q-07](#q-07) | What happens to stored history after a removal request? | ML-052 | Public release |
| [Q-08](#q-08) | What do Sri Lankan privacy and other laws require? | ML-051 | Public release |
| [Q-09](#q-09) | Do existing sites already compare ink bottles? | ML-001 | Nothing; affects motivation |
| [Q-11](#q-11) | How do sellers state tax, card and delivery terms? | ML-002 | Eligibility on real data |
| [Q-12](#q-12) | Will the repository be public? | ML-010 | Storing page samples |
| [Q-13](#q-13) | Which host, region and domain? | ML-034 | Hosting |
| [Q-14](#q-14) | What would show that buyers find this useful? | ML-044 | Expansion |

<a id="q-03"></a>
### Q-03 Who contacts the sellers, and how long do we wait?

- **Impact:** applies only where a store's terms restrict collection or are unclear. For those stores, replies are likely to be the longest wait in the plan.
- **Default:** the owner writes personally, offers attribution and a removal contact, follows up once after 7 days, and starts the fallback plan after 14.
- **Evidence needed:** none.

<a id="q-04"></a>
### Q-04 Are HP M0H54AA and M0H54AE the same variant?

- **Impact:** if wrongly joined, buyers compare two different items. If wrongly separated, a real comparison is missed.
- **Known:** both are described by HP as GT52 cyan, 70 ml. The stated yields differ: about 9,100 pages on the Sri Lanka site and about 8,000 on the Middle East site.
- **Default:** M0H54AA is active. M0H54AE stays pending, so listings quoting it go to review.
- **Evidence needed:** a statement from HP or an authorized distributor, or packaging details for both.

<a id="q-05"></a>
### Q-05 Are 36 hours and 7 days the right freshness limits?

- **Impact:** too short makes offers flicker to stale. Too long shows old prices as current.
- **Default:** 36 hours and 7 days.
- **Evidence needed:** job timing and price-change frequency from ML-039.

<a id="q-06"></a>
### Q-06 How much overlap is enough to publish?

- **Impact:** with too few comparisons the site disappoints. A high bar may stop a useful pilot.
- **Default:** at least 5 variants with eligible offers from two distinct sellers.
- **Evidence needed:** the overlap audit in ML-038.

<a id="q-07"></a>
### Q-07 What happens to stored history after a removal request?

- **Impact:** seller trust against a complete record.
- **Default:** unpublish at once. If the seller also asks for deletion, delete that source's claims, samples and history from the live database within 30 days, and keep only the request date and outcome. Copies in backups [expire within six months](../operations/deployment.md#backup-and-recovery).
- **Evidence needed:** each source's terms or written permission; legal advice if disputed.

<a id="q-08"></a>
### Q-08 What do Sri Lankan privacy and other laws require?

- **Impact:** possible duties for even small web logs, and limits on collection.
- **Known:** a third-party tracker reports that parts of the Personal Data Protection Act take effect on 1 January 2027. The official order was not read ([context](../research/source-feasibility.md#legal-and-policy-context)).
- **Default:** collect no buyer data, keep web logs for 14 days, publish a short privacy note, and get local advice before release. The owner has accepted collecting where a store's terms are silent ([Q-15](#q-15)). Advice on that point is recommended before the first such live run, but the owner has not made it a condition.
- **Evidence needed:** the Gazette order and qualified advice.

<a id="q-09"></a>
### Q-09 Do existing sites already compare ink bottles?

- **Impact:** the category may already be served.
- **Default:** continue. Differentiate through exact variants, visible check times and honest gaps.
- **Evidence needed:** search each [listed site](../research/source-feasibility.md#competitive-context) by hand for "GT52" and "Epson 003", and note the date and result.

<a id="q-11"></a>
### Q-11 How do sellers state tax, card and delivery terms?

- **Impact:** decides how many real offers are eligible.
- **Default:** the [price rules](../analytics/prices.md#what-price-means): displayed full-payment price before delivery; unclear terms are not compared.
- **Evidence needed:** a hand sample from ML-002.

<a id="q-12"></a>
### Q-12 Will the repository be public?

- **Impact:** a public repository would publish page samples and research notes. It also changes CI allowances.
- **Default:** treat it as public. Commit nothing that could not be published, and store real samples only when the source's terms or written permission cover republishing them.
- **Evidence needed:** the owner's intention.

<a id="q-13"></a>
### Q-13 Which host, region and domain?

- **Impact:** response time, cost and account ownership.
- **Default:** one 2 GB server in Singapore or Bangalore, whichever measures faster from Sri Lanka. The owner registers the domain.
- **Evidence needed:** latency measurements and current quotes in ML-034.

<a id="q-14"></a>
### Q-14 What would show that buyers find this useful?

- **Impact:** without an answer, expansion rests on enthusiasm.
- **Default:** before expanding, watch 5 to 10 printer owners or small offices use the site, and record whether they found the right bottle and would return. Count searches without identifying people.
- **Evidence needed:** notes from those sessions.

## Answered

<a id="q-10"></a>
### Q-10 What evidence proves a volume the manufacturer page omits?

- **Answer (owner, 2027-01-01):** only something the manufacturer published: a product page, including a regional one, a data sheet or a manual. A photo of the packaging is not enough, even one taken by the owner.
- **Effect accepted:** a bottle whose volume the manufacturer does not publish stays a draft and cannot be compared. The Epson 003 and Canon GI-790 pages checked so far give no volume, so other publications must be found for them.
- **Recorded in:** [catalogue evidence](../database/schema.md#catalogue-evidence).
- **Changed as a result:** the evidence kinds, ML-003 and the risks.

<a id="q-01"></a>
### Q-01 What counts as permission to collect?

- **Answer (owner, 2026-12-31):** the store's terms must allow it. Written permission from every seller is not required.
- **Recorded in:** [permission to collect](../data-pipeline/ingestion.md#permission-to-collect) and [ADR 0002](../decisions/0002-source-order.md). The source order in that record is still Proposed.
- **Changed as a result:** onboarding, source health, Gate B, the source fields and the backlog.
- **Not covered by the answer:** terms that say nothing. The owner answered that separately in [Q-15](#q-15).

<a id="q-15"></a>
### Q-15 What if a store's terms say nothing about collection?

- **Answer (owner, 2026-12-31):** treat it as allowed.
- **Risk accepted:** silence is not the seller's agreement. A seller may object later, and no local legal advice has been taken. The earlier default was to ask the seller first.
- **Recorded in:** [permission to collect](../data-pipeline/ingestion.md#permission-to-collect) and [ADR 0002](../decisions/0002-source-order.md).
- **Changed as a result:** onboarding, Gate B, the source fields, the risks and the backlog.
- **Not covered by the answer:** terms that restrict copying or automated access, or that are unclear. Those still need written permission.

<a id="q-02"></a>
### Q-02 Server-rendered pages or Next.js?

- **Answer (owner, 2026-12-31):** Next.js, with TypeScript and Tailwind.
- **Recorded in:** [ADR 0009](../decisions/0009-frontend.md), now Accepted.
- **Changed as a result:** architecture, API, frontend, deployment, quality and the backlog.
