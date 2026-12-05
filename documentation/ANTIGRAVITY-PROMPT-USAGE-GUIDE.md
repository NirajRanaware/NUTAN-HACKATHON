# Antigravity Prompt Usage Guide (NUTAN-HACKATHON Toolkit)

This manual explains, in plain English, how to use all **8 reusable prompts** in your `prompts/` folder during your **5-hour Nutan Vibe Coding Hackathon** with Google Antigravity.

> **Most Important Rule:**
> **Do NOT run prompts blindly one after another without reading and checking the output.** And **never allow Antigravity to start coding** until you have reviewed and approved:
> 1. Problem Analysis & Essential MVP Scope (`01`)
> 2. UI/UX Design Plan (`02`)
> 3. Technical Architecture & Milestone Plan (`03`)

---

## Quick-Reference Table (All 8 Prompts)

| # | Filename | Purpose | 5-Hour Hackathon Stage |
| --- | --- | --- | --- |
| **01** | `prompts/01-problem-statement-analysis.md` | Break down the official problem, users, MVP vs. optional features, risks, and feasibility (no code) | `00:00 – 00:25` (Problem Analysis) |
| **02** | `prompts/02-ui-ux-design-planner.md` | Design pages, layout wireframes, colors, typography, mobile responsiveness, and UI states (no code) | `00:25 – 01:00` (UI/UX Planning) |
| **03** | `prompts/03-project-architecture-planner.md` | Choose the simplest tech stack, folder structure, DB schema, API endpoints, security, and milestones (no code) | `00:25 – 01:00` (Architecture Planning) |
| **04** | `prompts/04-full-stack-development.md` | Build the real working MVP in small tested milestones, stopping for approval after each milestone | `01:00 – 03:25` (MVP Development) |
| **05** | `prompts/05-testing-and-debugging.md` | Run the live app, test all journeys/APIs/DB/mobile/console, fix root causes, and re-verify | `03:25 – 04:05` (Testing & Debugging) |
| **06** | `prompts/06-deployment-engineer.md` | Run production build, deploy safely, verify the live public URL, and keep a working local backup | `04:05 – 04:40` (Deployment) |
| **07** | `prompts/07-github-and-documentation.md` | Audit `.gitignore` & secrets, write accurate `README.md`, and safely commit/push to GitHub | `04:05 – 04:40` (GitHub & Docs) |
| **08** | `prompts/08-antigravity-hackathon-master-controller.md` | Central controller prompt that guides Antigravity through Prompts `01`–`07`, skills, and rules from start to finish | **Start of Event (`00:00`)** -> Whole 5 Hours |

---

## How the Master Controller (`08`) Coordinates Prompts `01`–`07`

Think of **`08-antigravity-hackathon-master-controller.md`** as the **team manager**, and **`01` through `07`** as the **7 specialist playbooks** it follows in strict order:

1. **First Response Behavior:** When you send `08` to Antigravity, it does **not** guess a stack or write code. Instead, its very first reply confirms the rules and **asks you to paste the official problem statement, event rules, deadlines, and any available tools/keys**.
2. **Stage-by-Stage Gating:** Once you reply with the official statement, the master controller runs `01` -> `02` -> `03` in order, pausing after each stage for your approval before moving forward.
3. **Skill Selection:** It automatically chooses the right workspace skills:
   - `frontend-design` for general UI design
   - `webapp-testing` for Playwright browser testing
   - `flowforge-design-engineer` **only** if you are building a FlowForge-related interface (never forced onto unrelated projects).
4. **Controlled Coding (`04`) & Quality (`05`–`07`):** Only after you approve `01`–`03` does it move into `04` (milestone-by-milestone coding), followed by `05` (real testing), `06` (deployment + local backup), and `07` (GitHub & `README.md`).

> **Tip:** You can either run the hackathon using **`08` as your main prompt** (recommended for beginners), OR paste individual prompts **`01`–`07`** one by one if you start a fresh chat later.

---

## Detailed Guide to All 8 Prompts (In Order)

