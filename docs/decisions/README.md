# Decision records

**Authoritative for:** why each consequential choice was made · **Last reviewed:** 2026-12-31

Record 0009 is **Accepted**. The other twelve are **Proposed**, although the owner has already decided the permission rule in 0002. The repository held no earlier decisions when these were written, so nothing is superseded.

The column "Recommendation" shows the accepted choice where there is one.

| No. | Decision | Recommendation | Strongest alternative |
| --- | --- | --- | --- |
| [0001](0001-first-category.md) | First category | Original ink bottles | Calculators |
| [0002](0002-source-order.md) | Source order | Two overlapping sources first, where their terms allow collection or are silent | Three sources at once |
| [0003](0003-identity-model.md) | Identity model | Family, variant and listing; sellers separate from sources | Listings grouped by a text key |
| [0004](0004-category-attributes.md) | Category attributes | Typed table per category | JSONB on variants |
| [0005](0005-matching.md) | Matching | Deterministic rules plus human confirmation | Similarity scoring with a threshold |
| [0006](0006-price-history.md) | History | Rows on change only, with separate stock and check records | Daily snapshot of everything |
| [0007](0007-scheduling.md) | Scheduling | Short-lived scheduled process | Persistent queue and worker |
| [0008](0008-search.md) | Search | Parsed tokens and indexed lookups | PostgreSQL trigram search |
| [0009](0009-frontend.md) | Frontend (**Accepted** 2026-12-31) | Next.js with TypeScript and Tailwind | Server-rendered pages from the Python application |
| [0010](0010-backend-database.md) | Backend and database | FastAPI modular monolith on PostgreSQL | Django |
| [0011](0011-deployment.md) | Deployment | One server with Docker Compose and nginx | Managed platform and database |
| [0012](0012-testing.md) | Testing | Offline fixtures first, real PostgreSQL | Tests against live sources |
| [0013](0013-fetching.md) | Fetching and parsing | Plain HTTP client and HTML parser | Scrapy |

## The earlier technology baseline, item by item

| Baseline item | Proposal | Why |
| --- | --- | --- |
| FastAPI, SQLAlchemy, Alembic, PostgreSQL | Keep | [0010](0010-backend-database.md) |
| Python ingestion | Keep, without a crawling framework | [0013](0013-fetching.md) |
| Docker Compose, Nginx, GitHub Actions | Keep | [0011](0011-deployment.md) |
| Next.js, TypeScript, Tailwind | **Keep: accepted by the owner**, with a short list of features not used | [0009](0009-frontend.md) |

## How records work

- **Statuses:** Proposed → Accepted, or Rejected. An accepted record can later become Superseded.
- Only the owner accepts a record. Add the date and "Accepted by the owner".
- Do not rewrite an accepted decision. Write a new record that supersedes it, and link both ways. Fixing a typo or a link is fine.
- Use the next free number. Keep the headings used in the existing records. "Recommendation" becomes "Decision" once accepted.
- Update the affected documents in the same change.
