# Deployment, security and operations

**Status:** Proposed · **Authoritative for:** environments, CI/CD, security controls, monitoring, recovery, capacity and costs · **Last reviewed:** 2026-12-31

One server, five containers (nginx, `frontend`, `api`, PostgreSQL and the short-lived `ingest`), and one timer. The recommendation and its strongest alternative are in [ADR 0011](../decisions/0011-deployment.md).

## Environments

| Environment | Purpose | Data | Network collection |
| --- | --- | --- | --- |
| Local | Daily development | Fictional fixtures | Off |
| CI | Automated checks | Fictional fixtures, fresh database | Off; tests fail if they open an outbound connection |
| Private host | Milestones 2 and 3; reachable only by the operator | Approved sources | On, approved sources only |
| Production | Public release | Same server, opened to the public after Gate C | Same |

There is no permanent staging server in the pilot. A migration is rehearsed on a restored copy of the database. That is an accepted risk at 99% availability.

**Local development** needs Git, Python, Node.js and Docker (for PostgreSQL). No other service is required, and everything in Milestone 1 runs offline.

### Proposed versions

| Component | Version | Support status, verified 2026-12-31 |
| --- | --- | --- |
| Python | 3.14 | Bug-fix support; end of life scheduled for October 2030 ([Python][py]) |
| PostgreSQL | 18 | Supported until 14 November 2030 ([PostgreSQL][pg]). Version 19 was released on 19 November 2026; one more year of field use is worth waiting for. |
| Next.js | 16 | Active long-term support ([Next.js][next-support]). It needs Node.js 20.9 or later ([installation][next-install]). Stay on 16 during the pilot, even if 17 appears. |
| Node.js | 24 | Listed as LTS ([Node.js][node]) |
| Tailwind CSS | 4 | Documentation shows version 4.3 ([Tailwind][tailwind]) |
| Libraries and images | Pinned at ML-010 | Record versions in the lock file, not here |

## Deployment view

```mermaid
flowchart TB
    dev["Developer"] -->|"push, pull request"| gh["GitHub<br/>repository + Actions"]
    gh -->|"two tested images"| reg["Container registry"]
    dev -->|"approves release"| gh
    subgraph server["One server"]
        ng["nginx :443"]
        ngi["nginx internal<br/>127.0.0.1 only"]
        fe["frontend<br/>no database access,<br/>no internet access"]
        app["api"]
        pg[("PostgreSQL<br/>not exposed")]
        job["ingest<br/>started by timer"]
    end
    reg -->|"pull by version"| server
    internet(("Public")) --> ng
    ng -->|"pages"| fe
    ng -->|"/api/v1"| app
    fe -->|"public data only"| app
    tunnel["Operator via SSH tunnel"] --> ngi
    ngi -->|"review pages"| fe
    ngi -->|"/internal/v1"| app
    app --> pg
    job --> pg
    pg -->|"encrypted daily dump"| store[("Object storage,<br/>different region")]
    job -->|"heartbeat"| hb["Heartbeat monitor"]
```

## CI/CD

**On every pull request, backend:** format and lint, type check, unit tests, matching regression, database integration tests against real PostgreSQL, migration from empty, API contract comparison.

**On every pull request, frontend:** format and lint, regenerate the API types and fail if they differ, type check, component tests, production build.

**On every pull request, both:** browser tests through frontend, API and database; dependency vulnerability audit for Python and Node.js; secret scan; documentation link check.

**On merge to main:** build the `frontend` and `api` images, tag both with the same commit, and store them. Images are never built on the server, because a frontend build needs more memory than running it.

**Release (manual approval):**