### Prompt 01 — `prompts/01-problem-statement-analysis.md`
- **What it does:** Turns the official hackathon prompt into a clear, jargon-free plan covering target users, pain points, Essential MVP vs. Optional features, 5-hour feasibility, risks/fallbacks, and clarifying questions.
- **When to use:** `00:00 – 00:25` (first 25 minutes after receiving the prompt).
- **What you provide:** Exact official problem statement, any organizer rules/deadlines/judging criteria, and your team's comfort level.
- **What output to expect:** All 13 analysis sections, `[ASSUMPTION]` labels for unconfirmed details, clarifying questions, and a stop gate with **zero code written**.
- **How to verify it completed correctly:**
  - Every required section (1–13) is filled out.
  - Nothing was invented outside the prompt without an `[ASSUMPTION]` tag.
  - Essential MVP is small enough to finish in ~2.5 hours of coding.
- **When to approve and move on:** Once you confirm the MVP features match the problem statement and answer any critical questions.
- **Copy-paste example instruction:**
  ```text
  Follow prompts/01-problem-statement-analysis.md. Here is the official hackathon problem statement and rules: [PASTE TEXT]. Do not write any code yet.
  ```

---

### Prompt 02 — `prompts/02-ui-ux-design-planner.md`
- **What it does:** Plans the visual identity, HEX color palette, fonts, navigation, desktop/tablet/mobile ASCII wireframes, reusable components, Lucide icons, accessibility, and loading/empty/success/error states—then self-critiques the design (Stage A -> Stage B).
- **When to use:** `00:25 – 01:00` (right after approving Prompt 01).
- **What you provide:** Your approved Prompt 01 analysis (plus any visual/brand preferences, or `"none"`).
- **What output to expect:** Stage A design plan, Stage B self-critique + refined changes, and an Approval Gate with **zero frontend code written**.
- **How to verify it completed correctly:**
  - Only MVP pages are included (typically 1–4 views, no bloated dashboards).
  - Desktop, tablet, and mobile layouts are described.
  - Loading, empty, success, and error states are planned.
- **When to approve and move on:** Once the pages look simple, clean, mobile-friendly, and realistic to build in your remaining time.
- **Copy-paste example instruction:**
  ```text
  My Prompt 01 analysis is approved. Now follow prompts/02-ui-ux-design-planner.md using that approved analysis. Complete Stage A and Stage B, and stop for my approval before writing any code.
  ```

---

### Prompt 03 — `prompts/03-project-architecture-planner.md`
- **What it does:** Designs the simplest reliable tech stack (with beginner-friendly trade-offs), frontend & backend folder structure, database schema, API endpoints, `.env` variable list, security checklist, deployment plan, and 5-hour milestones.
- **When to use:** `00:25 – 01:00` (immediately after approving Prompt 02, before touching code).
- **What you provide:** Approved Prompt 01 + Prompt 02 outputs, plus which tools/accounts/API keys you actually have ready.
- **What output to expect:** All 8 required artifacts (technology table, folder tree, DB schema, API contract, data-flow explanation, security checklist, deployment plan, milestone sequence) plus a Safe Demo / Fallback Mode plan—still **zero code or installs**.
- **How to verify it completed correctly:**
  - Every UI button/form in Prompt 02 maps to a real endpoint or logic in Prompt 03.
  - Stack is simple (no microservices or unnecessary complexity).
  - External API dependencies have a clear Safe Demo / Fallback Mode.
- **When to approve and move on:** Once you understand the stack, folder layout, and Milestone 1–5 sequence.
- **Copy-paste example instruction:**
  ```text
  My Prompt 02 UI/UX plan is approved. Now follow prompts/03-project-architecture-planner.md. Keep the stack simple for a 5-hour Windows PowerShell build and stop at the approval gate before creating files or installing packages.
  ```

---

### Prompt 04 — `prompts/04-full-stack-development.md`
- **What it does:** Implements your approved MVP **one small milestone at a time** (scaffold -> backend/DB -> frontend wiring -> UI states/tests -> docs), verifying commands and tests at every stop.
- **When to use:** `01:00 – 03:25` (the main 145-minute build phase).
- **What you provide:** Approved Prompt 01, 02, and 03 plans (plus your local `.env` API keys if needed—set locally by you, never pasted into prompts/Git).
- **What output to expect:** Before each milestone: a quick preview of what will be built. After each milestone: a **Milestone Report** listing exact files changed, features implemented, commands run, tests run, known issues, and a **STOP** asking for your approval.
- **How to verify it completed correctly:**
  - Only the current milestone was built (no skipping ahead or adding unrequested features).
  - Antigravity actually ran commands/checks and showed observed results.
  - The app starts cleanly on `localhost` and has no fake buttons or hardcoded success responses.
