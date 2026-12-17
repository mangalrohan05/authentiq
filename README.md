# QR-Authentiq

Anti-counterfeit product verification platform powered by a multi-stage computer-vision and Vision-Language Model pipeline (**YOLOv8 + OpenCLIP / DINOv2 + EasyOCR + Qwen2.5-VL 7B**), paired with a **FastAPI** backend and **Next.js 16** admin, vendor, and consumer scan portals.

## How It Works

Product brands register reference views and issue unique cryptographic QR tags (`company_qr` / `qr`). When a consumer scans a QR tag and uploads a photo, the pipeline runs region detection, feature/embedding comparison, text extraction, and VLM adjudication before returning a structured verdict (`highly_authentic`, `likely_authentic`, `needs_review`, or `suspicious`).

```text
Consumer Photo Upload
       │
       ▼
  YOLOv8 Region Proposal ─── crops packaging / artwork ROI
       │
       ▼
  OpenCLIP / DINOv2 ──────── visual similarity & gross-mismatch filter
       │
       ▼
  ORB / Feature Align + OCR ── homography alignment + EasyOCR text extraction
       │
       ▼
  Qwen2.5-VL 7B (Ollama/vLLM) ─ primary authenticity verdict & structured rationale
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Object Detection | YOLOv8 (`ultralytics`) |
| Visual Embeddings | OpenCLIP (`ViT-B-32`) & pluggable DINOv2 (`ViT-S/14`, `ViT-B/14`) |
| OCR & Alignment | EasyOCR, OpenCV ORB / SuperPoint feature matching, RANSAC, perceptual hash |
| VLM Adjudicator | Qwen2.5-VL (`qwen2.5vl:7b` via Ollama or vLLM OpenAI-compatible endpoint) |
| Backend API | FastAPI (`15` route modules), PyMongo (`MongoDB` + auto `mongomock` dev fallback), Celery + Redis (optional async jobs) |
| Frontend | Next.js `16.2`, React `19.2`, TypeScript, Tailwind CSS |
| Auth & Security | JWT (`python-jose`, `passlib` + `bcrypt`), SlowAPI rate limiting, Bandit |
| Testing | `pytest` (`27` backend test modules), Jest & Playwright (`frontend/`), Locust load testing |

## Repository Structure

```text
authentiq/
├── docs/                           # Architecture, API, setup, deployment & testing guides
├── authentiq-app/
│   ├── backend/
│   │   ├── app/
│   │   │   ├── routes/             # 15 FastAPI router modules
│   │   │   ├── services/           # YOLOv8, OpenCLIP/DINOv2, EasyOCR, alignment, scoring & VLM orchestration
│   │   │   └── core/               # DB, JWT security, Celery app, rate limiter, Prometheus metrics
│   │   ├── tests/                  # 27 backend pytest modules
│   │   ├── .env.example            # Pipeline, MongoDB & VLM configuration template
│   │   └── requirements.txt
│   └── frontend/                   # Next.js admin, vendor & public consumer scan portals
├── run_tests.bat / run_tests.sh    # Test runner scripts
└── website/                        # Landing page
```

## Documentation

| Document | Topic |
| :--- | :--- |
| [INITIAL_SETUP.md](./docs/INITIAL_SETUP.md) | Step-by-step dependencies, MongoDB, Redis & environment configuration |
| [QUICK_START.md](./docs/QUICK_START.md) | Daily backend, frontend & Celery run commands |
| [AI_MODEL.md](./docs/AI_MODEL.md) | Multi-stage CV, OCR, embedding backends & scoring architecture |
| [API_REFERENCE.md](./docs/API_REFERENCE.md) | REST & WebSocket endpoint reference |
| [TESTING_GUIDE.md](./docs/TESTING_GUIDE.md) | Backend (`pytest`), security & frontend (`Jest`/`Playwright`) suites |

## Quick Start

```bash
# 1. Clone repository
git clone https://github.com/mangalrohan05/authentiq.git
cd authentiq

# 2. Backend (Windows) / use python3 & `cp .env.example .env` on Linux/macOS
cd authentiq-app/backend
python -m venv venv
# Windows: .\venv\Scripts\activate  |  Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # On Windows CMD: copy .env.example .env
uvicorn app.main:app --reload --port 8000

# 3. Frontend (new terminal)
cd ../../authentiq-app/frontend
npm install
npm run dev
```

> **Dev Notes:** If MongoDB is not running locally, the backend falls back to in-memory `mongomock` (non-persistent). For full VLM adjudication in development without a running Qwen2.5-VL Ollama/vLLM server, inspect `AUTHENTIQ_VLM_FAIL_MODE` and `AUTHENTIQ_VLM_DEV_MOCK` in `authentiq-app/backend/.env.example`.

- **Frontend:** [http://localhost:3000](http://localhost:3000)
- **Backend API & Swagger Docs:** [http://localhost:8000](http://localhost:8000) · [http://localhost:8000/docs](http://localhost:8000/docs)
