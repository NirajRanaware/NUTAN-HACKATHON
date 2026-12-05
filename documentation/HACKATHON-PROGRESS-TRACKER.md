# Hackathon Progress Tracker (5-Hour Sprint)

Keep this tracker open during the **Nutan Vibe Coding Hackathon** so you always know what is done, what is blocked, what is untested, and how much time remains.

> **Tracking Rules (Beginner-Friendly):**
> - **Never mark a feature `Completed` unless you actually tested it** (`Verified Working? = Yes`).
> - Clearly separate **`Blocked`** (waiting on an error/key/answer), **Untested** (`In Progress` or built but not yet run), and **`Completed`** (tested and verified).
> - Never assume something works just because code was generated.

---

## 1. Project Information

| Field | Event-Day Entry |
| --- | --- |
| **Project Name** | |
| **Official Problem Statement (Summary / Link to Notes)** | |
| **Start Time** | |
| **Official Submission Deadline & Timezone** | |
| **Team Members** | |

---

## 2. Five-Hour Timeline

| Time Block | Phase | Target Done Criteria | Status (`Not Started` / `In Progress` / `Completed` / `Blocked`) | Completed? |
| --- | --- | --- | --- | --- |
| `00:00 – 00:25` | Problem analysis | Problem understood, constraints noted, MVP scope approved | | `[ ]` |
| `00:25 – 01:00` | UI/UX and architecture | Stack chosen, UI/UX plan + architecture approved, `.gitignore` & `.env.example` set | | `[ ]` |
| `01:00 – 03:25` | MVP development | Core backend/DB + frontend wired end-to-end with Git checkpoints | | `[ ]` |
| `03:25 – 04:05` | Testing | Main user journey, forms, APIs, persistence, mobile & error states tested | | `[ ]` |
| `04:05 – 04:40` | Deployment and GitHub | Production build passes, live URL verified (or local backup ready), README & GitHub pushed | | `[ ]` |
| `04:40 – 05:00` | Final presentation | 2-min demo rehearsed, backup demo ready, submission form sent | | `[ ]` |

---

## 3. MVP Feature Tracker

> Only mark **`Completed`** after testing the feature live and setting **Verified Working?** to `Yes`. Keep **`Optional`** features untouched until all **`Critical`** features are `Completed` and `Yes`.

| Feature | Priority (`Critical` / `Important` / `Optional`) | Status (`Not Started` / `In Progress` / `Completed` / `Blocked`) | Verified Working? (`Yes` / `No`) | Notes (Include Untested / Blocker Details) |
| --- | --- | --- | --- | --- |
| | `Critical` | | | |
| | `Critical` | | | |
| | `Important` | | | |
| | `Important` | | | |
| | `Optional` | | | |

---

## 4. Development Milestone Tracker

| Milestone | Expected Result | Actual Result (Observed) | Test Status (`Not Tested` / `Passed` / `Failed` / `Blocked`) | Git Commit / Checkpoint |
| --- | --- | --- | --- | --- |
| Milestone 1: Setup & Skeleton | App & `/health` start locally cleanly | | | |
| Milestone 2: Core Backend & Data | Core API & storage work with validation | | | |
| Milestone 3: Frontend Wired to Backend | Main user journey works end-to-end | | | |
| Milestone 4: States, Edge Cases & Polish | Loading/empty/error states & mobile checked | | | |
| Milestone 5: Final Build & Docs | Clean build, README & submission ready | | | |

---

## 5. Bug & Issue Tracker

| Bug ID | Issue Description | Severity (`Critical` / `High` / `Medium` / `Low`) | Root Cause | Fix Applied | Retest Result (`Passed` / `Failed` / `Blocked` / `Not Retested`) |
| --- | --- | --- | --- | --- | --- |
| `B-01` | | | | | |
| `B-02` | | | | | |
| `B-03` | | | | | |
| `B-04` | | | | | |

---

