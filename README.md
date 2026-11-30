# Valetora

**Policy-controlled Moove payment links for AI agents.**

Valetora is a small Node.js service that puts owner-defined spending limits between an AI agent and Moove payment-link creation. An agent can check its available budget and request a link; Valetora evaluates the request against the owner's policy before calling Moove.

The owner retains control through a separate admin credential, a spending policy, an audit log and a global pause switch.

## What it does

- **Spending policy:** configure rolling daily and weekly limits, a per-link maximum and an optional counterparty allow-list.
- **Owner controls:** update policy, pause or resume agent requests, inspect the audit log and reconcile payment-link status.
- **Separate access levels:** agent credentials can check the budget and request links; admin-only operations remain unavailable to agents.
- **Moove integration:** create one-time or multi-use payment links after a request passes policy checks.
- **Audit trail:** record blocked, pending, approved and failed requests with policy outcomes.
- **MCP interface:** expose `check_budget` and `create_payment_link` to compatible AI-agent clients over standard input/output.
- **Read-only demo:** optionally expose a public snapshot and policy simulator. Simulation does not create a payment link or write to the audit log.
- **Storage choices:** use a local JSON file or Upstash Redis REST storage.

Valetora creates payment links. It does not independently sign, authorise or execute the payer's payment.

## Request flow

1. The agent calls `check_budget` to read the pause state, per-link maximum and remaining daily/weekly budget.
2. The agent submits a payment-link request with an amount and optional counterparty, description, link type and expiry.
3. Valetora checks the global pause, per-link limit, allow-list (when enabled), and rolling 24-hour and 7-day budgets.
4. A blocked request is logged with its policy reason. An approved request is durably reserved in the log before Valetora calls Moove.
5. The result and remaining budget are returned to the agent. The owner can later reconcile payment-link status with Moove.

## Architecture

| File | Responsibility |
|---|---|
| `core.js` | Spending-policy evaluation, budget accounting, persistence, Moove API client, audit log and demo simulation |
| `server.js` | HTTP API, owner dashboard serving, bearer-token access control and optional reconciliation schedule |
| `mcp.js` | JSON-RPC/MCP stdio server exposing the agent tools |
| `demo-agent.js` | Scripted agent for exercising approved and blocked requests |
| `public/index.html` | Owner dashboard |
| `public/demo.html` | Optional read-only public demo |
| `mock-moove.js`, `mock-upstash.js` | Local service mocks used by the test scripts |
| `test.sh`, `test-upstash.sh` | HTTP/policy smoke tests and Upstash persistence checks |
| `MILESTONES.md` | Moove setup and deployment runbook |

## Requirements

- Node.js 20 or later
- A Moove API key with payment-link create/read access
- Upstash Redis credentials only if you want remote persistence

The project currently declares no third-party npm runtime dependencies.

## Run locally

Install Node.js 20 or later, then set the required environment variables:

```bash
export MOOVE_API_KEY="your-moove-api-key"
export VALETORA_ADMIN_TOKEN="$(openssl rand -hex 24)"
export VALETORA_AGENT_TOKEN="$(openssl rand -hex 24)"
```

Start the HTTP service:

```bash
npm start
```

The service listens on port `8787` by default. Open `http://localhost:8787` and authenticate with the admin token.

### Optional configuration

| Variable | Purpose | Default |
|---|---|---|
| `PORT` | HTTP listening port | `8787` |
| `MOOVE_API_KEY` | Moove API credential | Required for real link creation |
| `MOOVE_API_BASE_URL` | Moove API base URL; useful for local mocks | `https://api.moove.xyz` |
| `VALETORA_ADMIN_TOKEN` | Owner access to dashboard and admin endpoints | Required by HTTP server |
| `VALETORA_AGENT_TOKEN` | Agent access to budget checks and link requests | Required by HTTP server |
| `VALETORA_DATA` | Local JSON persistence file | `./valetora-data.json` |
| `UPSTASH_REDIS_REST_URL` | Upstash Redis REST endpoint | Unset; uses local file |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis REST token | Unset; uses local file |
| `VALETORA_REDIS_KEY` | Redis key used for state | `valetora:state` |
| `VALETORA_PUBLIC_DEMO` | Set to `1` to enable the read-only demo routes | Disabled |
| `VALETORA_RECONCILE_MINUTES` | Background payment-link reconciliation interval | `0` (disabled) |
| `VALETORA_URL` | HTTP service URL used by the MCP server to share the dashboard's policy state | Unset |
| `VALETORA_AGENT_NAME` | Agent label stored in audit entries | `mcp-agent` |

