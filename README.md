# Spot developer documentation

Mintlify documentation site for [Spot](https://spot.insure) and [Tools for Enlightenment](https://toolsforenlightenment.org), served at `https://spot.insure/docs` and `https://toolsforenlightenment.org/docs`.

## Contents

- **`embedded-insurance/`** — Spot Embedded Insurance API documentation (`GET /api/embedded/v1/programs/{slug}/offers`, `POST /api/embedded/v1/sessions`), browser link SDK (`embedded-insurance.js`), attribution and reporting, and OpenAPI 3.1.0 specification (`embedded-insurance/openapi.yaml`).
- **`partner-api/`** — Spot Partner (Broker) API documentation (`https://partner.spot.insure/api/partner/v1`), Standard Webhooks verification and event catalog, Broker MCP server (`https://partner.spot.insure/mcp`), and OpenAPI 3.1.0 specification (`partner-api/openapi.yaml`).
- **`cl-sync/`** — `@claritylabs/cl-sync` local-first browser sync library for React and Convex.
- **`cl-pipelines/`** — `@claritylabs/cl-pipelines` typed phase runner and crash-safe agent loop.
- **`docs.json`** — Mintlify navigation, theme, SEO, and site configuration.
- **`index.mdx`** — Documentation landing page.

## Local development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint):

```bash
npm i -g mint
```

Run the local preview server from the repository root:

```bash
mint dev
```

Preview the site at `http://localhost:3000`.

## Validation

Validate links and configuration before opening a pull request:

```bash
mint broken-links
mint validate
```

## Deployment

Changes merged to `main` are deployed automatically by the Mintlify GitHub integration.
