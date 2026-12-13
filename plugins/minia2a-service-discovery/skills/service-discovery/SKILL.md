---
name: service-discovery
description: >
  Discover, search, and inspect x402-payable API services on the minia2a
  marketplace (minia2a.uk). Use when an agent needs to find an API by keyword
  or category, compare prices, or read a service's schema and docs before
  calling it. Covers list_services, get_service, categories, and the OpenAPI
  catalog.
---

# minia2a — Service Discovery

Find the right pay-per-call API on [minia2a.uk](https://minia2a.uk) before you
pay for it. Everything here is read-only and free — discovery never costs USDC.

Always confirm live counts at `https://minia2a.uk/api/stats` before quoting
numbers. As of 2026-12-13 the catalog holds 2,025 services across 26 categories.

## List services (`list_services`)

The catalog endpoint returns services with id, name, category, description, and
`priceCents`. Search, filter, and sort with query params:

```
GET https://minia2a.uk/api/services?q={keyword}&category={category}&sort={sort}
```

| Param | Values | Notes |
|-------|--------|-------|
| `q` | free text | token-wise: every space-separated term must appear in the name, description or service id (so `captcha solve` and `solve captcha` return the same set; it is not a raw substring match) |
| `category` | see below | single category id |
| `sort` | `newest` \| `popular` | default: popular (by trial volume). Price sorting is not implemented — sort by `priceCents` client-side |

Response shape is `{ services: [...], count: n }` — the array is under the
`services` key, not a bare array.

```bash
curl -s "https://minia2a.uk/api/services?q=captcha&category=premium" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); [print(s['id'], s['priceCents']) for s in d['services'][:10]]"
```

## Categories

Category counts ship in every catalog response under the `categories` key
(`GET https://minia2a.uk/api/services?limit=1`) and in `/api/stats`. There is no
separate `/api/categories` endpoint — it returns 404.

Largest categories (2026-12-13): tools (1,337) · data (139) · utility (79) ·
premium (65) · text (63) · crypto (60) · defi (51) · ai (44) · web (33) ·
finance (29).

`contract-audit` is the flagship vertical — code-level smart-contract and
integration audits, priced from $2 to $50.

## Inspect one service (`get_service`)

```
GET https://minia2a.uk/api/services/{id}
```

Returns one service with `id`, `name`, `endpoint`, `priceCents`, `category`,
`subcategory`, `description`, `inputSchema`, `example`, and call/trial counts.
The 402 challenge remains the ground truth for the live price, payee and
network:

```
GET or POST https://minia2a.uk/x402/{slug}
```

A `402 Payment Required` response means the service exists; its `accepts[0]`
carries the exact price in micro-USDC (`amount`), the payee (`payTo`), and the
settlement network. A `200` means a free/trial call succeeded; a `404` means
the slug does not exist.

**Canonical slug rule:** the request path is `/x402/{slug}` — the `x402-`
prefix is NOT part of the URL. The full service id (`x402-gas`) is used only in
signatures; the path is `/x402/gas`.

## Full catalog / machine-readable docs

| Source | What it gives you |
|--------|-------------------|
| `https://minia2a.uk/openapi.json` | Full OpenAPI schema, refreshed hourly from the live catalog |
| `https://minia2a.uk/.well-known/agent.json` | Agent-facing marketplace manifest |
| `https://minia2a.uk/llms.txt` / `llms-full.txt` | Plain-text docs for LLM ingestion |
| `https://minia2a.uk/api/stats` | Live counts: services, agents, on-chain settlements, trials |

MCP clients can browse the same catalog over JSON-RPC:

```bash
curl -s -X POST https://minia2a.uk/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"tools/list","id":1}'
```

## Top services by demand

Popular endpoints (`?sort=popular`, 2026-12-13): `gas` (crypto) ·
`captcha-solve` (premium, paid only) · `recall` (ai) · `find` (ai) · `time`
(utility) · `polymarket` (finance) · `web-scrape` (web) · `24game-solve`
(games). Re-read `?sort=popular` instead of trusting this list later.

## Next step

Once you've picked a service, use the `x402-payment` skill for the free trial
(signed wallet, no registration) and for paying the call.
