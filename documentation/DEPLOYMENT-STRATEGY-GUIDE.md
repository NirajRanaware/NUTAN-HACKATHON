# Nutan Vibe Coding Hackathon — Deployment Strategy Guide

Welcome! This guide is a **beginner-friendly, step-by-step deployment playbook** built for your **5-hour Nutan Vibe Coding Hackathon** using **Google Antigravity on Windows 11**.

Because the **official problem statement and technology stack will only be announced on event day**, this guide does **not** lock you into one framework or hosting provider. Instead, it teaches you how to pick the simplest hosting setup for whatever problem you receive, deploy it safely using **Windows PowerShell**, verify the live public URL, and keep a rock-solid local backup ready.

> **Golden Rule:**
> Keep your **local version (`localhost`) working at all times**, choose hosting **based on the actual problem statement and stack**, and **never commit secrets or `.env` files to GitHub**.

---

## Table of Contents

1. [Deployment Fundamentals](#1-deployment-fundamentals)
2. [Hosting Platform Comparison](#2-hosting-platform-comparison)
3. [Stack-to-Hosting Decision Table](#3-stack-to-hosting-decision-table)
4. [Pre-Deployment Checklist (Including Unknown Build & Start Commands)](#4-pre-deployment-checklist)
5. [Environment Variables and Secret Safety](#5-environment-variables-and-secret-safety)
6. [Beginner-Friendly Deployment Procedures (Vercel, Netlify & Render)](#6-beginner-friendly-deployment-procedures)
7. [Database and Backend Considerations](#7-database-and-backend-considerations)
8. [Live Deployment Verification](#8-live-deployment-verification)
9. [Common Deployment Errors and Fixes](#9-common-deployment-errors-and-fixes)
10. [Five-Hour Deployment Timeline](#10-five-hour-deployment-timeline)
11. [Emergency Deployment Fallback and Local Demo Strategy](#11-emergency-deployment-fallback-and-local-demo-strategy)
12. [Final Deployment Sign-Off Checklist](#12-final-deployment-sign-off-checklist)

---

## 1. Deployment Fundamentals

Before touching any cloud dashboard, make sure these six terms feel completely clear:

| Term | Plain-English Meaning | Everyday Analogy |
| --- | --- | --- |
| **`localhost`** | Your own Windows 11 laptop acting as a private server (for example, `http://localhost:5173` or `http://127.0.0.1:8000`). Only **you** can open it on your computer. | Practicing a recipe in your own kitchen. |
| **Public URL** | A live internet address (for example, `https://my-app.vercel.app`) that anyone—including hackathon judges—can open from their laptop or phone. | Opening the restaurant doors so guests can walk in. |
| **Frontend** | Everything the user sees and clicks in the browser (HTML, CSS, JavaScript, React, Next.js pages). | The storefront, menu, and dining room. |
| **Backend** | A behind-the-scenes server program (Node/Express, Python Flask/FastAPI) that protects private API keys, runs business logic, talks to AI APIs, and reads/writes data. | The kitchen and staff working behind the counter. |
| **Database** | Long-term structured storage that remembers data (users, tasks, bookings, scores) even if the server restarts or the user refreshes their browser. | The locked filing cabinet or pantry inventory. |
| **Hosting** | A cloud service that runs your code on always-on computers connected to the internet so your Public URL works without your laptop being open. | Renting the building and electricity for the shop. |

### Do You Even Need a Backend or Database?

**Do not assume every hackathon project needs a separate backend or database.** Extra moving parts take extra time to configure and debug in a 5-hour sprint.

- **Frontend-only is enough** if your app is a static page, calculator, interactive visualizer, client-side AI/tool interface with user-provided keys, or a single-user tool that saves state in browser `localStorage`.
- **Frontend + API routes (one deployment)** is often enough if you use a full-stack framework like Next.js and only need light server endpoints to hide an API key.
- **Separate Backend + Database is needed** only when the problem requires shared multi-user data, file processing, Python/ML libraries, long-running jobs, or a dedicated REST API.

---

## 2. Hosting Platform Comparison

Each platform below solves a **different part** of an application. Always check each provider's official documentation on event day for current free-tier plans, quotas, and restrictions rather than guessing.

### Vercel
- **Primary Purpose:** Frontend cloud and serverless web platform (built by the Next.js team).
- **Best For:** Next.js apps, React + Vite apps, and static HTML/CSS/JS websites.
- **Strengths:** Fast GitHub auto-deployments, automatic HTTPS, zero-config support for Next.js and Vite, preview links for every push.
- **Limitations:**
  - Serverless functions are short-lived—**not** built for long-running background workers, heavy Python ML servers, or persistent WebSockets.
  - The runtime filesystem is temporary/read-only, so you **cannot** rely on saving local SQLite or JSON files there.
  - Free/hobby plans enforce current limits on serverless execution duration, build usage, and bandwidth—check Vercel's official limits page before relying on heavy server routes.

### Netlify
- **Primary Purpose:** Static site and frontend application host with optional lightweight serverless functions.
- **Best For:** Plain HTML/CSS/JS, React + Vite, static landing pages, and frontend-only SPAs.
- **Strengths:** Very beginner-friendly, connects directly to GitHub, and even supports quick manual drag-and-drop deploys of a built static folder (`dist/` or HTML folder) in an emergency.
- **Limitations:**
  - Like Vercel, it is designed for static assets and short serverless functions—not continuous Node/Python backend servers.
  - No persistent local disk for SQLite or user-uploaded files.
  - Single-page React apps (using client-side routing) need a redirect rule so refreshing sub-pages does not show a `404`.
  - Free plans have current limits on build minutes, bandwidth, and function timeouts.

### Render
- **Primary Purpose:** General-purpose cloud application host for continuously running servers, APIs, and static sites.
- **Best For:** Standalone **Node/Express** backends, **Python Flask/FastAPI** APIs, and full-stack servers that need a real running process (`node`, `uvicorn`, `gunicorn`).
- **Strengths:** Runs custom build and start commands, supports both Node and Python natively, provides automatic HTTPS, and works cleanly with `$PORT` binding.
- **Limitations:**
  - **Cold starts (sleep mode):** Free web services spin down after a period of inactivity. The first visitor after a pause waits noticeably longer while the server wakes up—always open your live URL a few minutes before judging!
  - **Ephemeral disk:** On free web services, local files written to disk (including SQLite databases or uploaded files) are wiped whenever the service restarts, sleeps, or redeploys.
  - Subject to current plan resource, build, and bandwidth limits—verify on Render's website on event day.

### Supabase
- **Primary Purpose:** **Managed PostgreSQL Database, Authentication, and File Storage** (Backend-as-a-Service). **It is NOT a website/HTML host.**
- **Best For:** Storing persistent data across refreshes and restarts, user sign-up/login, and storing uploaded images or PDFs.
- **Strengths:** Gives you a real cloud PostgreSQL database (`DATABASE_URL`), a visual Table Editor, built-in Auth, Storage buckets, and auto-generated REST APIs.
- **Limitations:**
  - Cannot host your React, Next.js, or HTML frontend pages—you still host your app on Vercel, Netlify, or Render.
  - Free-tier projects can pause after extended inactivity and have current storage, bandwidth, and database connection limits—check Supabase's current plan page on event day.
  - Requires careful key separation: the public `anon` key is safe for the browser (when protected by Row Level Security), while the **`service_role` key** and **`DATABASE_URL` password** must **never** be exposed in frontend code.

---

## 3. Stack-to-Hosting Decision Table

Once you read the event-day problem statement and choose your stack, use this table to pick the simplest reliable hosting setup:

| Stack | Needs Separate Backend? | Needs External Database? | Recommended Hosting Setup | Why It Fits | Main Watch-Out |
| --- | --- | --- | --- | --- | --- |
| **Plain HTML / CSS / JS** | No | No (unless storing shared user data) | **Vercel** or **Netlify** | Zero build step; fastest possible deploy from GitHub or drag-and-drop. | Avoid storing secrets in client-side JS; use relative file paths (`./style.css`). |
| **React + Vite (SPA)** | Only if hiding API keys or saving shared data | Only if data must persist across users | **Vercel** or **Netlify** (frontend) + optional **Render** (API) + optional **Supabase** (DB) | Vite builds static files into `dist/` that load fast on Vercel/Netlify. | Client-side routes need SPA rewrite rules (`404` on page refresh); `VITE_*` vars are public! |
| **Next.js** | Usually **No** (use Next.js Route Handlers/Server Actions) | Only if data must persist beyond session | **Vercel** (+ **Supabase** if DB needed) | Vercel supports Next.js SSR, API routes, and static assets out of the box. | Heavy/long-running Python or background jobs do not fit serverless routes; keep server secrets out of `NEXT_PUBLIC_*`. |
| **Node / Express** | Yes (it *is* the backend) | Only if persisting records | **Render** (Web Service) (+ **Vercel/Netlify** if separate frontend, + **Supabase** if DB needed) | Render runs persistent `node` processes natively. | Must bind to `process.env.PORT`; configure CORS; beware Render sleep delay & ephemeral disk. |
| **Python Flask / FastAPI** | Yes (it *is* the backend) | Only if persisting records | **Render** (Web Service) (+ **Vercel/Netlify** if separate frontend, + **Supabase** if DB needed) | Render installs `requirements.txt` and runs `uvicorn` or `gunicorn` cleanly. | Must bind to `0.0.0.0:$PORT`; watch out for Windows-only packages in `requirements.txt` (hosts run Linux). |
| **Full-Stack App (e.g., React/Next + Express/FastAPI + DB)** | Yes | Yes | **Vercel/Netlify** (Frontend) + **Render** (Backend API) + **Supabase** (PostgreSQL DB) | Keeps each layer on the platform built for it and isolates secrets cleanly. | Highest moving-part count in 5 hours: configure CORS, production API URL, and env vars carefully. |

### 60-Second Event-Day Decision Rule
1. **Does the problem only need browser UI + local logic?** -> Pick **HTML/CSS/JS** or **React + Vite** on **Vercel or Netlify** (1 deploy).
2. **Does it need a hidden API key (like Gemini/OpenAI) and React UI?** -> Pick **Next.js** on **Vercel** (1 deploy) OR **React + Vite** on **Vercel** + **Express/FastAPI** on **Render** (2 deploys).
3. **Does it need shared user data saved permanently?** -> Add **Supabase** (PostgreSQL) instead of local SQLite or local JSON files.

---

## 4. Pre-Deployment Checklist

Do **not** open a hosting website until your project builds and runs cleanly on your own Windows 11 machine.

### How to Identify Build and Start Commands for an Unknown Project

On event day, Google Antigravity may scaffold a project whose exact commands you have not memorized. Use **Windows PowerShell** inside your project folder to inspect it directly:

1. **See what files are in the project root:**
   ```powershell
   Get-ChildItem
   ```
   - If you see `package.json`, it is a Node/JavaScript/TypeScript project (or full-stack monorepo).
   - If you see `requirements.txt` or `pyproject.toml`, it is a Python project.
   - If you see separate `frontend/` and `backend/` folders, check **both** folders separately!

2. **For JavaScript / TypeScript projects, inspect `package.json`:**
   ```powershell
   Get-Content package.json
   ```
   Look at the `"scripts"` section:
   - `"dev"`: Runs the **local development server** (for your laptop only—do **not** use `"dev"` as a production start command!).
   - `"build"`: Compiles/bundles the app for production (for example, `npm run build`).
   - `"start"`: Starts the production server (for Next.js or Node/Express, e.g., `npm start`).
   - `"preview"`: Previews a built Vite app locally (for local testing, not cloud hosting).

3. **Find the Output Directory (for static/frontend builds):**
   - **Vite / React + Vite:** Usually `dist` (verify by checking `vite.config.js` or `vite.config.ts` for `outDir`, or run `npm run build` and see which folder appears).
   - **Create React App:** Usually `build`.
   - **Next.js:** Uses `.next` internally (Vercel detects Next.js automatically—leave Output Directory at default).
   - **Plain HTML/CSS/JS (no build step):** Output directory is `.` (root) or whichever folder holds `index.html`.

4. **For Python projects, inspect dependencies and entry file:**
   ```powershell
   Get-Content requirements.txt
   Select-String -Path *.py -Pattern "FastAPI|Flask|uvicorn|gunicorn"
   ```
   - Look for the file that creates `app = FastAPI()` (say `main.py`) or `app = Flask(__name__)` (say `app.py`).
   - **FastAPI start command:** `uvicorn main:app --host 0.0.0.0 --port $PORT` (add `uvicorn` to `requirements.txt`).
   - **Flask start command:** `gunicorn app:app --bind 0.0.0.0:$PORT` (add `gunicorn` to `requirements.txt`—note that `gunicorn` runs on Linux hosting servers like Render even though you develop on Windows!).

5. **Ask Google Antigravity to verify before deploying:**
   Tell Antigravity: *"Inspect `package.json`, `requirements.txt`, and framework configs, run the production build locally, and list the exact Build Command, Output Directory, and Start Command for each deployable service."*

### Pre-Deployment Readiness Checklist

Run these checks in **Windows PowerShell** before pushing to GitHub:

- [ ] **Local production build succeeds** (for Node/frontend projects):
  ```powershell
  npm run build
  ```
- [ ] **No hardcoded `http://localhost:...` URLs in frontend API calls** (search your `src/` or `app/` folder):
  ```powershell
  Select-String -Path src\* -Pattern "localhost" -Recurse -ErrorAction SilentlyContinue
  ```
- [ ] **Backend binds to dynamic `$PORT` and `0.0.0.0`** (not hardcoded `127.0.0.1` or fixed `8000` only):
  - Node/Express example: `const port = process.env.PORT || 5000; app.listen(port, "0.0.0.0", ...)`
  - Python FastAPI/Flask example: uses `--host 0.0.0.0 --port $PORT` in the Start Command.
- [ ] **Health check endpoint exists** on any backend API (for example, `GET /health` returning `{ "status": "ok" }` with HTTP `200`).
- [ ] **CORS configured safely** on any standalone backend so both your future deployed frontend URL and `http://localhost:...` are allowed.
- [ ] **`.gitignore` is present and blocks secrets & heavy folders** (`.env`, `.env.local`, `.env.production`, `node_modules/`, `.venv/`, `__pycache__/`, `dist/`, `.next/`).
  *(You can reuse `templates/GITIGNORE-TEMPLATE.txt` in this workspace if needed.)*

---

## 5. Environment Variables and Secret Safety

An **environment variable** is a `NAME=VALUE` setting stored outside your source code so secrets (API keys, database passwords) never enter GitHub.

### The Golden Rule: Public vs. Secret Variables

Beginners often leak API keys without realizing how modern frontends work:

| Variable Type | Where It Runs | Visible to Visitors in Browser? | What Should Go Here |
| --- | --- | --- | --- |
| **`VITE_*`** (Vite) or **`NEXT_PUBLIC_*`** (Next.js) | Bundled into browser JavaScript | **YES — anyone can view it in DevTools!** | Public backend URL (`VITE_API_URL`), public Supabase URL, public Supabase `anon` key (only with Row Level Security). |
| **Plain Names** (`GEMINI_API_KEY`, `DATABASE_URL`, `JWT_SECRET`, `SUPABASE_SERVICE_ROLE_KEY`) | Server-only (Render, Next.js API routes, Vercel serverless) | **NO — stays on the server** | AI API keys, database passwords, auth secrets, payment keys, `service_role` keys. |

> **Never put a private AI key, database password, or `SUPABASE_SERVICE_ROLE_KEY` into a `VITE_*` or `NEXT_PUBLIC_*` variable.**

### Safe Local Workflow on Windows 11 (PowerShell)

1. **Create `.env.example` (safe to commit to GitHub):**
   Keep **names only** with placeholder descriptions—never real values (see `templates/ENV-TEMPLATE.txt` for an example layout):
   ```text
   VITE_API_URL=http://localhost:8000
   GEMINI_API_KEY=your_api_key_here
   DATABASE_URL=postgresql://user:password@host:5432/postgres
   ```

2. **Keep real values in `.env` (never committed):**
   Verify Git is ignoring `.env` before adding or committing files:
   ```powershell
   git check-ignore -v .env
   ```
   Expected output: `.gitignore:...: .env` (meaning Git will skip it). If nothing prints, **stop** and add `.env` and `.env.*` (except `.env.example`) to `.gitignore`.

3. **Test setting a temporary environment variable in PowerShell (current terminal session only):**
   ```powershell
   $env:PORT = "8000"
   ```
   *(Never print or screenshot files containing real secrets during your demo.)*

4. **Scan tracked files for accidental secrets before pushing:**
   ```powershell
   git status
   ```
   Confirm `.env`, `.env.local`, or credential `.json` files do **not** appear under "Untracked files" or "Changes to be committed".

5. **What if you accidentally committed an API key?**
   Deleting the key in a second commit does **not** remove it from Git history! Immediately go to that API provider's dashboard, **revoke/delete the leaked key**, generate a brand-new key, and store the new key only in `.env` and your hosting dashboard.

---

## 6. Beginner-Friendly Deployment Procedures

### Step 0: Push Your Verified Code to GitHub (PowerShell)

Vercel, Netlify, and Render all deploy smoothly from a GitHub repository. From your project root in PowerShell:

```powershell
git status
git add .
git commit -m "Prepare verified MVP for deployment"
git push origin main
```
*(If your default branch is `master`, use `git push origin master`. Verify with `git branch`.)*

---

### A. Deploying to Vercel (Best for Next.js, React + Vite, Static Sites)

1. Sign in to **Vercel** with your GitHub account.
2. Click **Add New... -> Project** and **Import** your GitHub repository.
3. **Configure Project Settings:**
   - **Root Directory:** Leave as `.` if your app is at the root. If your frontend lives in a subfolder (e.g., `frontend/`), click **Edit** and select `frontend`.
   - **Framework Preset:** Vercel usually auto-detects **Next.js** or **Vite**. If plain HTML/CSS/JS, select **Other**.
   - **Build Command:**
     - Next.js / React + Vite: `npm run build` (usually auto-filled).
     - Plain HTML/CSS/JS: leave blank (or none).
   - **Output Directory:**
     - Next.js: leave default (`.next` handled automatically).
     - React + Vite: `dist`.
     - Create React App: `build`.
     - Plain HTML/CSS/JS: `.` (or folder containing `index.html`).
4. **Environment Variables:**
   - Expand **Environment Variables** before clicking Deploy.
   - Add each variable name and value from your `.env.example` (for example, `VITE_API_URL` pointing to your deployed Render backend URL, or server keys for Next.js API routes).
5. Click **Deploy** and watch the **Build Logs** tab until it finishes.
6. Click **Visit** to open your live `https://...vercel.app` URL.

> **React Router / Vite Tip for Vercel:** If refreshing a sub-page like `/about` shows `404`, add a `vercel.json` file in your frontend root with a rewrite from `/(.*)` to `/index.html`.

---

### B. Deploying to Netlify (Best for HTML/CSS/JS, React + Vite, Static Sites)

1. Sign in to **Netlify** with your GitHub account.
2. Click **Add new site -> Import an existing project -> GitHub**, and select your repository.
3. **Configure Build Settings:**
   - **Base directory:** Leave blank for root, or enter `frontend` if your frontend is in a subfolder.
   - **Build command:**
     - React + Vite: `npm run build`.
     - Plain HTML/CSS/JS (no build): leave blank.
   - **Publish directory:**
     - React + Vite: `dist` (or `frontend/dist` if Base directory is blank).
     - Plain HTML/CSS/JS: `.` (or the folder containing `index.html`).
4. **Environment Variables:**
   - Click **Add environment variables** (or **Site configuration -> Environment variables** after creation) and enter every variable name and value needed at build/runtime.
5. Click **Deploy site** and inspect the **Deploys -> Deploy log**.
6. **Important for React/Vite SPAs on Netlify:** To stop `404 Page Not Found` errors when refreshing routes like `/dashboard`, create a plain text file named `_redirects` inside your `public/` folder (so Vite copies it to `dist/`) with this single line:
   ```text
   /* /index.html 200
   ```

> **Emergency Netlify Tip:** For a pure static site or already-built `dist/` folder, you can drag and drop the folder directly onto **Netlify Drop** (`app.netlify.com/drop`) in seconds!

---

### C. Deploying to Render (Best for Node/Express, Flask/FastAPI, Full-Stack Servers)

> **Deploy Order Tip:** If you have both a frontend and a backend, deploy your **Database (Supabase)** first, your **Backend (Render)** second (so you get its live `https://...onrender.com` URL), and your **Frontend (Vercel/Netlify)** third (so you can paste the Render URL into `VITE_API_URL` / `NEXT_PUBLIC_API_URL`). Finally, update your Render CORS setting with the live Vercel/Netlify URL!

1. Sign in to **Render** with your GitHub account.
2. Click **New + -> Web Service** and connect your GitHub repository.
3. **Configure Service Settings:**
   - **Name:** Short lowercase name (e.g., `nutan-hackathon-api`).
   - **Root Directory:** Leave blank if at root, or enter `backend` if your server is inside `backend/`.
   - **Language / Runtime:** Select **Node** or **Python 3**.
   - **Build Command:**
     - Node/Express: `npm install` (or `npm install && npm run build` if using TypeScript).
     - Python Flask/FastAPI: `pip install -r requirements.txt`.
   - **Start Command:**
     - Node/Express: `npm start` or `node server.js` (or `node dist/index.js` for compiled TS).
     - Python FastAPI: `uvicorn main:app --host 0.0.0.0 --port $PORT` (replace `main:app` with your actual `<filename>:<app_variable>`).
     - Python Flask: `gunicorn app:app --bind 0.0.0.0:$PORT` (replace `app:app` with your `<filename>:<app_variable>`).
4. **Environment Variables:**
   - Scroll to **Environment Variables** and add your server secrets (`GEMINI_API_KEY`, `DATABASE_URL`, `FRONTEND_URL`, etc.).
   - *(Tip: Add `PYTHON_VERSION` or `NODE_VERSION` only if your code requires a specific version.)*
5. **Advanced -> Health Check Path:** Enter `/health` (if you created a `/health` endpoint).
6. Click **Create Web Service** and watch the **Logs** tab. Wait until the logs show your server listening on the port and Render marks it **Live**.

### Quick Build & Start Command Cheat Sheet

| Framework | Build Command | Output Directory | Start Command |
| --- | --- | --- | --- |
| **Plain HTML/CSS/JS** | *(none)* | `.` | *(none — static host)* |
| **React + Vite** | `npm run build` | `dist` | *(none — static host)* |
| **Next.js** | `npm run build` | *(auto: `.next`)* | `npm start` |
| **Node / Express (JS)** | `npm install` | *(none)* | `node server.js` or `npm start` |
| **Node / Express (TS)** | `npm install && npm run build` | `dist` | `node dist/index.js` |
| **Python FastAPI** | `pip install -r requirements.txt` | *(none)* | `uvicorn main:app --host 0.0.0.0 --port $PORT` |
| **Python Flask** | `pip install -r requirements.txt` | *(none)* | `gunicorn app:app --bind 0.0.0.0:$PORT` |

---

## 7. Database and Backend Considerations

### Why Local SQLite and JSON Files Fail in Production

Beginners often build locally with **SQLite (`database.db`)** or save data to a **local JSON file (`data.json`)** because it works great on Windows 11. However, on free cloud hosts:
- **Vercel & Netlify:** Serverless functions do not have a shared writable hard drive across requests. SQLite writes either fail or vanish immediately.
- **Render (Free Web Services):** Uses an **ephemeral filesystem**. Every time you push new code, restart the service, or the server wakes up from sleep, the container resets to a fresh copy of your Git repo—**wiping all data saved in `database.db` or `data.json`**.

### Choose the Right Storage Strategy

1. **No Database Needed (Fastest):**
   - **Read-only reference data:** Keep static JSON/CSV inside your repo if users only read/search it and never create/edit records.
   - **Single-user browser state:** Use `localStorage` if each user only needs data saved on their own device.
2. **Managed Cloud Database Needed (Persistent):**
   - Use **Supabase (PostgreSQL)** when users create, edit, delete, or share records that must survive browser reloads and server restarts.
   - Store the `DATABASE_URL` in your **backend or Next.js server environment variables** (never in browser `VITE_*` code).
   - Run your database table creation / schema SQL / migration script against Supabase **before** testing the live app, and verify at least one sample/seed record exists if helpful for the demo.
   - For **file uploads** (images, PDFs), upload to **Supabase Storage** rather than saving to a local `uploads/` folder on Render.

### Backend Production Checklist
- **CORS Allowlist:** On Express or FastAPI, explicitly allow both your live frontend URL (`https://your-app.vercel.app`, with **no trailing slash**) and your local dev URL (`http://localhost:5173`) so local testing keeps working.
- **Pre-Warming:** Free Render backends go to sleep when idle. Open your live frontend and trigger one API call **3–5 minutes before judges arrive** so the backend is awake.

---

## 8. Live Deployment Verification

**A green "Deploy Succeeded" badge does NOT prove your app works.** Always verify the real Public URL using this 7-point check:

1. **Open the Public URL in an Incognito / Private Window:**
   - Confirms there are no hidden dependencies on your local cookies, local storage, or local files.
   - Verify HTTPS loads cleanly (`200 OK`) with all CSS styles, fonts, and images visible.
2. **Test the Main User Journeys End-to-End:**
   - Run through your #1 and #2 demo flows from start to finish exactly as a judge would.
3. **Test Forms and Edge Cases:**
   - Submit a valid form AND try submitting blank/invalid inputs to confirm friendly validation messages appear instead of a crash.
4. **Verify Live APIs (DevTools + PowerShell):**
   - In your browser, press `F12` -> **Network** tab, trigger an action, and confirm API requests return `200`/`201` (not `404`, `401`, `403`, or `500`).
   - Optionally check a backend health endpoint from Windows PowerShell:
     ```powershell
     Invoke-RestMethod -Uri "https://your-backend.onrender.com/health"
     ```
5. **Verify Persistence:**
   - Create or update a record in the live app, press **`Ctrl + R`** to fully reload the page, and confirm your saved data is still there.
6. **Check Browser Console for Errors:**
   - Press `F12` -> **Console** tab. Confirm there are **zero** uncaught red JavaScript errors, CORS errors, or mixed-content warnings.
7. **Check Mobile Responsiveness:**
   - In DevTools, click the **Toggle Device Toolbar** icon (`Ctrl + Shift + M`) and test a narrow phone screen (for example, `375 x 812`).
   - Also open the Public URL on your actual phone to verify buttons are tappable, text does not cut off, and there is no awkward horizontal scrolling.

---

## 9. Common Deployment Errors and Fixes

| Symptom | Most Likely Cause | Quick Fix |
| --- | --- | --- |
| **Blank white page on Vercel/Netlify**, worked on `localhost` | Wrong Output/Publish directory (e.g., `.` instead of `dist`), or runtime JS crash due to missing `VITE_*` env var. | Check DevTools Console (`F12`). Set Output Directory to `dist` (for Vite), add missing env vars, and trigger a **Redeploy**. |
| **`404 Not Found` when refreshing `/dashboard` or `/items/1`** | Single-page React/Vite app lacks rewrite rules for client-side routes. | Add `_redirects` (`/* /index.html 200`) in `public/` for Netlify, or `vercel.json` rewrite for Vercel. |
| **CORS error in Console** (`Access-Control-Allow-Origin` missing) | Backend CORS list does not include the exact deployed frontend URL, or includes a trailing `/` (`...app/`). | Add exact origin `https://your-app.vercel.app` (no trailing slash) to backend CORS allowlist and redeploy backend. |
| **Deployed frontend still calls `http://localhost:8000`** | Frontend code fell back to `localhost`, or you added `VITE_API_URL` *after* the build without redeploying. | Vite/Next.js bake `VITE_*`/`NEXT_PUBLIC_*` vars at **build time**. Trigger a fresh **Clear cache & redeploy** after adding them. |
| **Build fails on host with `Cannot find module './card'`** | Windows filenames are case-insensitive (`Card.tsx` matches `./card`), while Linux hosting servers are strictly case-sensitive! | Match exact upper/lower-case spelling in every `import` statement, commit, and push. |
| **Render fails to start (`Port scan timeout` / `No open ports`)** | Server hardcoded `localhost`/`127.0.0.1` or hardcoded port `8000` instead of `$PORT`. | Bind to `0.0.0.0` and `process.env.PORT` (Node) or `--host 0.0.0.0 --port $PORT` (Python). |
| **Very slow first API response or temporary `502` on Render** | Render free web service went to sleep due to inactivity (cold start) or crashed on startup. | Check Render **Logs** tab for crashes; if just sleeping, wait for wake-up and open the URL 3–5 min before judging. |
| **Data vanishes after refresh or redeploy** | Writing to local SQLite (`database.db`) or `data.json` on an ephemeral host filesystem. | Switch persistent data to a managed database like **Supabase (PostgreSQL)**. |
| **`500 Internal Server Error` on AI or DB call** | Missing server env var on host, or DB tables were never created in production Supabase. | Compare host Environment Variables against `.env.example`; run schema/table setup in Supabase SQL Editor. |

---

## 10. Five-Hour Deployment Timeline

Plan deployment into your 5-hour hackathon schedule instead of leaving it for the final 5 minutes:

| Time Window | Focus | Deployment Actions |
| --- | --- | --- |
| **0:00 – 1:00** | **Understand & Plan** | Read problem statement. Decide if a backend/DB is truly needed. Pick the simplest stack + matching host from Section 3. Ensure `.gitignore` and `.env.example` exist. |
| **1:00 – 3:15** | **Build MVP Safely** | Build features using `.env` (never hardcoded keys) and API base URL variables (never hardcoded `localhost` in UI). Run `npm run build` once mid-build to catch TypeScript/import issues early. |
| **3:15 – 4:00** | **Local Test & Freeze Prep** | Test all core user journeys on `localhost` first. **Rule:** Never deploy broken local code hoping the cloud will fix it. |
| **4:00 – 4:40** | **Deploy & Verify Live** | **4:00–4:15:** Push to GitHub; deploy DB (if needed) -> Backend (if needed) -> Frontend.<br>**4:15–4:30:** Set env vars, update CORS, run DB schema/seed.<br>**4:30–4:40:** Run Section 8 Live Verification (Incognito, persistence, console, mobile). |
| **4:40 – 5:00** | **Code Freeze & Demo Prep** | **Stop making risky code edits!** Pre-warm sleeping services, verify your local fallback still boots, record a quick backup video, and submit your links early. |

> **4:40 Code Freeze Rule:** Do not refactor code or add new libraries in the last 20 minutes. A clean, working core demo beats a half-broken "extra feature" every time.

---

## 11. Emergency Deployment Fallback and Local Demo Strategy

If cloud deployment fails near the deadline, venue Wi-Fi drops, or a third-party API goes down, stay calm and switch immediately to your backup plan.

### Scenario A: Backend Deployment Fails, Frontend Deploys Cleanly
- Keep the live frontend URL ready for UI inspection, and if your app has a **Safe Demo / Mock Mode** toggle (using static sample data when no API responds), enable it clearly as a fallback rather than showing a broken `500` screen.

### Scenario B: Cloud Deploy Is Completely Blocked -> 3-Step Local Fallback
Always keep `localhost` working cleanly throughout deployment edits so you can run this 3-step recovery in seconds:

1. **Connect Backup Internet (if needed for AI/DB calls):** Switch your Windows 11 laptop to your **phone hotspot** if venue Wi-Fi blocks ports or drops.
2. **Start Verified Local App in Windows PowerShell:**
   - *If single-app (e.g., Next.js or Vite):*
     ```powershell
     npm run dev
     ```
   - *If separate Backend + Frontend (use two PowerShell tabs):*
     - Tab 1 (Backend, e.g., FastAPI): `.\.venv\Scripts\Activate.ps1; uvicorn main:app --reload --port 8000`
     - Tab 2 (Frontend): `npm run dev`
3. **Open `http://localhost:<port>`** with pre-seeded sample inputs ready to paste.

### Scenario C: Total Laptop / Network Emergency -> Backup Video
- Around **4:45**, record a **60-to-120-second screen recording** of your working app (using **Windows Snipping Tool** record mode or **`Win + Alt + R`** via Xbox Game Bar) showing the main user journey, persistence across reload, and mobile view.
- Keep 3–4 clean screenshots in a local folder as well so you always have visual proof even if live Wi-Fi dies during your pitch.

---

## 12. Final Deployment Sign-Off Checklist

Complete this final check before submitting your hackathon form:

### Secret & GitHub Safety
- [ ] `.env`, `.env.local`, and private key files are **not** tracked by Git (`git status` is clean).
- [ ] `.env.example` lists **variable names only** (never real API keys or passwords).
- [ ] No private AI keys, DB passwords, or `service_role` keys appear inside `VITE_*` or `NEXT_PUBLIC_*` variables.

### Hosting & Production Config
- [ ] Hosting platform matches the actual stack (no SQLite/local file writes on ephemeral hosts).
- [ ] All required environment variables are added in Vercel / Netlify / Render dashboards.
- [ ] Backend CORS allows the exact live frontend origin (`https://...`) without breaking `localhost`.

### Live Public URL Verification
- [ ] Public URL loads with HTTP `200` in an **Incognito / Private** browser window.
- [ ] Main user journey works end-to-end on the live URL.
- [ ] Forms, buttons, and error states behave cleanly.
- [ ] Database/storage persistence verified across a full browser reload (`Ctrl + R`), if the app uses persistence.
- [ ] Zero red uncaught errors in Browser DevTools Console (`F12`).
- [ ] Mobile layout verified (`375 x 812` viewport or real phone) with no broken overflow.

### Fallback & Submission Readiness
- [ ] Local `localhost` version still starts and runs cleanly.
- [ ] Sleeping backend (if on Render free tier) pre-warmed 3–5 minutes before judging.
- [ ] Backup demo recording / screenshots saved locally.
- [ ] Official hackathon submission form checked for exact required links (Live URL, GitHub Repo URL, Demo Video/Slides if requested) and submitted **before** the deadline.
