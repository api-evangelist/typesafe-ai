# TypeSafe AI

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

TypeSafe AI is a San Francisco AI lab building System One models — a class of model trained to return typed, calibrated decisions for software instead of generated text. Its flagship and first System One model, Jev, is served by a single HTTP endpoint: POST /v1/systemone takes a `state` (a string, JSON object, or array) plus a map of typed questions and returns one structured answer per question. Three question primitives are published: Noul (a yes/no question answered with the probability the answer is yes), Choice (one option from a caller-defined set, returned with the full probability distribution) and Score (a rating against ordered rubric levels, returned as a probability-weighted value plus a legend). Choice and Score answers also carry a confidence value derived from the distribution, which is the mechanism TypeSafe intends callers to threshold on to decide when code may act autonomously and when it must escalate to a human. The model is trained with Reinforcement Learning for Calibrated Decisions (RLCD) rather than RLHF, is not fine-tuned or LoRA-adapted per customer, and is not trained on customer requests or responses. The company publishes an OpenAPI 3.1 contract on its API host, official Python and TypeScript SDKs, an installable Agent Skill for Claude Code and other coding agents, an A2A agent card, an anonymous documentation MCP server, an llms.txt index, a Better Stack status page and a Vanta trust center.

**Areas:** Artificial Intelligence · Machine Learning · Classification · Content Moderation · Decision Support · Structured Outputs · Inference · LLM Alternative · Agent Skills · MCP · Agent-Native · Developer Tools

## TypeSafe AI on APIs.io

Everything profiled for TypeSafe AI is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/typesafe-ai/](https://apis.io/providers/typesafe-ai/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [TypeSafe AI Documentation MCP Server](https://apis.io/apis/typesafe-ai/docs-mcp/) — Hosted, anonymous, read-mostly MCP server over the published TypeSafe documentation corpus. Three tools: search_type_safe_ai (knowledge-base search),…
- [TypeSafe AI Models API](https://apis.io/apis/typesafe-ai/typesafe-ai-models-api/) — The Models API from TypeSafe AI — 1 operation(s) for models.
- [TypeSafe AI Systemone API](https://apis.io/apis/typesafe-ai/typesafe-ai-systemone-api/) — The Systemone API from TypeSafe AI — 1 operation(s) for systemone.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [TypeSafe AI](https://apis.io/servers/typesafe-ai/typesafe-ai/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Typesafe Ai Openapi Overlay](https://apis.io/overlays/typesafe-ai/typesafe-ai-openapi-overlay/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Typesafe Ai Authentication](https://apis.io/security/typesafe-ai/typesafe-ai-authentication/)
- [Typesafe Ai Domain Security](https://apis.io/security/typesafe-ai/typesafe-ai-domain-security/)
- [Typesafe Ai Trust Center](https://apis.io/security/typesafe-ai/typesafe-ai-trust-center/)
- [Typesafe Ai Vulnerability Disclosure](https://apis.io/security/typesafe-ai/typesafe-ai-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Typesafe Ai Plans Pricing](https://apis.io/plans/typesafe-ai/typesafe-ai-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Typesafe Ai Rate Limits](https://apis.io/rate-limits/typesafe-ai/typesafe-ai-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://typesafe.ai/)
- [Documentation](https://docs.typesafe.ai/introduction)
- [Getting started](https://docs.typesafe.ai/introduction/quickstart)
- [API reference](https://docs.typesafe.ai/api)
- [Sign up](https://console.typesafe.ai/)
- [Blog](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
- [Trust centre](https://trust.typesafe.ai/)
- [Terms of service](https://typesafe.ai/legal/terms)
- [Privacy policy](https://typesafe.ai/legal/privacy-policy)
- [GitHub](https://github.com/typesafe-ai)
- [Status](https://status.typesafe.ai/)

## API Evangelist rating

**Kin Score 51.6** — developing · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 75.8 |
| Contract quality | 48.3 |
| Contract governance | 18.2 |
| Operational transparency | 36.8 |
| Developer ergonomics | 69.0 |
| Access clarity | 35.5 |

**Agent readiness 37.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | documented (partial credit) |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | yes |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |

**Regulatory alignment 47.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/typesafe-ai/](https://apis.io/providers/typesafe-ai/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for TypeSafe AI: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/typesafe-ai/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
