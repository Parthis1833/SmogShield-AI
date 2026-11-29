# SmogShield AI – 100% Free Production Deployment Guide

This document outlines the complete zero-cost (₹0 / $0) deployment architecture for **SmogShield AI** across all three platforms (Flutter Web, Android APK, and Python FastAPI Backend) using exclusively free-tier services.

---

## 1. Zero-Cost Hosting Architecture Summary

| Component | Free Platform | Tier / Plan | Cost Target | Limits & Considerations |
| :--- | :--- | :--- | :--- | :--- |
| **Flutter Web** | Firebase Hosting | Spark Plan (Free) | ₹0 / $0 | 10 GB storage, 360 MB/day transfer |
| **Backend API** | Render Web Service | Free Plan (Docker) | ₹0 / $0 | 512 MB RAM, spins down after 15 min inactivity |
| **Android Distribution** | GitHub Releases | Free Allowance | ₹0 / $0 | Unlimited public downloads |
| **Database & Auth** | Firebase Firestore & Auth | Spark Plan (Free) | ₹0 / $0 | 50k reads/day, 20k writes/day, 50k MAU |
| **CI / CD Automation** | GitHub Actions | Free Public Allowance | ₹0 / $0 | 2,000 min/month on public repositories |

---

## 2. Render Free Web Service Deployment (FastAPI Backend)

### Render Free Tier Characteristics & Behavior
1. **Inactivity Sleep:** The service automatically spins down after 15 minutes of inactivity.
2. **Cold Starts:** Incoming requests after spin-down experience a 30–50 second wake-up delay.
3. **Ephemeral Storage:** Any file created during runtime is erased on restart (all application data must live in Firebase Firestore).
4. **Free Quota:** 750 free instance hours per calendar month (sufficient to keep one instance continuously active or multiple sleeping instances).

### Deployment Steps on Render

