# MAOSA Legal Portal

> Case study — internal web portal for the Legal department of **MAOSA** (Manuel Arroyo Ortega y Sucesores, S.A. de C.V.), a Pemex associated fuel distributor based in Morelia, Michoacán, Mexico.
> Source code is private and owned by the company; this repository documents the problem, architecture, decisions and results.

🇲🇽 [Leer en español](README.es.md)

**My role:** Web Development & Digitalization, Commercial Area — designer and developer of the module end to end (data model, REST API, frontend, integrations, migrations and releases).  
**Period:** September 2026 – present · **Status:** in production — used daily by Legal and Finance, and weekly by gas station managers.

---

## The problem

The Legal department tracked lawsuits, contracts, daily activities and the accounts receivable of the company's gas stations in separate Excel files. Information was duplicated, there was no change history, managers could not see their own data, and monthly reports were assembled by hand.

## The solution

A module inside MAOSA's internal platform that centralizes Legal's work in one place, with permissions per user role:

| Area | What it does |
|---|---|
| **Command center dashboard** | KPIs by period (month, year, custom range), activity chart, alerts and workload per lawyer |
| **Monthly report** | Monthly cut-off with month-over-month comparison and yearly trend, computed on the fly (no snapshots to maintain) |
| **Lawsuits, Activities, Contracts** | Full CRUD with filters, soft deletes and automatic audit history |
| **Intelisis CRM integration** | Read-only view of the Intelisis CRM's sales opportunities and pending Legal actions, refreshed on demand; flags opportunities "ready for Legal" |
| **Station receivables** | Each gas station manager sees and updates only their own portfolio; Legal and Finance see all stations. Upload of statements (Excel/PDF), template download, credit vs. cash accounts, payment promises and follow-up |
| **GasLight sync** | Balances and debts imported from GasLight (the stations' back-office system), with a reconciliation indicator and before/after comparison between cut-offs |
| **Notices to stations** | Legal sends notes/notices/instructions to one or many stations; managers acknowledge and reply; Legal is alerted on replies |
| **Activity log (Bitácora)** | Access, screens visited and exports of interns, assistants and managers |
| **Contract generator** | Builds contract documents from templates |
| **Regulatory registry (Padrón)** | Supply contracts under the company's commercialization permit (suppliers, customers and destinations) |
| **Alerts bell** | New records, status changes, comments and upcoming/overdue dates |

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|session cookie| S[Platform Shell<br/>BFF / reverse proxy<br/>Auth0 login]
    S -->|/legal| W[legal-web<br/>React SPA on nginx]
    S -->|/api/legal<br/>Bearer token + X-User-Grants| A[legal-api<br/>FastAPI]
    A --> DB[(Cloud SQL<br/>PostgreSQL<br/>schema legal)]
    A -->|on-demand refresh| CRM[Intelisis CRM API]
    A -->|file import| GL[GasLight<br/>station reports]
```

- **Hub & spoke micro-frontends:** the company Shell handles login and proxies each module. The module never sees the access token; the backend is private (internal ingress only).
- **Attribute-based access control:** permissions arrive as grants (`module:submodule:action`) and are enforced on every endpoint; the frontend only hides what the user can't use.
- **Releases:** tag-triggered builds on Google Cloud Build deploy to Cloud Run (backend first, then frontend).

## Tech stack

- **Backend:** Python, FastAPI, SQLAlchemy 2, Pydantic, PostgreSQL, openpyxl, pdfplumber
- **Frontend:** React 19, TypeScript (strict), Vite, Tailwind CSS 4, React Router 7, lucide-react
- **Cloud:** Google Cloud Run, Cloud SQL, Cloud Build, Secret Manager, Auth0
- **Practices:** versioned SQL migrations, audit trail on every table, Git flow with release tags
- **AI-assisted development:** Claude Code (Anthropic) for implementation, refactoring and code review, with every change reviewed and tested locally by me before release

## Key decisions

- **Live date-range filters instead of monthly snapshots.** Correcting old data automatically updates past reports; no month-close job to run or fix.
- **Integrations on demand, not in the background.** Intelisis CRM and GasLight data refresh when a user presses a button. Nothing polls, which keeps Cloud Run and database costs low.
- **Light queries by design.** Date-range filters and limits everywhere, the yearly history is computed in 3 queries instead of one per month, and the alerts feed comes from a single query.
- **Row-level scoping for managers.** One table maps each manager to their station; the API filters by it, so a manager can never read another station's data even through the API.
- **Accessibility pass.** Keyboard-usable modals, focus management, readable notices, sufficient contrast and responsive layouts across all screens.

## Challenges solved

- Importing heterogeneous Excel and PDF statements from 7 stations into one consistent model, with a template to standardize future uploads.
- Reconciling portal data with GasLight: same sign convention as the source, customers missing from one report kept visible and flagged instead of deleted.
- Grant naming mismatches between platform and module (`-` vs `_`): diagnosed with an on-screen permissions view and fixed without breaking existing users.
- Migrating historical data from the legacy Excel files.

## Results

- Legal, Finance and station managers work from a single source of truth instead of separate spreadsheets.
- Managers update their own accounts receivable; Legal follows each station's activity without asking for files.
- Monthly reporting went from manual to automatic.
- 60+ versions released (backend + frontend) and 19 database migrations, with no change applied outside version control.

## Screenshots

_Coming soon — taken from a local environment with test data or blurred amounts and names._

---

*Built on MAOSA's shared micro-frontend platform (Shell, auth library and CI/CD templates maintained by the platform team). Published with the company's authorization. No source code, credentials or business data are included.*
