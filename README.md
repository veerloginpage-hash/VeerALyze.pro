# VeerAlyze Studio Pro — AI YouTube Video & Shorts Intelligence

VeerAlyze Studio Pro is a production-ready AI creator suite for YouTube Videos and Shorts: 16-phase algorithmic audits, real Full-HD freeze-frame thumbnails, adaptive CTR typography overlays, strict per-user Private Creator Vault storage, and YouTube Studio optimization tools.

---

## Core Capabilities

- **16-Phase AI Video & Shorts Audit:** 0–5s hook retention radar, speech WPM pacing, audio balance, viral scores, copyright/monetization checks, and bilingual (Hindi/Hinglish/English) coaching.
- **Genuine Full-HD Freeze-Frame Thumbnails:** Extracts sharp high-CTR frames directly from uploaded footage with aspect-aware viral typography overlays and instant HD downloads.
- **Guest Mode vs. Isolated Private Creator Vault:**
  - **Guest Mode (Without Sign-In):** Source videos are immediately deleted after analysis completes (`0` server retention).
  - **Signed-In Creators (Google Auth):** Uploaded videos, thumbnails, studio preferences, and reports save securely inside per-account UID-locked storage (`user_storage/<uid>/`), verified via Firebase ID Tokens and signed `HttpOnly` cookies.
- **Account Profile, Preferences & Vault Management:** Manage creator profile, default video format, data JSON export, YouTube connections, and 1-click vault cleanup.
- **AI Video Edit Studio & YouTube Studio Sync:** Automated edit planning with FFmpeg, AI SEO rewrites, comment tools, and direct publishing.

---

## Local Development

```bash
npm install
cp .env.example .env   # Add at least GEMINI_API_KEY_1
npm start
```

Open [http://localhost:3000](http://localhost:3000). Requires Node.js >= 20 and FFmpeg/FFprobe available on PATH.

---

## Deploying to Render

This repository includes both `Dockerfile` (with native Linux `ffmpeg` + `ffprobe` pre-installed and lightweight builds) and `render.yaml` for 1-click Blueprint setup.

### Option A: Render Web Service (Recommended)
1. Push or connect `https://github.com/veerloginpage-hash/VeerALyze.pro.git` in Render Dashboard (**New + -> Web Service**).
2. Settings:
   - **Language / Runtime:** `Docker` (auto-detected from `Dockerfile`)
   - **Health Check Path:** `/healthz`
3. Add **Environment Variables** in Render:
   - `GEMINI_API_KEY_1` (and optional `GEMINI_API_KEY_2..10`, `GEMINI_CHAT_KEY_1`, `GROQ_API_KEY`)
   - `SESSION_SECRET` (any random 32+ character string)
   - `NODE_ENV=production`
   - Optional (for YouTube channel sync): `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REDIRECT_URI=https://<your-service>.onrender.com/api/youtube/oauth2callback`

### Option B: Render Blueprint (`render.yaml`)
1. Go to **New + -> Blueprint** in Render Dashboard and select this repository.
2. Fill in the prompted `sync: false` environment keys and click **Apply**.

### Important Post-Deploy Setup (Firebase Google Sign-In & OAuth)
1. **Firebase Authorized Domains:** In [Firebase Console](https://console.firebase.google.com/) -> **Authentication -> Settings -> Authorized domains**, add your live domain (`your-app.onrender.com`), otherwise Google Sign-In popup will reject logins on Render.
2. **Google OAuth Redirect (if linking YouTube Channel):** In Google Cloud Console -> OAuth 2.0 Client IDs -> **Authorized redirect URIs**, add `https://your-app.onrender.com/api/youtube/oauth2callback`.
3. *(Optional)* **Persistent Disk for User Vault:** On Render Free plans container disk resets on redeploy/sleep. To persist signed-in user vault files permanently across deploys, attach a Render Persistent Disk (e.g. mount `/var/data`) on a paid plan and set env var `DATA_DIR=/var/data`.
