# Nutan Vibe Coding Hackathon — Event-Day Master Checklist

Welcome! This is your step-by-step survival guide and checklist for the **Nutan Vibe Coding Hackathon**. It is built for a **5-hour (300-minute)** sprint using **Google Antigravity** and the reusable toolkit in this workspace.

> **Golden Rule Before You Begin:**
> **Do NOT start coding until the problem statement is understood and your MVP scope is approved.** Spending the first hour planning saves three hours of panicked fixing later.

---

## Five-Hour Master Timeline Table

| Time Window | Duration | Phase | Primary Goal | Toolkit Helper |
| --- | --- | --- | --- | --- |
| **Before Event** | Pre-event | Setup & Readiness | Laptop, tools, accounts, and workspace ready | `.gitignore`, `templates/` |
| **0:00 – 0:25** | 25 min | Understand the Problem | Read official prompt, users, constraints & rubric | `prompts/01-problem-statement-analysis.md` |
| **0:25 – 1:00** | 35 min | Stack, UI/UX & Architecture | Pick simplest stack, design UI & API/DB plan | `prompts/02-...` & `prompts/03-...` |
| **1:00 – 3:25** | 145 min | Build the Real MVP | Build working vertical slice + core features in milestones | `prompts/04-full-stack-development.md` |
| **3:25 – 4:05** | 40 min | Test & Debug Everything | Test live user journeys, forms, APIs, mobile & errors | `prompts/05-testing-and-debugging.md` |
| **4:05 – 4:40** | 35 min | Deploy & Push to GitHub | Deploy live, verify public URL, polish README & push | `prompts/06-...` & `prompts/07-...` |
| **4:40 – 5:00** | 20 min | Demo & Submission Prep | Rehearse 2-min pitch, check backup demo & submit form | `templates/FINAL-SUBMISSION-CHECKLIST.md` |

---

## 1. Before the Event (Prep Day / Morning Setup)

Get these sorted *before* the hackathon clock starts so you never waste build minutes installing basics.

### Hardware & Environment
- [ ] Laptop fully charged + bring your **laptop charger** and power extension/adapter if available.
- [ ] Phone hotspot tested as a backup in case venue Wi-Fi drops or blocks ports.
- [ ] Headphones ready if you need focus during building or recording a video.

### Accounts & Tools
- [ ] Signed into **Google Antigravity** and confirmed your model/workspace works normally.
- [ ] Signed into **GitHub** in your browser and authenticated Git on your machine (`git --version`, `git config user.name`, `git config user.email`).
- [ ] Hosting & database accounts ready if you plan to deploy (for example, **Vercel**, **Render**, or **Supabase**—only use what fits the problem on event day).
- [ ] Core runtimes installed and verified in PowerShell (for example, `node -v`, `npm -v`, `python --version`, `pip --version`).

### Workspace Readiness (`NUTAN-HACKATHON`)
- [ ] Confirm your toolkit folders exist: `prompts/`, `templates/`, `.agents/skills/`, and root `.gitignore`.
- [ ] Confirm you know where your reusable files live:
  - `prompts/01` through `prompts/07` for each phase.
  - `templates/PROBLEM-STATEMENT-TEMPLATE.md`, `templates/README-TEMPLATE.md`, `templates/ENV-TEMPLATE.txt`, `templates/GITIGNORE-TEMPLATE.txt`, `templates/API-DOCUMENTATION-TEMPLATE.md`, and `templates/FINAL-SUBMISSION-CHECKLIST.md`.
- [ ] Keep any personal API keys in a safe local password manager—**never** paste keys into workspace files tracked by Git.

---

## 2. First 25 Minutes (0:00 – 0:25) — Understand the Problem Statement

> **Stop & Think Rule:** Keep your hands off application code during these 25 minutes. Do not assume the technology stack, APIs, or judging criteria—read what the organizers actually give you.

### Read & Capture Official Rules
- [ ] Copy the exact, unedited official problem statement into a notes file using `templates/PROBLEM-STATEMENT-TEMPLATE.md`.
- [ ] Record the **exact submission deadline**, **time zone**, **required deliverables** (GitHub link, live URL, slides, or demo video), and **official evaluation criteria** (write `"Not specified"` if organizers did not publish a rubric—never guess).
- [ ] Check if organizers mandate any specific technology, dataset, or API.