1. **Sign in to Render:** Go to [dashboard.render.com](https://dashboard.render.com/) and authenticate with your GitHub account.
2. **Create New Web Service:**
   - Click **New +** -> **Web Service**.
   - Select **Build and deploy from a Git repository**.
   - Connect repository: `Parthis1833/SmogShield-AI`.
3. **Configure Service Details:**
   - **Name:** `smogshield-api`
   - **Language / Runtime:** `Docker`
   - **Region:** `Oregon (US West)` or nearest free region.
   - **Branch:** `main`
   - **Root Directory:** (leave blank or `./`)
   - **Dockerfile Path:** `./backend/Dockerfile`
   - **Docker Context:** `./backend`
   - **Instance Type:** `Free` ($0/mo)
4. **Configure Environment Variables:**
   Under **Environment Variables**, add:
   - `PORT`: `8000`
   - `APP_ENV`: `production`
   - `GEMINI_MODEL`: `gemini-2.0-flash`
   - `GEMINI_API_KEY`: *(Your Google AI Studio Gemini API Key)*
   - `OPENAQ_API_KEY`: *(Your OpenAQ API Key)*
   - `GOOGLE_MAPS_API_KEY`: *(Your Google Maps API Key)*
   - `FIREBASE_PROJECT_ID`: `smogshield-c25ae`
   - `FIREBASE_SERVICE_ACCOUNT_BASE64`: *(Base64 string of your Firebase Service Account JSON, see command below)*

#### Generating the Base64 Service Account Secret
Run this in your terminal:
```bash
base64 -i backend/secrets/firebase-service-account.json | tr -d '\n'
```
Copy and paste this output into the Render environment variable `FIREBASE_SERVICE_ACCOUNT_BASE64`.

5. **Deploy:** Click **Create Web Service**. Once deployed, note down your public Render URL:
   `https://smogshield-api.onrender.com`
   - Public Health Check: `https://smogshield-api.onrender.com/health`
   - Public Swagger Docs: `https://smogshield-api.onrender.com/docs`

---

## 3. Flutter Web Deployment (Firebase Hosting Spark Plan)

### Step 1: Update API Base URL for Production
Update `config/frontend.json` with the deployed Render backend URL:
```json
{
  "APP_ENV": "production",
  "DEMO_MODE": "false",
  "API_BASE_URL_WEB": "https://smogshield-api.onrender.com",
  "API_BASE_URL_ANDROID": "https://smogshield-api.onrender.com",
  "API_BASE_URL": "https://smogshield-api.onrender.com",
  "FIREBASE_PROJECT_ID": "smogshield-c25ae",
  ...
}
```

### Step 2: Build Web in Release Mode
```bash
flutter build web --release
```
The output will be placed in `build/web`.

### Step 3: Deploy to Firebase Hosting
```bash
# Log in to Firebase CLI (if not already logged in)
firebase login

# Deploy hosting assets and firestore security rules
firebase deploy --only hosting,firestore:rules
```

Public Web Application URL:
- `https://smogshield-c25ae.web.app`
- `https://smogshield-c25ae.firebaseapp.com`

### Step 4: Authorize Web Domain in Firebase Authentication
1. Open the [Firebase Console](https://console.firebase.google.com/project/smogshield-c25ae/authentication/settings).
2. Go to **Authentication** -> **Settings** -> **Authorized Domains**.
3. Verify that `smogshield-c25ae.web.app` and `smogshield-c25ae.firebaseapp.com` are present.

---

## 4. Android Signed APK Distribution (GitHub Releases)

Google Play Store developer accounts require a one-time registration fee ($25). To maintain a **100% free solution**, SmogShield AI is distributed as a direct installable APK via GitHub Releases.

### Step 1: Generate Release Keystore (One-time)
```bash
keytool -genkey -v -keystore android/upload-keystore.jks \
  -alias upload -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass your_secure_password -keypass your_secure_password
```

### Step 2: Configure `android/key.properties`
Create `android/key.properties` (this file is ignored by Git):
```properties
storePassword=your_secure_password
keyPassword=your_secure_password
keyAlias=upload
storeFile=../upload-keystore.jks
```

### Step 3: Build Signed Release APK
```bash
flutter build apk --release
```
Output location:
`build/app/outputs/flutter-apk/app-release.apk`

### Step 4: Create a GitHub Release
1. Navigate to your GitHub repository: `https://github.com/Parthis1833/SmogShield-AI/releases`.
2. Click **Draft a new release**.
3. Tag version: `v1.0.0`.
4. Title: `SmogShield AI v1.0.0 Release`.
5. Drag and drop `build/app/outputs/flutter-apk/app-release.apk` into the release binaries area.
6. Click **Publish release**.

### Installation Instructions for Android Users
1. Download `app-release.apk` from the GitHub release page on your Android phone.
2. Tap the downloaded file.
3. If prompted, allow "Install unknown apps" for your browser/file manager.
4. Complete the installation and open **SmogShield AI**.

---

## 5. Automated CI/CD (GitHub Actions)

A zero-cost GitHub Actions pipeline is pre-configured at [`.github/workflows/ci_cd.yml`](.github/workflows/ci_cd.yml).

### Pipeline Stages
1. **Backend Validation:** Validates Python 3.12 dependencies, FastAPI imports, and Docker build context.
2. **Flutter Web Build & Analyze:** Runs `flutter analyze lib/` and compiles `flutter build web --release`.
3. **Android APK Build:** Assembles `app-release.apk` and uploads it as a downloadable GitHub Action artifact.
4. **Optional Automated Deployment:** Deploy to Firebase Hosting can be triggered manually on the `main` branch with `deploy_web: true`.

---

## 6. Security & Free-Tier Rules

1. **No Backend Secrets in Frontend:** The Flutter Web bundle contains only client-safe Firebase project credentials (web API key and app ID). Gemini, OpenAQ, and Google Maps API keys are securely held on the FastAPI backend only.
2. **Firestore Rules:** Protected by [firestore.rules](firestore.rules) enforcing strict user-level authorization (`request.auth.uid == userId`).
3. **No Paid Upgrades Required:** Do not upgrade to Blaze plan or paid Render instances. All configurations are tailored for Spark and Free tiers.