- **When to approve and move on:** Only after you see the milestone's server/test check pass and confirm (you can also do a quick Git commit checkpoint!).
- **Copy-paste example instruction:**
  ```text
  My architecture is approved. Follow prompts/04-full-stack-development.md and implement Milestone 1 only. Run verification checks, give me the Milestone Report, and stop for my approval before Milestone 2.
  ```

---

### Prompt 05 — `prompts/05-testing-and-debugging.md`
- **What it does:** Tests the **actual running application** across all 15 QA areas (startup, links, buttons, forms/validation, APIs, database persistence, responsiveness on desktop/tablet/mobile, console/network errors, security, and production build), fixes root causes, and re-tests.
- **When to use:** `03:25 – 04:05` (40-minute testing & debugging phase).
- **What you provide:** Your running workspace/ports and your #1 main user journey to prioritize.
- **What output to expect:** Executed checks (using existing test tools and Playwright via `webapp-testing`), root-cause fixes, re-verification results, and a 5-part QA report clearly separating `Passed`, `Failed`, `Blocked`, and `Not Tested`.
- **How to verify it completed correctly:**
  - Tests were actually executed after the final edit (never assumed).
  - Browser console and server logs are clean on the main user journey.
  - Desktop (`1280×800`) and Mobile (`375×812`) views were checked.
- **When to approve and move on:** When critical-path bugs are fixed, main user journey passes end-to-end, and the verdict is `READY FOR DEMO` (or only minor non-blocking caveats remain).
- **Copy-paste example instruction:**
  ```text
  Follow prompts/05-testing-and-debugging.md to test our running application end-to-end (including Playwright checks via webapp-testing). Prioritize our main user journey, fix root-cause bugs, re-run checks, and give the full report.
  ```

---

### Prompt 06 — `prompts/06-deployment-engineer.md`
- **What it does:** Checks production build, picks stack-matched hosting (such as Vercel, Render, or Supabase where suitable), configures production env vars & CORS safely, checks database persistence, verifies the **live public URL**, and ensures your `localhost` demo backup still works.
- **When to use:** `04:05 – 04:40` (first part of Deployment & GitHub phase).
- **What you provide:** Which hosting accounts you have signed into (or tell it `"Local demo only"` if not deploying publicly) and whether production API keys are ready in the host dashboard.
- **What output to expect:** Production build verification, variable names only (never secret values), verified live URL test results (including mobile check), free-tier caveats, and 3-step `localhost` fallback instructions.
- **How to verify it completed correctly:**
  - You personally open the deployed public URL and see the main journey work.
  - Database records survive a page reload on the live site (or limitation is clearly stated).
  - `localhost` still runs cleanly as backup.
- **When to approve and move on:** Once the live URL is verified working (or your `localhost` fallback is confirmed solid if hosting is blocked/skipped).
- **Copy-paste example instruction:**
  ```text
  Follow prompts/06-deployment-engineer.md. Inspect our stack, run the production build check, guide me step-by-step to deploy safely, verify the live URL, and confirm our localhost fallback still works.
  ```

---

### Prompt 07 — `prompts/07-github-and-documentation.md`
- **What it does:** Audits `.gitignore` and checks for exposed secrets, writes/updates an accurate `README.md` (with verified setup, API docs, live URL, and real test results), proposes clean Git commits, and asks approval before committing/pushing to GitHub.
- **When to use:** `04:05 – 04:40` (finalizing GitHub & docs right after deployment/testing).
- **What you provide:** Desired GitHub repository name & visibility (`Public`/`Private`), verified live URL (if any), and license preference.
- **What output to expect:** Secret-scan confirmation, `.gitignore` & `README.md` updates, proposed Git commands explained in plain English, an **approval gate before commit/push**, and the final Submission Report.
- **How to verify it completed correctly:**
  - Zero `.env` files, keys, or passwords appear in `git status` or GitHub.
  - `README.md` lists only real implemented features and actual observed test results.
  - GitHub repository URL opens cleanly in an incognito browser tab.