### Analyze with Antigravity (Prompt 01)
- [ ] Paste the problem statement into `prompts/01-problem-statement-analysis.md` and ask Antigravity to analyze it **without writing code**.
- [ ] Verify you can explain in 2 simple sentences:
  - **Who** the target users are and what pain point they face.
  - **What** the root cause of the real-world problem is.
  - **What** the expected outcome looks like for the user.
- [ ] Review all `[ASSUMPTION]` tags from the AI and ask organizers right away if a critical requirement is unclear.

### Lock Essential MVP vs. Optional Features
- [ ] Write down **Essential MVP Features** (the smallest set of features needed to prove the solution works end-to-end in a 2-minute live demo).
- [ ] Move everything else into an **Optional / Stretch Features** list—do **not** touch optional features until the core MVP is built, tested, and working.
- [ ] **Approval Gate:** Confirm your MVP scope out loud (or with your team) before moving to design and architecture.

---

## 3. Next 35 Minutes (0:25 – 1:00) — Stack, UI/UX & Architecture Plan

### Pick the Simplest Suitable Stack
- [ ] Choose technologies you and your team can debug easily under pressure—do not pick unfamiliar frameworks, microservices, or complex infrastructure.
- [ ] Verify whether you need:
  - Frontend only, OR Frontend + Backend API + Database.
  - User login (skip complex auth if a single demo workspace is allowed and fits the problem).
  - External AI/third-party APIs (plan a clearly labeled **Safe Demo / Fallback Mode** in case a key is missing or rate-limited).

### Plan UI/UX (Prompt 02)
- [ ] Run `prompts/02-ui-ux-design-planner.md` using your approved Problem Analysis (no code yet).
- [ ] Confirm the minimum pages/screens needed (aim for **1–4 clear views**), mobile + desktop layout plan, and real **loading, empty, success, and error** states.
- [ ] Check Stage B self-critique so the UI looks purposeful for the problem rather than a generic cluttered dashboard.

### Plan Technical Architecture & Initialize Safe Repo (Prompt 03)
- [ ] Run `prompts/03-project-architecture-planner.md` using your approved Problem Analysis + UI/UX plan.
- [ ] Review the folder structure, database schema, API endpoints, environment variable names, and 5-hour milestones.
- [ ] Create your new project folder (for example inside `practice-projects/<your-project-name>/` or a clean repo directory) and set up `.gitignore` from `templates/GITIGNORE-TEMPLATE.txt` **before** creating any `.env` file.
- [ ] Create `.env.example` with placeholder names only (using `templates/ENV-TEMPLATE.txt` as a reference). Keep real keys only in local `.env` / `.env.local`.

---

## 4. Main 145 Minutes (1:00 – 3:25) — Build the MVP in Checkpoints

Use `prompts/04-full-stack-development.md` and build in small milestones. **Verify each piece works before starting the next.**

### Milestone A: Working Foundation (~30 min | 1:00 – 1:30)
- [ ] Scaffold the project structure and install only needed packages.
- [ ] Start the local app/server and verify a basic page and backend health check (`/health`) actually load with zero errors.
- [ ] **Git Checkpoint 1:** Run `git status` (make sure `.env` is NOT listed), then commit your clean skeleton (`chore: initial project scaffold and env example`).

### Milestone B: Real Backend, Database & Core Logic (~50 min | 1:30 – 2:20)
- [ ] Implement real backend endpoints, input validation, and database/storage operations.
- [ ] Integrate any required external APIs on the **server side only** (never expose secret keys in frontend code).
- [ ] If using sample/seed data for demo readiness, **label it clearly as synthetic/sample demo data** in code and UI.
- [ ] Test endpoints directly (using PowerShell `Invoke-RestMethod` or `curl`) to confirm real requests and database persistence work.
- [ ] **Git Checkpoint 2:** Check `git status` and commit working backend logic (`feat: add core backend api and persistence`).

### Milestone C: Real Frontend Connected End-to-End (~65 min | 2:20 – 3:25)
- [ ] Build the primary MVP pages and connect every button and form to real backend APIs/logic.
- [ ] **No Fake Shortcuts:** Never add dead buttons, disconnected forms, fake analytics charts, or hardcoded success messages pretending to be live API calls.
- [ ] Implement real **loading**, **empty**, **success**, and **error** states on every core view.
- [ ] Confirm the #1 main user journey works end-to-end on `http://localhost:...` and survives a page reload.
- [ ] **Git Checkpoint 3:** Verify `.env` is ignored, then commit the working MVP (`feat: connect frontend user journey to backend`).

