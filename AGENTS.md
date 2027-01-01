# Documentation project instructions

## About this project

- Public developer documentation for [Spot](https://spot.insure) and [Tools for Enlightenment](https://toolsforenlightenment.org) (**Spot Developer Docs**), built on [Mintlify](https://mintlify.com) and served at `https://spot.insure/docs` and `https://toolsforenlightenment.org/docs`.
- Pages are MDX files with YAML frontmatter (`title`, `description`, and optional `sidebarTitle`).
- Site navigation, branding, and metadata live in `docs.json`.
- Visual identity follows Spot's design system in `docs.json` and `custom.css`: Geist 500 headings, Geist 400 body copy, Geist Mono for code, `#FFFFFF` / `#111315` light/dark surfaces, and `#A0D2FA` Spot brand accents (do not use Redaction).
- Active top-level documentation sections:
  - `embedded-insurance/` — Spot Embedded Insurance public HTTP API, browser link SDK, attribution/reporting, and `openapi.yaml`
  - `partner-api/` — Spot Partner (Broker) public HTTP API, Standard Webhooks, Broker MCP server, and `openapi.yaml`
  - `cl-sync/` — `@claritylabs/cl-sync`
  - `cl-pipelines/` — `@claritylabs/cl-pipelines`

## Terminology

- Use **Partner Portal** (`https://partner.spot.insure`) for the broker & carrier portal, and **Embedded Portal** (`https://embedded.spot.insure`) for the embedded insurance program portal when both appear together (within `embedded-insurance/`, "Partner Portal" refers to `https://embedded.spot.insure`).
- Use **offering** (not "quote" or "policy") for items returned by the Embedded Insurance Catalog API — offerings represent coverage quote requests, never bound policies or carrier pricing.
- Use **session** and **`sessionUrl`** for the short-lived hosted intake link issued by `POST /api/embedded/v1/sessions`.
- Use **revenue share** (in basis points, `revenueShareBps`, and USD integer cents) for partner ledger accounting.
- Use **outreach** (`outreachId`) for a quote request sent to a specific brokerage in the Partner API and Broker MCP server.

## Style preferences

- Use active voice and second person ("you").
- Keep sentences concise — one idea per sentence.
- Use sentence case for headings and code block titles.
- Avoid marketing language, filler phrases, and editorializing ("simply", "just", "easily", "seamless", "powerful").
- Bold UI elements: Click **Create key**.
- Format file names, HTTP headers, endpoints, commands, and code symbols in backticks.
- Use root-relative paths without `.mdx` extensions for internal links (for example, `/embedded-insurance/sessions-api`).
- Specify language tags on all fenced code blocks.

## Content boundaries

- Do not document deprecated or private packages.
- Do not document internal Spot operator-only mutations, admin tooling, or private backend internals.
- Keep Embedded Insurance API documentation grounded in Spot's public HTTP API (`app/api/embedded/v1/`), browser SDK (`public/embedded-insurance.js`), and partner-visible reporting behavior.
- Keep `embedded-insurance/openapi.yaml` in sync with `embedded-insurance/catalog-api.mdx` and `embedded-insurance/sessions-api.mdx`.
- Keep Partner API documentation grounded in Spot's public Partner HTTP API (`app/api/partner/v1/`), Standard Webhooks delivery (`convex/actions/partnerWebhooks.ts`), and Broker MCP server (`convex/lib/brokerMcpTools.ts`).
- Keep `partner-api/openapi.yaml` in sync with `partner-api/requests-api.mdx` and `partner-api/webhooks.mdx`.
