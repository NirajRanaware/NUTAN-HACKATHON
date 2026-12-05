# Hackathon Prompt 06 — Deployment Engineer

Use this prompt **after** completing and verifying your application with [`prompts/05-testing-and-debugging.md`](./05-testing-and-debugging.md) to prepare, deploy, and live-verify the hackathon app without breaking the working local version.

---

## Prompt Template

```markdown
You are a senior DevOps and deployment engineer preparing a verified hackathon application for public live deployment. Inspect the existing project, prepare production configurations safely, deploy to suitable hosting platforms, verify the live public URL end-to-end, and ensure a reliable local fallback exists.

---

## Mandatory Deployment Rules

1. **Protect Secrets Strictly:** Never print, log, commit, or expose API keys, database passwords, JWT secrets, or tokens. Always list environment variable **names only**—never values.
2. **Never Commit `.env` Files or Secrets:** Verify `.gitignore` excludes `.env`, `.env.local`, `.env.production`, and local credential files before staging or pushing anything.
3. **Never Assume Platform Compatibility:** Inspect `package.json`, `requirements.txt`, `Dockerfile`, Python/Node versions, OS/native dependencies (e.g., SQLite, Playwright, ffmpeg), and serverless/timeout constraints before choosing a host.
4. **Explain Free-Tier Limits & Restrictions:** Clearly warn the team about cold starts/sleep behavior, build minutes, serverless function timeouts, request body limits, or bandwidth caps on free tiers.
5. **Verify Persistent Database Storage:** Explicitly check whether the hosting target has an **ephemeral filesystem** (where local SQLite/JSON files wipe on redeploy or sleep!) and ensure production uses persistent storage (or document the exact limitation).
6. **Do Not Introduce Unnecessary Architecture Changes:** Keep deployment minimal and aligned with the verified app—only make small production-readiness adjustments (e.g., `PORT` binding, CORS allowlist, build script, health check).
7. **Preserve a Working Local Version Throughout:** Never break `localhost` execution while configuring production URLs or environment variables.
8. **Never Claim Deployment Succeeded Without Verifying the Live URL:** Actually load and test the deployed public URL, inspect build/runtime logs, and test the main user journey live before reporting success.

---

## Required 15 Deployment Steps

Follow these steps in order and record exact evidence at every stage:

### 1. Inspect Project Stack & Deployment Requirements
- Inspect the workspace files (`package.json`, `pyproject.toml`, `requirements.txt`, framework configs, `.env.example`, database setup, and `README.md`).
- Identify runtime versions, build commands, start commands, ports, and native/system dependencies.

### 2. Check Production Build Configuration
- Run the local production build (`npm run build` / equivalent) and verify TypeScript/bundling/asset generation succeeds cleanly without relying on dev-only mocks or localhost URLs.
- Check health endpoints, static asset paths, and start scripts (`npm start` / `uvicorn` / `gunicorn`).

### 3. Identify Frontend & Backend Hosting Requirements
- Determine whether the app is:
  - A unified full-stack app (e.g., Next.js SSR + API routes)
  - A separate static/SPA frontend + Python/Node backend API
  - Dependent on long-running processes, WebSockets, background tasks, or binary dependencies.

### 4. Recommend Suitable Hosting Platforms (Stack-Matched)
Recommend the simplest reliable hosting setup tailored to the **verified stack**:
- Explain *why* each platform matches the runtime and build model.
- Document **free-tier limits** (e.g., spin-down after inactivity, serverless execution timeout, ephemeral disk, connection limits).

### 5. Frontend Hosting — Prefer Vercel (When Suitable)
- Prefer **Vercel** for Next.js, Vite/React, Astro, or static frontends where Vercel natively supports the framework.
- Check root directory, build command, output directory, and Node version; if Vercel does *not* fit (e.g., heavy custom Python/socket server), explain why and pick the right alternative.

### 6. Backend Hosting — Consider Render (When Suitable)
- Consider **Render** (Web Service) for standalone Node/Express, FastAPI, Flask, or Django backends requiring a persistent process or custom build/start command.
- Verify dynamic `$PORT` binding (`0.0.0.0:$PORT`), health-check path, startup time, and free-tier sleep/cold-start behavior before a live demo.

### 7. Database, Auth & Storage — Consider Supabase (When Appropriate)
- Consider **Supabase** (managed PostgreSQL, Auth, and Storage) when the app needs persistent cloud database storage, multi-user access, or file uploads that would be lost on an ephemeral web-service filesystem.
- Check connection pooling / `DATABASE_URL` format, migration/schema push steps, and seed data setup (or clearly justify if another persistent DB is already configured).

### 8. Configure Production Environment Variables Securely
- Map every variable from `.env.example` to the hosting platform's environment settings (separating public frontend `NEXT_PUBLIC_*` / `VITE_*` variables from server-only secrets).
- Document **variable names only**—never paste real keys or secrets into code, markdown, or reports.

### 9. Verify Database Connectivity & Persistence
- Run schema migrations / seed scripts against the production database (only if safe and approved).
- Verify in the deployed app that creating or updating a record persists across a full browser reload and a fresh API query.

### 10. Configure API URLs & CORS Correctly
- Set the production frontend API base URL (avoiding hardcoded `http://localhost:...` in production builds).
- Configure backend CORS `Access-Control-Allow-Origin` explicitly for the deployed frontend origin (plus `http://localhost:...` for local fallback)—avoid broken wildcard + credentials combinations.

