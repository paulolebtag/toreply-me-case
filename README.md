# toreply.me — running a small business through AI agents on WhatsApp

**Role:** founder; product, strategy, design, prototypes and every decision are mine. The code was written by AI coding agents (Claude Code) that I directed.
**Period:** March 2026 – present
**Status:** multi-tenant SaaS in production with real customers · public site: [toreply.me](https://toreply.me)

> toreply.me connects a small business's day-to-day management to AI agents on WhatsApp. Customers order and get answers in the chat. The owner runs a lightweight ERP (orders, delivery, inventory, production, finance) and asks a chat about the business, which answers with dashboards and charts instead of a wall of text.

| | |
|---|---|
| **620** commits on the main app branch (Mar 5 → Dec 18, 2026) | **299** merged pull requests in the app, plus **26** in the AI assistant service |
| **89** page routes in the Next.js app, across 10 categories and ~40 functional areas | **307** active backend flows and **3,824** nodes (Oct 30, 2026) |
| **15** AI models measured on **242** business-owner messages | **98.8%** useful answers at **US$ 0.12** per thousand messages |

---

## The problem

- Small businesses (mostly food: restaurants, bakeries, small producers) run on WhatsApp. Orders, questions and payment receipts arrive there as fast, broken-up messages, voice notes and photos.
- Each business uses a different management system, or none. A product that needs custom code for every customer doesn't scale.
- Owners want to ask about their own numbers ("what was today's average ticket?") without opening reports.
- An AI that answers customers alone, all the time, is a risk. A person has to be able to step in.
- In a multi-tenant system, a free-form question to the database must never leak another company's data.

## What I built

- **AI agents on WhatsApp.** The agent engine is configured, not coded: each agent is a chain of steps (SQL before, script, external API, script after, SQL after), and a language model picks which agent handles each message. A new customer or a new ERP comes in without writing a new flow. Rapid-fire messages are grouped before the model is called, so the agent doesn't answer twice. Voice notes are transcribed.
- **Human handoff.** An inbox for WhatsApp and the site widget, with an AI/Human toggle (a manual reply pauses the AI), automatic handoff with a badge, sound and notification, and a Kanban board of conversations per attendant.
- **A lightweight ERP for small businesses.** Orders and order builder, catalog with AI import, kitchen display, point of sale, delivery, inventory, production (recipes, production orders, steps), shopping lists, payables and receivables. Payables accept a photo, voice note, PDF, XML or a crumpled paper slip: the AI drafts the entry and the user approves it.
- **A chat that answers with dashboards.** The owner asks in plain language and the answer comes back as indicators, line, bar and pie charts, or tables. Answers can be pinned to a personal dashboard with a date filter. My original idea: the AI produces a dashboard definition that doesn't depend on dates, and the front end's filter sets the period. Tenant isolation is enforced by a SQL syntax-tree guard that fails closed.
- **Campaigns and CRM.** Lead bases, CRM Kanban, campaigns by WhatsApp, email and tracked link with a daily goal and a send window, AI cost per campaign and opt-out. After an early lesson, opt-in became a product principle: no cold messaging.
- **Platform.** Tenant console, parent/child hierarchy with white-label themes, prepaid AI credits and subscriptions through MercadoPago, fine-grained permissions, embeddable widgets with single sign-on, and national service-invoice (NFS-e) issuing.

## Evaluating the models

I chose the models by measurement, not by price. The test bench had a **US$ 5 budget cap** and stopped itself at US$ 4.50. Claude Code generated the test material and the answer key, and judged the answers blind; the system under test called only the candidate models.

- **242 messages written as small-business owners write them**, in 9 groups: in a hurry, transcribed audio, typos, two requests in one, depends on the previous message, out of scope, attack attempts, regional slang and clean sentences. Every message was also run with typos and without accents, to measure **stability**.
- **42 synthetic Brazilian documents** (invoices, receipts, payment slips), photographed at 3 quality levels.
- **15 models, 5,528 calls, US$ 0.80 spent in total.** 31 of the corrections were to the answer key itself.

**Result:** a ladder of a fast classifier (Jev) that solves **86%** of messages alone in 0.2 s, with DeepSeek-V4-Flash behind it:

| What was measured | Result |
|---|---|
| Useful answers (understanding the request) | **98.8%** |
| Average response time | **0.44 s** |
| Cost | **US$ 0.12 per thousand messages** |
| Reading critical fields from document photos (Qwen3.6-35B) | **91%**, with **0 invented values** |
| PDFs with text | **94%**, and **100%** on the 18 PDFs that fell back to vision |

The answers are checked by code where possible (tax ID check digit, sum of the items, payment slip line).

**The security lesson:** the best model caught 95% of the attacks. That isn't enough for a gate, so **the company always comes from the login, never from the model.** Known limit: the documents were synthetic, and a round with real documents is still to be done.

## How it was built

- **I direct, agents implement.** I own the product, the design and the decisions; Claude Code writes the code, the plans and the benchmarks. The rule in the repository: nothing becomes code until I approve the proposal and, for screens, the prototype.
- **Prototype first, with real customers.** HTML prototypes are built on top of the real screens. A whole-system prototype with sample data and a company selector shows each task applied before it is built. Several merged PRs are titled "port of the prototype".
- **Real use as acceptance tests.** A business owner's observations about one real order became twelve tasks, each one checked against the database. A real WhatsApp conversation (voice notes, broken messages, the payer not being the recipient, a Pix receipt) became the acceptance script for the full order flow.
- **Saying no to my own roadmap.** In September 2026, after mapping ~40 functional areas and four market studies, I repositioned the product: out of the restaurant ERP/point-of-sale fight (hardware, mature incumbents) and into "the agent that acts on the customer's own system", with a light ERP that exports to theirs.
- **Reliability over speed.** In December 2026, with the backend measured (307 active flows, ~33,500 lines of JS and SQL inside them), I decided to move it to C# route by route, with an instant fallback, for fewer silent failures and tenant isolation in one place. The requirements for that rewrite were written first: 37 documents covering the active flows.

## Evidence from the private repositories

All of the code is private. These numbers come from the GitHub API (read-only) on 2026-12-19. Every commit and pull request in these repositories is from my account.

| Repository (private) | What it is | Evidence |
|---|---|---|
| `AgenciaIAVPS/toreply-me` | The main app: Next.js front end, migrations, realtime service, docs | 620 commits on `main` (2026-03-05 → 2026-12-18), 305 PRs (299 merged), 89 page routes, 44 branches · TypeScript, PL/pgSQL |
| `AgenciaIAVPS/insights-service` | The AI assistant: tool-use loop, tenant isolation, dashboard blocks, document and voice input | 40 commits (2026-07-04 → 2026-12-08), 28 PRs (26 merged) · TypeScript |
| `AgenciaIAVPS/fiscal-worker` | .NET 8 worker that issues national service invoices (NFS-e) and product invoices (NF-e) from a queue | 55 commits (2026-08-12 → 2026-12-14), 4 merged PRs · C# |
| `AgenciaIAVPS/wa-gateway` | Own WhatsApp gateway, compatible with the Evolution API | 64 commits (2026-12-08 → 2026-12-15) · Go |
| `AgenciaIAVPS/campaign-scheduler` | Schedules campaigns and triggers the backend flows | 12 commits (2026-04-26 → 2026-12-03) · Go |
| `AgenciaIAVPS/unarag-device` | Bridge between the cloud and a Windows console installed at the customer, to query local databases | 9 commits (2026-03-30 → 2026-12-03) · Go |
| `AgenciaIAVPS/impressao-broker` | Print broker for order printers, plus the Windows station program | 3 commits (2026-12-03) · Go |
| `AgenciaIAVPS/whatsapp-media-decryptor` | Decrypts WhatsApp media for speech-to-text | 2 commits (2026-06) · JavaScript |
| `AgenciaIAVPS/unarag` | Versioned history of the backend flows (first generation) | 6,162 commits (2026-01-07 → 2026-05-20), almost all automated flow syncs |
| `AgenciaIAVPS/backup-toreplyme` | Automatic PostgreSQL backups | 23 commits (2026-04-11 → 2026-05-03) |
| `AgenciaIAVPS/toreply-infra` | Infrastructure documentation (no secrets) | 1 commit (2026-12-15) |
| `AgenciaIAVPS/osrm` | Street routing for distance-based delivery fees | 1 commit (2026-12-03) |

**A sample of merged pull requests** (translated from Portuguese):

1. Agent → conversational dashboard (port of the prototype) — `toreply-me` #148
2. AI assistant: rich blocks such as KPI cards and charts inside the answer — `insights-service` #11
3. ERP agent (beta): conversation screen with a task list and confirmation by sentence — `toreply-me` #138
4. Agent: a classifier (Jev/TypeSafe) refines the route of each attached document — `insights-service` #18
5. Agent: voice input (speech-to-text with Whisper) — `insights-service` #9
6. Preparation epic (phases 1–8): kanban, typed statuses, inventory, production, delivery and MRP — `toreply-me` #185
7. Production: the order is born from the recipe and shows a diagram with the status of each step — `toreply-me` #98
8. Production: costs, margin and profit month by month — `toreply-me` #86
9. Agents v2: business-sales agent type (materials + human salesperson) — `toreply-me` #123
10. Replace the browser's native confirm() with an accessible dialog across the whole app — `toreply-me` #8
11. Service invoices: retry with backoff, reconciliation with the city, and a final outcome reported — `fiscal-worker` #4

## Screenshots from the private repositories

Taken from GitHub while signed in. Customer names and prices are masked (▇▇▇).

**Contributions of my account in the last year (toreply.me and my other private repositories)**

![Contributions of my account in the last year (toreply.me and my other private repositories)](images/contributions-2026.png)

**299 merged pull requests in the main app (customer names masked)**

![299 merged pull requests in the main app (customer names masked)](images/pull-requests.png)

## Stack

Next.js 16 · React 19 · TypeScript · Radix · Recharts · Zod · n8n · PostgreSQL · Supabase · WebSocket/SSE · Go · C#/.NET 8 · Node.js · Python · Docker · Cloudflare R2 · Evolution API (WhatsApp) · MercadoPago · DeepInfra · Claude · Jev (TypeSafe) · DeepSeek · Qwen · Whisper · Claude Code

---

Code is private; this repository documents the product and my work on it. — Paulo Lebtag · [paulo.lebtag.com](https://paulo.lebtag.com) · [linkedin.com/in/paulolebtag](https://linkedin.com/in/paulolebtag)