- **When to approve and move on:** After reviewing `git status` and the proposed commit message, approve the commit/push, then move to your final 20-minute demo rehearsal (`documentation/EVENT-DAY-MASTER-CHECKLIST.md` Section 7).
- **Copy-paste example instruction:**
  ```text
  Follow prompts/07-github-and-documentation.md. Audit .gitignore and secrets, update README.md with verified setup and test results, show me git status and the proposed commit message, and wait for my approval before committing or pushing.
  ```

---

### Prompt 08 — `prompts/08-antigravity-hackathon-master-controller.md`
- **What it does:** Runs the whole 5-hour workflow from start to finish by coordinating Prompts `01`–`07`, project skills, beginner PowerShell guidance, time management, and approval gates in one conversation.
- **When to use:** Right at **`00:00`** when you open Antigravity for the hackathon.
- **What you provide:** First paste the Prompt `08` template **by itself**. Wait for Antigravity to ask for the problem statement and rules, then paste them in your second message.
- **What output to expect:** First reply = confirmation of rules + request for your problem statement/rules (no code). After you reply = Stage 1 (`01`) analysis.
- **How to verify it completed correctly:** Antigravity respects every approval gate, never skips ahead to coding before `01`–`03` are approved, and reports `Completed` / `Failed` / `Blocked` / `Not Tested` honestly.
- **Copy-paste example instruction (Message 1 — Start of Hackathon):**
  ```text
  [Paste the Master Controller Prompt block from prompts/08-antigravity-hackathon-master-controller.md]
  ```

---

## Simple Event-Day Sequence (Step-by-Step)

1. **Step 1 (`00:00`):** Paste **`08-antigravity-hackathon-master-controller.md`** into a new Antigravity chat. Wait for it to ask for the official problem statement.
2. **Step 2 (`00:02`):** Paste the exact official problem statement, deadline, and rules. Fill out `documentation/PROBLEM-STATEMENT-QUICK-ANALYSIS.md` alongside Antigravity's **Prompt 01** analysis. Review assumptions and **approve MVP scope**.
3. **Step 3 (`00:25`):** Tell Antigravity to proceed to **Prompt 02 (UI/UX)**, review the pages/wireframes, and **approve**.
4. **Step 4 (`00:40`):** Tell Antigravity to proceed to **Prompt 03 (Architecture)**, review stack/DB/APIs/milestones, and **approve before coding**.
5. **Step 5 (`01:00`):** Tell Antigravity to build **Milestone 1** via **Prompt 04**. Test it, make a Git checkpoint, then approve Milestone 2 -> Milestone 3 (tracking progress in `documentation/HACKATHON-PROGRESS-TRACKER.md`).
6. **Step 6 (`03:25`):** Run **Prompt 05 (Testing & Debugging)** on the real running app. Fix critical bugs and re-verify.
7. **Step 7 (`04:05`):** Run **Prompt 06 (Deployment)** to build and verify your live URL + `localhost` backup, then **Prompt 07 (GitHub & Docs)** to audit secrets, polish `README.md`, and push cleanly.
8. **Step 8 (`04:40`):** Complete `templates/FINAL-SUBMISSION-CHECKLIST.md`, rehearse your 2-minute demo, and submit before the deadline!

---

## What to Do If Antigravity Produces Errors or Incomplete Work

Do not panic or delete everything. Copy one of these short correction prompts into Antigravity:

- **If Antigravity tries to start coding before you approved the plan:**
  ```text
  Stop—do not write code or install packages yet. Finish only the current planning/analysis stage and wait for my approval.
  ```
- **If Antigravity skips sections or leaves vague placeholders:**
  ```text
  Your previous response skipped [Section X / mobile layout / error states]. Complete only those missing parts now without modifying unrelated files.
  ```
- **If a command or server throws an error during Milestone development:**
  ```text
  Here is the exact PowerShell error output: [PASTE ERROR]. Reproduce and explain the root cause in simple language, fix only the broken part, and re-run the test to prove it works.
  ```
- **If Antigravity invents unverified metrics, fake buttons, or untested claims:**
  ```text
  Remove the fake/hardcoded data and implement real working logic (or a clearly labeled Safe Demo Fallback). Only report checks you actually ran and observed passing.
  ```
- **If time is running out (under 45 minutes left):**
  ```text
  Time is tight. Freeze all optional features right now. Focus only on fixing critical bugs blocking our main user journey, keeping localhost working, and finishing testing, README.md, and secret checks.
  ```
