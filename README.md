<p align="center">
  <img src="docs/README_banner.png" width="100%" alt="AI-Guardian" />
</p>
<h1 align="center">AI-Guardian</h1>
<h3 align="center">AI-Native Security Operations Platform</h3>
<p align="center">
  <em>智能驱动 · 证据闭环 · 协同处置 · 经验沉淀</em>
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-Agent-FF6F00?style=flat-square" />
  <img src="https://img.shields.io/badge/License-Apache%202.0-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

Agent-Driven Security Operations & Collaboration Platform — an intelligent hub that unifies alert triage, asset correlation, collaborative incident response, and automated reporting under a single AI-powered roof.

---

## Why AI-Guardian

Security teams today face a familiar set of challenges that slow down every response:

| Pain Point | What It Means |
|:---|:---|
| **Scattered context** | Analysts juggle SIEM, asset DB, threat intel feeds, and chat groups — switching between 5+ windows just to understand one alert |
| **Manual busywork** | Confirming a high-severity finding means copy-pasting the same info into Word reports, Excel tracking sheets, and WeChat groups |
| **Report fatigue** | Daily/weekly summary reports are assembled by hand; every reporting cycle triggers a scramble to gather stats |
| **AI that needs babysitting** | Generic AI chat tools require crafting prompts on the fly and manually feeding context — they don't understand the SOC workflow |
| **Blocklist anxiety** | Blocking an IP might break production; not blocking might let an attack through. The blacklist is a static wall of text |
| **Tool silos** | WAF, NDR, IPS, and situational awareness platforms each have their own consoles — there's no unified command center |
| **Tribal knowledge** | When senior analysts leave, their judgment patterns and experience walk out the door with them |

**AI-Guardian** was built to solve these problems. It doesn't replace your existing security stack — it connects the dots, automates the repetitive parts, and captures institutional knowledge so your team can focus on what matters.

---

## What is AI-Guardian

**AI-Guardian** is a next-generation security operations platform powered by a built-in AI Agent. It's not just another alert management tool — it's a **security intelligence hub** that orchestrates the entire incident lifecycle, from log ingestion to threat assessment to collaborative closure.

**Core philosophy:** Let AI handle 80% of repetitive analysis work so security professionals can focus on high-stakes decisions.

### How It's Different

| Dimension | Traditional SIEM/SOC | AI-Guardian |
|:---|:---|:---|
| Alert Analysis | Manual review, analyst-dependent efficiency | AI Agent auto-triaging with evidence-grounded conclusions |
| Log Parsing | Vendor-specific plugins, hard to extend | Visual regex rules engine, adapts to any format |
| Knowledge Retention | Lives in people's heads, lost on turnover | STE experience library — closed alerts auto-convert to reusable knowledge |
| Incident Workflow | Verbal coordination, no visibility | Four-stage workflow + role-based access + push notifications |
| Reporting | Hand-crafted reports, time-consuming | Template engine generates Markdown / Excel / CSV in one click |

---

## Quick Start

```bash
git clone https://github.com/HankLEE-1/AI-Guardian.git
cd AI-Guardian
cp .env.example .env
docker compose up -d --build
```

| Service | URL |
|:---|:---|
| Web Console | `http://localhost:8080` |
| API Docs | `http://localhost:8000/docs` |
| Health Check | `http://localhost:8000/healthz` |

Default admin: `admin / admin123`

> ⚠️ For production, change `JWT_SECRET`, `INITIAL_ADMIN_PASSWORD`, and API keys in `.env`.

---

## Architecture