*(Only if you finish Milestone C early with time to spare: add one high-value Optional feature without breaking the main journey.)*

---

## 5. Next 40 Minutes (3:25 – 4:05) — Test & Debug Thoroughly

Use `prompts/05-testing-and-debugging.md` (and the `webapp-testing` skill if testing a web app with Playwright). **Test the actual running app—never assume code works just because it looks right.**

### Functional & End-to-End Checks
- [ ] Restart the app cleanly and confirm both frontend and backend start without crashing.
- [ ] Walk through the **entire main user journey** from start to finish with realistic inputs.
- [ ] Click every visible button, navigation link, modal, tab, and filter—verify none are broken or disconnected.
- [ ] Test forms with **empty fields**, **wrong formats**, and **unusual/long inputs** to verify validation and clear error messages.
- [ ] Confirm data saves to and loads from the database/storage after refreshing the browser.
- [ ] Test **Safe Demo / Fallback Mode** (if applicable) to confirm the app still works gracefully if an external API is unavailable.

### Quality, Responsiveness & Safety Checks
- [ ] Open Browser DevTools (`F12`) -> **Console** and **Network** tabs while testing; fix uncaught JavaScript errors and unexpected `4xx`/`5xx` API failures.
- [ ] Check backend terminal/server logs for unhandled exceptions.
- [ ] Test layouts on **Desktop**, **Tablet (~768px)**, and **Mobile (~375px)**—verify no clipped buttons or sideways scrolling.
- [ ] Test basic keyboard navigation (`Tab`, `Enter`, `Esc`) and readable text contrast.
- [ ] Run existing automated tests / linters / `npm run build` (or equivalent production build check) and record **only tests you actually ran and saw pass**.
- [ ] Scan files to confirm zero API keys, passwords, or `.env` files are tracked by Git.
- [ ] **Git Checkpoint 4:** Commit verified bug fixes (`fix: resolve validation, responsive, and console errors`).

---

## 6. Next 35 Minutes (4:05 – 4:40) — Deploy, Verify Live URL & Push to GitHub

Use `prompts/06-deployment-engineer.md` and `prompts/07-github-and-documentation.md`.

### Deploy & Verify Live (If Deploying Publicly)
- [ ] Run a local production build first (`npm run build` / equivalent) to catch build-only errors early.
- [ ] Deploy frontend and backend to stack-appropriate hosts (for example, **Vercel** for compatible frontends, **Render** for standalone backend servers, **Supabase** for persistent cloud DB/storage if needed).
- [ ] Set production environment variables securely in the hosting dashboard (including production `CORS` origins and API base URL—never commit secrets).
- [ ] Check whether your database is **persistent** (remember: local SQLite/JSON files on free ephemeral servers can reset on sleep or redeploy).
- [ ] **Verify the Live Public URL Yourself:** Open the deployed URL in an incognito/fresh browser tab, run the main user journey end-to-end, and check mobile layout. **Never claim deployment worked without testing the live URL.**
- [ ] Confirm your **local version (`localhost`) still runs cleanly** as an emergency backup!

### Finalize GitHub Repository & Documentation
- [ ] Write or update `README.md` using `templates/README-TEMPLATE.md` with:
  - Problem, solution, actually implemented features, tech stack, and architecture.
  - Verified setup & run instructions, `.env.example` variable names, live URL (if deployed), and actual test results.
  - Honest known limitations (and clearly labeled synthetic demo data if used).
- [ ] Verify `.gitignore` blocks `.env`, `node_modules/`, `.venv/`, build folders, and logs.
- [ ] Check `git status` and `git diff` one last time to verify **zero secrets, passwords, or `.env` files** are staged.
- [ ] Commit documentation (`docs: add README, env example, and verified demo instructions`) and push safely (`git push`—**never** `git push --force`).
- [ ] Open your GitHub repository URL in a browser to verify files, `README.md` formatting, and repository visibility (Public if required by rules).

---

## 7. Final 20 Minutes (4:40 – 5:00) — Demo Prep & Final Submission

Stop editing core code unless fixing a show-stopping crash. Focus 100% on a smooth, honest presentation and accurate submission.