## 6. API & Database Integration Tracker (When Applicable)

> Leave rows blank or mark `N/A` if your MVP does not use a backend API or database.

| Component / Endpoint / Table | Connected? (`Yes` / `No` / `N/A`) | Persistence / Fallback Verified? | Test Command or Check Used | Status (`Untested` / `Completed` / `Blocked`) |
| --- | --- | --- | --- | --- |
| Database / Storage Connection | | | | |
| Seed / Sample Data (Labeled Synthetic) | | | | |
| Core Read Endpoint (`GET`) | | | | |
| Core Write Endpoint (`POST` / `PATCH`) | | | | |
| External API / Safe Demo Fallback Mode | | | | |

---

## 7. Deployment Tracker

- **Hosting Platform(s) Used:** `________________________________________` *(or `Local Demo Only`)*

| Check | Status (`Not Started` / `Passed` / `Failed` / `Blocked` / `N/A`) | Verified? | Notes / Observed Details |
| --- | --- | --- | --- |
| **Production Build** (`npm run build` / equivalent) | | `[ ]` | |
| **Environment Variables** (Names configured in host; zero secrets exposed) | | `[ ]` | |
| **Backend / API Connectivity** (CORS & production API URL working) | | `[ ]` | |
| **Database Persistence** (Data survives reload / restart) | | `[ ]` | |
| **Live Public URL** (`________________________________________`) | | `[ ]` | |
| **Live User Journey Verification** (Main flow tested end-to-end on live URL + mobile) | | `[ ]` | |
| **Local `localhost` Backup Preserved** | | `[ ]` | |

---

## 8. GitHub Tracker

| Item | Event-Day Entry / Status | Verified? |
| --- | --- | --- |
| **Repository URL** | | `[ ]` |
| **Active Branch** | | `[ ]` |
| **Last Commit (Hash & Message)** | | `[ ]` |
| **Push Status** (`Not Pushed` / `Pushed` / `Blocked`) | | `[ ]` |
| **Secret Review** (`.gitignore` active; zero `.env`, API keys, or passwords staged/pushed) | | `[ ]` |

---

## 9. Final Submission Tracker

| Submission Requirement | Details / Link / Status | Verified? |
| --- | --- | --- |
| **Required Submission Links** (GitHub URL, Live URL, Video if required) | | `[ ]` |
| **Demo Readiness** (2-min walkthrough timed + backup `localhost` ready) | | `[ ]` |
| **`README.md` Complete** (Accurate setup, run commands, features, test results) | | `[ ]` |
| **Screenshots / Media** (Verified working links, if included/required) | | `[ ]` |
| **Known Limitations Documented** (Honest scope boundaries & demo-mode notes) | | `[ ]` |
| **Final Verification** (All form fields checked & submitted before deadline) | | `[ ]` |

---

## 10. Emergency Time Check (Use If Falling Behind Schedule)

### What to STOP Building Immediately When Time Is Running Out
- [ ] Stop adding any **`Optional`** or stretch features right away.
- [ ] Stop chasing minor visual tweaks, extra animations, or extra secondary pages.
- [ ] Stop fighting complex live hosting changes in the last 20 minutes if `localhost` already works cleanly.
- [ ] Stop refactoring working code unless fixing a crash blocking the main user journey.

### What MUST Remain Working Before Submission
- [ ] **Main User Journey:** The #1 end-to-end flow works reliably from start to finish without crashing.
- [ ] **Honest Demo & Fallback:** External API failures fall back cleanly (with clearly labeled synthetic/demo data if used).
- [ ] **Secret Safety:** `.env` files and private credentials are excluded from GitHub (`.gitignore` + `.env.example` verified).
- [ ] **Accurate `README.md` & Repo:** Judges can read what the project does, see honest limitations, and run it locally or open the verified live URL.
- [ ] **Backup Demo Ready:** A working `localhost` run (and/or recorded walkthrough if permitted) is ready before you present.
