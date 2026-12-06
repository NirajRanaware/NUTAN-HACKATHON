# Hackathon Final Master Checklist and Event-Day Execution Playbook

Welcome! This is your **central event-day execution manual** for a **5-hour AI-assisted vibe-coding hackathon** inside `C:\NUTAN-HACKATHON` using **Google Antigravity** on **Windows 11 (Windows PowerShell 5.1)**.

Because you receive the official problem statement only on event day, this playbook **does not assume a problem domain or pre-build any application**. Instead, it connects every prompt, template, skill, and specialist guide in your toolkit into one clear, step-by-step workflow from `00:00` to final submission.

> **Golden Rule:**
> **Official event rules, judging criteria, and submission deadlines always take priority.** Keep your workflow simple, verify every milestone before moving on, and protect a working Minimum Viable Product (MVP) above all else.

---

## Table of Contents

1. [How to Use This Master Playbook](#1-how-to-use-this-master-playbook)
2. [Before the Hackathon](#2-before-the-hackathon)
3. [First 30 Minutes After Receiving the Problem Statement](#3-first-30-minutes-after-receiving-the-problem-statement)
4. [Technology and Architecture Selection](#4-technology-and-architecture-selection)
5. [Five-Hour Master Execution Timeline](#5-five-hour-master-execution-timeline)
6. [Antigravity Execution Workflow](#6-antigravity-execution-workflow)
7. [MVP Development Rules](#7-mvp-development-rules)
8. [Milestone Verification Checklist](#8-milestone-verification-checklist)
9. [GitHub Workflow](#9-github-workflow)
10. [Testing and Quality Assurance](#10-testing-and-quality-assurance)
11. [Deployment Workflow](#11-deployment-workflow)
12. [Final 20-Minute Presentation and Submission](#12-final-20-minute-presentation-and-submission)
13. [Emergency Decision Rules](#13-emergency-decision-rules)
14. [Master Antigravity Prompt Sequence](#14-master-antigravity-prompt-sequence)
15. [Final Event-Day Printable Checklist](#15-final-event-day-printable-checklist)
16. [Post-Hackathon Review](#16-post-hackathon-review)

---

## 1. How to Use This Master Playbook

Treat this playbook as your **single dashboard** on hackathon day. Rather than repeating hundreds of pages of detail, it tells you **what to do next** and links directly to the right toolkit resource when you need deeper help:

| Toolkit Folder | What Lives There | Key Resources |
| --- | --- | --- |
| **`prompts/`** | Step-by-step AI instructions for Google Antigravity | [`08-antigravity-hackathon-master-controller.md`](../prompts/08-antigravity-hackathon-master-controller.md) orchestrating [`01`](../prompts/01-problem-statement-analysis.md)–[`07`](../prompts/07-github-and-documentation.md) |
| **`templates/`** | Ready-to-fill worksheets and repo starter files | [`PROBLEM-STATEMENT-TEMPLATE.md`](../templates/PROBLEM-STATEMENT-TEMPLATE.md), [`ENV-TEMPLATE.txt`](../templates/ENV-TEMPLATE.txt), [`GITIGNORE-TEMPLATE.txt`](../templates/GITIGNORE-TEMPLATE.txt), [`README-TEMPLATE.md`](../templates/README-TEMPLATE.md), [`API-DOCUMENTATION-TEMPLATE.md`](../templates/API-DOCUMENTATION-TEMPLATE.md), [`FINAL-SUBMISSION-CHECKLIST.md`](../templates/FINAL-SUBMISSION-CHECKLIST.md) |
| **`documentation/`** | Specialist guides & trackers | [`EVENT-DAY-MASTER-CHECKLIST.md`](./EVENT-DAY-MASTER-CHECKLIST.md), [`PROBLEM-STATEMENT-QUICK-ANALYSIS.md`](./PROBLEM-STATEMENT-QUICK-ANALYSIS.md), [`HACKATHON-PROGRESS-TRACKER.md`](./HACKATHON-PROGRESS-TRACKER.md), [`ANTIGRAVITY-PROMPT-USAGE-GUIDE.md`](./ANTIGRAVITY-PROMPT-USAGE-GUIDE.md), plus guides for Tech Selection, APIs, Database, Security, Testing, Deployment, GitHub, Presentation, and Emergencies |
| **`.agents/skills/`** | Specialized agent capabilities | [`frontend-design`](../.agents/skills/frontend-design/SKILL.md), [`webapp-testing`](../.agents/skills/webapp-testing/SKILL.md), and [`flowforge-design-engineer`](../.agents/skills/flowforge-design-engineer/SKILL.md) *(FlowForge interfaces only)* |

> **Important Scope Note:** This playbook is a **workflow**, not a requirement to use every technology or resource. If your problem needs only a simple static site, skip the database, backend, and AI guides completely!

---

## 2. Before the Hackathon

Complete these checks **before** the 5-hour clock starts (do **not** pre-build any application before receiving the official problem statement):

1. **Workspace & Antigravity:** Confirm Google Antigravity opens cleanly on `C:\NUTAN-HACKATHON`.
2. **Verify Local Tools in Windows PowerShell 5.1:**
   ```powershell
   cd C:\NUTAN-HACKATHON
   git --version
   gh --version
   gh auth status
   node -v
   npm -v
   python --version
   ```
3. **Verify Existing `.venv` & Playwright (Read-Only Check):**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   python -m playwright --version
   ```
   *(Do not reinstall Playwright or Chromium if they already report cleanly.)*
4. **Confirm GitHub Access & Internet:** Check you can open GitHub in your browser, verify venue Wi-Fi, and test your **phone hotspot** as a backup.
5. **Review Key Toolkit Files:** Skim [`ANTIGRAVITY-PROMPT-USAGE-GUIDE.md`](./ANTIGRAVITY-PROMPT-USAGE-GUIDE.md) and [`EVENT-DAY-MASTER-CHECKLIST.md`](./EVENT-DAY-MASTER-CHECKLIST.md), and keep [`HACKATHON-PROGRESS-TRACKER.md`](./HACKATHON-PROGRESS-TRACKER.md) ready.

---

## 3. First 30 Minutes After Receiving the Problem Statement

Keep your hands **off application code** during these first 30 minutes:

| Minute | Action | Resource to Use |
| --- | --- | --- |
| **`00:00 – 00:05`** | **Read Everything Carefully:** Read the complete official problem statement word-for-word. Record the exact submission deadline, timezone, required deliverables, and official judging criteria. | [`PROBLEM-STATEMENT-TEMPLATE.md`](../templates/PROBLEM-STATEMENT-TEMPLATE.md) |
| **`00:05 – 00:10`** | **Define Problem, Users & Rules:** Identify who the real target users are, what pain point they face, and list every **mandatory** requirement, constraint, and risk. | [`PROBLEM-STATEMENT-QUICK-ANALYSIS.md`](./PROBLEM-STATEMENT-QUICK-ANALYSIS.md) |
| **`00:10 – 00:15`** | **Lock MVP vs. Optional Features:** Pick the smallest 1–3 core features that solve the main problem cleanly; move everything else to an **Optional / Later** list. | [`PROBLEM-STATEMENT-QUICK-ANALYSIS.md`](./PROBLEM-STATEMENT-QUICK-ANALYSIS.md) |
| **`00:15 – 00:22`** | **Run Antigravity Analysis:** Paste the official prompt into Antigravity using Master Controller (`08`) or Prompt `01` (with **no coding** allowed yet). | [`08-antigravity-hackathon-master-controller.md`](../prompts/08-antigravity-hackathon-master-controller.md) / [`01-problem-statement-analysis.md`](../prompts/01-problem-statement-analysis.md) |
| **`00:22 – 00:26`** | **Ask Clarifying Questions:** Ask organizers if any mandatory rule or submission format is ambiguous (where permitted). | Official event channel / mentors |
| **`00:26 – 00:30`** | **Scope Approval Gate:** Review Antigravity's analysis against the official prompt and explicitly approve the Essential MVP scope before moving to UI/UX & architecture. | [`HACKATHON-PROGRESS-TRACKER.md`](./HACKATHON-PROGRESS-TRACKER.md) |

---

## 4. Technology and Architecture Selection

Once the problem is clear, spend 10–15 minutes locking the **simplest viable stack**:

1. **Pick Simple & Familiar Tools:** Avoid unnecessary frameworks, microservices, or heavy dependencies.
2. **Answer the Three Core Questions:**
   - **Do we need a separate backend?** Skip it if a static site, client-only tool, or Next.js route handlers already cover everything cleanly.
   - **Do we need a database?** Skip it unless user data must persist across refreshes/devices or be shared by multiple users.
   - **Are AI or external APIs genuinely needed?** Skip them if deterministic rules, formulas, or bundled data solve the problem faster and more reliably.
3. **Plan Hosting & Security Early:** Check whether your hosting choice fits your stack (for example, avoid writable local SQLite on ephemeral free cloud hosts) and plan `.env` secret isolation from minute one.

**Specialist Guides for Deeper Decisions:**
- Tech Stack & Decision Trees -> [`HACKATHON-TECHNOLOGY-SELECTION-GUIDE.md`](./HACKATHON-TECHNOLOGY-SELECTION-GUIDE.md)
- External APIs & Keys -> [`HACKATHON-API-INTEGRATION-GUIDE.md`](./HACKATHON-API-INTEGRATION-GUIDE.md)
- Database Schema & Persistence -> [`HACKATHON-DATABASE-DESIGN-GUIDE.md`](./HACKATHON-DATABASE-DESIGN-GUIDE.md)
- Auth, Access Control & Secret Safety -> [`HACKATHON-AUTHENTICATION-SECURITY-GUIDE.md`](./HACKATHON-AUTHENTICATION-SECURITY-GUIDE.md)

---

## 5. Five-Hour Master Execution Timeline

> **Schedule Note:** This 5-hour schedule is a **planning baseline**, not a guarantee—**official event deadlines, pitch slots, and rules always take priority**. Adjust block lengths to match your event's real clock.

| Time | Duration | Activity | Primary Goal |
| --- | --- | --- | --- |
| **`00:00–00:25`** | 25 min | **Problem analysis and requirements** | Understand users, official rules, constraints, and lock Essential MVP scope |
| **`00:25–01:00`** | 35 min | **UI/UX and architecture** | Approve simple UI wireframes, stack, DB/API plan, and milestone list |
| **`01:00–03:25`** | 145 min | **MVP development** | Build core backend/data + frontend end-to-end in small Git-saved milestones |
| **`03:25–04:05`** | 40 min | **Testing and debugging** | Verify core user journey, edge cases, API/DB, responsiveness, and console logs |
| **`04:05–04:40`** | 35 min | **Deployment and GitHub** | Run production build, deploy (if applicable), verify live URL, polish README & push |
| **`04:40–05:00`** | 20 min | **Presentation and final submission** | Code freeze, rehearse live demo + local fallback, verify links & submit early |

### Recovery Strategy If Running Behind Schedule
- **Behind at `02:30`?** Immediately drop all `Optional` features and secondary pages—focus 100% on finishing the #1 core user journey.
- **Behind at `03:45`?** Freeze new code edits, stabilize the main happy path, test it end-to-end, and keep a clean `localhost` demo backup ready if cloud deployment runs out of time.

---

## 6. Antigravity Execution Workflow

Follow this disciplined loop so AI accelerates your work instead of creating tangled bugs:

1. **Start Cleanly with Master Controller (`08`):** Paste [`08-antigravity-hackathon-master-controller.md`](../prompts/08-antigravity-hackathon-master-controller.md) at the start of the event, then provide the official problem statement.
2. **Respect the 3 Pre-Code Approval Gates:** Never let Antigravity generate app code until you review and approve:
   - Problem Analysis (`01`)
   - UI/UX Plan (`02`)
   - Technical Architecture & Milestones (`03`)
3. **Use Installed Skills Appropriately:**
   - [`frontend-design`](../.agents/skills/frontend-design/SKILL.md) for clean UI design and layout direction.
   - [`webapp-testing`](../.agents/skills/webapp-testing/SKILL.md) for Playwright browser verification.
   - [`flowforge-design-engineer`](../.agents/skills/flowforge-design-engineer/SKILL.md) **only** for FlowForge AI interfaces.
4. **Build One Milestone at a Time (`04`):** Never ask Antigravity to *"build the entire full-stack app in one prompt."* Build Milestone 1 (skeleton) -> verify -> Milestone 2 (backend/data) -> verify -> Milestone 3 (UI wiring) -> verify.
5. **Require Verification Reports:** After every milestone, require Antigravity to report **exact files changed** and **actual commands/tests run**. Check `git status --short` in PowerShell before approving the next milestone.

---

## 7. MVP Development Rules

1. **Smallest Working Solution First:** One complete, reliable end-to-end workflow beats five half-working screens.
2. **Prioritize the Primary User Journey:** Input -> real processing -> visible output -> persistence (if needed).
3. **Functionality Before Decoration:** Wire real forms, buttons, and APIs before tweaking animations or extra themes.
4. **No Fake UI or Disconnected Buttons:** Every visible control must work or be removed before the demo.
5. **Label Synthetic Demo Data Honestly:** If sample records or a Safe Demo Mode are included, mark them clearly as synthetic/demo data.
6. **Always Build All 4 UI States:** Loading indicator, clear empty state, success result, and friendly error message.
7. **Keep Optional Features Out of the Critical Path:** Only touch "nice-to-have" items if core MVP + testing are already done ahead of schedule.

---

## 8. Milestone Verification Checklist

Run this quick check after **every** development milestone before moving on:

- [ ] **Project Starts:** Frontend and/or backend start cleanly with zero startup crashes.
- [ ] **Main Page Loads:** Primary route renders cleanly in the browser (`200 OK`).
- [ ] **Primary User Action Works:** Core button/form performs its intended action end-to-end.
- [ ] **Input Validation Works:** Empty or invalid inputs show friendly messages instead of crashing.
- [ ] **Backend / API Works** *(where applicable)*: Endpoints return expected status codes and JSON.
- [ ] **Database Operations Work** *(where applicable)*: Records save and survive a page refresh (`Ctrl + R`).
- [ ] **Error Handling Works:** Failed requests display a clear, safe user message.
- [ ] **Responsive Layout Works:** Usable on both desktop (`1280 x 800`) and mobile (`375 x 812`) with no horizontal overflow.
- [ ] **Clean Console & Terminal:** Zero critical red JS console errors or unhandled server tracebacks.
- [ ] **Saved in Git:** Working milestone committed safely (without `.env`, `node_modules/`, or `.venv/`).

---

## 9. GitHub Workflow

1. **Initialize / Verify Repo Early:** Confirm `git status`, `main` branch, and `git remote -v`.
2. **Protect Secrets with `.gitignore` & `.env.example`:** Check [`GITIGNORE-TEMPLATE.txt`](../templates/GITIGNORE-TEMPLATE.txt) and [`ENV-TEMPLATE.txt`](../templates/ENV-TEMPLATE.txt); run `git check-ignore -v .env` in PowerShell before `git add`.
3. **Commit Small Working Milestones:** Write clear commit messages (`"Add task creation API and UI form"`) and push after each working milestone.
4. **Keep `README.md` Updated:** Use [`README-TEMPLATE.md`](../templates/README-TEMPLATE.md) (and [`API-DOCUMENTATION-TEMPLATE.md`](../templates/API-DOCUMENTATION-TEMPLATE.md) if helpful).
5. **Follow Official Visibility Rules:** Check whether organizers require a **public** or **private** repository—never assume public is mandatory.

See [`HACKATHON-GITHUB-COLLABORATION-GUIDE.md`](./HACKATHON-GITHUB-COLLABORATION-GUIDE.md) for full PowerShell Git commands, branching, and team workflows.

---

## 10. Testing and Quality Assurance

During `03:25–04:05` (and after each milestone):
1. **Test Critical Journeys First:** Walk through the exact demo steps in an Incognito browser window.
2. **Test Negative & Edge Cases:** Blank submissions, bad inputs, empty lists, unauthorized access (`401`/`403` if auth exists).
3. **Test APIs & Persistence:** Verify endpoints in PowerShell (`Invoke-RestMethod` / `Invoke-WebRequest`) and reload persistence.
4. **Use Playwright When Helpful:** Run browser checks via your existing `.venv` and [`webapp-testing`](../.agents/skills/webapp-testing/SKILL.md) skill (without reinstalling working tools).
5. **Verify Mobile Layout:** Check `375 x 812` viewport in DevTools (`Ctrl + Shift + M`).
6. **Fix Critical Bugs First:** Resolve demo-blockers before touching cosmetic tweaks.

See [`HACKATHON-TESTING-QA-GUIDE.md`](./HACKATHON-TESTING-QA-GUIDE.md) for reusable test-case tables and Playwright examples.

---

## 11. Deployment Workflow

During `04:05–04:40` (when deployment applies):
1. **Choose Stack-Matched Hosting:** Match your actual stack (e.g., Vercel/Netlify for static/Vite/Next.js, Render for Node/Python servers, Supabase for persistent PostgreSQL).
2. **Configure Env Vars Safely:** Add server secrets and `VITE_*` / `NEXT_PUBLIC_*` public URLs in the hosting dashboard (never in Git).
3. **Deploy & Inspect Logs:** Read build and runtime logs carefully; verify database schema/seed is applied and persistence works across reloads.
4. **Verify the Real Public URL:** Open the deployed link in an **Incognito** window and test the main user journey live (plus pre-warm sleeping free-tier servers before judging).
5. **Keep a Local Fallback Ready:** Never break `localhost` while configuring production settings, if local backup demos are permitted.

See [`DEPLOYMENT-STRATEGY-GUIDE.md`](./DEPLOYMENT-STRATEGY-GUIDE.md) for full Vercel, Netlify, Render, and Supabase instructions.

---

## 12. Final 20-Minute Presentation and Submission

At **`04:40`**, trigger a **Code Freeze** and follow this exact 10-step finish:

- [ ] **1. Confirm Working App:** Core user journey runs cleanly with zero crashing buttons.
- [ ] **2. Verify Public URL:** Live URL opens cleanly in Incognito (or local demo verified if not deployed).
- [ ] **3. Check GitHub Repo:** Latest working code pushed to `main`; zero `.env` or secret files exposed.
- [ ] **4. Finalize `README.md`:** Includes problem summary, tech stack, PowerShell setup steps, env var names, and demo URL.
- [ ] **5. Capture Backup Media:** Take 3–4 clean screenshots and a short backup screen recording (where permitted).
- [ ] **6. Prepare Concise Pitch:** Fill in problem -> solution -> live demo -> stack -> honest limits/impact.
- [ ] **7. Rehearse Live Demo:** Practice your exact clicks, sample inputs, and fallback switch out loud with a timer.
- [ ] **8. Check All Submission Fields:** Verify every field in the official form against [`FINAL-SUBMISSION-CHECKLIST.md`](../templates/FINAL-SUBMISSION-CHECKLIST.md).
- [ ] **9. Submit Before Deadline:** Submit 5+ minutes early to avoid portal slowdowns.
- [ ] **10. Confirm Submission:** Save confirmation receipt/screenshot of the submitted form.

See [`HACKATHON-PRESENTATION-DEMO-PITCH-GUIDE.md`](./HACKATHON-PRESENTATION-DEMO-PITCH-GUIDE.md) for slide templates, scripts, and Q&A frameworks.

---

## 13. Emergency Decision Rules

When something breaks under time pressure, prioritize a **working, honest MVP**:

| Emergency | Immediate Safe Action |
| --- | --- |
| **Antigravity stops responding / loops** | Stop repeating vague prompts; start a clean turn asking it to read the exact error and relevant file *without editing* first. |
| **A major feature breaks** | Check `git status` & `git diff`; restore only the broken edit, or hide an optional broken tab so the core journey stays intact. |
| **Cloud deployment fails** | Read host build logs (check Linux case-sensitivity, `$PORT`, missing env vars); if time is under 15 min, switch cleanly to your verified `localhost` demo backup. |
| **External API goes down / rate-limits** | Switch to an honestly labeled **Demo / Sample Fallback Mode** and explain the live API design to judges. |
| **Database issues occur** | Verify `DATABASE_URL`, missing `schema.sql` tables, or ephemeral SQLite resets; never run destructive `DROP`/`DELETE` blindly on demo data. |
| **Git push fails** | Pull remote changes first (`git pull --rebase origin main`), resolve conflict markers cleanly, and never force-push (`--force`) blindly. |
| **Time is running out** | Freeze all new features immediately, test only the #1 judge demo flow, push working code, and submit early. |

For step-by-step recovery commands, open [`HACKATHON-EMERGENCY-TROUBLESHOOTING-GUIDE.md`](./HACKATHON-EMERGENCY-TROUBLESHOOTING-GUIDE.md).

---

## 14. Master Antigravity Prompt Sequence

Use [`08-antigravity-hackathon-master-controller.md`](../prompts/08-antigravity-hackathon-master-controller.md) as your main controller, or run the 7 specialist prompts in exact order:

| Stage | Exact Prompt File | What You Provide | Output to Verify | Approval Gate |
| --- | --- | --- | --- | --- |
| **Master** | [`prompts/08-antigravity-hackathon-master-controller.md`](../prompts/08-antigravity-hackathon-master-controller.md) | Paste at `00:00` to set all rules | Agent asks for official prompt (no code) | Confirm rules active |
| **1 (`00:00`)** | [`prompts/01-problem-statement-analysis.md`](../prompts/01-problem-statement-analysis.md) | Official problem, rules & deadline | Users, MVP vs. optional, risks, `[ASSUMPTION]` tags | Approve MVP scope |
| **2 (`00:25`)** | [`prompts/02-ui-ux-design-planner.md`](../prompts/02-ui-ux-design-planner.md) | Approved Stage 1 output | Wireframes, palette, mobile plan, 4 UI states + self-critique | Approve UI/UX plan |
| **3 (`00:40`)** | [`prompts/03-project-architecture-planner.md`](../prompts/03-project-architecture-planner.md) | Approved Stage 1 + 2 + available tools | Simple stack, folder tree, schema/API, milestones, fallback | Approve architecture |
| **4 (`01:00`)** | [`prompts/04-full-stack-development.md`](../prompts/04-full-stack-development.md) | Approved Stage 1–3 plans | Working code **one milestone at a time** + tests | Verify & approve each milestone |
| **5 (`03:25`)** | [`prompts/05-testing-and-debugging.md`](../prompts/05-testing-and-debugging.md) | Running local app + journeys | End-to-end checks, bug root-cause fixes, mobile & console checks | Confirm P0 flows pass |
| **6 (`04:05`)** | [`prompts/06-deployment-engineer.md`](../prompts/06-deployment-engineer.md) | Verified app + hosting choice | Clean build, env var names only, live URL tested + local backup | Confirm live URL or local backup |
| **7 (`04:25`)** | [`prompts/07-github-and-documentation.md`](../prompts/07-github-and-documentation.md) | Verified code + live URL | Clean `.gitignore`, secret audit, `README.md`, safe commit/push | Approve final push & submit |

---

## 15. Final Event-Day Printable Checklist

### Before the Event
- [ ] Antigravity, PowerShell 5.1, `git`, `gh`, `node`, `npm`, `python`, and `.venv` verified.
- [ ] GitHub login & phone hotspot backup tested.

### Problem Analysis
- [ ] Exact official problem statement, deadline, rules, and judging criteria recorded.
- [ ] Essential MVP separated from Optional features; Stage 1 approved before coding.

### Planning
- [ ] UI/UX wireframes (`02`) and simplest stack/architecture (`03`) approved before coding.
- [ ] Backend, database, and AI included **only** if genuinely needed.

### Development
- [ ] Built milestone-by-milestone (`04`) with real working buttons, forms, and UI states.
- [ ] Secrets kept in `.env` (never hardcoded or exposed in frontend bundles).

### Testing
- [ ] Core journey, invalid inputs, API/DB persistence, console errors, and mobile layout (`375 x 812`) verified.

### Deployment
- [ ] Production build passed; public URL tested in Incognito (or local demo fallback ready).

### GitHub
- [ ] `.gitignore` verified (`git check-ignore -v .env`), zero secrets committed, `README.md` complete, latest code pushed cleanly to `main`.

### Presentation
- [ ] 9-slide deck / pitch cues ready, backup screenshots/recording saved, live demo rehearsed twice.

### Submission
- [ ] All official form fields verified against [`FINAL-SUBMISSION-CHECKLIST.md`](../templates/FINAL-SUBMISSION-CHECKLIST.md) and submitted **before** the deadline.

---

## 16. Post-Hackathon Review

After the dust settles, spend 15 minutes locking in your learning:
1. **Save & Verify Final Repo:** Confirm your final working version and `README.md` are cleanly backed up on GitHub.
2. **Audit Public Repos for Secrets:** Double-check that no keys or private files were accidentally pushed—revoke/rotate immediately if anything slipped through.
3. **Record Lessons Learned:** Note what worked smoothly, which step took longer than expected, and which bugs hit hardest.
4. **Document Realistic Future Improvements:** Write down 2–3 next features if you decide to keep building the project.
5. **Preserve Reusable Prompts & Patterns:** Save effective prompt refinements for your next hackathon—without overwriting your clean starter templates unnecessarily.
