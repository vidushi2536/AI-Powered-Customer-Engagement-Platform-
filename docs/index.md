---
hide:
  - navigation
---

![TIET logo](assets/tiet-logo.svg){ .tiet-logo }

**UCS503: Software Engineering (Project)**  
**Thapar Institute of Engineering & Technology, Patiala · 2026–27 Odd Semester**

# Estate Desk { .hero-title }

<p class="hero-tagline">An AI property assistant on WhatsApp, with a live lead dashboard for real-estate brokers.</p>

[:material-rocket-launch: Open the live site](https://estate-desk.estatedesk.workers.dev){ .md-button .md-button--primary }
[:fontawesome-brands-github: Source code](https://github.com/vidushi2536/AI-Powered-Customer-Engagement-Platform-){ .md-button }
[:material-notebook-edit: Work journals](#team){ .md-button }

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?logo=cloudflare&logoColor=white)
![WhatsApp](https://img.shields.io/badge/Channel-WhatsApp-25D366?logo=whatsapp&logoColor=white)
![React](https://img.shields.io/badge/Web-React%20%2F%20Vinext-61DAFB?logo=react&logoColor=black)
![OpenClaw](https://img.shields.io/badge/AI%20agent-OpenClaw-6E56CF)
![Tests](https://img.shields.io/badge/System%20tests-20%2F20%20passing-2EA44F)

!!! abstract "In one line"
    Buyers chat naturally on WhatsApp. An AI agent learns their budget, bedrooms,
    area and timeline, suggests **only verified listings**, and moves serious
    buyers toward a site visit. The broker watches every conversation turn into
    a qualified lead on a live dashboard.

---

## :material-star-four-points: What it does

<div class="grid cards" markdown>

-   :material-whatsapp:{ .lg .middle } **AI agent on WhatsApp**

    ---

    Buyers message a normal WhatsApp number. The agent asks one question at a
    time and recommends up to three matching properties from the broker's
    catalogue.

-   :material-view-dashboard:{ .lg .middle } **Live broker dashboard**

    ---

    Every message updates the lead in about 2 seconds: requirements, chat
    summary, next step, matched properties and meeting readiness.

-   :material-shield-check:{ .lg .middle } **Safe by design**

    ---

    A safety filter blocks made-up listings or prices. Prompt-injection attempts
    are refused, and imported numbers are never cold-messaged.

-   :material-account-multiple-check:{ .lg .middle } **Private workspaces**

    ---

    Google sign-in gives every broker an isolated workspace with their own
    agent, WhatsApp number, CRM, listings and conversations.

-   :material-hand-back-right:{ .lg .middle } **Consent built in**

    ---

    STOP opts a buyer out immediately and START resumes. Contacts are
    inbound-only until they message first or explicitly opt in.

-   :material-calendar-check:{ .lg .middle } **Viewings and exports**

    ---

    Propose, confirm, complete or reschedule property visits, and download a
    CSV of each buyer's requirements, recommendations and chat.

</div>

## :material-cog-transfer: How it works

1. **Sign in** with Google. A private workspace is created for you.
2. **Upload** your CRM contacts (with consent) and your property listings, or
   start with the 120-listing Gurugram sample catalogue.
3. **Link WhatsApp** by scanning a QR code from the dashboard.
4. **Buyers chat** on WhatsApp. The agent qualifies them using only your
   verified listings.
5. **Every message syncs** to the website, where it is checked, de-duplicated
   and turned into lead insights.
6. **You act** on a live dashboard: who is ready, what to show them, and when
   to meet.

```mermaid
flowchart LR
    B([Buyer on WhatsApp]) <--> G[OpenClaw gateway<br/>AI agent + safety filter]
    G -- signed message events --> W[Estate Desk web app<br/>Cloudflare Worker]
    W <--> D[(Cloudflare D1<br/>database)]
    W -- live updates --> M([Broker dashboard])
    W -- CRM, listings, meetings --> T[Bridge via<br/>Cloudflare Tunnel] --> G
    G -- AI replies --> O[OpenAI model]
```

## :material-drawing: System design

=== "Use case"

    ![Use case diagram](Diagrams/Use%20Case%20Diagram.drawio%20%281%29.png)

=== "Sequence"

    ![Sequence diagram](Diagrams/sequence.drawio.png)

=== "Collaboration"

    ![Collaboration diagram](Diagrams/Collaboration%20diagram.drawio.png)

=== "Activity"

    ![Activity diagram](Diagrams/Activity_Diagram.drawio.png)

=== "Class"

    ![Class diagram](Diagrams/class%20diagram.drawio.png)

=== "ER"

    ![ER diagram](Diagrams/ER_Diagram.drawio.png)

=== "Deployment"

    ![Deployment diagram](Diagrams/Deployment%20diagram.drawio.png)

=== "DFD Level 0"

    ![DFD level 0](Diagrams/level%200.drawio%20%281%29.png)

=== "DFD Level 1"

    ![DFD level 1](Diagrams/level1.drawio%20%281%29.png)

=== "DFD Level 2"

    ![DFD level 2](Diagrams/level2.drawio%20%281%29.png)

## :material-layers-triple: Technology

| Layer | Technology |
| --- | --- |
| Web app | React 19 on Vinext (Next.js-compatible), Tailwind CSS, shadcn/ui |
| Hosting & data | Cloudflare Workers, Cloudflare D1 (SQLite) |
| Sign-in | Google OAuth 2.0 with PKCE |
| AI agent | OpenClaw gateway in Docker, OpenAI model, custom safety-filter plugin |
| Messaging | WhatsApp (linked device), optional Meta WhatsApp Cloud API |
| Live updates | Server-sent events |
| Data | 3,909-row historical Gurgaon dataset, 120-listing sample catalogue |

## :material-check-decagram: Testing and quality

<div class="grid" markdown>

!!! success "20 / 20 system tests pass"
    Sign-in, onboarding, WhatsApp linking, incoming messages, consent,
    safety policy, live dashboard, meetings and workspace isolation, run on
    the live site and a local copy of the production build.

!!! info "Defects found and fixed"
    Testing uncovered six defects. Five are fixed: buyer messages not syncing,
    the safety filter blocking uploaded listings, broken links in the production
    build, the tunnel address being refused, and START with quotation marks.

</div>

Read more in the [implementation status](implementation-status.md).

## :material-account-group: Team { #team }

<div class="grid cards" markdown>

-   :material-account-circle:{ .lg .middle } **Aman Kapoor**  
    Roll no. 1024240140

    ---

    Web application, WhatsApp and OpenClaw integration, multi-broker
    isolation and the agent's live context.

    [:octicons-arrow-right-24: Work journal](journals/AmanKapoor_1024240140/index.md)

-   :material-account-circle:{ .lg .middle } **Vidushi Jain**  
    Roll no. 1024240020

    ---

    System design diagrams, campaign pipeline, cloud deployment, test design
    and execution.

    [:octicons-arrow-right-24: Work journal](journals/VidushiJain_1024240020/index.md)

</div>

!!! warning "Sample data"
    The included listings are historical sample data, not live offers. A human
    broker must confirm price, availability, legal details, consent and every
    property visit before acting.
