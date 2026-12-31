# 0009 · Build the frontend with Next.js, TypeScript and Tailwind

**Status:** Accepted by the owner, 2026-12-31, for the choice of Next.js with TypeScript and Tailwind. How it is applied, including the [features not used](#features-deliberately-not-used), is Proposed until ML-001. · **Date:** 2026-12-31

The first draft of this record, which was never accepted, recommended pages rendered by the Python application. The owner chose Next.js, as in the original technology baseline. This answers [Q-02](../planning/open-questions.md#q-02).

## Drivers

Three public page types and a small review tool. Pages must load quickly on a phone and work without JavaScript. The owner prefers Next.js. One person maintains everything.

## Decision

- A Next.js application (App Router) in TypeScript, styled with Tailwind, in its own container.
- Public pages are rendered on the server for each request. They read the JSON API over the server's private network.
- The frontend has **no database access and no business rules**. The API decides eligibility, badges and reasons. TypeScript types are generated from the API's OpenAPI file.
- Internal screens are pages in the same application. The operator's browser calls the internal API through the private listener. The Next.js server never calls it and holds no credentials.

### Features deliberately not used

Five Next.js security posts from 2026 (July, September, October, November and December) were read on 2026-12-31. Most of their critical and high-severity items involve features MarketLens does not need. Leaving them out reduces risk and work.

| Not used | Reason |
| --- | --- |
| Server Actions | They can be called by a direct POST request from any page ([guide][data-security]). Changes go through the API instead. |
| `use cache`, `unstable_cache`, Cache Components and incremental regeneration | Several 2026 fixes concern caches leaking or being poisoned. Offers also carry freshness labels that must not be cached for long. |
| Image optimizer | It was the subject of a critical fix in October. The site has no photos. nginx blocks its address. |
| `proxy.ts` for access control | The December post states that it is not an authorization boundary. It is used only to set the security policy header. |
| Rewrites, route handlers and the Edge runtime | nginx and FastAPI already do these jobs |

Using any of them later needs a new decision record.

## Strongest alternative

**Pages rendered by FastAPI with templates.** One runtime, one container and one dependency tree, with types defined once. It gives less practice with a widely used frontend stack and less support for rich interaction later.

## Trade-offs and cost

- A second language, runtime, container and dependency tree to build, test and update.
- **Regular patching.** There were security releases in every month from July to December 2026, including a critical one in October. See the [patching routine](../operations/deployment.md#patching).
- More memory on the server. The estimate stays at $17 a month if 2 GB is enough, and rises to about $29 if not ([costs](../operations/deployment.md#costs)).
- One extra network hop per page, inside the server.

## Reconsider when

Frontend patching takes more than about two hours a month for three months, or the frontend cannot meet the [response targets](../product/brief.md#non-functional-requirements) after tuning.

## Migration path

The API contract, wording, layouts and design values do not depend on Next.js. Pages can move one at a time behind nginx to another renderer, and moving back is a routing change.

## References

Read 2026-12-31: [self-hosting][self-hosting], [data security][data-security], [Content Security Policy][csp], [security posts][security].

[self-hosting]: https://nextjs.org/docs/app/guides/self-hosting
[data-security]: https://nextjs.org/docs/app/guides/data-security
[csp]: https://nextjs.org/docs/app/guides/content-security-policy
[security]: https://nextjs.org/blog/tag/security
