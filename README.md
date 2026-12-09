# DAT Freight & Analytics

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

DAT Freight & Analytics operates the largest truckload freight marketplace in North America - the DAT One load board - along with RateView, the industry's benchmark for spot and contract freight rates drawn from hundreds of billions of dollars in real transactions. DAT exposes these products to Transportation Management Systems (TMS) and freight platforms through the DAT Developer Portal (developer.dat.com), a RESTful API suite covering load posting and search, RateView rate lookups, BookNow instant booking, and shipment tracking. Access is subscription-gated: RESTful integration requires a DAT One load board subscription and a service (organization) account, and RateView access requires a Combo Pro or Combo Premium plan. Every request is authenticated with a two-tier token model - an organization token issued from service-account credentials plus a user token for the account making the call.

**Areas:** Freight · Trucking · Load Board · Logistics · Freight Rates · Rate View · Supply Chain · Transportation · Analytics

## DAT Freight & Analytics on APIs.io

Everything profiled for DAT Freight & Analytics is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/dat-freight/](https://apis.io/providers/dat-freight/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [DAT Freight & Analytics BookNow API](https://apis.io/apis/dat-freight/dat-freight-booknow-api/) — Instant digital load booking.
- [DAT Freight & Analytics Freight Posting API](https://apis.io/apis/dat-freight/dat-freight-freight-posting-api/) — Create and manage load and truck postings.
- [DAT Freight & Analytics Identity API](https://apis.io/apis/dat-freight/dat-freight-identity-api/) — Two-tier organization and user token issuance.
- [DAT Freight & Analytics Load Board Search API](https://apis.io/apis/dat-freight/dat-freight-load-board-search-api/) — Search available loads and trucks on the DAT One marketplace.
- [DAT Freight & Analytics RateView API](https://apis.io/apis/dat-freight/dat-freight-rateview-api/) — Spot and contract freight-rate lookups.
- [DAT Freight & Analytics Tracking API](https://apis.io/apis/dat-freight/dat-freight-tracking-api/) — Shipment location and status visibility.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [DAT Freight & Analytics Agentic Access](https://apis.io/agentic-access/dat-freight/dat-freight-agentic-access/)

#### JSON Schema (13)

The data models the API reads and writes.

- [Asset](https://apis.io/schemas/dat-freight/dat-freight-asset/)
- [AssetInput](https://apis.io/schemas/dat-freight/dat-freight-asset-input/)
- [Booking](https://apis.io/schemas/dat-freight/dat-freight-booking/)
- [BookingRequest](https://apis.io/schemas/dat-freight/dat-freight-booking-request/)
- [LoadSearchRequest](https://apis.io/schemas/dat-freight/dat-freight-load-search-request/)
- [LoadSearchResults](https://apis.io/schemas/dat-freight/dat-freight-load-search-results/)
- [OrganizationTokenRequest](https://apis.io/schemas/dat-freight/dat-freight-organization-token-request/)
- [RateLookupRequest](https://apis.io/schemas/dat-freight/dat-freight-rate-lookup-request/)
- [RateLookupResults](https://apis.io/schemas/dat-freight/dat-freight-rate-lookup-results/)
- [Shipment](https://apis.io/schemas/dat-freight/dat-freight-shipment/)
- [ShipmentInput](https://apis.io/schemas/dat-freight/dat-freight-shipment-input/)
- [TokenResponse](https://apis.io/schemas/dat-freight/dat-freight-token-response/)
- [UserTokenRequest](https://apis.io/schemas/dat-freight/dat-freight-user-token-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Dat Freight Context](https://apis.io/jsonld/dat-freight/dat-freight-context/)

#### Collections (7)

Postman and Open Collection request collections.

- [DAT Freight & Analytics API (Modeled)](https://apis.io/collections/dat-freight/open-dat-freight/)
- [DAT Freight & Analytics API (Modeled) BookNow API](https://apis.io/collections/dat-freight/open-dat-freight-booknow-api/)
- [DAT Freight & Analytics API (Modeled) BookNow Freight Posting API](https://apis.io/collections/dat-freight/open-dat-freight-freight-posting-api/)
- [DAT Freight & Analytics API (Modeled) BookNow Identity API](https://apis.io/collections/dat-freight/open-dat-freight-identity-api/)
- [DAT Freight & Analytics API (Modeled) BookNow Load Board Search API](https://apis.io/collections/dat-freight/open-dat-freight-load-board-search-api/)
- [DAT Freight & Analytics API (Modeled) BookNow RateView API](https://apis.io/collections/dat-freight/open-dat-freight-rateview-api/)
- [DAT Freight & Analytics API (Modeled) BookNow Tracking API](https://apis.io/collections/dat-freight/open-dat-freight-tracking-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [DAT Freight & Analytics API Rules](https://apis.io/rules/dat-freight/dat-freight-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [DAT Freight & Analytics Authentication](https://apis.io/security/dat-freight/dat-freight-authentication/)
- [DAT Freight & Analytics Domain Security](https://apis.io/security/dat-freight/dat-freight-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [DAT Freight & Analytics Plans Pricing](https://apis.io/plans/dat-freight/dat-freight-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [DAT Freight & Analytics Rate Limits](https://apis.io/rate-limits/dat-freight/dat-freight-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [DAT Freight & Analytics Finops](https://apis.io/finops/dat-freight/dat-freight-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.dat.com)
- [Documentation](https://developer.dat.com/)
- [Pricing](https://www.dat.com/pricing)
- [Sign up](https://www.dat.com/api-integration)
- [Support](https://support.dat.com/)
- [Blog](https://www.dat.com/blog)
- [Terms of service](https://www.dat.com/terms-and-conditions)
- [Privacy policy](https://outgo.dat.com/legal/privacy)
- [Status](https://status.dat.com)

## API Evangelist rating

**Kin Score 29.2** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 55.0 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 25.0 |
| Access clarity | 17.0 |

**Agent readiness 23.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/dat-freight/](https://apis.io/providers/dat-freight/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for DAT Freight & Analytics: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/dat-freight/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
