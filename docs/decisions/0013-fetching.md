# 0013 · Fetch with a plain HTTP client and parse with a small HTML parser

**Status:** Proposed · **Date:** 2026-12-31

## Drivers

A few dozen pages a day, one at a time, with strict outbound rules. Parsing must be testable offline.

## Recommendation

Use an authorized feed or API when one exists. Otherwise use a standard Python HTTP client inside one [guarded wrapper](../operations/deployment.md#outbound-requests), and a small HTML parser in each adapter. Read structured product data embedded in the page first, when present, then specific elements.

## Strongest alternative

**Scrapy.** It provides throttling, retries, robots handling and pipelines. These overlap with job state, per-listing transactions and outbound checks that MarketLens needs in its own form. For three sources, configuring around the framework costs more than it saves.

**Playwright** renders pages that need JavaScript. It uses far more memory and sends many more requests per page. It is not part of collection in the pilot.

## Trade-offs and cost

The wrapper must be written and tested carefully (ML-031). A source that needs JavaScript to show its price cannot be used without a feed.

## Reconsider when

More than about ten HTML sources are approved, or two valuable, permitted sources cannot be read without a browser.

## Migration path

Adapters have a pure `parse` function, so Scrapy or a browser could replace only the fetching half. Permission and limits still apply to any tool.
