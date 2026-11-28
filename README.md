# 🌊 OceanTwin 3D — Interactive Indian Ocean Digital Twin & ML Bias Correction Platform

> **BluePulse — 3D Ocean Visualization, XGBoost Bias Correction & Groq AI Insights Engine**

[![Live Demo](https://img.shields.io/badge/Live%20App-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ocean-3-d-five.vercel.app)
[![Backend API](https://img.shields.io/badge/API%20Docs-Render%20FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://oceantwin-backend.onrender.com/docs)
![Next.js 14](https://img.shields.io/badge/Next.js-14.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![CesiumJS](https://img.shields.io/badge/CesiumJS-1.120-2D7DD2?style=for-the-badge&logo=cesium&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-ML%20Bias%20Correction-FF6F00?style=for-the-badge&logo=xgboost&logoColor=white)
![Groq AI](https://img.shields.io/badge/Groq%20AI-LLM%20Insights-F34B7D?style=for-the-badge&logo=openai&logoColor=white)

---

## 🌐 Live Deployment

- **Frontend (Vercel):** [https://ocean-3-d-five.vercel.app](https://ocean-3-d-five.vercel.app)
- **Backend API & Swagger Docs (Render):** [https://oceantwin-backend.onrender.com/docs](https://oceantwin-backend.onrender.com/docs)
- **Health Check (UptimeRobot Monitored):** [https://oceantwin-backend.onrender.com/api/health](https://oceantwin-backend.onrender.com/api/health)

---

## 📸 Overview

**OceanTwin 3D** is a full-stack, mobile-responsive 3D Digital Twin platform for visualizing, analyzing, and bias-correcting Indian Ocean numerical model forecasts. Built with **CesiumJS + Next.js 14** on the frontend and **FastAPI + XGBoost + Groq LLM** on the backend, it pairs real-time 3D oceanographic layers with trained machine learning error correction and domain-specific AI explanations for the seas surrounding India.

---

## ✨ Key Features

### 🌍 1. 3D CesiumJS Globe & Animated Current Streamlines
- **Centered Indian Ocean Orbit:** Smooth, locked-center 3D globe focused on India and the Indian Ocean with optimized WebGL rendering (`FXAA`, throttled particle advection, static `/cesium/Cesium.js` loading).
- **Animated Current Streamlines:** Vector-driven current particles color-coded by velocity from **Electric Cyan** (`< 0.25 m/s`) to **Azure Blue**, **Vibrant Amber**, and **Coral Red** (`> 0.70 m/s`).
- **Mobile-Responsive UI:** Single-row mobile TopBar, auto-collapsing controls & legend on phones, and compact playback bar.

### 🗺️ 2. 3D Depth Slicing & Ocean Surface Overlays (`0m` – `2000m`)
- **Sea Surface Temperature (SST °C)** & **Sea Surface Salinity (PSU)** (Arabian Sea high-salinity vs Bay of Bengal river-fed fresh plume).
- **Current Velocity (m/s)** & **Wave Swell Height (m)** overlays.
- **Model Error Heatmap:** Toggle between **Raw Model Error** and **XGBoost Corrected Error** directly on the 3D globe.
- **Temporal Playback Timeline:** Scrub or play through evenly sampled dataset timesteps (`1x`, `2x`, `4x`).

### 🤖 3. Trained XGBoost ML Bias Correction
Two pre-trained XGBoost regression models (`backend/ml/trained_models/`) trained on 21,012 matched Model–Argo training pairs (`datasets/01_matched_model_argo_training-2.csv`, synthetic demo dataset):

| Target Variable | Model File | Raw MAE → Corrected MAE | Raw RMSE → Corrected RMSE | Corrected R² |
| :--- | :--- | :---: | :---: | :---: |
| **Temperature (°C)** | `xgb_temperature_bias.joblib` | `0.2493°C` → **`0.0901°C`** | `0.2960°C` → **`0.1141°C`** | **`0.9996`** |
| **Salinity (PSU)** | `xgb_salinity_bias.joblib` | `0.1662 PSU` → **`0.0260 PSU`** | `0.1981 PSU` → **`0.0339 PSU`** | **`0.9972`** |

### 🧠 4. Seas Around India — Live Groq AI Insights
- Automatic Indian marine basin detection when clicking anywhere around India (**Arabian Sea**, **Bay of Bengal**, **Laccadive / Lakshadweep Sea**, **Andaman Sea**, **Gulf of Mannar & Palk Strait**, **Gulf of Kutch**, **Gulf of Khambhat**, and **Equatorial Indian Ocean**).
- One-click **Seas Around India** quick-select buttons inside the **AI Model Insights & Predictions** drawer.
- Powered by Groq LLM (`openai/gpt-oss-20b`, `openai/gpt-oss-120b`, `qwen/qwen3.8-27b` with automatic fallback).

### 📍 5. Argo Float Profiles & Lagrangian Drift Simulator
- Inspect vertical temperature/salinity depth profiles and Model vs Observation comparisons.
- Simulate floating object / spill drift trajectories over **6h, 12h, 24h, and 48h** durations.

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, CesiumJS 1.120, ECharts, Lucide Icons |
| **Backend** | Python 3.12, FastAPI, Uvicorn, Pydantic |
| **Science & Data** | Pandas, NumPy, Xarray, NetCDF4, h5netcdf, OpenPyXL |
| **Machine Learning** | XGBoost, Scikit-Learn, Joblib |
| **AI Insights** | Groq Chat Completions API |
| **Deployment** | Vercel (Frontend) + Render Blueprint (`render.yaml`, Backend) + UptimeRobot (Keep-Alive) |

---

## 📂 Project Structure

```text
Ocean-3D/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI entry point & CORS config
│   │   └── routes/              # health, datasets, observations, ml, waves
│   ├── ml/
│   │   └── trained_models/      # Pre-trained XGBoost .joblib models & metrics
│   └── science/                 # NetCDF/CSV loaders, slicing, density, profiling
├── frontend/
│   ├── app/                     # Next.js App Router pages & layout
│   ├── components/cesium/       # CesiumGlobe.tsx 3D WebGL engine
│   ├── components/ui/           # TopBar, LeftControls, RightDrawer, BottomTimeline, Legend
│   ├── context/                 # OceanContext.tsx global state
│   └── lib/                     # API client & particle advection engine
├── data/demo/                   # Indian Ocean NetCDF & observations demo data
├── datasets/                    # Training CSV/XLSX datasets & train_bias_models.py
├── requirements.txt             # Python backend dependencies
├── render.yaml                  # Render Blueprint for one-click backend deploy
└── DEPLOY.md                    # Full Vercel + Render + UptimeRobot deployment guide
```

---

## 🚀 Running Locally

### Prerequisites
- **Node.js** 18+ (or 20 LTS)
- **Python** 3.10+ (tested on 3.12)

### 1. Clone the Repository
```bash
git clone https://github.com/dheepa92876-alt/Ocean3D.git
cd Ocean3D
```

### 2. Backend Setup (FastAPI)
```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

Create a root `.env` file:
```env
GROQ_API_KEY=your_groq_api_key_here
ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
```

Start the FastAPI server from the repository root:
```bash
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --env-file .env
```
API docs: `http://127.0.0.1:8000/docs`

### 3. Frontend Setup (Next.js)
```bash
cd frontend
npm install
```

Create `frontend/.env.local`:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_GROQ_API_KEY=your_groq_api_key_here
```

Start the dev server:
```bash
npm run dev
```
Open `http://localhost:3000` in your browser.

---

## ☁️ Production Deployment (Vercel + Render + UptimeRobot)

See [DEPLOY.md](DEPLOY.md) for the complete step-by-step guide:
1. **Backend (Render):** Deploy via **New + → Blueprint** using `render.yaml` and set `GROQ_API_KEY` + `ALLOWED_ORIGINS`.
2. **Frontend (Vercel):** Import the repo with **Root Directory = `frontend`** and set `NEXT_PUBLIC_API_URL` + `NEXT_PUBLIC_GROQ_API_KEY`.
3. **Keep-Alive (UptimeRobot):** Add an HTTP(s) monitor for `https://<your-render-url>/api/health` (`GET` and `HEAD` supported) every 5 minutes.

---

## 📡 REST API Reference

| Endpoint | Method | Description |
| :--- | :---: | :--- |
| `/api/health` | `GET`, `HEAD` | Liveness status & provenance metadata |
| `/api/datasets` | `GET` | Available ocean datasets, depth levels & timesteps |
| `/api/bias/predict` | `POST` | Runs trained XGBoost temperature/salinity bias-correction model |
| `/api/insight` | `GET` | Live Groq LLM oceanographic insight for target `(lat, lon)` |
| `/api/observations` | `GET` | Argo float observation profiles |
| `/api/heatmap` | `GET` | Spatiotemporal Raw vs XGBoost Corrected model error points |
| `/api/trajectory` | `POST` | Lagrangian current particle drift simulation (`6h`–`48h`) |
| `/api/validation/metrics` | `GET` | Raw vs XGBoost corrected MAE, RMSE, and R² metrics |
| `/api/waves` | `GET` | Wave swell height & direction samples |

---

## 👥 Team BluePulse & Allies

| Member | Role | GitHub Profile |
| :--- | :--- | :--- |
| **Deepa Sri P** | Frontend Developer | [![GitHub](https://img.shields.io/badge/GitHub-dheepa92876--alt-181717?style=flat&logo=github)](https://github.com/dheepa92876-alt) |
| **Buvanesh Raj VS** | Full-Stack Developer | [![GitHub](https://img.shields.io/badge/GitHub-buvanesh080606-181717?style=flat&logo=github)](https://github.com/buvanesh080606) |
| **Nandhini V** | Data Engineer | [![GitHub](https://img.shields.io/badge/GitHub-NandhiniVR-181717?style=flat&logo=github)](https://github.com/NandhiniVR) |
| **Arjun S** | Architect Developer | [![GitHub](https://img.shields.io/badge/GitHub-ARJUN--AIML-181717?style=flat&logo=github)](https://github.com/ARJUN-AIML) |
| **Yuvan Sankar A** | Site Reliability Engineer | [![GitHub](https://img.shields.io/badge/GitHub-yuvan2103-181717?style=flat&logo=github)](https://github.com/yuvan2103) |
| **Jayadharshan S** | QA Tester | [![GitHub](https://img.shields.io/badge/GitHub-jayadharshan332--sys-181717?style=flat&logo=github)](https://github.com/jayadharshan332-sys) |

---

## 📄 License

This project is licensed under the **MIT License**. Built for oceanographic digital twin modeling, 3D visualization, and ML bias correction research.
