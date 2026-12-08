# PPS · ACS · WISDOM 3-Way Validator

**Catches FOB price mismatches across three systems before they turn into a wrong purchase order.**

A web dashboard that pulls a factory's PPS quotes and checks every row's price against two
authoritative databases at once — flagging the disagreements, explaining *which* source disagrees,
and letting the team annotate and export the result.

<p>
  <img alt="Python 3.9+" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript strict" src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white">
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-ODBC-CC2927?logo=microsoftsqlserver&logoColor=white">
  <img alt="Status: internal deployment" src="https://img.shields.io/badge/status-internal%20deployment-success">
</p>

---

## The problem

The same garment style carries a FOB price in three different places:

| Source | What it is |
| --- | --- |
| **PPS** | The quote actually sent out — the number that becomes an order |
| **ACS** | The master per-style / per-colour / per-size price database |
| **WISDOM Costsheet** | The newer costsheet view, which *should* agree with ACS |

They drift. Someone updates one and not the others, or a quote goes out against a stale price.
Finding those cases was a manual Excel VLOOKUP-and-eyeball job — too slow and too error-prone for
the volume of rows moving through the ordering process, and a missed mismatch is a real cost.

This tool replaces that workflow.

## What it does

- **Pick the factories you want** — PPS rows load straight from the database by factory code, up to
  four factories at a time.
- **All three sources come from SQL Server** — nothing to export, upload or keep in sync by hand.
- **Matches rows the way a human would** — normalising sizes, falling back through five levels of
  size specificity, expanding multi-colourway rows, and picking the newest costsheet entry.
- **Checks USD and THB quotes** — a quote held in both currencies shows as two rows, each compared
  against the matching-currency prices in ACS and WISDOM.
- **Shows every price side by side** — regular and extended-size FOB for PPS, ACS and WISDOM, with
  only the price actually used for that row's size highlighted, so the colour never points at a
  number that wasn't checked.
- **Gives every row a verdict** — Match, Diff (with a chip naming *which* source disagrees and by
  how much), No Key Match, or Not Compared for a currency with no price to check against. A
  **details** pop-up on Diff and No Key Match rows breaks it down: every source's price and size,
  which column it came from, and which source is the odd one out.
- **Shared annotations** — an *Error From* dropdown, a *Done* checkbox and a free-text *Remark* per
  row, saved server-side, so what one person marks the next person sees, stamped with who saved it
  (every change is also kept in the admin change log).
- **Summary view** — a Match / Diff / No Key donut per factory, never lumping factories together;
  click a factory's donut to drop down its per-season numbers, with a factory-totals table below.
  Each quote is counted once, even when it's listed in two currencies.
- **Company look** — the corporate orange-and-white theme, with a matching dark mode and a
  Light/Dark switch in the header that remembers each user's choice.
- **CSV export** of the full comparison, annotations included.
- **Active Directory login** with per-group editor / read-only roles enforced on both the UI and the API.

## How it works

```mermaid
flowchart LR
    PPS[("PPS<br/>quotes, by factory")] --> API
    ACS[("ACS<br/>master price DB")] --> API
    CS[("WISDOM<br/>costsheet view")] --> API
    API["Flask backend<br/>normalise · expand colourways · derive size"] --> CMP
    CMP["Comparison engine<br/>pure TypeScript, runs client-side"] --> V{"Verdict<br/>per row"}
    V --> M["✓ Match"]
    V --> D["✗ Diff<br/>PPS≠ACS · PPS≠WISDOM · No WISDOM"]
    V --> N["? No Key Match"]
```

All three sources are read **read-only**. The only thing the app ever writes is its own small
annotations database — the row notes, groups and audit log.

## The comparison, in short

Order of operations is the whole game. The backend prepares the data, the browser does the matching:

**Backend** — stringify every cell, derive a normalised size from the row ID, then expand
multi-colourway rows into one row per colourway.

**Browser** — keep every currency (USD and THB quotes each become their own row), collapse quote
history down to the live quote, index ACS by *season · style · colour · factory*, and for each PPS row:

1. Pick the best ACS row using a **5-tier size fallback**
2. Pick the right ACS price column — regular vs extended size, in the quote's currency
3. Pick the costsheet row with the **newest input date within the size-matched subset**, and its
   price column the same way
4. Compare, and emit a verdict

