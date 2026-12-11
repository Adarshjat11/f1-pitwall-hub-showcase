# F1 Pit-Wall Telemetry & Archive Hub

An interactive Formula 1 telemetry, race-calendar, championship simulation, ML race-outcome forecasting, AI SQL analyst, 3D livery customization, and historical archive platform (**1950–2026**) built with **FastAPI**, **SQLite**, **LightGBM**, **FastF1**, **Gemini**, and **Streamlit**.

> **Repository Note:** Production source code is maintained in a private repository (`Adarshjat11/f1-pitwall-hub`). This public showcase repository provides live deployment links, system architecture, UI previews, and access-request details.

---

## Live Deployments

* **Interactive Pit-Wall Dashboard (Streamlit):** [https://f1-pitwall-app.streamlit.app](https://f1-pitwall-app.streamlit.app)
* **Backend API & Health Status (Render):** [https://f1-pitwall-hub.onrender.com](https://f1-pitwall-hub.onrender.com)

---

## Application Previews

### 1. Official Formula 1 Race Calendar (1950–2026)
Synchronized season switching across the sidebar, monthly race weekend calendar grid, round metrics, and session/driver selector.

![Official Formula 1 Race Calendar](Screenshot%202026-12-10%20210838.png)

### 2. Telemetry Replay, Fuel-Burn Correction & Archive Reconstruction
Head-to-head driver comparison with lap-by-lap pace deltas, optional fuel-burn mass correction (`-0.033s/lap`), interactive lap scrubber, and automatic historical archive telemetry reconstruction.

![Telemetry Replay & Archive Reconstruction](Screenshot%202026-12-11%20155501.png)

### 3. LightGBM ML Race Outcome Forecaster & What-If Grid Simulator
Machine learning race-outcome and podium-probability predictor trained on historical race results, featuring interactive starting-grid overrides (`+5 Grid Penalty`, `Reverse Top 6`).

![ML Race Outcome Forecaster & What-If Simulator](Screenshot%202026-12-11%20155529.png)

### 4. Pit-Wall AI Analyst (Natural-Language to Read-Only SQL)
Conversational F1 data assistant powered by Gemini (`gemini-3.5-flash-lite`) with self-healing read-only SQLite query generation across 1950–2026 World Championship records.

![Pit-Wall AI Analyst](Screenshot%202026-12-11%20155600.png)

---

## Key Capabilities

* **1950–2026 Historical Archive & Calendar:** Complete World Championship records across 77 seasons, including driver career milestones, constructor lineages, and circuit profiles.
* **Telemetry Replay & 24-Sector GPS Maps:** Lap-by-lap pace comparison with fuel-burn mass correction (`-0.033s/lap`), pit-stop timelines, tyre degradation curves, and automatic historical archive fallbacks when live FastF1 telemetry streams are unavailable or rate-limited.
* **ML Race Outcome Forecaster & Title Simulator:** LightGBM rank and podium-probability predictor with custom what-if starting grids, paired with a remaining-race drivers' championship permutation simulator.
* **Pit-Wall AI Analyst:** Natural-language F1 querying backed by Gemini and a hardened read-only SQLite execution layer.
* **3D Livery Studio & Circuit Challenge:** Interactive chassis wrap/decal customizer with server-side magic-byte file verification and a track-drawing challenge.
* **Security & Quota Hardening:** Constant-time `ADMIN_API_KEY` verification, strict `FRONTEND_ORIGINS` CORS policies, per-IP sliding-window rate limiting, and FastF1 upstream quota management.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Presentation Tier — Streamlit Community Cloud"]
        UI["F1 Pit-Wall Web Console\n(Plotly Charts • 3D Three.js Livery • Track Canvas)"]
    end

    subgraph Security["Edge & API Security Layer — FastAPI (Render)"]
        CORS["CORS & CSP Middleware\n(Strict Origin Allowlist)"]
        RL["Sliding-Window Rate Limiter\n& Constant-Time Admin Auth"]
    end

    subgraph Core["Application & Intelligence Services"]
        TEL["Telemetry & Archive Fallback Engine\n(Fuel-Burn Correction • 24-Sector Reconstruction)"]
        ML["LightGBM Race Forecaster\n& Title Permutation Simulator"]
        SQLAI["Pit-Wall AI Analyst\n(Gemini NL-to-SQL + Self-Healing Validator)"]
        SYNC["Async Background Workers\n(Startup Archive Backfill & Incremental Sync)"]
    end

    subgraph Data["Data & External Upstream Layer"]
        DB[("SQLite Archive & Telemetry DB\n1950–2026 Results • Laps • Liveries")]
        FF1["FastF1 Live Timing API\n(LRU Session Cache)"]
        JOL["Jolpica / Ergast F1 API\n& Wikipedia / Media Resolvers"]
        GEM["Google Gemini API\n(gemini-3.5-flash-lite)"]
    end

    UI <-->|"HTTPS / REST JSON"| CORS
    CORS --> RL
    RL --> TEL & ML & SQLAI

    TEL <-->|"Live Telemetry"| FF1
    TEL <-->|"Archive Fallback"| DB
    ML <-->|"Feature Engineering"| DB
    SQLAI <-->|"Prompt & Schema"| GEM
    SQLAI -->|"Read-Only SELECT"| DB
    SYNC -->|"Scheduled Ingestion"| JOL
    SYNC -->|"Upsert Records"| DB