```
                          ┌─────────────────────┐
                          │   AI-Guardian Web    │
                          │  React + Ant Design  │
                          └──────────┬──────────┘
                                     │ REST API
                          ┌──────────┴──────────┐
                          │  AI-Guardian Backend  │
                          │    FastAPI + ORM      │
                          │                       │
                          │  ┌─────────────────┐  │
                          │  │   AI Agent 引擎  │  │
                          │  │  LangGraph 驱动  │  │
                          │  └─────────────────┘  │
                          │  ┌────┐ ┌────┐ ┌────┐ │
                          │  │告警│ │资产│ │情报│ │
                          │  └────┘ └────┘ └────┘ │
                          │  ┌────┐ ┌────┐ ┌────┐ │
                          │  │规则│ │模板│ │报告│ │
                          │  └────┘ └────┘ └────┘ │
                          └──────────┬──────────┘
                        ┌────────────┴────────────┐
                   ┌────┴────┐              ┌─────┴─────┐
                   │PostgreSQL│              │   Redis   │
                   └─────────┘              └───────────┘
```

---

## Core Capabilities

### 🧠 AI Agent Engine

The platform's brain — a LangGraph-powered agent that autonomously drives the analysis pipeline:

- **Task-aware planning**: Upon receiving an alert, the Agent automatically constructs an investigation plan based on alert type, severity, and available context
- **Multi-source evidence retrieval**: Pulls asset registry data, threat intelligence lookups, and historical similar alerts in parallel
- **Self-correcting reasoning**: Runs structured reflection on its own conclusions — when contradictions are found, it automatically schedules follow-up queries
- **Experience-driven learning**: Every closed alert is distilled into a structured STE (Security Threat Experience) record, which the Agent retrieves and weighs when handling similar future events
- **Model-agnostic**: Supports OpenAI, DeepSeek, Qwen, GLM, SiliconFlow, Ollama, and any OpenAI-compatible endpoint

### 📊 Alert Lifecycle Management

- **Universal log parsing**: Raw logs → regex extraction → structured fields → asset enrichment → threat intel augmentation
- **Deduplication**: Each alert carries a unique `alert_hash` for precise tracking across time windows
- **Four-stage workflow**: Monitor → Analyst → Disposer → Closure, with claim/release/force-unlock mechanisms
- **Real-time collaboration**: In-app notifications for status changes, assignments, and escalations

### 🔗 Asset & Threat Intelligence

- **Asset registry**: Individual IPs + CIDR ranges, bulk import from Excel, auto-correlation with alert source/destination addresses
- **Threat intelligence**: Integrated feeds for real-time IP/domain reputation checks
- **IP lists**: Whitelist/blacklist management with CIDR matching, batch import/export, sub-millisecond lookup

### 📝 Reporting & Export

- **Template engine**: Drag-and-drop field builder for message / Excel / CSV templates
- **Report center**: One-click generation from operational data and alert summaries
- **Webhook integration**: Auto-push alert arrivals and status changes to WeCom, DingTalk, or Feishu

### 🔧 Rules & Templates

- **Regex rule engine**: Visual testing interface, device-level rule adaptation, auto-generated rules from sample logs
- **Template catalogs**: Pre-built message templates for incident notifications, Excel row templates for tracking sheets, CSV templates for data exchange

---

## Core Scenario Flows / 核心场景流程

### 1️⃣ AI Agent Execution Chain / AI Agent 执行链路

The AI Agent orchestrates the entire alert triage and analysis pipeline — from receiving raw alerts, planning investigation steps, retrieving evidence, to generating structured conclusions. This is the brain of AI-Guardian.

<img width="1672" alt="AI Agent Architecture" src="https://github.com/user-attachments/assets/80fb66ac-429e-4fe8-8ebf-b50d977ba9fd" />

### 2️⃣ Alert Closure & Group Collaboration / 告警闭环与分组协作机制

Multi-role collaboration workflow: monitor → analyst → disposer → closure. Each alert follows a clear lifecycle with claim/release/transfer mechanisms, ensuring every incident is handled by the right person. The entire process is auditable and traceable.

