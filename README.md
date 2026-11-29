# SmogShield AI — GenAI-Powered Clean Air Companion

[![Flutter](https://img.shields.io/badge/Flutter-3.47.1-blue.svg)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.13.1-blue.svg)](https://dart.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-green.svg)](https://fastapi.tiangolo.com)
[![Docker](https://img.shields.io/badge/Docker-Render%20Free-2496ED.svg)](https://render.com)
[![Firebase](https://img.shields.io/badge/Firebase-Hosting%20%7C%20Auth%20%7C%20Firestore-FFCA28.svg)](https://firebase.google.com)
[![Platform](https://img.shields.io/badge/Platforms-Android%20%7C%20Web-teal.svg)](https://flutter.dev)

**SmogShield AI** is a GenAI-powered clean-air wellness application built for **Android** and **Web** to help individuals and families monitor air pollution, manage winter smog exposure, and get personalized non-diagnostic environmental guidance.

---

## 🌐 Live Deployment (100% Free-Tier Stack)

| Component | Hosting / Platform | URL / Distribution |
|---|---|---|
| **Python FastAPI Backend** | Render Free Web Service (Docker) | https://smogshield-ai-r7x5.onrender.com |
| **Backend Health Check** | Render Free | https://smogshield-ai-r7x5.onrender.com/health |
| **Backend Swagger Docs** | Render Free | https://smogshield-ai-r7x5.onrender.com/docs |
| **Flutter Web App** | Firebase Hosting (Spark Plan) | https://smogshield-c25ae.web.app |
| **Android APK** | GitHub Releases | [Releases](https://github.com/Parthis1833/SmogShield-AI/releases) |
| **Database & Auth** | Firebase Firestore & Auth (Spark Plan) | Project `smogshield-c25ae` |
| **CI / CD** | GitHub Actions | [`.github/workflows/ci_cd.yml`](.github/workflows/ci_cd.yml) |

> **Note on Render Free Tier:** The backend automatically spins down after 15 minutes of inactivity. The first request after sleep may take ~30–50 seconds to wake the container.

See [`DEPLOYMENT.md`](DEPLOYMENT.md) for full step-by-step deployment instructions.

---

## 🌟 Key Features

1. **Environmental Home Dashboard & Live Air Monitoring:**
   - Live OpenAQ station monitoring by GPS or Google Places city/location search, with station coordinates, observation timestamps, and pollutant concentrations (`PM2.5`, `PM10`, `NO₂`, `SO₂`, `CO`, `O₃`).
   - Semi-circular AQI gauge with Indian CPCB and US EPA standard support (scales are never mixed).
   - 24-hour pollution trend visualization and clear watermarks whenever demonstration data is displayed.
2. **SmogShield AI Assistant (Gemini):**
   - Conversational chat interface backed by FastAPI + Google Gemini (`gemini-2.0-flash`) with family health context awareness.
   - Rule-based `SimulatedGeminiService` fallback is isolated strictly to explicit `DEMO_MODE=true`.
3. **Personal & Family Health Profiles (Firestore):**
   - Full personal profile (`name`, `email`, `phone`, `dateOfBirth`, auto-calculated `age`, `gender`, `city`, `state`, `country`) stored in `users/{userId}`.
   - Multiple family member profiles in `users/{userId}/family_members/{memberId}` with optional respiratory/asthma severity details (`hasAsthma`, `asthmaSeverity`, `otherRespiratoryConditions`, `healthNotes`).
   - Strict owner-only Firestore security rules (`request.auth.uid == userId`).
4. **Authentication (Firebase Auth):**
   - Email/Password sign-in & registration and **Google Sign-In** across Web and Android.
5. **Personalized Daily Routine & Indoor Air Audit:**
   - Morning, Afternoon, Evening, and Night smog-shielding checklists with scientific rationale.
   - Evidence-based HEPA (H13/H14) filtration and timed ventilation guidance.
6. **Eco Impact Tracker & Community Challenges:**
   - Log sustainable commute/habit actions with transparent CO₂e formulas.
   - Explicit safety distinction separating societal emissions savings from personal pollutant exposure reduction.
   - Join or create neighborhood clean-air challenges.
7. **Responsive Material 3 UI:**
   - Adaptive layout for Mobile (`NavigationBar`) and Tablet/Desktop (`NavigationRail`), with Light and Dark themes.

---

## 🏗️ Architecture & Project Structure

- **Frontend:** Flutter + Dart (Material 3, Riverpod 3, GoRouter 18, FL Chart)
- **Backend:** Python 3.12+ FastAPI + Pydantic v2 + Uvicorn (Dockerized)
- **AI Integration:** Google Gemini API (`backend/app/services/gemini_service.py`)
- **Air Quality & Geocoding:** OpenAQ API + Google Places API (New)
- **Database & Auth:** Firebase Authentication + Cloud Firestore

```text
SmogShield-AI/
├── lib/
│   ├── app/                  # GoRouter & responsive AppShell
│   ├── core/
│   │   ├── config/           # AppConfig (loads config/frontend.json & --dart-define)
│   │   ├── constants/        # Palette & AQI standards
│   │   ├── data/             # Repositories & Riverpod providers
│   │   ├── models/           # Typed models (UserProfile, FamilyMember, AirQuality, etc.)
│   │   ├── services/         # Firebase, Gemini, API client
│   │   ├── theme/            # Material 3 light/dark themes
│   │   └── widgets/          # AQI gauge, charts, pollutant grid, responsive scaffold
│   ├── features/             # Dashboard, Assistant, Routine, Impact, Indoor Air, Auth, Profile, Settings
│   ├── firebase_options.dart # Dynamic FirebaseOptions mapped from AppConfig
│   └── main.dart             # AppConfig.load() + Firebase.initializeApp()
├── backend/
│   ├── app/
│   │   ├── main.py           # FastAPI app, CORS, /health, /api/v1/* endpoints
│   │   ├── models.py         # Pydantic request/response schemas
│   │   └── services/         # Firebase Admin, Gemini, OpenAQ, Google Places
│   ├── Dockerfile            # Lightweight Python 3.12-slim container (non-root user, dynamic $PORT)
│   ├── .dockerignore         # Excludes .env, secrets/, caches
│   ├── .env.example          # Backend environment template
│   └── requirements.txt      # Python dependencies
├── config/
│   └── frontend.example.json # Frontend configuration template (copy to config/frontend.json)
├── android/
│   ├── app/build.gradle.kts  # Application ID com.smogshield + release signing config
│   ├── settings.gradle.kts   # AGP 9.1.1 + Google Services plugin
│   └── key.properties.example# Release keystore properties template
├── .github/workflows/
│   └── ci_cd.yml             # Backend/Docker check, Flutter analyze & web build, Android APK build
├── docker-compose.yml        # Local Docker backend development
├── render.yaml               # Render Free Web Service blueprint
├── firebase.json             # Firebase Hosting SPA config (build/web) & Firestore rules
├── .firebaserc               # Default Firebase project (smogshield-c25ae)
├── firestore.rules           # Owner-only Firestore security rules
└── DEPLOYMENT.md             # Complete 100% free deployment guide
```

---

## 🚀 Quick Start (Local Development)

### 1. Prerequisites
- **Flutter SDK:** 3.47.1+ (Dart 3.13+)
- **Python:** 3.12+ (or Docker Desktop)
- **Firebase CLI** (for deploying Hosting & Firestore rules)

### 2. Configure Frontend (`config/frontend.json`)
Copy the example config (never commit `config/frontend.json` — it is in `.gitignore`):
```bash
cp config/frontend.example.json config/frontend.json
```
Set your Firebase client config and backend URL (`http://127.0.0.1:8000` for local, or `https://smogshield-ai-r7x5.onrender.com` for production).

Run Flutter locally:
```bash
flutter pub get
flutter analyze --no-fatal-infos lib/

# Run on Web (Chrome)
flutter run -d chrome --dart-define-from-file=config/frontend.json

# Run on Android
flutter run --dart-define-from-file=config/frontend.json
```

### 3. Run FastAPI Backend (Python or Docker)

**Option A — Python Virtual Environment:**
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # Fill GEMINI_API_KEY, OPENAQ_API_KEY, GOOGLE_MAPS_API_KEY, Firebase creds
uvicorn app.main:app --reload --port 8000
```

**Option B — Docker Compose:**
```bash
docker compose up --build
```
Swagger docs will be available at `http://127.0.0.1:8000/docs`.

---

## 📦 Production Builds & Deployment

Full instructions are in [`DEPLOYMENT.md`](DEPLOYMENT.md). Summary commands:

- **Flutter Web (Firebase Hosting Spark):**
  ```bash
  flutter build web --release --dart-define-from-file=config/frontend.json
  firebase deploy --only hosting,firestore:rules
  ```
- **Android Release APK (GitHub Releases):**
  ```bash
  flutter build apk --release --dart-define-from-file=config/frontend.json
  # Output: build/app/outputs/flutter-apk/app-release.apk
  ```
- **Backend Service Account in Render:**
  Use `FIREBASE_SERVICE_ACCOUNT_BASE64` (generated via `base64 -i backend/secrets/firebase-service-account.json | tr -d '\n'`) in Render's Environment Variables.

---

## ⚙️ GitHub Actions CI/CD

[`.github/workflows/ci_cd.yml`](.github/workflows/ci_cd.yml) runs on push/PR to `main` and manual dispatch:
1. **`backend-test`**: Validates Python 3.12 dependencies, FastAPI app imports, and Docker image build.
2. **`frontend-build`**: Generates `config/frontend.json` from `secrets.CONFIG_FRONTEND_JSON` (or `frontend.example.json` fallback), runs `flutter analyze --no-fatal-infos lib/`, builds `build/web`, and optionally deploys to Firebase Hosting on manual approval (`deploy_web: true`).
3. **`android-build`**: Sets up `google-services.json` and release keystore (from secrets or ephemeral CI fallback), builds `app-release.apk`, and uploads it as a workflow artifact.

---

## 🔒 Security & Ethical AI Principles

1. **Secrets Stay Server-Side:** `GEMINI_API_KEY`, `OPENAQ_API_KEY`, `GOOGLE_MAPS_API_KEY`, and Firebase Admin service-account credentials are stored exclusively in Render environment variables / `backend/.env` and are excluded from Git and Docker images via `.gitignore` and `backend/.dockerignore`.
2. **Firestore Isolation:** [`firestore.rules`](firestore.rules) enforces `request.auth != null && request.auth.uid == userId` on user profiles, family health details, and impact logs.
3. **Never Mix AQI Scales:** Indian National AQI (CPCB) and US EPA AQI are kept strictly separate.
4. **Non-Diagnostic AI Guidance:** SmogShield AI provides general air-quality and environmental wellness precautions only — never medical diagnoses or medication advice.