A row is a **Match** only when every loaded source agrees — with the costsheet loaded, all three;
without it, PPS against ACS alone. A row whose costsheet entry is simply *missing* is a Diff, not a
pass: a three-way check can't be confirmed when a source has no data.

The full rule-by-rule breakdown — all 24 rules, in pipeline order, with the landmines each one has
caused — is in the [handover documentation](docs/HANDOVER.md#core-logic).

## Tech stack

| Layer | Choice | Why |
| --- | --- | --- |
| **Backend** | Python · Flask, served by waitress | Small surface: fetch, normalise, serve |
| **Database** | SQL Server via ODBC, Windows integrated auth | Read-only access to all three systems of record |
| **Frontend** | Vite · React 18 · TypeScript (strict) | Fast builds, typed domain logic |
| **Annotations** | SQLite | The one thing the app writes |
| **Styling** | Plain CSS with design tokens | No framework; corporate palette, light/dark from one token file |

Deliberately **no** Redux, no React Query, no chart library and no CSS framework. The comparison
logic lives in `frontend/src/lib/` as pure functions with **zero React**, which is what makes it
unit-testable — and it is the part that matters most.

## Screenshots

**Compare** — how many rows each source found and agreed on, the filters, and a verdict on every
row. The size and FOB columns show which price was used, and Diff rows name the source that
disagrees and by how much.

![The compare view: match counts for PPS, ACS and Costsheet above the filters, and a results table
with size, FOB source, FOB values and a verdict on each row](docs/images/compare.jpg)

**Summary** — the same validation as a quality picture: one donut per factory, never lumped
together. Click a donut to open that factory's per-season numbers, above the factory totals.

![The summary view: a Match/Diff/No Key donut for each of four factories, one factory's per-season
breakdown opened below them, and the factory totals table](docs/images/summary.jpg)

| Set up a validation | Sign-in | Home |
| --- | --- | --- |
| ![The setup screen: ACS, Costsheet and PPS cards feeding into a Validate button](docs/images/setup.jpg) | ![The login page](docs/images/login.jpg) | ![The view picker after signing in](docs/images/home.jpg) |

<sub>Business identifiers — developer names, style numbers, cost sheet numbers, MSC and colourway codes,
factory codes and seasons — are redacted in these screenshots.</sub>

## Getting started

You'll need Python 3.9+, Node 18+, the Microsoft ODBC Driver 17 or 18 for SQL Server, and a Windows
account with `SELECT` on the two source tables.

```powershell
# 1. configure — copy the template and fill in your SQL Server details
copy .env.example .env

# 2. backend
py -m pip install -r requirements.txt
py .\serve.py            # → waitress serving on http://0.0.0.0:5001

# 3. frontend, in a second terminal
cd frontend
npm install
npm run build
```

Full step-by-step setup, including what "working" looks like at each stage and the three database
errors that account for almost every failed first run:
**[docs/HANDOVER.md → First run](docs/HANDOVER.md#first-run--zero-to-a-working-dashboard)**

## Documentation

Everything technical lives in one place — **[docs/HANDOVER.md](docs/HANDOVER.md)**, written so a new
engineer can take ownership without asking questions:

| If you want to… | Go to |
| --- | --- |
| Run it for the first time | [First run](docs/HANDOVER.md#first-run--zero-to-a-working-dashboard) |
| Understand the matching rules before changing them | [Core logic](docs/HANDOVER.md#core-logic) |
| Know which file does what | [File map](docs/HANDOVER.md#0-file-map--which-file-does-what) |
| Dig into the domain logic | [Domain logic deep dive](docs/HANDOVER.md#6-domain-logic--deep-dive) |
| Work on login and permissions | [Authentication](docs/HANDOVER.md#authentication--ad-login-and-sessions) |
| Add a column, size or data source | [Extending the app](docs/HANDOVER.md#11-extending-the-app) |
| Fix something that's broken | [Troubleshooting](docs/HANDOVER.md#12-troubleshooting) |

## Status

Running as an internal deployment on the company network. Authentication, per-group roles, shared
annotations and the summary view are all built and in use. Remaining work before a wider rollout is
infrastructure rather than application code — HTTPS, a stable hostname and production secrets — all
tracked in the [go-live checklist](docs/HANDOVER.md#production-go-live-checklist).

---

<sub>Internal tooling. Database hostnames, network addresses and directory configuration are kept out
of this repository — see `.env.example` for the shape of the configuration required.</sub>