![](https://cdn.nlark.com/yuque/0/2026/png/28328372/1779764135445-c1674106-9e43-4d6c-bf4c-debd1a56694e.png)

### 3️⃣ Log-to-Alert Data Pipeline / 日志到告警的完整数据链路

From raw log ingestion → regex parsing → structured fields → asset enrichment → threat intelligence lookup → alert creation, the entire pipeline is automated and auditable. Every transformation step is tracked for full traceability.

![](https://cdn.nlark.com/yuque/0/2026/png/28328372/1779761999718-bb47057c-9f3d-4d43-b355-fd20f4c4c398.png)

---

## Use Cases

| Scenario | How AI-Guardian Helps |
|:---|:---|
| **Red/Blue team exercises** | Rapidly ingest, triage, and distribute alerts across team members in real time |
| **SOC daily operations** | Unify alerts from WAF, NDR, IPS, and situational awareness platforms into a single workbench |
| **Asset-aware incident response** | Automatically correlate every alert with asset ownership, criticality, region, and business impact |
| **Knowledge-driven SOC** | Build a growing repository of analyst experience that AI retrieves and applies to new incidents |
| **Compliance & reporting** | Standardize alert output to group chat bots, regulatory reports, CSV exports, and Excel tracking sheets |

---

## Modules

The platform is organized into 12 functional modules, each designed for a specific security operations role:

| Module | What It Does |
|:---|:---|
| **Dashboard** | Real-time alert volume, status distribution, average handling time, recent incidents, and operational metrics |
| **Log Parser** | Paste raw alert logs → one-click parse → auto-extract fields → match assets → check IP lists → save as an incident ticket |
| **Alert Workbench** | Hash-based search, claim/release mechanism, status transitions, AI-assisted analysis, threat intelligence lookup, manual/auto-refresh (30s/1m/3m/5m), server-side pagination for high-volume environments, CSV export |
| **AI Center** | Prompt management, multi-turn AI conversation with context, execution trace viewer, evidence package inspection, STE experience library, experience auto-extraction from closed alerts, AI-generated message templates |
| **Asset Center** | Individual IP and CIDR assets, Excel import/export, asset fingerprinting, owner and region management, auto-correlation with alert IPs |
| **Message Center** | Workflow-driven notifications, unread alerts, quick hash-based jump to the source alert |
| **Report Center** | Create, edit, copy, export (Markdown), and delete reports; one-click generation from templates and operational data |
| **Rule Center** | Meta-rules, custom regex rules, regex testing sandbox, device-level rule adaptation, rule generator from sample logs |
| **Template Center** | Message, Excel, and CSV templates with drag-and-drop field composition |
| **IP Lists** | Whitelist/blacklist with CIDR and IP range support, table-based CRUD, batch import, list export |
| **Settings** | AI model gateway configuration, threat intelligence integration, message notification setup (global vs. personal), connectivity test, model list fetch |
| **Admin Panel** | User management, projects, devices, NTP time sync, audit logs, background task monitoring, import history |

---

## Roles & Permissions

| Role | Scope | Key Permissions |
|:---|:---|:---|
| `admin` | System | Full access: user management, force unlock, delete, global configuration |
| `monitor` | Monitoring | Sync alerts, parse logs, view import history |
| `analyst` | Analysis | Claim alerts, run AI analysis, query threat intelligence, escalate to disposer or close as false positive |
| `disposer` | Disposal | Claim disposal tasks, block IPs, return to analyst for re-evaluation, confirm closure |
| `viewer` | Read-only | View all platform data, no write operations |

---

## Tech Stack

| Layer | Technology |
|:---|:---|
| Backend | FastAPI + SQLAlchemy + Pydantic + Alembic |
| Frontend | React 18 + TypeScript + Ant Design + Vite |
| Database | PostgreSQL 16 (Docker) / SQLite (local dev) |
| Cache | Redis 7 |
| AI Engine | LangGraph + OpenAI-Compatible API |
| Excel | openpyxl |
| Integration | Threat intelligence feeds, Webhook (WeCom / DingTalk / Feishu) |
| Deploy | Docker Compose + Nginx reverse proxy |

---

## Demo Data

Auto-initialized on first startup when `ENABLE_DEMO_DATA=true` (set in `.env`):

- **Users**: `demo_analyst / demo123456`, `demo_viewer / demo123456`
- **Projects**: Red Team Exercise, Daily SOC Operations
- **Devices**: WAF, NDR, Situational Awareness Platform
- **Assets**: Portal, Trading API, DB, Endpoints, WebLogic servers, CIDR ranges, auto-correlated with alert IPs
- **Rules**: Generic five-tuple + device-specific parsers
- **Templates**: Investigation report, Excel row, CSV export
- **Alerts**: Pre-loaded sample alerts for verifying asset matching, AI analysis, hash search, dedup, dashboard, and export features

> Public IPs in demo data use RFC 5737 documentation addresses.

---

## Changelog

### v2.1.4
- **System time management**: New "Time Sync" page in Admin Panel — configurable application timezone and NTP server list; business timestamps, daily stats, message read status, alert claims, and report generation follow the configured timezone
- **Alert workbench refresh**: Added manual refresh button + auto-refresh toggle (30s/1m/3m/5m); switched to server-side pagination for high-volume environments
- **IP list table view**: Migrated from text-area to per-record management — add, edit, delete, batch delete, filter, export, and batch import; CIDR/ranges preserved as rule entries
- **Message notification enhancement**: Platform-specific webhook configuration (DingTalk, WeCom, Feishu) with separate URL, secret, and @member settings per platform
- **Deployment compatibility**: Added `scripts/compose-up.sh` with automatic Docker Compose v1/v2 detection

### v2.1.3
- **Device rule/template export package**: New export/import feature for rule and template bundles per device — JSON format containing device info, parsing rules, and templates

### v2.1.2
- **Security incident tracking CSV**: Built-in export template with fields for alert ID, event ID, device, source/dest IP, analysis result, block location, and disposal notes
- **Device type classification**: Devices can now be tagged as "monitoring" or "blocking" devices; blocking disposal selects the specific blocking device
- **Demo data toggle**: `ENABLE_DEMO_DATA` defaults to `false` for clean production deployments

### v2.1.1
- **Unified configuration**: `.env` is the single source of truth — all passwords/secrets in `docker-compose.yml` reference `${VAR}`; `POSTGRES_PASSWORD` and `DEMO_USER_PASSWORD` as independent variables
- **Docker compatibility**: Fixed `VITE_API_BASE_URL` injection issue; `docker-compose.yml` now compatible with both Compose v1 and v2
- **Security hardening**: Startup validation module detects default JWT_SECRET and INITIAL_ADMIN_PASSWORD; logs `=== SECURITY WARNING ===` for insecure defaults
- **Health check enhancement**: `/healthz` and `/readyz` endpoints now perform actual database connectivity checks (`SELECT 1`)
- **Startup reliability**: Backend container waits for PostgreSQL readiness (up to 60s) before starting
- **Frontend error feedback**: Admin panel CRUD operations display backend error messages via `message.error()`

### v2.1
- **Report center**: Create, edit, copy, export (Markdown), and delete reports; one-click generation from log parser and dashboard
- **Permission fix**: Patched viewer role bypass vulnerability for write endpoints

### v2.0.1
- **Agent pipeline refactor**: Task modeling, evidence coverage check, structured reflection, targeted follow-up queries
- **Settings upgrade**: AI connectivity test, model list fetch, personal vs. global config isolation, encrypted secret storage
- **Rule engine**: `match_all` support for multi-hit extraction in parsing rules

---

## License

[Apache License 2.0](./LICENSE)

---

<p align="center">
  <b>AI-Guardian</b> — From Reactive Alert Triage to Proactive Threat Intelligence<br/>
  <sub>Built with ❤️ by <a href="https://github.com/HankLEE-1">HankLee</a></sub>
</p>