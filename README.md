<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:2563eb&height=170&section=header&text=Brahim%20NAJI&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Software%20Engineer%20%C2%B7%20Fullstack%20%26%20AI%20%C2%B7%20Java%20%C2%B7%20TypeScript%20%C2%B7%20Python&descSize=17&descAlignY=58" width="100%" alt="Brahim NAJI" />

<a href="https://github.com/BrahimNJ">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3200&pause=900&color=2563EB&center=true&vCenter=true&width=640&lines=I+build+fullstack+apps+from+API+to+production;LLM+agents+%C2%B7+RAG+%C2%B7+MCP+%C2%B7+Claude+API;Java+21+%C2%B7+Spring+Boot+%C2%B7+Angular+%C2%B7+PostgreSQL;TypeScript+%C2%B7+React+%C2%B7+Node.js+%C2%B7+Cloud+Run;Tested%2C+secured%2C+continuously+deployed;AI-assisted+%E2%80%94+always+human-reviewed" alt="Typing intro" />
</a>

<p>
  <a href="https://linkedin.com/in/brahimnaji"><img src="https://img.shields.io/badge/LinkedIn-brahimnaji-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:brahim.naji.pro@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p>
  <a href="https://invoice-flow-seven-omega.vercel.app"><img src="https://img.shields.io/badge/Live-InvoiceFlow-16A34A?style=for-the-badge&logo=vercel&logoColor=white" alt="InvoiceFlow live demo" /></a>
  <a href="https://leadpilot-demo-865877702597.europe-west1.run.app"><img src="https://img.shields.io/badge/Live-LeadPilot-7C3AED?style=for-the-badge&logo=googlecloud&logoColor=white" alt="LeadPilot live demo" /></a>
  <a href="https://devpulse-865877702597.europe-west1.run.app"><img src="https://img.shields.io/badge/Live-DevPulse-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="DevPulse live demo" /></a>
</p>

<img src="https://img.shields.io/badge/Open%20to-Software%20%26%20AI%20Engineer%20roles-2563EB?style=flat-square" alt="Open to software and AI engineer roles" />
<img src="https://img.shields.io/badge/Based%20in-Paris%2C%20France-1e3a8a?style=flat-square" alt="Based in Paris, France" />

</div>

---

## 👋 About me

Software engineer with a **State Engineering Degree** (ENSET Mohammedia) and an **MSc in Software Engineering** (Université de Lorraine).
I build fullstack applications end to end, and I care about the parts that make software last: clear architecture, tests, security and a delivery pipeline you can trust.

```text
Architecture  →  Backend  →  Frontend  →  Security  →  CI/CD  →  Production
```

- **Nexen Tech**: designed a multi-vendor abstraction API; 4 vendors with different protocols, plugged in without touching the shared core
- **LeadPilot**: AI-powered CRM with a **RAG** memory, a **Claude agent** that cites its sources, an **MCP server** and **n8n** automations through signed webhooks, **394 tests**
- **InvoiceFlow**: e-invoicing app for French SMEs, live in production, **680+ automated tests** and **~98 % coverage**
- **DevPulse**: GitHub repository analytics, live on **Google Cloud Run**, infrastructure as code with **Terraform**
- Comfortable with **Keycloak, OAuth2/OIDC, JWT refresh-token rotation, Vault**
- I use **Claude Code** as a coding agent, and I only ship code I can explain

---

## Featured projects

<table>
<tr>
<td colspan="2" valign="top">

### [LeadPilot](https://github.com/BrahimNJ/LeadPilot)

An AI-powered CRM for B2B sales teams: it keeps contacts, deals and their history, and puts an LLM to work on them.

- **RAG + agent**: ask the CRM a question in plain language; a Claude agent searches it with read-only tools and answers with a citation for every claim
- **Hybrid search**: BM25 over every note, email and deal, fused with embeddings (reciprocal rank fusion), plus similar won and lost deals for an open one
- **MCP server**: the CRM as typed, read-only tools, resources and prompts for Claude Desktop, Claude Code or Cursor, locally (stdio) or remotely behind API keys
- **Automation**: signed webhooks through an outbox, retries, SSRF protection, and ready-to-import **n8n** workflows (Slack alerts, weekly brief, lead intake)
- **LLM engineering**: structured outputs, prompt injection defence, an offline fallback, and evals for the lead score and the retrieval
- **Quality**: 394 tests · 97 % coverage · 7 ADRs · CI on PostgreSQL · deployed on Cloud Run
- **Next**: an agent that proposes actions a salesperson approves, agent evals and observability

`Python` `FastAPI` `Claude API` `MCP` `RAG` `n8n` `PostgreSQL` `Docker` `Cloud Run`

