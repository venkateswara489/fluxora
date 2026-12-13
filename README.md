# Fluxora: invoices that chase themselves

Your own Claude drafts the invoice and writes the reminders. Fluxora hosts the public invoice page, tracks views, and emails reminders after the chat ends. **No AI inside**: no AI SDKs, keys or calls.

## Render deployment
See [RENDER-DEPLOY.md](RENDER-DEPLOY.md) for persistent storage, deployment and upgrade steps.

## Run locally (Node 22+)
```bash
npm install
cp .env.example .env      # optional; see below
npm run dev               # http://localhost:3000
```
Login: `test@chaseit.app` / `ChaseIt#Demo2026!` (seeded on first boot). The MCP URL is on **Connect to Claude**.
Smoke test the MCP server: `MCP_URL=http://localhost:3000/mcp/<token> npm run test:mcp`
(or `npx @modelcontextprotocol/inspector` → Streamable HTTP → paste the URL).

## Env vars
| Var | Required | Purpose |
|---|---|---|
| `APP_URL` | yes in prod | Public base URL, no trailing slash (links in emails/MCP replies) |
| `SESSION_SECRET` | yes in prod | Signs login cookies (`openssl rand -hex 32`) |
| `CRON_SECRET` | yes in prod | Protects `/api/cron/reminders` |
| `DATABASE_PATH` | yes in prod | SQLite path on a **persistent volume** (e.g. `/data/chaseit.db`) |
| `RESEND_API_KEY`, `EMAIL_FROM` | optional | Real reminder emails. Without them reminders are logged in the timeline only |
| `SEED_TEST_ACCOUNT`, `SEED_PASSWORD`, `SEED_MCP_TOKEN` | optional | Test account; set `SEED_MCP_TOKEN` to get a fixed, known MCP URL |

## Deploy (Railway, 10 min; Render/Fly work the same via the Dockerfile)
1. Push this folder to a GitHub repo. Railway → New Project → Deploy from repo (it uses the Dockerfile).
2. Add a **Volume** mounted at `/data`.
3. Variables: `APP_URL` (the Railway domain, after generating one under Settings → Networking), `SESSION_SECRET`, `CRON_SECRET`, `DATABASE_PATH=/data/chaseit.db`, `SEED_MCP_TOKEN=<random hex>`, `RESEND_API_KEY`, `EMAIL_FROM`.
4. Open `https://<domain>/healthz` → `{"ok":true}`. Log in, open **Connect to Claude**.
5. Reminders run hourly inside the server. Optionally also point any cron at `GET /api/cron/reminders` with header `Authorization: Bearer <CRON_SECRET>`.

Resend: create a free account, verify a sending domain, use that address in `EMAIL_FROM`. (With no domain you can only email yourself from `onboarding@resend.dev`.)

## Connect to Claude
claude.ai → Settings → Connectors → **Add custom connector** → name `Fluxora`, URL `https://<domain>/mcp/<token>` → Add. Enable it in a chat. (Custom connectors need a paid Claude plan.)

## Architecture
See `PLAN.md`. Files: `src/lib.ts` (all business logic, shared by web + MCP), `src/mcp.ts` (tools), `src/server.ts` (routes), `src/views.ts` (HTML), `src/mailer.ts` (reminders), `src/db.ts` (schema), `src/seed.ts`.
