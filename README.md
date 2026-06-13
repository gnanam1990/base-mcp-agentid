# AgentID

> Onchain identity and trust scoring for autonomous agents on Base, with x402 payment-gated reputation reports.

![License](https://img.shields.io/badge/license-MIT-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue)

## Overview

AgentID is a Next.js App Router application that registers agent identities, surfaces trust signals, and sells reputation reports for agent-to-agent commerce. Premium "trust report" runs are gated behind the x402 payment protocol: a request returns `402 Payment Required` until a valid payment (or demo approval) is provided, after which the report is released and a receipt is recorded. It also exposes an MCP-style JSON endpoint so agent tooling can discover registered agents, fetch quotes, and prepare paid runs.

This is an MVP foundation. Agent state is persisted to a local JSON file (not a database), and trust scores/metrics are seeded demo values rather than computed from live onchain activity.

## Features

- File-backed agent registry: create, list, and look up agent identities (persisted to a JSON file).
- x402 payment gating on paid runs: `402 Payment Required` is returned until payment is verified.
- Two payment modes: `demo` accepts an `x-demo-payment` header for local rehearsals; `strict` requires a real `x-payment` header and verifies/settles it through an external x402 facilitator.
- Quote endpoint that returns the x402 payment requirement (scheme, network, asset, amount, pay-to address, resource URL).
- Receipt recording on each paid run, storing amount, network, payment mode, a SHA-256 payment-payload hash, and any facilitator reference.
- Dashboard status API exposing project data and aggregate stats (agent count, activity, paid runs, revenue).
- MCP-style JSON endpoint listing tools and serving discovery, quote, prepared-run, and stats requests.

## Tech stack

- **Next.js 16** (App Router) with Route Handlers for the API surface
- **React 19** / React DOM for the dashboard UI
- **TypeScript 5.9**
- **lucide-react** for icons
- **x402** payment protocol (`exact` scheme) for paid-run gating
- Node.js `fs` for file-backed persistence; Node.js `crypto` for payload hashing

## Architecture

- `lib/mvp-store.ts` — agent records, aggregate stats, file-backed persistence, and receipt creation. Seeds from `lib/project-data.json`.
- `lib/mvp-payment.ts` — builds x402 payment requirements and verifies demo or facilitator-backed payments (calls the facilitator `/verify` then `/settle`).
- `lib/types.ts` / `lib/project-data.json` — shared types and seed project data.
- `app/api/agentid/*` — agent listing/creation, quote, paid run, and dashboard status route handlers.
- `app/api/mcp/agentid` — MCP-style tool listing and tool dispatch.
- `app/` — App Router layout, page, and global styles for the dashboard.

## Getting started

### Prerequisites

- Node.js 20+ (the dependencies target Next.js 16 / React 19)
- npm

### Installation

```bash
npm install
```

### Configuration

Copy `.env.example` to `.env.local` and adjust as needed. All values are optional for local demo use; the app falls back to demo defaults when they are unset.

| Variable | Purpose |
| --- | --- |
| `AGENTID_PAYMENT_MODE` | `demo` (default) accepts the demo payment header; `strict` requires a real x402 payment. |
| `AGENTID_X402_NETWORK` | x402 network identifier used in payment requirements (default `eip155:8453`). |
| `AGENTID_DATA_FILE` | Override path for the persisted agent JSON file (useful for isolated runs). |
| `X402_FACILITATOR_URL` | Base URL of the x402 facilitator used to verify and settle payments in `strict` mode. |
| `X402_RECEIVING_ADDRESS` | Payout address used as the `payTo` in payment requirements. |
| `X402_DEFAULT_NETWORK` | Default network label for chain configuration. |
| `NEXT_PUBLIC_BASE_CHAIN_ID` | Public chain ID for the Base network. |
| `BASE_RPC_URL` | RPC endpoint for Base. |
| `BASE_ACCOUNT_CLIENT_ID` | Client ID for Base Account integration. |
| `BASE_MCP_URL` | URL of the Base MCP endpoint. |
| `DATABASE_URL` | Reserved for future database-backed persistence. |
| `REDIS_URL` | Reserved for future caching/queue use. |
| `NEXT_PUBLIC_APP_URL` | Public base URL of the app. |

> Note: do not commit real secret values. Several variables (`DATABASE_URL`, `REDIS_URL`) are placeholders for future work and are not yet read by the code.

### Running

```bash
npm run dev -- -p 3003
```

Then open `http://127.0.0.1:3003`.

By default, agent data is written to `.data/agentid-db.json` in the project directory (or `/tmp/agentid-db.json` on Vercel). Set `AGENTID_DATA_FILE` to use a custom path.

## Usage

The HTTP API is served under `/api`:

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/agentid/agents` | List active agents. |
| `POST` | `/api/agentid/agents` | Create an agent (returns `201`). |
| `GET` | `/api/agentid/agents/:slug/quote` | Return the x402 payment requirement for an agent's trust report. |
| `POST` | `/api/agentid/agents/:slug/run` | Run the paid trust report; returns `402` until payment is verified, then returns the result, a receipt, and a `payment-response` header. |
| `GET` | `/api/agentid/status` | Dashboard data and aggregate stats. |
| `GET` | `/api/mcp/agentid` | List available MCP tools. |
| `POST` | `/api/mcp/agentid` | Invoke an MCP tool (`list_agents`, `get_agent_quote`, `prepare_agent_run`, `get_agentid_stats`). |

Example — unlock a paid run in demo mode:

```bash
curl -X POST http://127.0.0.1:3003/api/agentid/agents/<slug>/run \
  -H "content-type: application/json" \
  -H "x-demo-payment: accepted" \
  -d '{"intent":"trust report"}'
```

## Testing

```bash
npm run typecheck   # next typegen + tsc --noEmit
npm run build       # production build
npm run test:smoke  # end-to-end smoke checks against a running server
```

The smoke test (`scripts/smoke-test.mjs`) exercises status, agent creation, listing, quote, the unpaid `402` lock, the demo paid unlock, and the MCP quote tool. It requires the dev server to be running and targets `http://127.0.0.1:3003` by default; override with `AGENTID_BASE_URL`.

## Project structure

```
app/
  api/
    agentid/        # agents, quote, run, status route handlers
    mcp/agentid/    # MCP-style tool endpoint
  layout.tsx, page.tsx, globals.css
lib/
  mvp-store.ts      # file-backed registry, stats, receipts
  mvp-payment.ts    # x402 requirements and verification
  types.ts, project-data.json
scripts/
  smoke-test.mjs    # end-to-end smoke checks
docs/               # architecture, UI system, demo script, roadmap
```

## Status

MVP foundation. The agent registry, x402 payment gating, demo/strict payment modes, receipts, and the MCP-style endpoint are implemented and covered by the smoke test. Persistence is a local JSON file rather than a database, and dashboard metrics/trust scores are seeded demo values, not computed from live onchain data. Strict-mode settlement depends on an external x402 facilitator that must be configured separately. Database/cache integrations are not yet wired up.

## License

MIT — see [LICENSE](LICENSE).