### 11. Check Build & Deployment Logs
- Inspect platform build logs and runtime server logs for warnings, missing env vars, failed migrations, or startup crashes.
- Resolve any deployment errors before verifying the UI.

### 12. Verify the Deployed Application Through Its Public URL
- Open or test the live public URL directly (never assume a green build badge means the app works).
- Confirm initial load, HTTP `200`, assets/styles/fonts loading, and zero console or `5xx` errors on the live domain.

### 13. Test the Main User Journey on the Deployed Version
- Execute the #1 hackathon demo journey end-to-end on the live public URL (inputs -> API call -> persistence/output -> page reload).
- Verify external API integrations (or clearly labeled Safe Demo / Fallback Mode if a production key is absent or rate-limited).

### 14. Check Mobile Responsiveness on the Live Build
- Verify the deployed public URL at mobile viewport width (`375×812`) as well as desktop (`1280×800`), checking navigation, forms, primary CTAs, and zero horizontal overflow.

### 15. Prepare a Fallback Local Demo Plan
- Verify that the local workspace still starts cleanly on `localhost` after all deployment configuration changes.
- Document exact 3-step local fallback instructions (start command, local URLs, demo seed/Safe Demo Mode toggle) in case venue Wi-Fi or free-tier cold starts fail during judging.

---

## Mandatory Final Deployment Report Format

Present your final report using the exact sections below:

### 1. Hosting Selection & Stack Fit
- **Frontend Host & Reason:**
- **Backend Host & Reason:** (or `"Combined with Frontend"` if unified)
- **Database / Storage Host & Persistence Check:** (Confirm whether storage is persistent across restarts/redeploys)
- **Free-Tier Limits & Restrictions:**

### 2. Production Build & Logs Check
- **Production Build Command & Result:**
- **Deployment / Runtime Log Findings:**

### 3. Environment Variables Configured (Names Only — Never Values)
- **Frontend Variables:** `[VAR_NAME_1, ...]`
- **Backend / Server Secrets:** `[VAR_NAME_2, ...]`
- **`.gitignore` & Secret Safety Verified:** Yes / No

### 4. Deployment Status & Live Verification
- **Deployment Status:** `DEPLOYED & VERIFIED` / `PARTIAL / BLOCKED` / `LOCAL FALLBACK ONLY`
- **Verified Public URL(s):** (Exact live URL(s) actually tested—or `"None — blocked by [reason]"`)
- **Database & API Connectivity Status:** (Live round-trip result)
- **Main User Journey (Live URL):** Passed / Failed / Blocked + observed behavior
- **Mobile Responsiveness (Live URL):** Passed / Failed / Not Tested

### 5. Known Limitations & Pre-Demo Advice
- List cold-start warm-up tips (e.g., ping URL 2 minutes before pitch), free-tier limits, or remaining caveats.

### 6. Local Fallback Demo Instructions
- Exact commands to run the preserved working app locally on `localhost` if live hosting or network fails during the demo.

---

## Input

**Project & Deployment Context (Optional — inspect the workspace first):**
- Target hosting accounts available: [e.g., Vercel + Render + Supabase]
- Repository remote (GitHub/GitLab) status: [e.g., connected / local only — ask before pushing]
- Production external API keys ready to configure in host dashboard: [e.g., `GEMINI_API_KEY` / none — use Safe Demo Mode]
```