[**▶ Live demo**](https://leadpilot-demo-865877702597.europe-west1.run.app) · [Source](https://github.com/BrahimNJ/LeadPilot)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [InvoiceFlow](https://github.com/BrahimNJ/InvoiceFlow)

Invoicing for the French e-invoicing reform (2026-2027).

- **Live**: accounts, customers, products with French VAT rates, and **invoices**: drafts, VAT per rate, gap-free numbering, readiness checks, issue, cancel, overdue tracking, and **payments**: instalments, balance due, paid status, safe under concurrent requests
- **Security**: 15-min JWT, rotating refresh tokens with reuse detection (RFC 9700), per-IP rate limiting, threat model
- **Roles**: admin back-office with least privilege (accounts and counts, never business data), suspension, append-only audit log, last-admin guard under a row lock
- **Quality**: 368 backend + 286 frontend + 27 end-to-end tests · 98.1 % / 96.7 % line coverage · 0 WCAG 2.1 AA violations · Lighthouse accessibility 100
- **Architecture**: modular monolith with boundaries enforced by Spring Modulith, OpenAPI reference
- **Delivery**: every green merge deployed **and verified in production**
- **Next**: AI assistant → PDF / Factur-X

`Java 21` `Spring Boot 4` `Angular 21` `PostgreSQL 17` `Playwright` `Docker` `GitHub Actions`

[**▶ Live demo**](https://invoice-flow-seven-omega.vercel.app) · [Source](https://github.com/BrahimNJ/InvoiceFlow)

</td>
<td width="50%" valign="top">

### [DevPulse](https://github.com/BrahimNJ/DevPulse)

Type any public GitHub repository and see how healthy it is and how fast it ships.

- **Branches**: stale work, protections (rules _and_ rulesets), divergence from the default branch
- **Delivery**: DORA-style metrics over 90 days: lead time, review time, throughput, releases, revert rate
- **Activity**: a year of commits, contributor flow, concentration and project rhythm
- **Architecture**: React app, HTTP API **and** CLI on one I/O-free domain · 188 tests · 13 ADRs
- **Delivery**: Cloud Run + Terraform, per-visitor quota, automated releases (v0.11), French and English

`TypeScript` `Node.js 24` `React 19` `Vite` `GraphQL` `GCP` `Terraform`

[**▶ Live demo**](https://devpulse-865877702597.europe-west1.run.app) · [Source](https://github.com/BrahimNJ/DevPulse)

</td>
</tr>
</table>

---

## Tech stack

**Backend**
<br/>
<img src="https://skillicons.dev/icons?i=java,spring,nodejs,nestjs&perline=8" alt="Java, Spring, Node.js, NestJS" />
<img src="https://img.shields.io/badge/Quarkus-4695EB?style=for-the-badge&logo=quarkus&logoColor=white" height="44" alt="Quarkus" />

**AI & LLM**
<br/>
<img src="https://skillicons.dev/icons?i=python,fastapi&perline=8" alt="Python, FastAPI" />
<img src="https://img.shields.io/badge/Claude%20API-D97757?style=for-the-badge&logo=anthropic&logoColor=white" height="44" alt="Claude API" />
<img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" height="44" alt="Model Context Protocol" />
<img src="https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge" height="44" alt="RAG" />
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" height="44" alt="n8n" />

**Frontend**
<br/>
<img src="https://skillicons.dev/icons?i=angular,react,ts,js,vite&perline=8" alt="Angular, React, TypeScript, JavaScript, Vite" />

**Data**
<br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,graphql&perline=8" alt="PostgreSQL, MySQL, MongoDB, GraphQL" />

**DevOps & Cloud**
<br/>
<img src="https://skillicons.dev/icons?i=docker,kubernetes,terraform,githubactions,jenkins,gitlab,gcp,linux&perline=8" alt="Docker, Kubernetes, Terraform, GitHub Actions, Jenkins, GitLab, GCP, Linux" />

**Security**
<br/>
<img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white" alt="Keycloak" />
<img src="https://img.shields.io/badge/Vault-FFEC6E?style=for-the-badge&logo=vault&logoColor=black" alt="Vault" />
<img src="https://img.shields.io/badge/OAuth2%20%2F%20OIDC-2563EB?style=for-the-badge&logo=openid&logoColor=white" alt="OAuth2 / OIDC" />
<img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />

**Testing**
<br/>
<img src="https://img.shields.io/badge/JUnit%205-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit 5" />
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright" />

---

## How I build software

AI speeds up the typing. Engineering decides what gets shipped.

```mermaid
flowchart LR
    A[Issue] --> B[Design & ADR]
    B --> C[AI-assisted implementation]
    C --> D{Human review}
    D -- changes needed --> C
    D -- approved --> E[Tests & CI]
    E --> F[Security checks]
    F --> G[Release & deploy]
    G --> H[Verify in production]
    H -. feedback .-> A
```

- **Decisions on record**: every technical choice is an ADR with the alternatives rejected and why
- **Small steps**: one issue per change, atomic Conventional Commits, one pull request
- **Independent review**: a read-only reviewer agent checks every non-trivial diff before a human reviews the pull request
- **Guardrails**: the agent never merges, never pushes to `main`, never touches secrets or cloud resources
- **Proof over promises**: coverage floors, accessibility and performance budgets fail the build when they regress

---

## Right now

- LeadPilot: **MCP server** shipped (v0.8 in progress); next, an **agent that proposes actions** a salesperson approves, then **agent evals** and **observability**
- InvoiceFlow: **payments** and **role-based access** done; now building the **AI assistant**: a sentence in, a draft invoice out (structured output validated by business rules, tests, human confirmation)
- Next on InvoiceFlow: **PDF** and **Factur-X** export
- Growing **DevPulse** after branches, delivery and activity: each new analysis is specified as an issue before it is built
- Looking for a **software engineer / fullstack / AI engineer** role in France

---

<div align="center">

**Let's talk**: [LinkedIn](https://linkedin.com/in/brahimnaji) · [brahim.naji.pro@gmail.com](mailto:brahim.naji.pro@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:1e3a8a&height=90&section=footer" width="100%" alt="" />

</div>
