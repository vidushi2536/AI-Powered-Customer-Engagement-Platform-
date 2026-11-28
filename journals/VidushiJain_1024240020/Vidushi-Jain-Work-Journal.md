**# Vidushi Jain — Estate Desk work journal #**

**Student:** Vidushi Jain

**Roll number:** 1024240020

**Group:** 3X11

**Course:** UCS503 — Software Engineering

**Project:** AI-Powered Customer Engagement Platform (Estate Desk)

**Updated:** 28 November 2026

## My role

I worked on three areas of the project: the system design documentation, the
campaign conversation pipeline, and taking the finished system to a live,
tested deployment. That last part covered hosting the website, running the
WhatsApp agent, finding and fixing the defects that only appeared in
production, and writing and executing the test plan.

## Chronological record

### Phase 1 — System design and campaign pipeline 

- Designed and created the first versions of the use case diagram, activity
  diagram, ER diagram and IR diagram for the platform.
- Built the multi-campaign contact allowlist and the outbound-message safety
  checks.
- Implemented storage for WhatsApp conversation messages.
- Added automatic requirement extraction from buyer conversations.
- Implemented property matching against campaign listings.
- Built the human-handoff workflow and the manager resume control.
- Added manager authentication and access control for the campaign routes.
- Built the campaign management section of the dashboard and the database
  migrations it needed.
- Wrote automated tests for the new functionality.
- Helped wire up the WhatsApp integration for the campaign pipeline.
- Uploaded the project proposal (prototype stage) and updated this journal.

### Phase 2 — Updating the design to match the final code 

The code changed a lot in the 15 November release (Google sign-in, one private
workspace per broker, per-workspace OpenClaw agents, WhatsApp linking by QR and
an autonomous agent with safety filters). The September diagrams still showed
the older "paste an enquiry and approve a draft reply" design, so I:

- Reviewed the new code against every diagram and listed what each one needed
  to change.
- Redrew the use case diagram with the new actors (broker, buyer, Google,
  OpenClaw, Meta WhatsApp Cloud API) and use cases (sign-in, onboarding,
  WhatsApp linking, STOP/START, viewings, export).
- Replaced the DFD Level 0, Level 1 and Level 2 diagrams. Level 2 now breaks
  down how an incoming WhatsApp message is verified, de-duplicated, checked
  against the CRM and consent, and stored.
- Rebuilt the sequence diagram for the WhatsApp enquiry flow: parallel agent
  reply and event sync, STOP/START, input and output policy checks, and the
  live dashboard update.
- Updated the activity and ER diagrams, and added a class diagram.
- Uploaded all updated diagrams to `docs/Diagrams`.


### Phase 3— Deployment 

**Choosing where to host.** I compared Vercel, Render, Cloudflare and Oracle
Cloud. The website is a single Cloudflare Worker that uses Cloudflare's D1
database, so I hosted it on Cloudflare Workers (free plan). The OpenClaw
WhatsApp gateway needs an always-on machine that keeps its WhatsApp login, so
free hosts that sleep or wipe their disk were not suitable. I tried an Oracle
Cloud Always Free VM, which failed with "out of capacity" in the Mumbai region,
so the gateway currently runs on a laptop.

**Website on Cloudflare.**

- Created the Cloudflare account, the `estate-desk-db` D1 database and all
  seven table migrations.
- Changed the build so it uses the real database ID instead of a placeholder.
- Deployed the site to `estate-desk.estatedesk.workers.dev`.
- Created a Google Cloud project and OAuth client for sign-in, set the
  redirect URIs and test users, and stored all keys as Cloudflare secrets.

**Keeping secrets safe.**

- The full project copy contained API keys, so I made a cleaned copy (without
  `.env`, `.dev.vars`, account secrets, WhatsApp login data and key files) and
  scanned it for anything that still looked like a key before sharing any
  files.
- Generated new production secrets instead of reusing the laptop values.

**WhatsApp agent.**

- Installed WSL and Docker Desktop. The standard WSL install failed with a 403
  error, so I installed it manually.
- Prepared a VM-ready `docker-compose.yml` that reads the site address and sync
  secret from a private `.env` file.
- Started the OpenClaw gateway and signed the AI model in with ChatGPT
  (device-code login).
- Ran the WhatsApp bridge and exposed it to the live site through a Cloudflare
  Tunnel.
- Linked a WhatsApp number by QR from the live site.
- Created sample CRM and property CSV files for testing.

**Production defects found and fixed.**

- **Broken buttons and menus (DEF-03).** These stopped working only in the
  production build, because the framework's link component crashes in this
  beta version. I reproduced it in a test browser and replaced the links with
  plain page links.
- **WhatsApp linking refused (DEF-04).** The deployed site would only talk to
  a bridge on `localhost`. I changed the check to also accept a secure HTTPS
  tunnel address.
- **Every reply replaced (DEF-02).** The agent answered every message with
  "I couldn't verify that property…". I traced this to the safety filter
  recognising only the sample listing IDs (`GGN-…`), so uploaded listings
  (`CSV-…`) looked like an empty catalogue. I fixed the filter and tested that
  it still blocks made-up listings and wrong prices.
- **Messages refused by the website (DEF-01, first part).** The website
  rejected messages from the agent with error 403. I added diagnostic logging
  to the sync hook, which showed that the buyer's own messages were never being
  forwarded.
- **Security finding (DEF-05).** The old phone sign-in endpoint is still active
  and accepts a demo code. I documented the risk and the fix; the team decided
  to leave it for now.

### Phase 5 — Test execution and final fixes (28 November)

- Ran all 20 test cases. The server-side checks ran on a local copy of the
  live build with a test database and a real browser. The WhatsApp and Google
  steps ran on the live site with a test buyer's phone.
- First run: 14 Pass and 6 Fail. All six failures had one cause: buyer
  messages never reached the website.
- **Fixed DEF-01.** OpenClaw blocks incoming WhatsApp events from add-ons
  unless `channels.whatsapp.pluginHooks.messageReceived` is enabled. After
  turning it on, buyer messages, requirements and chat summaries appeared on
  the dashboard.
- **Found and fixed DEF-06.** A buyer who typed "START" with quotation marks
  stayed opted out on the website even though the agent welcomed them back, so
  later replies were refused. I made START/STOP detection ignore quotes and
  punctuation. The project's 13 domain tests still pass.
- Found that leads added from the dashboard only reach the agent's allowlist
  while the bridge and tunnel are running.
- Final run: **20 of 20 test cases pass**. I recorded the results, evidence and
  a defect log (6 defects: 5 fixed, 1 left open by choice) in the test case
  workbook.

## Tools used

Cloudflare Workers, D1 and Wrangler; Google Cloud Console (OAuth); Docker
Desktop and WSL; OpenClaw; Cloudflare Tunnel; draw.io; VS Code; Excel; and
Claude (AI assistant) for code review, debugging and documentation support.

## Result

Estate Desk is live. Brokers sign in with Google, upload their CRM and
listings, and link WhatsApp. Buyers chat with the AI agent on WhatsApp. The
agent answers only from verified listings, respects STOP/START, and refuses
prompt-injection attempts. The dashboard shows each buyer's messages,
requirements, next steps and viewings as they happen. The design diagrams
match the final code, and all 20 test cases pass.