1. Back up the database and confirm the file is readable.
2. Pull both tested images for the chosen commit.
3. Run the migration.
4. Restart `api` and wait until it is ready. Then restart `frontend`.
5. Run a short smoke test: search "HP GT52 cyan" and open one variant.
6. If it fails, start the previous pair of images. Migrations are written so the previous release still works ([migration strategy](../database/schema.md#migration-strategy)).

A few seconds of downtime per release is acceptable.

## Security

### Administrator access

- Internal pages and `/internal/v1` return 404 on the public address. A second nginx listener, bound to the server's loopback address, serves them.
- The API checks the operator's password on every internal request. nginx and Next.js are not trusted to have checked it.
- Internal pages arrive without data. Only the operator's browser requests data, so the frontend container never holds the password.
- The operator opens an SSH tunnel with a key. Password login and root login are disabled.
- Docker can publish ports around a host firewall. Bind internal ports to `127.0.0.1` explicitly, and verify from outside.
- The tunnel makes the internal site available on the operator's own machine, where another web page could try to send it requests. The internal API therefore also checks the `Host` and `Origin` headers against an exact list, and accepts changes only as JSON.

### Controls

| Risk | Control |
| --- | --- |
| Secrets leaking | Environment file on the server readable by one account; GitHub environment secrets for deployment. Nothing secret in the repository, images or logs. Rotate after any suspected exposure. |
| SQL injection | Bound parameters only. Sort and filter names come from a fixed list. |
| Hostile seller text | Treat all source content as untrusted. Extract plain text and limit its length. React escapes text by default, so never use its raw HTML option. |
| Hostile seller links | HTTPS only, and the host must be on the source's allow list. External links use `rel="noopener nofollow external"`. |
| Script injection in the browser | Content Security Policy with a new random value (nonce) for each page, because Next.js adds inline scripts; `nosniff`; a strict referrer policy. Nonces need per-request rendering and rule out page caching ([guide][next-csp]), which matches the [caching policy](../backend/api.md#caching). |
| A flaw in the frontend framework | The [features not used](../decisions/0009-frontend.md#features-deliberately-not-used). The container has no secrets, no route to PostgreSQL and no internet access, and runs as an ordinary user. nginx blocks `/_next/image`. |
| Server-side request forgery | See below |
| Excess access in the database | Three roles: migrations; ingestion and internal; read-only for public routes |
| Traffic floods | nginx limit of 5 requests per second per address with a burst of 20, on pages and the API but not static files; short timeouts; API cache |
| Vulnerable packages | Locked versions, weekly automated update pull requests, CI audit, automatic operating-system security updates, and the routine below |
| Prompt-like text in listings | Listing text is data. No tool or AI assistant may treat it as an instruction. |

### Patching

Next.js now announces security releases in advance ([July 2026 post][next-july]). There was at least one in every month from July to December 2026.

| Severity | Affects a feature in use | Does not affect one |
| --- | --- | --- |
| Critical | Within 2 days | Within 2 weeks |
| High | Within 1 week | Next monthly update |
| Medium or low | Next monthly update | Next monthly update |

- Subscribe to the Next.js security posts, and to alerts for the other main packages.
- If unsure whether a feature is in use, treat it as in use.
- A patch goes through the same tests and release steps. If a critical one cannot be applied in time, take the public site offline. Collection can continue.
- Record the time spent. It is the trigger for reconsidering [ADR 0009](../decisions/0009-frontend.md#reconsider-when).

Turn off Next.js [telemetry][next-telemetry] in builds and on the server.

### Outbound requests

Only `ingest` may contact source websites. The approach follows the [OWASP guidance][owasp] for applications that call only known destinations.

- Build requests only for exact host names in `allowed_hosts`. No suffix or substring matching.
- HTTPS on port 443 only, with certificate checks on.
- Do not follow redirects automatically. A redirect to an allowed host is checked again and followed at most three times. Any other is a failure.
- Resolve the name, reject private, loopback, link-local and other special addresses, then connect to the address that was checked.
- Apply the size, time and rate limits in [ingestion](../data-pipeline/ingestion.md#default-limits).

### Privacy

The public site has no accounts, no advertising and no third-party analytics. Web logs contain IP addresses, so they are kept for 14 days, used only for security and faults, and described on the coverage page. Review this against current Sri Lankan law before release: [Q-08](../planning/open-questions.md#q-08).

## Logs

Structured JSON to standard output, collected by the host, with a request ID or job ID on each line. Job logs name the source, listing, outcome, duration and error code. Never log secrets, authorization headers or full page bodies. Keep application logs for 30 days and web access logs for 14.

## Monitoring

| Signal | Threshold | Tells the operator |
| --- | --- | --- |
| External check of a health page that passes through frontend, API and database | 2 failures, 5 minutes apart | The site is down |
| Memory | Above 85% for 15 minutes | The server may be too small for both runtimes |
| Ingestion heartbeat | None for 26 hours | The scheduler or server stopped |
| Final job failure | Any | A source could not be checked |
| [Source health rules](../data-pipeline/ingestion.md#source-health) | As listed there | Layout, count or block problem |
| Integrity checks | Any row returned | Data needs attention |
| Backup | No verified upload for 26 hours | Recovery is at risk |
| Disk | Above 80% | Capacity |
| Certificate | Under 14 days left | Renewal failed |
| Review queue | Oldest item over 7 days | Human backlog |

Alerts go to one email address or messaging channel. The heartbeat must be watched by something **outside** the server, because a dead server cannot report itself. The public health page reveals only "ok" or "unavailable".

## Backup and recovery

| Item | Proposal |
| --- | --- |
| What | Full database dump. Code and reference data are in Git. Secrets are kept in the owner's password manager. |
| When | Daily at 03:00 UTC, after the morning checks; and before each migration |
| Where | Encrypted before upload, to storage in a different region from the server |
| Keep | 7 daily, 4 weekly, 6 monthly |
| Access | The server can add backups but not delete old ones |
| Objectives | RPO 24 hours, RTO 4 hours |

**Restore test.** Before Gate C, then every three months, and after any PostgreSQL major upgrade:

1. Restore the latest backup into an empty database on another machine.
2. Run the integrity checks.
3. Compare row counts with those recorded at backup time.
4. Open the HP GT52 cyan page (or a live equivalent) and compare its history.
5. Record the date, the time taken and any problem.

A backup that has never been restored does not count as a backup.

**Removals and backups.** An old backup still contains sources that were removed or unpublished later.

- After any real restore, keep every source unpublished until the [removal log](../data-pipeline/ingestion.md#removal-requests) has been applied again and later unpublish actions have been checked.
- Deleted history stays inside older backups until they expire, which takes up to six months with the retention above. Tell a seller this if they ask for deletion.

### Short runbooks to write during ML-034 and ML-035

Server lost · bad release · bad migration · source blocked or changed · removal request · wrong match published · certificate expired · suspected secret exposure · urgent Next.js patch.

## Capacity

Assumptions: 54 listings on 3 sources, one check a day, about 6 product-list pages in total, 300 KB per page, 30 days a month. These are estimates for a normal day without retries. Excluded listings are not checked daily, so a normal day may need fewer. The hard limit is the daily budget of 200 requests per source.

| Quantity | Estimate | Calculation |
| --- | ---: | --- |
| Source requests per day | 63 | 54 listings + 6 list pages + 3 robots files |
| Source requests per month | 1,890 | 63 × 30 |
| Download per month | 567 MB | 1,890 × 300 KB |
| Database growth per year | About 12 MB | [Schema estimate](../database/schema.md#lifecycle-retention-and-growth) |
| Saved page samples | About 27 MB | 63 × 300 KB × 7 days, compressed about 5:1 |
| Public traffic planned for | 5 requests per second at peak | Design target, not a forecast |

Memory, not load, decides the server size, because PostgreSQL, Python and Node.js share it. Start with 2 GB, and measure in ML-034. Move to 4 GB if normal use leaves less than 25% free.

## Costs

**Published prices**, read 2026-12-31 from official pages, in US dollars before tax. The pages did not state whether prices vary by region.

| Item | Price |
| --- | ---: |
| DigitalOcean Basic Droplet, 2 GiB, 1 vCPU ([price page][do-droplet]) | $12.00 / month |
| DigitalOcean Basic Droplet, 4 GiB, 2 vCPU | $24.00 / month |
| Weekly / daily server backups | 20% / 30% of the server price |
| DigitalOcean Spaces, 250 GiB included ([price page][do-spaces]) | $5.00 / month |
| DigitalOcean managed PostgreSQL, smallest listed ([price page][do-db]) | $15.15 / month |
| GitHub Free, included Actions compute for private repositories ([GitHub][gh-usage]) | $12.00 / month included |

Singapore and Bangalore both offer Basic Droplets ([availability][do-regions], page dated 2026-12-17). Measure latency from Sri Lanka before choosing.

**Estimated monthly total**

| Set-up | Calculation | Estimate |
| --- | --- | ---: |
| Local development | Existing computer | $0 |
| **Recommended start** | $12 server (2 GiB) + $5 off-site storage | **$17** |
| If memory is tight | $24 server (4 GiB) + $5 storage | $29 |
| With managed database | $12 + $5 + $15.15 | $32.15 |

**Not included:** domain registration (get a quote), tax, currency conversion, a paid monitoring plan if a free one is insufficient, and the operator's time. Review time is likely to be the largest real cost, and it is measured during the pilot.

DigitalOcean is used here as a priced example, not a commitment. Any provider with a Linux server near Sri Lanka works. Hetzner also has a Singapore location. Third-party reports describe large price increases there during 2026, and its official prices were not checked.

## References

All accessed 2026-12-31.

[py]: https://devguide.python.org/versions/
[pg]: https://www.postgresql.org/support/versioning/
[owasp]: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
[do-droplet]: https://www.digitalocean.com/pricing/droplets
[do-spaces]: https://www.digitalocean.com/pricing/spaces-object-storage
[do-db]: https://www.digitalocean.com/pricing/managed-databases
[do-regions]: https://docs.digitalocean.com/platform/regional-availability/
[gh-usage]: https://docs.github.com/en/billing/reference/product-usage-included
[next-support]: https://nextjs.org/support-policy
[next-install]: https://nextjs.org/docs/app/getting-started/installation
[next-csp]: https://nextjs.org/docs/app/guides/content-security-policy
[next-july]: https://nextjs.org/blog/july-2026-security-release
[next-telemetry]: https://nextjs.org/telemetry
[node]: https://nodejs.org/en/about/previous-releases
[tailwind]: https://tailwindcss.com/docs/theme

[Python versions][py] · [PostgreSQL versions][pg] · [OWASP SSRF prevention][owasp] · [Droplet pricing][do-droplet] · [Spaces pricing][do-spaces] · [Managed database pricing][do-db] · [Regional availability][do-regions] · [GitHub included usage][gh-usage] · Next.js [support policy][next-support], [installation][next-install], [security policy guide][next-csp], [July 2026 security post][next-july] and [telemetry][next-telemetry] · [Node.js releases][node] · [Tailwind theme][tailwind]
