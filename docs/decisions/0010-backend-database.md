# 0010 · Build a FastAPI modular monolith on PostgreSQL

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

Correct data matters more than throughput. The API and ingestion share rules. The owner's baseline is Python, FastAPI and PostgreSQL.

## Recommendation

One Python package with the [modules in the overview](../architecture/overview.md#logical-modules). FastAPI serves the JSON API, and the [Next.js frontend](0009-frontend.md) displays it. SQLAlchemy and Alembic handle access and migrations. PostgreSQL is the only data service.

## Strongest alternative

**Django.** It includes an administration site, forms, authentication and migrations, so catalogue editing and part of the review tool would come almost free.

FastAPI is preferred because it is the baseline and its contract is generated from typed models. With Next.js chosen, that contract is also what produces the frontend's types, which strengthens the case. The reference catalogue is a reviewed data file rather than an editing screen, so Django's largest advantage matters less.

**SQLite** was considered for simplicity. PostgreSQL wins on advisory locks, exact numeric types, partial indexes and safe concurrent writes by two processes.

**Microservices** were rejected. They would add network failure and deployment work between parts that share one transaction.

## Trade-offs and cost

The review screens must be built by hand (ML-021, ML-033). PostgreSQL needs backups and upgrades.

## Reconsider when

More than about five internal editing screens are needed before Milestone 1 is complete. After that, switching costs more than it saves.

## Migration path

Rules are pure Python with no framework imports, so they can move to Django unchanged. A module can later become a service, because each owns its tables. PostgreSQL can move to a managed service with a dump and restore.