### Prepare a Crisp 2-Minute Demo
- [ ] **Problem (20 sec):** Explain the real-world problem and who struggles with it in plain language.
- [ ] **Solution & Live Demo (60 sec):** Walk through the working main user journey step-by-step on the live URL (or local backup). Keep sample inputs ready to paste fast.
- [ ] **Unique Value & Tech Stack (25 sec):** Highlight why your solution helps users and briefly explain your stack/architecture simply.
- [ ] **Honest Results & Limitations (15 sec):** Share what works end-to-end, any clearly labeled synthetic data or demo mode, and realistic next steps.
- [ ] Keep **both** tabs pre-loaded before your turn: the live deployed URL **and** a running `localhost` backup (plus a quick screen recording if allowed).
- [ ] If your backend is on a free tier that sleeps, open/ping the live URL **2 minutes before** presenting to wake it up.

---

## 8. Emergency Troubleshooting Playbook

Stay calm—almost every hackathon crisis has a fast, safe fix:

| Emergency | What to Do Immediately |
| --- | --- |
| **Broken Dependencies (`npm` / `pip` errors)** | Delete only the broken local environment/lock conflict if needed (`node_modules` or `.venv`), verify runtime version (`node -v` / `python --version`), reinstall cleanly, or switch to a simpler standard library/package. |
| **Server Crashes or Port Already in Use** | Read the exact terminal error line first (missing env var, syntax typo, or port conflict). Kill the old stuck process or start on a clean port (`3001` / `8001`), and test `/health`. |
| **External API Key Missing, Slow, or Rate-Limited** | Switch to your **Safe Demo / Fallback Mode** with clearly labeled sample/synthetic responses so the workflow still runs cleanly—never pretend offline fallback data is live API output. |
| **Deployment Fails at the Last Minute** | Do **not** spend the final 20 minutes rewriting architecture for hosting. Keep your working `localhost` app intact, verify it runs smoothly, and document local run instructions clearly in `README.md`. |
| **Time Is Running Out (Under 45 Min Left)** | Freeze all new features immediately. Cut optional features, fix only critical-path bugs blocking the main user journey, verify `README.md` + `.gitignore` + secret safety, and rehearse your demo. |

---

## 9. Final Submission Checklist

Use `templates/FINAL-SUBMISSION-CHECKLIST.md` for full sign-off, and verify every item here right before clicking **Submit**:

- [ ] **Official Deadline & Rules Checked:** Confirmed submission deadline, timezone, and required fields from official hackathon instructions.
- [ ] **Main User Journey Verified:** Core flow runs end-to-end without critical errors (on live URL and/or `localhost` backup).
- [ ] **No Fake Features or Misleading Claims:** Every demonstrated feature works as described; synthetic demo data is clearly labeled.
- [ ] **Secrets Protected:** Zero `.env` files, API keys, or passwords committed to GitHub or written in `README.md`.
- [ ] **GitHub Repo Verified:** Repository URL opens cleanly, `README.md` is accurate, and `.env.example` lists required variable names only.
- [ ] **Submission Form Complete:** Submitted exact GitHub URL, verified live demo URL (if deployed), team member details, and video/screenshots (if required).
- [ ] **Backup Demo Ready:** Working `localhost` server tested and ready on your laptop right before judging.

---

## 10. Rules for Using Google Antigravity Efficiently

Get higher-quality results faster without breaking your app:

1. **Follow the 7-Prompt Pipeline in Order:** Use `prompts/01` -> `02` -> `03` -> `04` -> `05` -> `06` -> `07` so you never jump into messy code before the problem and plan are clear.
2. **Keep Prompts Small & Focused:** Ask Antigravity to build **one milestone at a time** (backend endpoint -> test -> connect UI -> test) instead of generating 30 files at once.
3. **Give Exact Context:** Paste only the relevant approved plan, error traceback, or file path when asking for a fix—clear context prevents wrong guesses.
4. **Always Verify After Edits:** Never assume generated code works. Ask Antigravity (or run in PowerShell) to start the server, hit the endpoint, or run Playwright via `webapp-testing` and show real command output.
5. **Reject Overengineering Early:** If a suggestion adds Docker, microservices, complex Redux setups, or unneeded libraries for a 5-hour MVP, tell Antigravity to simplify.
6. **Protect Working Code with Git:** Commit after every working milestone so you can safely revert (`git checkout` / `git restore`) if an experimental edit breaks things.
7. **Demand Honest Output:** Instruct the agent to clearly separate **verified facts** from **`[ASSUMPTION]`** items, never invent test results or URLs, and never hardcode secrets.
