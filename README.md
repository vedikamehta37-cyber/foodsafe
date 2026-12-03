# FoodSafe — AI-Powered Food Adulteration Detection & Safety Platform

FoodSafe is a full-stack, multilingual (English, Hindi, Marathi) web application and AI platform designed to help Indian households detect potential food adulteration, track cumulative toxin exposure across family members, and monitor regional Food Safety and Standards Authority of India (FSSAI) alerts.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Running Frontend and Backend](#running-frontend-and-backend)
- [ML Implementation](#ml-implementation)
- [Environment Variable Configuration](#environment-variable-configuration)
- [Deployment Instructions](#deployment-instructions)
- [Future Scope](#future-scope)
- [License](#license)

---

## Problem Statement

Food adulteration in everyday staples—such as lead chromate in turmeric, Sudan red or brick powder in chilli powder, urea and detergents in milk, argemone oil in mustard oil, high-fructose corn syrup in honey, vanaspati in ghee, and kesari dal in pulses—poses severe acute and chronic health risks. Existing consumer workflows suffer from three key gaps:

1. **Accessibility & Language Barriers:** Safety advisories and FSSAI recall notices are predominantly technical and English-centric, limiting reach among Hindi- and Marathi-speaking households.
2. **Lack of Personalized Risk Context:** Generic advisories do not account for vulnerable household profiles (children, pregnant women, elderly individuals, or people with diabetes, hypertension, or kidney disease) or cumulative weekly toxin exposure.
3. **Reactive Rather Than Predictive Awareness:** Consumers rarely have visibility into seasonal adulteration spikes (such as festive periods) or localized regional risk patterns before purchasing food items.

---

## Project Overview

FoodSafe combines multimodal AI vision/text analysis, Retrieval-Augmented Generation (RAG) over FSSAI violation records, Random Forest personalized toxin exposure scoring, and Prophet seasonal risk forecasting into a unified Progressive Web App (PWA) and WhatsApp-accessible backend.

---

## Key Features

- **Multimodal Food Adulteration Scanning:** Supports camera capture (`react-webcam`), image upload, and text queries for Indian food items, returning risk levels, safety scores, suspected adulterants, and at-home screening guidance.
- **Multilingual UI & Regional NLP:** Full English, Hindi, and Marathi UI translations (`frontend/src/i18n/translations.js`) paired with regional food name normalization (`haldi`/`हल्दी`/`हळद` -> `turmeric`, etc.) and multilingual intent classification.
- **Family Profiles & Personalized Risk Scoring:** Allows users to manage family member profiles with health conditions (`diabetic`, `hypertensive`, `kidney_disease`, `pregnant`, `child`, `elderly`) and computes cumulative weekly toxin exposure.
- **Seasonal Adulteration Alerts & Festival Guide:** Predicts elevated adulteration risk by food category and month using Prophet-generated forecasts and seasonal rules.
- **FSSAI Violation RAG & Safe Brands Directory:** Searches seeded and scraped FSSAI violation data with LLM reranking and provides a verified safe brands directory.
- **Interactive Risk Map & Community Reporting:** Visualizes city/state risk trends on an interactive Leaflet map and supports crowdsourced community adulteration reports with upvoting.
- **Food Diary & PDF Export:** Logs scan history and generates downloadable PDF safety diaries (`jspdf` + `html2canvas`).
- **Meal Planner, Food Safety News & AI Chatbot:** Provides risk-aware meal suggestions, curated food safety news, symptom tracking, and a conversational assistant.
- **WhatsApp Bot & Web Push Notifications:** Integrates a Twilio WhatsApp webhook (`/api/whatsapp`) supporting `EN`/`HI`/`MR` commands and VAPID web push notifications (`/api/push`).
- **Admin Moderation & Analytics Dashboard:** Displays scan statistics, live scan feeds, community report moderation, FSSAI violation records, and ML/worker status.
- **Progressive Web App (PWA):** Configured via `vite-plugin-pwa` with Workbox runtime caching for alerts, brand data, and community risk endpoints.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        Client Layer (PWA)                            │
│  React 18 + Vite + Tailwind CSS + Zustand + Leaflet + react-webcam   │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ REST API (/api/*) & Web Push
┌──────────────────────────────────▼───────────────────────────────────┐
│                     FastAPI Backend (backend/main.py)                │
│  15 Routers: scan, users, diary, brands, fssai, community, map,      │
│  symptoms, recommendations, meal_planner, festival, news, chat,      │
│  push, whatsapp, admin                                               │
└──────┬─────────────────────┬──────────────────────┬──────────────────┘
       │                     │                      │
       ▼                     ▼                      ▼
┌──────────────┐   ┌──────────────────┐   ┌────────────────────────────┐
│  AI & RAG    │   │   ML Scorers     │   │  Data & Async Workers      │
│  Services    │   │  (ml/)           │   │                            │
│              │   │                  │   │  PostgreSQL / SQLite       │
│ • Groq LLM   │   │ • Prophet JSON   │   │  (SQLAlchemy + Alembic)    │
│ • Groq Vision│   │   Seasonal Risk  │   │  Redis + Celery Worker     │
│ • FSSAI RAG  │   │ • Random Forest  │   │  & Beat (FSSAI Scraper)    │
└──────────────┘   └──────────────────┘   └────────────────────────────┘
```

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 7, Tailwind CSS 3, React Router v6, Zustand, Axios, Framer Motion, Lucide React, Leaflet / React-Leaflet, `react-webcam`, `jspdf`, `html2canvas`, `qrcode`, `vite-plugin-pwa` |
| **Backend** | Python 3.11, FastAPI 0.109, Pydantic Settings, SQLAlchemy (async), `asyncpg` / `aiosqlite`, Alembic, `httpx`, `beautifulsoup4`, `bcrypt`, Celery 5, Redis |
| **AI & ML** | Groq API (`llama-3.1-8b-instant`, `meta-llama/llama-4-scout-17b-16e-instruct`, `meta-llama/llama-4-maverick-17b-128e-instruct`), scikit-learn Random Forest (`joblib`), Prophet, YOLOv8 & MuRIL/IndicBERT training pipelines (`ml/notebooks/`) |
| **Messaging & Alerts** | Twilio WhatsApp API, Web Push (VAPID) |
| **Deployment** | Docker & Docker Compose, Vercel (Frontend), Render (Backend & PostgreSQL) |

---

## Project Structure

```
FoodSafe/
├── backend/
│   ├── app/
│   │   ├── core/config.py          # Pydantic settings & environment validation
│   │   └── db/database.py          # Async SQLAlchemy engine & session setup
│   ├── migrations/                 # Alembic database migrations
│   ├── ml/                         # Backend-packaged ML scorers & artifacts
│   ├── models/models.py            # User, RefreshToken, FamilyMember, ScanRecord, etc.
│   ├── routers/                    # FastAPI route modules (15 feature routers)
│   ├── scrapers/fssai_scraper.py   # FSSAI violation web scraper
│   ├── scripts/                    # Seeding & FSSAI index build utilities
│   ├── services/                   # ai_service, yolo_service, indicbert_service, rag_service, overconsumption_service
│   ├── tasks/                      # Celery worker & beat tasks (scraper, ML, digests)
│   ├── tests/test_api.py           # Backend API test suite
│   ├── .env.example                # Backend environment template
│   ├── Dockerfile                  # Backend container definition
│   ├── main.py                     # FastAPI app entrypoint & lifespan
│   └── requirements.txt            # Python dependencies
├── frontend/
│   ├── public/                     # PWA icons & static assets
│   ├── src/
│   │   ├── components/             # Modular UI & feature components
│   │   ├── hooks/                  # Push notification hook
│   │   ├── i18n/translations.js    # English, Hindi, Marathi translations
│   │   ├── pages/                  # 16 application & admin pages
│   │   ├── services/               # Axios API client & AI helpers
│   │   ├── store/                  # Zustand state stores
│   │   └── utils/                  # Date, risk formatting & PDF diary generator
│   ├── .env.example                # Frontend environment template
│   ├── Dockerfile                  # Frontend Nginx production build
│   ├── package.json                # Node dependencies & scripts
│   ├── vercel.json                 # Vercel routing rewrites
│   └── vite.config.js              # Vite & PWA configuration
├── ml/
│   ├── data/                       # YOLOv8, MuRIL, and Prophet config/training data
│   ├── models/                     # Trained .joblib model & encoder artifacts
│   ├── notebooks/                  # Training & evaluation notebooks (01–04)
│   ├── personalized_scorer.py      # Random Forest + toxin exposure scorer
│   ├── risk_scorer.py              # Prophet seasonal risk predictor
│   ├── seasonal_predictions.json   # Precomputed monthly seasonal risk table
│   ├── toxin_weights.json          # Toxin severity weights & food mappings
│   └── *_metrics.json              # Recorded evaluation metrics
├── docs/
│   ├── DEPLOYMENT.md               # Step-by-step hosting & Colab guide
│   └── research_paper_draft.md     # IEEE-format research paper draft
├── foodsafe-landing/               # Standalone landing page asset
├── foodsafe_for_claude/            # Companion frontend/ML snapshot
├── CHANGELOG.md                    # Project version history
├── COMMANDS.md                     # Developer setup & troubleshooting commands
├── docker-compose.yml              # Full-stack multi-container orchestration
└── render.yaml                     # Render deployment blueprint
```

---

## Installation and Setup

### Prerequisites

- **Node.js** 18+ (Node 24.x configured in `frontend/package.json`) and `npm`
- **Python** 3.11+ (`runtime.txt` specifies `python-3.11.9`)
- **PostgreSQL** 16 & **Redis** 7 (optional for quick local dev—backend defaults to local SQLite `sqlite+aiosqlite:///./foodsafe.db` when `DATABASE_URL` is not overridden, while Celery tasks require Redis)
- **Docker & Docker Compose** (optional, for containerized full-stack setup)

### 1. Clone the Repository

```bash
git clone https://github.com/vedikamehta37-cyber/foodsafe.git
cd foodsafe
```

### 2. Configure Environment Files

```bash
# Backend
cp backend/.env.example backend/.env

# Frontend
cp frontend/.env.example frontend/.env
```

Edit `backend/.env` and provide your `GROQ_API_KEY` and a secure `SECRET_KEY`.

---

## Running Frontend and Backend

### Option 1: Run Locally (Without Docker)

#### Backend (`http://localhost:8000`)

```bash
cd backend
python -m venv venv

# Linux / macOS
source venv/bin/activate
# Windows PowerShell
.\venv\Scripts\Activate.ps1

pip install -r requirements.txt
alembic upgrade head
python seed.py
uvicorn main:app --reload
```

Interactive API documentation is available at `http://localhost:8000/docs`.

#### Run Backend Tests

```bash
cd backend
pytest
```

#### Frontend (`http://localhost:3000`)

```bash
cd frontend
npm install
npm run dev
```

Vite runs on port `3000` and proxies `/api` requests to `http://localhost:8000` (configured in `frontend/vite.config.js`).

### Option 2: Run Full Stack with Docker Compose

From the project root (`FoodSafe/`), create a `.env` file (or export `GROQ_API_KEY` and `SECRET_KEY`) and start all 6 services (`db`, `redis`, `backend`, `worker`, `beat`, `frontend`):

```bash
docker-compose up --build
```

- **Frontend:** `http://localhost:3000`
- **Backend API:** `http://127.0.0.1:8000` (Swagger UI at `/docs`)

---

## ML Implementation

FoodSafe pairs lightweight runtime ML inference with offline training/evaluation notebooks in `ml/notebooks/`:

1. **Food Image Detection (`backend/services/yolo_service.py`, `ml/notebooks/01_yolov8_food_detection.ipynb`):**
   - Training notebook evaluates YOLOv8 across 10 common adulteration-prone Indian foods (`turmeric_powder`, `chilli_powder`, `milk`, `mustard_oil`, `dal`, `rice`, `honey`, `ghee`, `paneer`, `wheat_flour`), recording `mAP50: 0.886` in `ml/yolov8_metrics.json`.
   - At runtime, `yolo_service.py` performs async vision detection via Groq Vision (`meta-llama/llama-4-scout-17b-16e-instruct` with `meta-llama/llama-4-maverick-17b-128e-instruct` fallback) behind a shared async semaphore, avoiding heavy PyTorch runtime dependencies.
2. **Multilingual Intent & Food Normalization (`backend/services/indicbert_service.py`, `ml/notebooks/02_indicbert_nlp.ipynb`):**
   - Evaluates `google/muril-base-cased` across English, Hindi, and Marathi samples (`ml/indicbert_metrics.json`).
   - At runtime, normalizes Hindi/Marathi/English food queries using `ml/food_name_mapping.json` and classifies user intent (`food_scan`, `symptom_report`, `brand_query`, `general`) via Groq `llama-3.1-8b-instant`.
3. **Seasonal Risk Forecasting (`ml/risk_scorer.py`, `ml/notebooks/03_prophet_seasonal_prediction.ipynb`):**
   - Uses Prophet-generated monthly risk scores stored in `ml/seasonal_predictions.json` with deterministic seasonal fallback rules for high-risk months.
4. **Personalized Toxin Exposure Scorer (`ml/personalized_scorer.py`, `ml/risk_scorer_rf.joblib`):**
   - Loads a trained scikit-learn Random Forest classifier (`accuracy: 0.682`, `f1_score: 0.742`, `roc_auc: 0.777` on 1,000 test samples in `ml/risk_scorer_metrics.json`) and computes cumulative weekly toxin exposure weighted by user health condition multipliers and `ml/toxin_weights.json`.
5. **FSSAI Violation RAG (`backend/services/rag_service.py`):**
   - Performs fast keyword pre-filtering over stored FSSAI violation records followed by Groq LLM reranking to ground scan results in regulatory history.

---

## Environment Variable Configuration

### Backend (`backend/.env` / `backend/app/core/config.py`)

| Variable | Required | Default / Example | Description |
| :--- | :---: | :--- | :--- |
| `APP_ENV` | Yes | `development` / `production` | Environment mode; non-`development` enforces changing `SECRET_KEY` |
| `GROQ_API_KEY` | Yes | `your_groq_api_key_here` | API key for Groq text, vision, NLP, and RAG reranking |
| `SECRET_KEY` | Yes | `dev-secret-key-change-in-production` | JWT signing key (must be changed in production) |
| `DATABASE_URL` | No | `sqlite+aiosqlite:///./foodsafe.db` | Async SQLAlchemy connection string (PostgreSQL `postgresql+asyncpg://...` in production) |
| `REDIS_URL` | No | `redis://localhost:6379` | Redis broker/backend URL for Celery worker & beat |
| `CORS_ORIGINS` | No | `["http://localhost:3000", ...]` | JSON list of allowed frontend origins |
| `ALGORITHM` | No | `HS256` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | No | `15` (dev) / `10080` (example) | Access token TTL in minutes |
| `REFRESH_TOKEN_EXPIRE_DAYS` | No | `7` | Refresh token TTL in days |
| `TWILIO_ACCOUNT_SID` | No | — | Twilio SID for WhatsApp bot webhook |
| `TWILIO_AUTH_TOKEN` | No | — | Twilio auth token |
| `TWILIO_WHATSAPP_FROM` | No | `whatsapp:+14155238886` | Twilio WhatsApp sender number |
| `VAPID_PRIVATE_KEY` | No | — | VAPID private key for Web Push notifications |
| `VAPID_PUBLIC_KEY` | No | — | VAPID public key for Web Push notifications |
| `VAPID_EMAIL` | No | `mailto:admin@foodsafe.app` | Contact URI for VAPID claims |
| `ANTHROPIC_API_KEY` | No | — | Optional Anthropic API key |

### Frontend (`frontend/.env`)

| Variable | Required | Example | Description |
| :--- | :---: | :--- | :--- |
| `VITE_API_URL` | Yes | `http://localhost:8000` | Base URL for backend API requests |

---

## Deployment Instructions

1. **Frontend on Vercel:**
   - Set the root directory to `frontend`.
   - `frontend/vercel.json` handles SPA rewrites (`/app/*` -> `/index.html`, `/` -> `/landing.html`).
   - Configure `VITE_API_URL` to point to your deployed backend URL.
2. **Backend & PostgreSQL on Render:**
   - Use the included `render.yaml` (or `backend/render.yaml`) blueprint:
     - Root directory: `backend`
     - Build command: `pip install -r requirements.txt`
     - Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
   - Set `APP_ENV=production`, `GROQ_API_KEY`, `DATABASE_URL`, `REDIS_URL`, `CORS_ORIGINS`, and a generated `SECRET_KEY`.
   - Run `alembic upgrade head` and `python seed.py` against the production database.
3. **Self-Hosted via Docker:**
   - Configure `.env` in the repository root and run `docker-compose up -d --build`.

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for additional hosting and Google Colab notebook training instructions.

---

## Future Scope

- **Edge / Offline ML Inference:** Deploy quantized YOLOv8 and MuRIL/IndicBERT ONNX models directly on-device or in dedicated inference workers to reduce external LLM API reliance.
- **Expanded Indian Language Coverage:** Extend UI and NLP normalization beyond English, Hindi, and Marathi to Tamil, Telugu, Bengali, Gujarati, and Kannada.
- **Automated Lab & FSSAI Portal Integration:** Integrate direct state food-testing laboratory feeds and FSSAI FoSCoS license verification APIs.
- **Barcode & Batch QR Scanning:** Support packaged food barcode lookup linked to batch-level recall notices and brand compliance scores.
- **Longitudinal Health Correlation:** Correlate weekly toxin exposure scores with user-logged symptoms for clinical research validation.

---

## License

MIT License — open for research and educational use.
