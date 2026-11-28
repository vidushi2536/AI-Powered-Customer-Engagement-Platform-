<p align="center">
  <img src="assets/tiet-logo.svg" alt="TIET" height="64">
</p>

<h1 align="center">Estate Desk</h1>

<p align="center">
  <b>An AI property assistant on WhatsApp, with a live lead dashboard for real-estate brokers.</b><br>
  UCS503: Software Engineering (Project) · TIET Patiala · 2026–27 Odd
</p>

<p align="center">
  <a href="https://estate-desk.estatedesk.workers.dev"><b>🚀 Live site</b></a> ·
  <a href="https://vidushi2536.github.io/AI-Powered-Customer-Engagement-Platform-/"><b>📘 Project page</b></a> ·
  <a href="#deploy"><b>⚙️ Deploy guide</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers + D1">
  <img src="https://img.shields.io/badge/Channel-WhatsApp-25D366?logo=whatsapp&logoColor=white" alt="WhatsApp">
  <img src="https://img.shields.io/badge/Web-React%20%2F%20Vinext-61DAFB?logo=react&logoColor=black" alt="React / Vinext">
  <img src="https://img.shields.io/badge/AI%20agent-OpenClaw-6E56CF" alt="OpenClaw">
  <img src="https://img.shields.io/badge/System%20tests-20%2F20%20passing-2EA44F" alt="20/20 tests passing">
</p>

Estate Desk is a WhatsApp-first real-estate lead and meeting assistant for
Gurugram. Buyers chat with a narrowly scoped OpenClaw AI agent on WhatsApp. Each
property broker uses the website to see live conversation summaries, buyer
requirements, matched properties, meeting readiness and market trends. There is
no buyer chat on the website.

**Team:** Aman Kapoor (1024240140) · Vidushi Jain (1024240020)

## Features

- **Sign-in and isolation.** Google sign-in gives each broker a private
  workspace. Each workspace has its own OpenClaw agent, WhatsApp account, CRM,
  listings and conversations.
- **Onboarding.** Brokers upload a CRM contact CSV and either upload listings or
  use the built-in sample catalogue, then link WhatsApp by scanning a QR code.
- **Consent.** Contacts are `inbound-only`, `opted-in` or `opted-out`. Imported
  numbers are never cold-messaged; STOP opts a buyer out and START resumes.
- **Grounded AI agent.** The agent discusses only verified catalogue listings.
  A safety filter replaces any reply that names a non-existent listing or a
  wrong price, and prompt-injection attempts are refused.
- **Live dashboards.** The Today, Clients, Properties and Meetings pages update
  as WhatsApp conversations happen, with buyer requirements, next steps,
  matched properties and meeting status.
- **Meetings.** Brokers propose, confirm, complete or reschedule viewings; the
  agent always treats a viewing as proposed until a human confirms it.
- **Data.** A 3,909-row historical Gurgaon dataset, a 120-property sample
  catalogue, CSV templates and a CSV export of agent analysis and chat history.

All included listings are historical sample data, not live offers. A human must
verify price, ownership, availability, legal facts, consent and meeting details
before acting.

## How it fits together

```text
Buyer (WhatsApp) ──► OpenClaw gateway + Estate Desk agent ──► signed events ──► Website (Cloudflare Worker + D1)
                          ▲                                                       │
                          └──── bridge (port 18791) ◄── Cloudflare Tunnel ◄───────┘
                                (provisioning, QR login, CRM/listing sync)
```

- **Website:** a Vinext (Next.js-compatible) app that runs as a Cloudflare Worker
  with a Cloudflare D1 database. It holds sign-in, workspaces, the CRM,
  listings, conversations and dashboards.
- **OpenClaw gateway:** runs in Docker on an always-on machine. It owns the
  WhatsApp sessions and the AI agents. A sync hook sends every message to the
  website, and a guard plugin checks every reply before it is sent.
- **Bridge** (`openclaw/runtime/server.mjs`): lets the website create agents,
  show the WhatsApp QR code and push each workspace's CRM, listings and
  meetings to its agent.

## Repository layout

```text
code/estate-desk/       Website: Vinext/React app, APIs, D1 schema, tests, sample data
openclaw/               Agent workspace, guard plugin, sync hook and bridge runtime
docker-compose.yml      OpenClaw gateway container (reads settings from .env)
docs/                   MkDocs documentation, diagrams and test cases
journals/               Individual contribution journals
project-proposal/       LaTeX project proposal
project-report-*/       Prototype and final report workspaces
```

## Run locally

Node.js 22.13 or newer is required.

```powershell
cd code/estate-desk
Copy-Item .env.example .dev.vars      # then fill in the values
npm ci
Get-ChildItem drizzle\*.sql | Sort-Object Name | ForEach-Object { npx wrangler d1 execute site-creator-d1 --local --config wrangler.local.json --file $_.FullName }
npm run dev
```

Open <http://localhost:3000/> and continue with Google. For a local Google
sign-in, register `http://localhost:3000/api/auth/google/callback` as a
redirect URI on your OAuth client.

## Deploy

The website and the WhatsApp gateway are deployed separately.

### 1. Website on Cloudflare Workers (free plan)

```powershell
cd code/estate-desk
npm ci
npx wrangler login
npx wrangler d1 create estate-desk-db
```

Put the printed `database_id` and `estate-desk-db` into the D1 settings in
`vite.config.ts`, then create the tables, build and deploy:

```powershell
Get-ChildItem drizzle\*.sql | Sort-Object Name | ForEach-Object { npx wrangler d1 execute estate-desk-db --remote --file $_.FullName }
npm run build
npx wrangler deploy --config dist/server/wrangler.json --name estate-desk
```

Add the secrets. Each command asks for the value:

| Secret | Value |
| --- | --- |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | From your Google Cloud OAuth client (Web application) |
| `GOOGLE_REDIRECT_URI` | `https://<your-site>/api/auth/google/callback` |
| `WHATSAPP_SYNC_SECRET` | A long random string |
| `ESTATE_DESK_RUNTIME_SECRET` | Another long random string, shared with the bridge |
| `ESTATE_DESK_RUNTIME_URL` | The HTTPS address of the bridge (see step 2) |

```powershell
npx wrangler secret put GOOGLE_CLIENT_ID --name estate-desk
```

In Google Cloud, add the site as an authorised JavaScript origin and the
callback URL as an authorised redirect URI. While the OAuth app is in *Testing*,
add each user under **Test users**.

To make a random secret: `node -e "console.log(crypto.randomUUID()+crypto.randomUUID())"`.

### 2. WhatsApp gateway (Docker, always-on machine)

The gateway keeps a logged-in WhatsApp session, so it needs a machine that stays
on. Free hosts that sleep or wipe their disk will log WhatsApp out. Use a laptop
for demos, or a VM for continuous use.

1. Install Docker (on Windows: Docker Desktop with WSL 2).
2. Copy `.env.example` to `.env` in the repository root and fill it in:

   ```dotenv
   ESTATE_DESK_APP_URL=https://<your-site>
   ESTATE_DESK_SYNC_URL=https://<your-site>/api/whatsapp/events
   ESTATE_DESK_SYNC_SECRET=<same as WHATSAPP_SYNC_SECRET>
   ESTATE_DESK_RUNTIME_SECRET=<same as the Worker secret>
   OPENCLAW_OWNER_PHONE=+91XXXXXXXXXX
   ```

3. Start the gateway and sign the AI model in (ChatGPT device-code login):

   ```powershell
   if (!(Test-Path openclaw\runtime\account-secrets.json)) { '{}' | Set-Content openclaw\runtime\account-secrets.json }
   docker compose up -d
   docker compose exec -it estate-desk-gateway openclaw models auth login --provider openai --method device-code
   ```

4. Make sure incoming WhatsApp messages reach the sync hook. OpenClaw blocks
   them by default, so `openclaw/runtime/openclaw.template.json` must contain
   `"pluginHooks": { "messageReceived": true }` under `channels.whatsapp`. To
   apply it to a running gateway:

   ```powershell
   docker compose exec estate-desk-gateway openclaw config set channels.whatsapp.pluginHooks.messageReceived true --strict-json
   ```

5. Start the bridge and keep it running:

   ```powershell
   cd openclaw/runtime
   node server.mjs
   ```

6. Give the bridge an HTTPS address with a Cloudflare Tunnel, then save it as
   `ESTATE_DESK_RUNTIME_URL`:

   ```powershell
   cloudflared tunnel --url http://127.0.0.1:18791
   npx wrangler secret put ESTATE_DESK_RUNTIME_URL --name estate-desk
   ```

   A quick tunnel gets a new address every time it starts, so update the
   secret after each restart. For a permanent address, use a named tunnel on
   your own domain.

7. Open the site, finish onboarding and select **Connect WhatsApp** to scan
   the QR code.

To stop, press Ctrl+C in the bridge and tunnel windows and run
`docker compose stop`. Never use `docker compose down -v`: it deletes the
WhatsApp link and the AI sign-in.

## Testing

```powershell
cd code/estate-desk
npx tsc --noEmit
npx tsx --test tests/domain.test.ts
npm run build
node tests/api-smoke.mjs
node tests/multi-tenant-smoke.mjs
```

The smoke tests need the local development server and all local migrations.
The 20 system test cases (sign-in, onboarding, WhatsApp, consent, safety
policy, dashboards, meetings and workspace isolation), with their execution
results and defect log, are in `docs/`. In the final run on 28 November 2026,
20 of 20 passed.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Buyer messages don't appear on the dashboard, only the agent's replies | Enable `channels.whatsapp.pluginHooks.messageReceived` (step 2.4) and restart the gateway. |
| The agent doesn't reply to a newly added lead | The bridge and tunnel must be running when the lead is added, and `ESTATE_DESK_RUNTIME_URL` must be the current tunnel address. Ask the buyer to send a new message after the sync. |
| "Local WhatsApp runtime URL is not trusted" or Connect WhatsApp fails | The bridge isn't reachable. Start `node server.mjs` and the tunnel, then update `ESTATE_DESK_RUNTIME_URL`. |
| "WhatsApp is still closing the previous connection" | Usually clears in 10–30 seconds. If not, check the bridge is listening on port `18791`, then select **Connect WhatsApp** once and scan the new QR. |
| Every reply is "I couldn't verify that property…" | The guard plugin must recognise both `GGN-` (sample) and `CSV-` (uploaded) listing IDs. Restart the gateway after updating `guard.ts`. |
| OpenRouter billing error while OpenAI sign-in is active | Remove the agent's `model` field (`openclaw agents list --json`) so it inherits `agents.defaults.model.primary`. |
| The site looks stuck after a redeploy | Hard-refresh with Ctrl+Shift+R so the browser loads the new version. |

Never commit `.env`, `.dev.vars`, `openclaw/runtime/account-secrets.json` or any
OpenClaw state folder: they contain secrets and the WhatsApp login.
