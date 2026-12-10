# 🏎️ F1 Pit-Wall Telemetry & Archive Hub

An interactive Formula 1 telemetry, race-calendar, championship simulation, and historical archive platform (**1950–2026**) built with a **FastAPI** backend and a **Streamlit** frontend.

> **Source Code Visibility:** The core application source code is maintained in a private repository (`Adarshjat11/f1-pitwall-hub`). This showcase README provides the live deployment links, feature overview, architecture, and preview screenshots.

---

## 🌐 Live Deployments

* **Interactive Dashboard (Streamlit Cloud):** [https://f1-pitwall-app.streamlit.app](https://f1-pitwall-app.streamlit.app)
* **Backend API & Health Check (Render):** [https://f1-pitwall-hub.onrender.com](https://f1-pitwall-hub.onrender.com)

---

## 📸 Application Screenshots

> *Note: Upload your exported PNG/JPG images to `docs/screenshots/` in this repository so GitHub renders them automatically.*

| Feature View | Preview |
| :--- | :--- |
| **Pit-Wall Telemetry & Driver Comparison** | ![Pit-Wall Telemetry Console](docs/screenshots/telemetry-console.png) |
| **Official 1950–2026 Race Calendar & Schedule** | ![Official Formula 1 Race Calendar](docs/screenshots/race-calendar.png) |
| **Championship Title Permutation Simulator** | ![Championship Simulator](docs/screenshots/championship-simulator.png) |
| **ML Race Outcome & What-If Grid Forecast** | ![Race Outcome Predictor](docs/screenshots/race-predictor.png) |
| **Pit-Wall AI Analyst (Natural Language SQL)** | ![Pit-Wall AI Analyst](docs/screenshots/ai-analyst.png) |

---

## ✨ Key Features

* **1950–2026 Season Archive & Calendar:** Synchronized season selection across the sidebar, yearly race calendar, standings, constructor histories, and circuit encyclopedias.
* **Race Telemetry & Driver Coaching:** Lap-by-lap pace replay with optional fuel-burn mass correction (`-0.033s/lap`), pit-stop and race-control timelines, tyre degradation curves, and 24-sector GPS delta maps.
* **ML Race Outcome & What-If Simulator:** LightGBM-powered finishing order and podium probability forecaster with interactive starting-grid overrides and automatic archive fallback.
* **Championship Title Simulator:** Drivers' and Constructors' standings calculator with remaining-race permutation modeling.
* **3D Livery Studio & Track Lab:** Interactive chassis livery customizer, circuit layout drawing challenge, and downloadable paddock credentials.
* **Pit-Wall AI Analyst:** Natural-language Q&A backed by Gemini and guarded read-only SQLite execution.
* **Security & Resilience:** Constant-time `ADMIN_API_KEY` protection for administrative routes, strict `FRONTEND_ORIGINS` CORS policy, per-IP rate limiting, magic-byte image validation, and FastF1 rate-limit quota protection.

---

## 🏗️ System Architecture

```text
f1-pitwall-hub/
├── backend/
│   ├── main.py               # FastAPI server, CORS, security headers, rate limits & API routes
│   ├── telemetry_engine.py   # Lap replay metrics, fuel correction & 24-sector GPS delta coach
│   ├── predictor.py          # LightGBM race outcome model with historical archive fallback
│   ├── calendar_service.py   # 1950–2026 season calendars, standings & title permutations
│   ├── auto_updater.py       # Background incremental season sync (Jolpica-F1)
│   ├── ingest.py             # FastF1 telemetry ingestion with rate-limit safeguards
│   └── database.py           # SQLite schema, read-only query guard & storage limits
├── frontend/
│   ├── app.py                # Streamlit multi-view Pit-Wall console
│   └── widgets.py            # 3D livery studio, circuit game & scorecard components
├── Dockerfile                # Production container configuration (includes libgomp1 for LightGBM)
└── requirements.txt
```

---

## 🛠️ Local Development Setup

```bash
# 1. Clone the repository
git clone https://github.com/Adarshjat11/f1-pitwall-hub.git
cd f1-pitwall-hub

# 2. Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate     # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
ADMIN_API_KEY=your_admin_secret_key
FRONTEND_ORIGINS=http://localhost:8501
```

Run the backend and frontend in separate terminals:

```bash
# Terminal 1: FastAPI Backend
uvicorn backend.main:app --reload --port 8000

# Terminal 2: Streamlit Frontend
streamlit run frontend/app.py
```

---

## 🔑 Requesting Source Code Access

If you are a recruiter, collaborator, or technical reviewer and would like read access to the private source repository (`Adarshjat11/f1-pitwall-hub`), please reach out to **Adarsh Jat**:

* **Email:** `adarshjat3011@gmail.com`
* **GitHub:** [@Adarshjat11](https://github.com/Adarshjat11)

Please include your **name**, **role/organization**, **GitHub username**, and a brief note on the purpose of your review.
