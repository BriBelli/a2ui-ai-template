# A2UI Platform — Quick Intro

> 1–2 min before we jump into the live demo

---

## What we built on

This isn't a side project — it's wired into our real enterprise stack:

- ✅ **MARS Monorepo** — Nx-based, all our apps and libs live in one repo
- ✅ **Okta** — Auth just works, SSO out of the box
- ✅ **AI API Gateway** — One key, enterprise-approved LLMs on Bedrock (Claude, GPT)
- ✅ **Canvas** — DA&E design system, keeps everything on-brand
- ✅ **AWS** — Deploying to dev now via MARS Terraform
- ✅ **Genie** — Provides analytics from genie end-points
- ✅ **Data Sources** — Allow multiple data sources (apis, genie, etc.)

---

## What's in the repo

Three projects, one monorepo:

- **Front end** (`a2ui-chat`) — Client-side React app — hosts the UI, auth, chat, and the A2UI rendering engine
- **Back end** (`a2ui-agent`) — Server-side Python/FastAPI — a single AI agent that reasons about each request, pulls data, and assembles responses through a multi-step pipeline
- **Data layer** (`databricks-api`) — Kathryn will walk through the data connections in her segment

---

Cool — let's see it live.

```
bash /Users/c92629/Projects/mars-pxo-prototype/scripts/send-teams-alert.sh
```

---

## Application Flow

How a request moves through the platform end to end:

```mermaid
flowchart LR
    U["👤 User"] --> FE["⚛️ a2ui-chat\n(React)"]
    FE -->|"POST /api/chat\n(SSE stream)"| BE["🐍 a2ui-agent\n(FastAPI)"]
    BE -->|"LiteLLM Gateway"| LLM["🤖 LLM\n(Bedrock)"]
    BE -->|"query"| DS["📊 Data Sources\n(Databricks, APIs)"]
    BE -->|"SSE events:\nstep → token → complete"| FE
    FE -->|"A2UI JSON → live UI"| U
```

---

## The AI Pipeline (simplified)

**A2UI** = AI-to-UI — a protocol that lets the AI return structured component JSON instead of plain text. The front end renders it into real UI: charts, tables, alerts, dashboards — no manual HTML, all dynamic.

The real work happens _before_ the render. Context, data, and behavior are assembled dynamically per route and persona.

```mermaid
flowchart LR
    A["🗣️ User Query"] --> B["🔍 Analyze"]
    B --> C["📊 Enrich"]
    C --> D["🤖 Generate"]
    D --> E["🧩 A2UI Render"]

    DS["Data Sources"] -.-> C
    MC["Micro Contexts"] -.-> C
    RP["Route + Persona"] -.-> C
```

| Step            | What happens                                                                     |
| --------------- | -------------------------------------------------------------------------------- |
| **Analyze**     | Classify the query and route to the right data sources                           |
| **Enrich**      | Pull in data sources, inject micro context layers, apply route-specific behavior |
| **Generate**    | LLM builds the response with all that context baked in                           |
| **A2UI Render** | Structured UI streams to the front end — charts, tables, alerts, dashboards      |

> The magic isn't just the render — it's everything we feed _into_ it.

---

## Data Sources

```
data-sources/
├── Claims Insights API (databricks-api, 20+ endpoints)
│   ├── KPIs
│   │   ├── claims-metrics-by-date
│   │   └── claims-metrics-by-month
│   ├── Denials
│   │   ├── top-denial-reasons
│   │   ├── top-denial-reasons-by-claim-count
│   │   └── ...
│   ├── Adjustments + ePend
│   │   ├── monthly-adjustment-pct
│   │   ├── monthly-adjustment-count
│   │   └── ...
│   ├── Providers
│   │   ├── top5-health-systems-colonoscopy
│   │   ├── healthcare-facility-breakdown
│   │   └── ...
│   ├── Trends
│   │   ├── monthly-avg-paid-amount-and-time-to-pay
│   │   ├── monthly-avg-billed-and-paid-amount
│   │   └── ...
│   └── Drill-Down
│       ├── run-query
│       ├── describe-table
│       └── claims-by-claim-event
├── PXO Alerts (fixture data)
│   ├── /api/alerts
│   └── /api/alerts/{id}
└── Genie Spaces (Databricks NL-to-SQL)
    ├── Space 1 — Claims Analytics
    └── Space 2 — Exploratory fallback
```

The AI agent picks which branches to query per request — most questions hit 1–2 sources, not all.

---

## FAQ

- **Is this an MCP agent?** — No. MCP is a wire protocol (JSON-RPC, tool discovery, stdio transport). We don't need it — our front end and back end are purpose-built for each other.
- **Is this multi-agent?** — No. Single Python app, one orchestrator, one gateway. No agent-to-agent coordination.
- **What is it then?** — A multi-step AI pipeline — the most common production AI pattern today. Anthropic, LangChain, and most RAG systems use this shape: classify → retrieve → generate. Specialized LLM calls with full predictability.
- **What is A2UI** - A2UI (Agent-to-User Interface) is an open-source, declarative protocol created by Google that allows AI agents to generate rich, interactive user interfaces instead of just text.
