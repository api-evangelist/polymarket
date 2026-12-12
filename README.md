# Polymarket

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

Polymarket is a decentralized prediction‑market platform built on Polygon that enables users to buy and sell binary outcome shares for real‑world events. The platform settles outcomes on‑chain using the UMA optimistic oracle and matches orders through a hybrid central‑limit order book (CLOB). Its developer surface includes a RESTful CLOB API for order placement and market data, a Gamma API for market and event metadata, a Data API for historical and analytical reads, a WebSocket stream for real‑time updates, and official client SDKs in TypeScript, Python, and Rust. Polymarket aims to provide transparent, trustless market mechanisms for forecasting and speculation across a wide range of topics, leveraging blockchain security and decentralized governance.

**Areas:** Prediction Markets · DeFi · Polygon · Order Book · Cryptocurrency · Markets · Polymarket · Real-Time

## Polymarket on APIs.io

Everything profiled for Polymarket is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/polymarket/](https://apis.io/providers/polymarket/)** — or go straight to one of the APIs or properties below.

### APIs (21)

- [Polymarket CLOB API](https://apis.io/apis/polymarket/clob-api/) — Central-limit order book REST API for Polymarket - place, cancel, and query orders, list markets and tokens, fetch order books and trades, and look up user…
- [Polymarket Gamma API](https://apis.io/apis/polymarket/gamma-api/) — Read-only metadata API for markets, events, tags, and categories - the surface that powers polymarket.com's listings and search. Useful for discovery and…
- [Polymarket Data API](https://apis.io/apis/polymarket/data-api/) — Historical and analytical data API exposing trades, prices, volumes, holders, and time-series aggregates across Polymarket markets, intended for research,…
- [Polymarket WebSocket](https://apis.io/apis/polymarket/websocket/) — Real-time streaming feed for order book updates, trades, and market events on the Polymarket CLOB - used by trading clients to maintain a live view of the…
- [py-clob-client (Python SDK)](https://apis.io/apis/polymarket/py-clob-client/) — Official Python SDK for the Polymarket CLOB API - wallet signing, EIP-712 order construction, place / cancel / query, and market data helpers.
- [clob-client (TypeScript SDK)](https://apis.io/apis/polymarket/clob-client-ts/) — Official TypeScript / JavaScript SDK for the Polymarket CLOB API - typed clients, wallet integration (viem), order construction, and market data helpers.
- [clob-client (Rust SDK)](https://apis.io/apis/polymarket/clob-client-rust/) — Official Rust SDK for the Polymarket CLOB API.
- [Polymarket CLOB Market Data API](https://apis.io/apis/polymarket/polymarket-clob-market-data-api/) — Public CLOB market data.
- [Polymarket CLOB Trade API](https://apis.io/apis/polymarket/polymarket-clob-trade-api/) — Order placement and management on the central-limit order book.
- [Polymarket Gamma Events API](https://apis.io/apis/polymarket/polymarket-gamma-events-api/) — Read-only event metadata.
- [Polymarket Gamma Markets API](https://apis.io/apis/polymarket/polymarket-gamma-markets-api/) — Read-only market metadata.
- [Polymarket Blp API](https://apis.io/apis/polymarket/polymarket-blp-api/) — The Blp API from Polymarket, for blp.
- [Polymarket Data API](https://apis.io/apis/polymarket/polymarket-data-api/) — The Data API from Polymarket, for data.
- [Polymarket Info API](https://apis.io/apis/polymarket/polymarket-info-api/) — The Info API from Polymarket, for info.
- [Polymarket Market Data API](https://apis.io/apis/polymarket/polymarket-market-data-api/) — The Market Data API from Polymarket, for market data.
- [Polymarket Markets API](https://apis.io/apis/polymarket/polymarket-markets-api/) — Market data endpoints
- [Polymarket Notifications API](https://apis.io/apis/polymarket/polymarket-notifications-api/) — User notification endpoints
- [Polymarket Rebates API](https://apis.io/apis/polymarket/polymarket-rebates-api/) — Maker rebate endpoints
- [Polymarket Rewards API](https://apis.io/apis/polymarket/polymarket-rewards-api/) — Rewards and earnings endpoints
- [Polymarket Account API](https://apis.io/apis/polymarket/polymarket-account-api/) — Account and authentication endpoints
- [Polymarket Trade API](https://apis.io/apis/polymarket/polymarket-trade-api/) — Trade endpoints

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Polymarket CLOB WebSocket API](https://apis.io/asyncapis/polymarket/polymarket-asyncapi/)
- [Polymarket Webhooks](https://apis.io/asyncapis/polymarket/polymarket-webhooks/)

#### Event channels (2)

Individual events and webhooks the provider emits.

- [/ws/market](https://apis.io/channels/polymarket/ws-market/)
- [/ws/user](https://apis.io/channels/polymarket/ws-user/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Polymarket Agentic Access](https://apis.io/agentic-access/polymarket/polymarket-agentic-access/)

#### JSON Schema (38)

The data models the API reads and writes.

- [AccountLimits](https://apis.io/schemas/polymarket/polymarket-account-limits/)
- [BlpEnrollRequest](https://apis.io/schemas/polymarket/polymarket-blp-enroll-request/)
- [BlpEnrollment](https://apis.io/schemas/polymarket/polymarket-blp-enrollment/)
- [BlpLiquidations](https://apis.io/schemas/polymarket/polymarket-blp-liquidations/)
- [BookRequest](https://apis.io/schemas/polymarket/polymarket-book-request/)
- [BuilderEarningsSummary](https://apis.io/schemas/polymarket/polymarket-builder-earnings-summary/)
- [BuilderTradesResponse](https://apis.io/schemas/polymarket/polymarket-builder-trades-response/)
- [ClobMarketDetails](https://apis.io/schemas/polymarket/polymarket-clob-market-details/)
- [CompetitionAccount](https://apis.io/schemas/polymarket/polymarket-competition-account/)
- [CompetitionDetail](https://apis.io/schemas/polymarket/polymarket-competition-detail/)
- [Event](https://apis.io/schemas/polymarket/polymarket-event/)
- [FeeRate](https://apis.io/schemas/polymarket/polymarket-fee-rate/)
- [GenericAccepted](https://apis.io/schemas/polymarket/polymarket-generic-accepted/)
- [Instrument](https://apis.io/schemas/polymarket/polymarket-instrument/)
- [LiveActivityMarket](https://apis.io/schemas/polymarket/polymarket-live-activity-market/)
- [Market](https://apis.io/schemas/polymarket/polymarket-market/)
- [MarketByTokenResponse](https://apis.io/schemas/polymarket/polymarket-market-by-token-response/)
- [NegRisk](https://apis.io/schemas/polymarket/polymarket-neg-risk/)
- [Notification](https://apis.io/schemas/polymarket/polymarket-notification/)
- [OpenOrder](https://apis.io/schemas/polymarket/polymarket-open-order/)
- [OrderBookSummary](https://apis.io/schemas/polymarket/polymarket-order-book-summary/)
- [OrderData](https://apis.io/schemas/polymarket/polymarket-order-data/)
- [OrderRequest](https://apis.io/schemas/polymarket/polymarket-order-request/)
- [OrderResponse](https://apis.io/schemas/polymarket/polymarket-order-response/)
- [OrdersResponse](https://apis.io/schemas/polymarket/polymarket-orders-response/)
- …and 13 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Polymarket Context](https://apis.io/jsonld/polymarket/polymarket-context/)

#### Collections (5)

Postman and Open Collection request collections.

- [Polymarket APIs (CLOB and Gamma)](https://apis.io/collections/polymarket/open-polymarket/)
- [Polymarket APIs (CLOB and Gamma) CLOB Market Data API](https://apis.io/collections/polymarket/open-polymarket-clob-market-data-api/)
- [Polymarket APIs (CLOB and Gamma) CLOB Market Data CLOB Trade API](https://apis.io/collections/polymarket/open-polymarket-clob-trade-api/)
- [Polymarket APIs (CLOB and Gamma) CLOB Market Data Gamma Events API](https://apis.io/collections/polymarket/open-polymarket-gamma-events-api/)
- [Polymarket APIs (CLOB and Gamma) CLOB Market Data Gamma Markets API](https://apis.io/collections/polymarket/open-polymarket-gamma-markets-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Polymarket — asyncapi rules](https://apis.io/rules/polymarket/polymarket-asyncapi-spectral-rules/)
- [Polymarket API Rules](https://apis.io/rules/polymarket/polymarket-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Polymarket Authentication](https://apis.io/security/polymarket/polymarket-authentication/)
- [Polymarket Domain Security](https://apis.io/security/polymarket/polymarket-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Polymarket Plans Pricing](https://apis.io/plans/polymarket/polymarket-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Polymarket Rate Limits](https://apis.io/rate-limits/polymarket/polymarket-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Polymarket Finops](https://apis.io/finops/polymarket/polymarket-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://polymarket.com/)
- [Documentation](https://docs.polymarket.com/)
- [Getting started](https://docs.polymarket.com/getting-started/sdks-apis)
- [API reference](https://docs.polymarket.com/api-reference/predictions/overview)
- [Support](https://help.polymarket.com/)
- [Trust centre](https://polymarket.com/trust)
- [Terms of service](https://polymarket.com/tos)
- [Privacy policy](https://polymarket.com/privacy)

## API Evangelist rating

**Kin Score 40.3** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 56.3 |
| Contract governance | 11.4 |
| Operational transparency | 38.1 |
| Developer ergonomics | 26.2 |
| Access clarity | 10.6 |

**Agent readiness 23.4** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 16.7** — Securities & Market Data

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/polymarket/](https://apis.io/providers/polymarket/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Polymarket: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/polymarket/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
