# 0007 · Run ingestion as a scheduled process

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

About 63 requests a day. Retries, a lock and crash recovery are needed. One person operates it.

## Recommendation

A systemd timer starts a short-lived ingestion command every 15 minutes. Job state lives in PostgreSQL. An advisory lock per source prevents overlap and is released automatically if the process dies.

## Strongest alternative

**A persistent queue with a worker**, such as Celery with Redis.

| | Scheduled process | Queue and worker |
| --- | --- | --- |
| Extra services | None | Broker and worker |
| Retry delay | Rounded up to the next 15 minutes | Exact |
| Crash recovery | Next run resumes from the job row | Depends on acknowledgement settings |
| Many sources in parallel | Limited | Good |
| Work to operate | One timer and one log | Two more services to monitor and patch |

A scheduler inside the API process was rejected. An API restart would interrupt collection, and a second API process could run every job twice.

## Trade-offs and cost

No extra running cost. Retry timing is coarse, which does not matter for a daily check.

## Reconsider when

A daily cycle cannot finish within its window for 7 consecutive days, or sources must be checked concurrently at a scale the timer cannot handle.

## Migration path

Jobs are already database rows. First run several workers that claim rows with row locks. Add a broker only if that is not enough. Rollback is to re-enable the timer. Details are in [ingestion](../data-pipeline/ingestion.md#scheduling-and-jobs).
