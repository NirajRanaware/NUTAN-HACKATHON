# Hackathon Emergency Troubleshooting and Recovery Guide

Welcome! Things break in every hackathon—usually right when the clock feels tightest. This guide gives you **calm, step-by-step, safe recovery procedures** for a **5-hour AI-assisted vibe-coding hackathon** on **Windows 11** using **Windows PowerShell 5.1**, **Google Antigravity**, **Git**, **GitHub CLI**, **Node.js/npm**, and **Python**.

Every command below uses **Windows PowerShell 5.1 syntax**, explains **what it does before you run it**, and clearly separates **safe read-only diagnostic commands** from commands that **modify or delete files/data**.

> **Golden Rule of Emergency Recovery:**
> **Stop editing immediately when something breaks, read the actual error message from top to bottom, never run destructive reset/delete commands blindly, and never reinstall tools as your first guess.**

---

## Table of Contents

1. [Emergency Troubleshooting Fundamentals](#1-emergency-troubleshooting-fundamentals)
2. [First Five-Minute Emergency Procedure](#2-first-five-minute-emergency-procedure)
3. [Google Antigravity Troubleshooting](#3-google-antigravity-troubleshooting)
4. [Node.js and npm Troubleshooting](#4-nodejs-and-npm-troubleshooting)
5. [Python Troubleshooting](#5-python-troubleshooting)
6. [Frontend Troubleshooting](#6-frontend-troubleshooting)
7. [Backend and API Troubleshooting](#7-backend-and-api-troubleshooting)
8. [Database Troubleshooting](#8-database-troubleshooting)
9. [AI and External API Troubleshooting](#9-ai-and-external-api-troubleshooting)
10. [Git and GitHub Troubleshooting](#10-git-and-github-troubleshooting)
11. [Deployment Troubleshooting](#11-deployment-troubleshooting)
12. [Browser and Demo Troubleshooting](#12-browser-and-demo-troubleshooting)
13. [Common PowerShell Errors](#13-common-powershell-errors)
14. [Emergency Recovery Prompts for Antigravity](#14-emergency-recovery-prompts-for-antigravity)
15. [Five-Hour Emergency Decision Strategy](#15-five-hour-emergency-decision-strategy)
16. [Emergency Troubleshooting Quick Reference](#16-emergency-troubleshooting-quick-reference)
17. [Final Emergency Recovery Checklist](#17-final-emergency-recovery-checklist)

---

## 1. Emergency Troubleshooting Fundamentals

1. **Stay Calm & Identify the Real Failure:** Ask *"What exactly broke? Did the server crash, did a browser button fail, or did a deployment fail?"*
2. **Read the Exact Error Before Touching Code:** Scroll to the **first** red error line in PowerShell or Browser Console (`F12`). Copy that exact error text.
3. **Preserve Working Code:** Before trying any big fix, check `git status` so you know what already works and don't accidentally wipe good progress.
4. **Make One Change at a Time:** If you change three files and five settings at once, you won't know what fixed or broke the app. Change one thing -> test -> observe.
5. **Avoid Random Commands & Unnecessary Reinstalls:** Reinstalling Node, Python, `.venv`, or `node_modules` takes precious minutes and rarely fixes a typo, wrong folder, or missing `.env` key.

---

## 2. First Five-Minute Emergency Procedure

When your working app suddenly breaks mid-hackathon, run this **5-minute triage** before editing anything:

1. **Freeze Risky Edits:** Stop asking AI to add new features or rewrite whole folders.
2. **Read Terminal & App Logs:** Look at the frontend terminal, backend terminal, and Browser Console (`F12`).
3. **Check Git Status (Read-Only Diagnostic):**
   *What this does:* Lists which files were modified or created since your last commit.
   ```powershell
   cd C:\NUTAN-HACKATHON
   git status --short
   ```
4. **Check Recent Working Milestones (Read-Only Diagnostic):**
   *What this does:* Shows your last 5 saved snapshots so you know where your last clean version lives.
   ```powershell
   git log -n 5 --oneline
   ```
5. **Save Working Parts Safely:** If you have good uncommitted code mixed with one broken edit, inspect changes first with `git diff` (read-only) before deciding what to keep or restore.
6. **Prioritize the Core MVP:** Focus exclusively on restoring the **main demo path** first. Optional features can wait—or be hidden.

---

## 3. Google Antigravity Troubleshooting

| Situation | What Went Wrong | Safe Recovery Action |
| --- | --- | --- |
| **Agent stops responding / hangs** | Long context, network hiccup, or waiting on a background server command. | Wait briefly; if stuck, stop/start a clean focused turn rather than spamming duplicate prompts. |
| **Agent edits unexpected files** | Prompt was too broad (*"fix the whole app"*). | Run `git status --short` and `git diff` immediately to inspect every changed file. |
| **Agent keeps generating broken code** | You kept replying *"still broken"* without pasting the actual error or inspecting files. | Stop! Paste the exact PowerShell/Browser error and tell Antigravity to **read the relevant file first without editing**. |
| **Context becomes huge or confusing** | Too many back-and-forth errors piled up in one chat. | Summarize the current working state and exact single bug in a clean message (or `/compact`), naming only the relevant files. |
| **Terminal command fails** | Often Linux bash syntax (`&&`, `rm -rf`) ran in PowerShell 5.1, or wrong working folder. | Remind Antigravity: *"Use Windows PowerShell 5.1 syntax (`;` instead of `&&`) and verify current directory first."* |
| **App broke right after an AI edit** | Recent diff introduced a typo, bad import, or removed working code. | Run `git diff` to see the exact lines changed, then revert only that broken edit. |

### Best Practices for Repair Prompts
- **Inspect Before Editing:** Always ask Antigravity to read the error and relevant lines first before modifying files.
- **Require Summaries & Verification:** End repair prompts with: *"Summarize every file you changed and verify the app/build works after the edit."*

---

## 4. Node.js and npm Troubleshooting

Run **safe read-only diagnostics** first to see what is actually wrong:

```powershell
# Check current folder (make sure package.json is in this folder!)
Get-Location
Test-Path package.json

# Check Node and npm availability and versions
Get-Command node, npm -ErrorAction SilentlyContinue
node -v
npm -v

# Validate package.json syntax without modifying anything
Get-Content package.json -Raw | ConvertFrom-Json | Select-Object name, scripts
```

- **`node` or `npm` not recognized:** Open a fresh PowerShell window (new `PATH` changes need a new window) or check where Node is installed before reinstalling anything.
- **Dependency install failures / `Missing module`:** Confirm you are inside the folder that actually has `package.json` (e.g., `frontend/` vs root). Read the exact missing package name in the error.
- **Version incompatibilities:** Check if `package.json` specifies an `"engines"` Node version.
- **`package.json` errors:** The `ConvertFrom-Json` diagnostic above immediately catches stray commas or broken quotes.
- **Port already in use (`EADDRINUSE`):**
  *Diagnostic (read-only):* Find which process ID (`OwningProcess`) is holding a port such as `5173` or `3000`:
  ```powershell
  Get-NetTCPConnection -LocalPort 5173 -ErrorAction SilentlyContinue | Select-Object LocalPort, State, OwningProcess
  ```
  *Note:* First check if another terminal tab is still running your server and press **`Ctrl + C`** there. Only stop a lingering background PID (`Stop-Process -Id <PID>`) after confirming it is your old dev server—stopping unknown system processes can close unrelated apps!

---

## 5. Python Troubleshooting

Run **safe read-only diagnostics** first:

```powershell
# Check current folder and which Python interpreter is active
Get-Location
Get-Command python, py -ErrorAction SilentlyContinue
python --version
py --version
```

- **`python` not recognized:** Try `py --version` (the standard Windows Python Launcher) or check if your virtual environment is activated.
- **Virtual environment activation (`.venv`):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
  *Check active interpreter (read-only):*
  ```powershell
  python -c "import sys; print(sys.executable)"
  ```
  *(If PowerShell blocks `.ps1` script activation with a policy error, you can either run `.\.venv\Scripts\python.exe` directly or allow local scripts for your user: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.)*
- **`ModuleNotFoundError` / Wrong interpreter selected:** 90% of the time, `.venv` wasn't activated so global Python ran instead! Activate `.venv` and check installed packages with `python -m pip list` (read-only) before installing anything.
- **Flask / FastAPI startup errors:**
  - Confirm you are in the backend folder containing `main.py` or `app.py`.
  - Check exact module/app variable name (`uvicorn main:app --reload` vs `app:app`).
  - Check for missing `.env` variables read at startup.
- **Port conflicts:** Use `Get-NetTCPConnection -LocalPort 8000` (read-only) to see if an old server tab is still open.

---

## 6. Frontend Troubleshooting

Press **`F12`** in your browser to open **Developer Tools** (**Console**, **Network**, and **Elements** tabs):

| Problem | Where to Look | Common Cause & Fix |
| --- | --- | --- |
| **Blank white page** | **Console** tab (`F12`) | Uncaught JS error (e.g., `Cannot read properties of undefined`) or wrong Output Directory (`dist` vs `.`). Guard optional values (`items?.length`) and fix Console error #1. |
| **JavaScript errors** | **Console** tab | Missing prop, `null` API response, or `JSON.parse` on non-JSON text. Add safe null checks and `try/catch`. |
| **CSS not loading** | **Network** tab (filter `CSS`) | Broken stylesheet path, wrong base path, or Tailwind config mismatch. Look for red `404` CSS requests. |
| **Broken navigation (`404` on refresh)** | Browser address bar / Network | Client-side React Router routes need SPA rewrites (`_redirects` on Netlify or `vercel.json` on Vercel). |
| **API request failures / CORS** | **Console** & **Network** tab | Backend is stopped, URL points to wrong port, or backend CORS header lacks your exact frontend origin. |
| **Responsive layout broken** | **Elements** + Device Toolbar (`Ctrl + Shift + M`) | Fixed pixel widths (`w-[600px]`) overflowing `375px` mobile screens. Replace with responsive classes (`w-full max-w-xl`) and `overflow-x-auto` on tables. |

---

## 7. Backend and API Troubleshooting

Test the backend directly from **Windows PowerShell** (read-only / safe test) so you know immediately whether the bug is in the frontend or backend:

```powershell
# Safe health-check test (replace PORT with your backend port)
Invoke-WebRequest -Uri "http://localhost:8000/health" -Method Get | Select-Object StatusCode, Content
```

- **Backend does not start:** Read the **first** error in the backend terminal (missing `.env` variable, syntax error, wrong port, or bad import).
- **Incorrect endpoint (`404`):** Compare the exact path your frontend requests (`/api/tasks`) with the exact route registered in Express/Flask/FastAPI (`/tasks` vs `/api/tasks`).
- **Status code quick check:**
  - `400` / `422`: Bad or missing JSON fields / wrong `Content-Type: application/json`.
  - `401` / `403`: Missing/invalid auth token or insufficient role permission.
  - `404`: Wrong URL path or record ID doesn't exist.
  - `409`: Duplicate unique value (e.g., email already exists).
  - `429`: Rate limit hit—stop rapid loops!
  - `500`: Unhandled backend crash—look at the backend terminal traceback!
- **Frontend cannot connect:** Confirm backend is running, port matches `.env` (`VITE_API_URL`), and CORS includes your exact frontend origin (`http://localhost:PORT`).

---

## 8. Database Troubleshooting

> **Data-Loss Warning:** **Never** run `DROP TABLE`, `TRUNCATE`, `DELETE` without `WHERE`, or database reset scripts on live/production demo data right before judging! Always inspect first.

- **Database connection errors:** Confirm database service is running (if local) or `DATABASE_URL` in `.env` is accurate and includes `?sslmode=require` for cloud PostgreSQL.
- **Missing tables (`relation "..." does not exist`):** Run your `CREATE TABLE IF NOT EXISTS` (`schema.sql`) script on the target database (especially on cloud DBs like Supabase!).
- **Incorrect database path (SQLite):** Relative paths like `./app.db` break when you launch Python from a parent folder. Run from the expected folder or use an explicit path / cloud PostgreSQL.
- **Invalid SQL queries:** Test the SQL query cleanly, verify column/table names match `schema.sql`, and always use parameterized placeholders (`$1`, `%s`, `?`).
- **Data not persisting:**
  - Did raw Python SQL code forget `conn.commit()`?
  - Are you storing data only in React `useState` (resets on refresh)?
  - Are you writing local SQLite/JSON on a free ephemeral cloud host (resets on restart/redeploy)? Switch to managed PostgreSQL!
- **Backup precaution:** Keep a clean copy of `schema.sql` and non-sensitive sample `seed.sql` so you can rebuild empty test data safely if needed.

---

## 9. AI and External API Troubleshooting

- **Invalid API key (`401`/`403`):** Confirm the key exists in `.env` (or host dashboard) under the exact variable name your code reads, and restart your local server after editing `.env`. **Never log or print the key!**
- **Rate limits (`429`):** Check for accidental loops in React `useEffect`, pause briefly, and keep prompts concise.
- **Network timeout:** Set an explicit `10–15` second timeout on backend HTTP calls and show a clear loading + retry UI.
- **Incorrect model or endpoint:** Check the provider's official documentation for exact current model IDs and endpoint URLs.
- **Unexpected AI response:** Wrap JSON parsing in `try/catch`—if an AI returns markdown backticks or extra text, handle it gracefully instead of crashing with `500`.
- **Missing environment variables:** Compare `.env` against `.env.example`.
- **Safe fallback behavior:** If an external AI/API is unavailable during demo, return a clean error message or switch cleanly to an **honestly labeled Demo Mode fallback** (never disguise mock data as live API output).

---

## 10. Git and GitHub Troubleshooting

| Problem | Safe Diagnostic Command | Safe Recovery Step |
| --- | --- | --- |
| **Auth failure (`403`)** | `gh auth status` | Run `gh auth login` or update GitHub credentials in Windows Credential Manager. |
| **Rejected push** | `git status -sb` | Run `git pull --rebase origin main` (or `git pull origin main`), resolve conflicts if any, then `git push`. |
| **Merge conflict** | `git status --short` | Open `both modified:` files, keep desired code, remove `<<<<<<<` / `=======` / `>>>>>>>` markers, test app, then `git add` & `git commit`. |
| **Accidental staging** | `git status --short` | **Safe:** `git restore --staged <file>` unstages without deleting your edits. |
| **Wrong branch** | `git branch --show-current` | Switch cleanly with `git switch main` (or merge your branch into `main`). |
| **Missing remote** | `git remote -v` | Add it with `git remote add origin <YOUR-REPO-URL>`. |
| **Accidentally committed secrets** | `git log -n 3 --stat` | **1. Immediately revoke/rotate the leaked key** in the provider dashboard! 2. Remove from tracking (`git rm --cached .env`) & add to `.gitignore`. |

### Destructive Git Warnings (Avoid Unless Certain!)
- **`git restore <file>`:** **Permanently discards uncommitted local edits** in `<file>`. Inspect with `git diff <file>` first!
- **`git reset --hard`:** **Permanently destroys all uncommitted changes** across the repo. Avoid in emergencies unless you explicitly want to erase local edits!
- **`git push --force`:** **Rewrites remote history** and can delete teammates' work. **Never** use as a routine fix—use `git revert <commit-hash>` to undo a pushed commit safely.

---

## 11. Deployment Troubleshooting

1. **Build fails on cloud host:** Read the **Build Logs** tab carefully. Most common Windows-to-Linux bug: case-sensitive filenames (`import Card from './card'` fails on Linux when the file is `Card.tsx`).
2. **Missing environment variables:** Add every variable from `.env.example` in Vercel/Netlify/Render dashboards, then **trigger a fresh redeploy** (frontend `VITE_*` / `NEXT_PUBLIC_*` vars are baked at build time!).
3. **Starts locally, fails online:** Check for hardcoded `http://localhost:...` URLs in frontend fetches, missing CORS origin on backend, or missing `schema.sql` tables on production DB.
4. **Backend/frontend URL mismatch:** Verify `VITE_API_URL` / `NEXT_PUBLIC_API_URL` matches your live backend URL with **no trailing slash** unless expected.
5. **Database persistence issues:** Local SQLite/JSON wipes on free ephemeral hosts—use managed PostgreSQL (e.g., Supabase).
6. **Hosting port config (Render):** Ensure backend binds to `0.0.0.0` and `$PORT` (`process.env.PORT` in Node, `--host 0.0.0.0 --port $PORT` in Python).
7. **Domain & HTTPS errors:** Ensure an `https://` frontend never calls an insecure `http://` backend (blocked as mixed content).
8. **Verify the Real Public URL:** Always test your live URL in an **Incognito (`Ctrl + Shift + N`)** window!

---

## 12. Browser and Demo Troubleshooting

- **App doesn't load / shows stale version:** Press **`Ctrl + Shift + R`** (hard refresh) or test in an **Incognito window** (`Ctrl + Shift + N`) to bypass stale browser cache.
- **Login failure during demo:** Confirm demo account exists in the production database (not just local DB!) and keep a 1-click demo credential ready in Notepad.
- **Broken user journey / missing demo data:** Keep a small clean `seed.sql` or safe demo seed ready, and test the exact click sequence 10 minutes before judging.
- **Slow response on Render:** Open your live URL **3–5 minutes before judging** to wake up sleeping free-tier servers.
- **Backup screenshots & screen recording:** Capture 3–4 clean screenshots and a short screen recording (`Win + Alt + R` or Snipping Tool) where permitted by event rules.
- **Local demo fallback:** If venue Wi-Fi or cloud hosting fails, switch to your **phone hotspot** (if needed for APIs) and present your verified **`localhost`** backup tab cleanly!

---

## 13. Common PowerShell Errors

| PowerShell Error | Why It Happened | Safe Fix |
| --- | --- | --- |
| **`'xyz' is not recognized...`** | Tool isn't installed, isn't in `$env:PATH`, or `.venv` isn't activated. | Check `Get-Command xyz` or activate `.\.venv\Scripts\Activate.ps1`; open a new PowerShell window after installs. |
| **`Access is denied` / file in use** | A running dev server or open app locks the file, or you are writing to a system folder. | Stop running servers in PowerShell with `Ctrl + C` first; stay inside `C:\NUTAN-HACKATHON`. |
| **`Cannot find path '...'`** | You are in the wrong folder, or a folder path with spaces lacks quotes. | Check `Get-Location`, `cd` to the right folder, and wrap paths with spaces in `"quotes"`. |
| **Unexpected token / quoting error** | Mixed single/double quotes, or used bash `&&` instead of PowerShell `;`. | Use `;` to separate commands in PowerShell 5.1; use `"..."` when expanding `$env:VAR`. |
| **Command ran in wrong folder** | Ran `npm run dev` in `C:\NUTAN-HACKATHON` instead of `frontend/`. | Always run `Get-Location` and `Get-ChildItem` before install/start commands. |
| **Copied ```` ```powershell ```` lines** | Pasted Markdown code-fence backticks directly into PowerShell! | Copy **only** the commands inside the code block—never the triple backticks (```` ``` ````). |

---

## 14. Emergency Recovery Prompts for Antigravity

Copy, fill in the brackets, and send to Google Antigravity whenever you hit a wall:

### 1. Diagnose Without Editing
> "Do NOT edit any files yet. Inspect `[file path or area]` and explain why this exact error is happening: `[paste exact error]`. List the exact files and lines involved."

### 2. Fix a Specific Error
> "Fix ONLY this bug: `[paste exact error]` occurring when `[exact user action]`. Keep all existing working features untouched. Summarize every file you changed and verify the fix."

### 3. Restore the Last Working State
> "Inspect `git status` and `git diff` first without deleting anything. Help me undo only the broken changes in `[file]` while preserving my working code in `[other file]`."

### 4. Investigate a Broken Frontend
> "The frontend shows `[blank page / console error: paste error]`. Inspect the entry file, component, and build config, explain the root cause, and verify `npm run build` passes after fixing."

### 5. Investigate a Backend / API Issue
> "When calling `[METHOD /api/path]`, the server returns `[status code + error]`. Inspect the route handler, request validation, and `.env.example` variable names (do not print real secrets), fix the root cause, and test the endpoint."

### 6. Diagnose Deployment Failure
> "My app works on `localhost` but fails on `[Vercel / Netlify / Render]` with `[paste build or runtime log error]`. Inspect config files, case-sensitive imports, `$PORT`, CORS, and env var names, and tell me the minimal fix."

### 7. Review Changes Before Accepting
> "Run a read-only summary of all modified files (`git status --short` and `git diff --stat`), verify no `.env` or secrets are exposed, and confirm the main user journey still works."

---

## 15. Five-Hour Emergency Decision Strategy

When the clock is ticking down, use this triage rule:

- **Fix the Bug (Worth It):** If it breaks the **#1 judge demo journey** and the error message is clear (fixable in `< 15 minutes`).
- **Simplify the Feature:** If a complex filter, chart, or multi-step form keeps breaking, replace it with a clean, reliable simpler version (e.g., 1 form instead of a 4-step wizard).
- **Cut Broken Optional Extras:** If a secondary tab, animation, or bonus API integration is broken at `4:15`, **remove or hide the broken button** so judges only see polished working features!
- **Switch to Safe Fallback:** If an external API hits rate limits or venue Wi-Fi blocks cloud deploys, enable your honestly labeled demo fallback or verified `localhost` demo.
- **Hard Feature Freeze (`~4:35–4:40`):** Stop adding *anything* new. Protect the working Minimum Viable Product!

---

## 16. Emergency Troubleshooting Quick Reference

| Symptom | First Safe Diagnostic Action | Safe Read-Only PowerShell Command |
| --- | --- | --- |
| **App won't start** | Check folder & read first red error line | `Get-Location; Get-ChildItem` |
| **Port already in use** | Find which PID holds the port | `Get-NetTCPConnection -LocalPort 8000` |
| **Python module missing** | Check which Python interpreter is active | `python -c "import sys; print(sys.executable)"` |
| **Node/npm missing package** | Confirm `package.json` is in current folder | `Test-Path package.json; npm run` |
| **Frontend blank / broken** | Press `F12` -> read Console error #1 | *(Browser DevTools Console)* |
| **API call fails (`4xx`/`5xx`)** | Test backend directly from PowerShell | `Invoke-WebRequest -Uri "http://localhost:8000/health"` |
| **Git messed up after AI edit** | Inspect modified files before touching anything | `git status --short; git diff --stat` |
| **Secret safety check** | Confirm `.env` is ignored by Git | `git check-ignore -v .env` |
| **Live URL fails after deploy** | Test in Incognito (`Ctrl + Shift + N`) & check host logs | `Invoke-WebRequest -Uri "https://your-app.example.com"` |

---

## 17. Final Emergency Recovery Checklist

Run through these 8 checks once you stabilize the app:

- [ ] **App Starts Cleanly:** Frontend/backend start reliably with zero startup crashes.
- [ ] **Main User Journey Works:** End-to-end #1 demo flow passes from input to output.
- [ ] **Backend Responds:** Health check and core endpoints return expected `200`/`201` responses.
- [ ] **Database Works (If Used):** Records save and remain visible after refreshing the page.
- [ ] **Critical APIs / Fallback Ready:** Live APIs work or an honestly labeled Safe Demo Fallback is active.
- [ ] **GitHub Updated Safely:** Working code is cleanly committed/pushed (zero `.env` or secret files).
- [ ] **Deployment URL Verified:** Live Public URL tested in an Incognito browser window (or `localhost` fallback ready if blocked).
- [ ] **Demo Backup Ready:** `localhost` backup tab + sample inputs + screenshots/recording ready for judging.
