# Zero-Sub Business OS — Open-Core Lite (`zerosub-grist-crm-lite`)

> **A single-file SQLite CRM, Orders & Automated Monthly P&L architecture with engine-level column RBAC — built on open-source [Grist](https://github.com/gristlabs/grist-core) + Docker.**

[![Live Read-Only Demo](https://img.shields.io/badge/Live_Grist_Demo-Read--Only-10b981?style=flat-square)](https://docs.getgrist.com/ri8ngUbBDBB8/ZeroSubBusinessOSDemo)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Grist Image](https://img.shields.io/badge/Grist-1.7.22-0f172a?style=flat-square)](docker-compose.starter.yml)

**Live Read-Only Grist Demo:** https://docs.getgrist.com/ri8ngUbBDBB8/ZeroSubBusinessOSDemo  
*(No signup required — click through all 7 views, inspect live Python formulas, and verify the relational schema.)*

---

## What This Repo Gives You

Most 2–10 person teams end up paying `$150–$500/mo` for fragmented subscriptions (HubSpot/Pipedrive per-seat CRM + Notion + QuickBooks/Xero + Zapier) or sharing leaky Google Sheets where a sales rep can view unit costs, operating expenses, and export every client phone number.

This open-core repository gives you the complete, MIT-licensed engineering blueprint for **Zero-Sub Business OS**:

- **[`schema/tables_and_rbac.md`](schema/tables_and_rbac.md)** — Exact 6-table relational schema, 7 connected views, Python P&L & follow-up formula patterns (with `None` and double-counting guards), and the full 19-rule Owner vs. Editor (`Sales Manager`) RBAC matrix.
- **[`docker-compose.starter.yml`](docker-compose.starter.yml)** — Hardened self-hosted Grist stack pinned to `gristlabs/grist:1.7.22` (`no-new-privileges:true`, loopback `127.0.0.1:8484` binding, gVisor/Pyodide formula sandbox, persistent volume, and `/status` healthcheck).

---

## Architecture: 6 Relational Tables → 7 Connected Views

Everything lives inside one portable `.grist` (SQLite) file (`schemaVersion 46`, `user_version 9`).

```mermaid
flowchart LR
    C[1. Clients<br/>Phone & Email locked to Owner] -->|Client_Ref| D[2. Deals<br/>Pipeline + Is_Due_Today]
    C -->|Client_Ref| O[3. Orders<br/>Qty x Price/Cost -> Margin %]
    O -->|Order_Ref| R[4. Returns<br/>Approved_By_Owner lock]
    E[5. Expenses<br/>Owner-only -RUCD] --> MS[6. Monthly_Summary<br/>Revenue, COGS, Refunds, OpEx, Net Profit]
    O --> MS
    R --> MS
    D --> MS

    MS --> ED[View 1: Executive Dashboard<br/>KPIs + Today's Tasks + Recent Orders]
    D --> ED
    O --> ED
```

```text
+-----------------------------------------------------------------------------+
|                      SINGLE PORTABLE .GRIST (SQLite) FILE                   |
+-----------------------------------------------------------------------------+
|  [Clients] <---Client_Ref--- [Deals]  (Is_Due_Today = due <= TODAY())       |
|      ^                                                                      |
|      | Client_Ref                                                           |
|      +--------- [Orders]  (Revenue, Cost, Gross_Profit, Margin_Pct)         |
|                     ^                                                       |
|                     | Order_Ref                                             |
|                 [Returns] (Approved_By_Owner required for P&L deduction)    |
|                                                                             |
|  [Expenses] (Owner-only: -RUCD)                                             |
|      |                                                                      |
|      v                                                                      |
|  [Monthly_Summary] <--- Python rollups across Orders, Returns, Expenses,    |
|                         and open Deals (Revenue - COGS - Refunds - OpEx)    |
+-----------------------------------------------------------------------------+
|  7 Connected Views:                                                         |
|   1. Executive Dashboard (Monthly KPIs | Today's Tasks Filter | Recent Ords)|
|   2. Clients   3. Deals   4. Orders   5. Returns   6. Expenses   7. Monthly |
+-----------------------------------------------------------------------------+
```

### Engine-Level RBAC Boundary (Owner vs. Editor / Sales Manager)

Unlike Notion or Google Sheets, Grist enforces Access Rules in the document engine rather than hiding UI tabs:

| Resource | Owner (`user.Access == OWNER`) | Editor / Sales Manager (`user.Access == EDITOR`) |
| :--- | :--- | :--- |
| **`Deals` & `Today's Tasks`** | Full `+RUCDS` | View, create, edit (`+RUC-D`); **cannot delete** (`-D`) |
| **`Orders` (Commercial fields)** | Full `+RUCDS` | View, create, edit (`+RUC-D`); **cannot delete** (`-D`) |
| **`Orders` (`Unit_Cost_USD`, `Cost_USD`, `Gross_Profit_USD`, `Margin_Pct`)** | Read / Write | **Blocked (`-RU`)** + insert blocked via `newRec.Unit_Cost_USD` (`-C`) |
| **`Expenses.*`** | Full `+RUCDS` | **Completely hidden (`-RUCD`)** |
| **`Monthly_Summary` (`COGS_USD`, `Operating_Expenses_USD`, `Net_Profit_USD`, `Margin_Pct`)** | Read / Write | **Blocked (`-RU`)** + rows read-only (`-UCD`) |
| **`Clients` (`Phone`, `Email`, `Owner_Role`)** | Read / Write | `Phone`/`Email` **blocked (`-RU`)**; `Owner_Role` locked (`-U`); `newRec` `-C` guard |
| **`Returns` (`Approved_By_Owner`)** | Read / Write | **Cannot approve or self-approve (`-U` + `newRec` `-C`)** |
| **`*SPECIAL:FullCopies` & Schema (`*:*`)** | Allowed | **Full `.grist` download blocked (`-R`)**; schema edits blocked (`-S`) |

See [`schema/tables_and_rbac.md`](schema/tables_and_rbac.md) for all 19 rules in exact evaluation order.

---

## Why Grist Beats Notion, Airtable & Google Sheets for Small Teams

| Capability | Notion | Google Sheets | Airtable | **Grist (SQLite + Python)** |
| :--- | :--- | :--- | :--- | :--- |
| **Underlying engine** | Cloud blocks | Flat grid | Proprietary cloud | **Single portable SQLite `.grist` file** |
| **Multi-table P&L math** | Slow rollups at 500+ rows | Brittle `SUMIFS` ranges | Formula + rollup limits | **Native Python expressions (`Orders.all`)** |
| **Column-level RBAC** | No (page-level only) | No (view-only / sheet-level) | Paid Enterprise/Business tiers | **Built-in engine-level `_grist_ACLRules`** |
| **Block full export / schema bypass** | Partial | No | Paid plans | **`*SPECIAL:FullCopies -R` + `*:* -S`** |
| **Self-hosting / GDPR residency** | No | No | No | **1-container Docker (`gristlabs/grist`)** |
| **Team cost** | Per-seat SaaS | Free, but leaks margins | `$20–$45/user/mo` | **`$0/mo` (Free Cloud, Desktop, or Docker)** |

---

## Quickstart (`docker-compose.starter.yml`)

### Option A — Free Cloud or Desktop (No Docker Required)

1. Sign up free at [`getgrist.com`](https://www.getgrist.com) (free tier supports up to **5,000 rows per document** and **up to 10 team members on a free Grist team site**, plus 2 guests per document) or download **Grist Desktop**.
2. Create a new document and recreate the 6 tables, Python formulas, views, and 19 ACL rules documented in [`schema/tables_and_rbac.md`](schema/tables_and_rbac.md).

### Option B — Self-Host with Docker (`127.0.0.1:8484`)

1. Create a local `.env` file alongside `docker-compose.starter.yml`:

```bash
cat <<EOF > .env
GRIST_BIND_HOST=127.0.0.1
GRIST_PORT=8484
APP_HOME_URL=http://localhost:8484
GRIST_SESSION_SECRET=$(openssl rand -hex 32)
GRIST_DEFAULT_EMAIL=owner@yourcompany.example
GRIST_SANDBOX_FLAVOR=gvisor
TZ=America/New_York
EOF
chmod 600 .env
```

> *(If running on a VPS or container host without gVisor/ptrace support, switch `GRIST_SANDBOX_FLAVOR=pyodide`.)*

2. Start the container and verify the healthcheck:

```bash
docker compose -f docker-compose.starter.yml up -d
docker compose -f docker-compose.starter.yml ps
curl -fsS http://127.0.0.1:8484/status
```

3. Open `http://127.0.0.1:8484`.

### Transparent Security Note (`127.0.0.1:8484` + Auth Proxy)

Standalone `grist-core` using `GRIST_DEFAULT_EMAIL` has **no built-in password login screen**. `docker-compose.starter.yml` intentionally binds **`127.0.0.1:8484:8484`** (loopback only).

**Never bind `0.0.0.0` or expose port `8484` publicly while `GRIST_DEFAULT_EMAIL` is set**, or any visitor on the internet will be authenticated as the document Owner. For multi-user production deployments on a VPS:
1. Terminate TLS behind **Caddy** or **Traefik**.
2. Put **OIDC/SAML**, **Cloudflare Access**, **Authelia**, or **Authentik** forward-auth in front of Grist (and remove `GRIST_DEFAULT_EMAIL` once external authentication supplies user identity).
3. Update `APP_HOME_URL` to match your HTTPS domain.

---

## Build It Free (This Repo) vs. Zero-Sub Business OS

Everything needed to understand and build this CRM + P&L system yourself is documented openly in this repository under the MIT license. If you prefer skipping the ~30–50 hours of schema assembly, view layout wiring, formula edge-case debugging, and ACL verification, we also package tested `.grist` files and automation extras:

| Feature / Deliverable | **Build It Free (This Repo)** | **Standard (`$29` once)** | **Pro Pack (`$59` once)** | **Done-For-You (`$299` once)** |
| :--- | :---: | :---: | :---: | :---: |
| **License & Price** | MIT (`$0`) | Commercial (`$29` one-time) | Commercial (`$59` one-time) | Service + Pro (`$299` one-time) |
| **6-Table Schema, Formulas & 19 ACLs** | Full docs to build manually | **Pre-built `Demo` + `Blank` `.grist`** | **Pre-built `Demo` + `Blank` `.grist`** | **Customized to your business** |
| **7 Connected Views + `_grist_Filters`** | DIY setup in Grist UI | Included & pre-wired | Included & pre-wired | Tailored stages, currency & roles |
| **Docker Self-Hosting Config** | Starter compose (`docker-compose.starter.yml`) | Use starter compose | Production `docker-compose.yml` + `.env.example` | Deployed on your VPS (optional) |
| **Telegram Daily Digest Bot** | — | — | Included (`telegram_digest_bot.py`) | Configured & scheduled |
| **15 AI Sales & P&L Audit Prompts** | — | — | Included (`AI_Sales_Prompts.md`) | Included |
| **HubSpot / CSV Data Migration + Loom** | DIY | 15-min Quick-Start checklist | 15-min Quick-Start checklist | **Full cleanup, import & custom Loom (3–5 days)** |

- **Explore the Live Read-Only Demo:** https://docs.getgrist.com/ri8ngUbBDBB8/ZeroSubBusinessOSDemo
- **Get the Pre-Built `.grist` Templates & Pro Pack:** https://zerosub-os.netlify.app/?utm_source=github  
  *(Includes a 14-day unconditional money-back guarantee and 100% 30-day upgrade credit from Standard/Pro toward Done-For-You Setup.)*

---

## Author & License

- Built by **Theodor Moskot** · **Zero-Sub Business OS** · [@zero.sub.crm](https://www.instagram.com/zero.sub.crm/)
- Documentation & starter config in this repository are licensed under the [MIT License](LICENSE).