Generate different, high-entropy values for the admin and agent tokens. Never give an AI agent the admin token. Store all credentials in your deployment provider's secret manager, not in source control.

### Run the scripted agent

In another terminal:

```bash
export VALETORA_URL="http://localhost:8787"
export VALETORA_AGENT_TOKEN="your-agent-token"
node demo-agent.js
```

The scripted agent sends requests to the running HTTP service. Requests that pass policy checks can create real Moove payment links. Use a Moove test environment or low-value test amounts when experimenting.

Useful flags:

- `--once` sends one request.
- `--burn` repeats requests until a policy limit blocks one.
- `--delay <ms>` sets the delay between requests.

## Connect an MCP client

Run the stdio server with the HTTP service URL and agent token:

```bash
VALETORA_URL="https://your-valetora-host" \
VALETORA_AGENT_TOKEN="your-agent-token" \
node mcp.js
```

The MCP server exposes two tools:

| Tool | Purpose |
|---|---|
| `check_budget` | Read pause state, per-link maximum and remaining daily/weekly budget |
| `create_payment_link` | Request a Moove payment link subject to the owner's policy |

When `VALETORA_URL` is configured, MCP calls are proxied through the HTTP service so they use the same state and policy as the dashboard. Without it, the MCP process uses the local core directly and needs the relevant Moove/storage environment variables itself.

Agents cannot change policy, pause spending or resume spending.

## HTTP API

Authenticated endpoints use `Authorization: Bearer <token>`.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET` | `/health` | Public | Health and storage-mode check |
| `GET` | `/` | Public page | Owner dashboard |
| `GET` | `/demo` | Public page, when demo enabled | Read-only demo |
| `GET` | `/public/state` | Public, when demo enabled | Read-only policy, budget and audit snapshot |
| `POST` | `/public/simulate` | Public, when demo enabled | Simulate a request without creating a link or recording it |
| `GET` | `/v1/budget` | Agent or admin | Read remaining budget and pause state |
| `POST` | `/v1/links` | Agent or admin | Evaluate policy and request a Moove link |
| `GET` / `PUT` | `/v1/policy` | Admin | Read or update policy |
| `POST` | `/v1/pause` | Admin | Pause agent spending |
| `POST` | `/v1/resume` | Admin | Resume agent spending |
| `GET` | `/v1/log` | Admin | Read audit entries |
| `POST` | `/v1/reconcile` | Admin | Refresh link status from Moove |

## Policy model

The default policy is:

- Daily budget: 30
- Weekly budget: 150
- Maximum per link: 10
- Counterparty mode: any
- Global pause: off

Amounts use the settlement token configured for the Moove account. The budget windows are rolling 24-hour and 7-day periods.

The allow-list mode accepts a listed domain and its subdomains. A blocked request is recorded with a reason. Approved and pending requests count against the budget; a failed Moove request is recorded as an error and is no longer counted.

## Tests

Run the local smoke tests:

```bash
npm test
```

The test script starts a local Moove mock and exercises approval, per-link limits, pause/resume permissions, allow-list checks, daily limits, MCP tool handling and unauthenticated access.

The separate `test-upstash.sh` script exercises persistence across a process restart and storage-failure handling against a local Upstash mock. Run it with:

```bash
bash test-upstash.sh
```

## Deployment

Deployment configuration is included for Fly.io, Render and Railway:

- `fly.toml` configures the HTTP service, health check and persistent volume mount.
- `render.yaml` describes a free web service using Upstash for persistent state.
- `railway.json` configures Docker builds and the health-check path.

See [MILESTONES.md](MILESTONES.md) for the Moove account setup and deployment runbook. The repository contains deployment configuration; configure the required secrets and provider resources before deploying.

## Security and current scope

- The owner and agent use separate bearer tokens.
- Agent access is limited to budget checks and payment-link requests.
- Admin-only endpoints control policy, pause/resume, audit-log access and reconciliation.
- The public demo is opt-in and its simulation endpoint does not create links or mutate the audit log.
- Each deployment currently uses one Moove API key and one shared policy/state store. Multi-tenant owner accounts and per-user credentials are not implemented.
- Payment status is only as current as the latest manual or scheduled reconciliation.
- Protect the Moove API key, admin token, agent token and Upstash credentials. Do not commit them.

## License

No license file is currently present. Add an explicit license before granting others permission to reuse or distribute this project.
