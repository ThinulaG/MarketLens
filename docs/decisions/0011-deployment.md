# 0011 · Deploy to one server with Docker Compose and nginx

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

Low cost, one operator, a scheduled command, private admin routes and a 99% availability target.

## Recommendation

One Linux server near Sri Lanka. Docker Compose runs nginx, the Next.js frontend, the API, PostgreSQL and the ingestion command. GitHub Actions tests and builds both images. Releases are approved by hand. Backups go to storage in another region.

nginx is kept from the baseline because request limiting and API caching are built in. The Next.js guide also recommends a reverse proxy such as nginx in front of a self-hosted server. **Caddy** would automate certificates with less setup, but request limiting would need an added module or application code.

## Strongest alternative

**A managed application platform with a managed database.** It removes server patching and gives easier database recovery. It costs more, and private admin access and exact scheduling depend on the provider. The smallest managed PostgreSQL seen adds $15.15 a month ([costs](../operations/deployment.md#costs)).

**Splitting the frontend onto Vercel** was also considered. It simplifies Next.js hosting, but the API would have to be reachable from the internet for every page, and the project would have two platforms to run.

## Trade-offs and cost

- About $17 a month before tax and domain, by estimate, or about $29 if both runtimes need a 4 GB server.
- The operator patches the server and owns recovery.
- One server is a single point of failure, accepted within the RTO.

## Reconsider when

Recovery takes longer than 4 hours in a drill, availability misses 99% for two months, or server care takes more than about two hours a month.

## Migration path

Move PostgreSQL to a managed service first: dump, restore, compare, switch the connection. The application image runs anywhere containers do. Keep the old server for 7 days as the rollback.
