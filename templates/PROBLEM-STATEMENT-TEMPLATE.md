# Hackathon Problem Statement Notes

> **Quick-Fill Rules (Read Before Typing):**
> - Separate **Official Facts** (explicitly written in the problem statement or organizer rules) from **`[ASSUMPTION]`** items (your team's interpretation).
> - **Never invent** hackathon rules, judging criteria, prizes, or mandatory technologies—write `"Not specified by organizers"` if omitted.
> - Keep entries short and scannable so you can finish this sheet in **10–15 minutes**.

---

## 1. Hackathon Name & Date

- **Hackathon Name:** `[HACKATHON_NAME]`
- **Date & Time Window:** `[YYYY-MM-DD — e.g., 5-Hour Build Window]`
- **Track / Challenge Theme:** `[TRACK_NAME or "Not specified"]`
- **Team Members:** `[NAME_1, NAME_2, ...]`

---

## 2. Original Problem Statement (Full Official Text)

> Paste the exact, unedited official problem statement below for reference.

```text
[PASTE FULL OFFICIAL PROBLEM STATEMENT TEXT HERE]
```

---

## 3. Problem Statement Summary (In Simple Language)

- **Plain-English Summary (2–3 sentences):** `[What are we actually asked to build, and why does it matter?]`
- **Core Goal:** `[What single outcome proves the solution works?]`

---

## 4. Real-World Problem & Root Causes

- **Real-World Problem:** `[Who is struggling in the real world and what goes wrong today?]`
- **Root Causes:**
  1. `[ROOT_CAUSE_1 — e.g., manual data entry / slow handoffs]`
  2. `[ROOT_CAUSE_2 — e.g., fragmented tools / no visibility]`
  3. `[ROOT_CAUSE_3]`

---

## 5. Target Users

| User Type | Official or `[ASSUMPTION]`? | Context / Role | Primary Goal |
| --- | --- | --- | --- |
| `[PRIMARY_USER]` | `[Official / ASSUMPTION]` | `[Where & how they use it]` | `[What they need to get done]` |
| `[SECONDARY_USER — optional]` | `[Official / ASSUMPTION]` | `[Context]` | `[Goal]` |

---

## 6. User Pain Points

- `[PAIN_POINT_1 — What frustrates the target user right now?]`
- `[PAIN_POINT_2 — Where do errors, delays, or high costs happen?]`
- `[PAIN_POINT_3]`

---

## 7. Expected Solution (What the Statement Asks For)

- **Official Expected Outcome:** `[Summarize what the prompt explicitly expects the solution to achieve]`
- **Primary Input -> Output:** `[What goes into the system?] -> [What useful result comes out?]`

---

## 8. Required Features (Official / Must-Have)

> List only requirements explicitly stated in the prompt (or mark `[ASSUMPTION]` if inferred as strictly necessary).

- [ ] `[REQUIRED_FEATURE_1]` — *(Source: Official / `[ASSUMPTION]`)*
- [ ] `[REQUIRED_FEATURE_2]` — *(Source: Official / `[ASSUMPTION]`)*
- [ ] `[REQUIRED_FEATURE_3]` — *(Source: Official / `[ASSUMPTION]`)*

---

## 9. Optional Features (Nice-to-Have / Stretch)

> Build **only** if the working MVP is finished and tested ahead of schedule.

- [ ] `[OPTIONAL_FEATURE_1]`
- [ ] `[OPTIONAL_FEATURE_2]`

---

## 10. Constraints & Restrictions

> Only record rules stated by the organizers. Write `"Not specified"` for anything unstated.

- **Time Limit:** `[e.g., 5 hours]`
- **Team / Submission Rules:** `[e.g., open-source repo, original code written during event, or "Not specified"]`
- **Data / Privacy / Platform Restrictions:** `[e.g., no paid-only APIs, offline demo required, or "Not specified"]`

---

## 11. Required Technologies or APIs (If Specified)

- **Officially Mandated Stack / APIs:** `[e.g., Must use Gemini API / Python / "None specified by organizers"]`
- **Allowed / Recommended Tools (`[ASSUMPTION]`):** `[e.g., React + FastAPI + SQLite]`

---

## 12. Expected Deliverables

> Check every deliverable actually required by the hackathon organizers.

- [ ] `[Working live web app / local demo]` — *(Official / `[ASSUMPTION]`)*
- [ ] `[Public GitHub repository + README.md]` — *(Official / `[ASSUMPTION]`)*
- [ ] `[Live pitch / recorded demo video]` — *(Official / `[ASSUMPTION]`)*
- [ ] `[Other — e.g., slide deck / architecture diagram / "Not specified"]`

---

## 13. Evaluation Criteria & Judging Priorities

> **Do NOT invent weights or criteria.** Paste official rubric items here, or write `"Not published — ask organizers"`.

| Criterion | Weight / Priority | How Our MVP Addresses It |
| --- | --- | --- |
| `[CRITERION_1 or "Not specified"]` | `[% or Priority]` | `[How we demonstrate this]` |
| `[CRITERION_2]` | `[% or Priority]` | `[How we demonstrate this]` |
| `[CRITERION_3]` | `[% or Priority]` | `[How we demonstrate this]` |

---

## 14. Our Proposed Solution

- **One-Line Pitch:** `[Product Name] helps [Target User] achieve [Outcome] by [Core Mechanism].`
- **How It Works (3 Steps):**
  1. `[Step 1: User action / input]`
  2. `[Step 2: Core processing / AI / automation / logic]`
  3. `[Step 3: Actionable result displayed & saved]`

---

## 15. Unique Selling Point (USP)

- **Why This Stands Out:** `[1–2 sentences on the single most memorable, useful, or practical differentiator for judges]`

---

## 16. MVP Scope (Locked for 5-Hour Build)

> Keep this small enough to finish, test, and demo cleanly.

- **Core User Journey (Demo Path):** `[Page/Action 1] -> [Action 2] -> [Verified Result]`
- **Minimum Pages / Screens Needed:** `[e.g., 1. Home/Workspace, 2. Result/History View]`
- **Safe Demo Fallback Plan:** `[What happens if an external API key fails or Wi-Fi drops?]`

---

## 17. Features Explicitly Out of Scope

> Agree upfront on what you will **NOT** build during the hackathon.

- `[OUT_OF_SCOPE_1 — e.g., Complex multi-role admin dashboard]`
- `[OUT_OF_SCOPE_2 — e.g., Payment billing / native mobile app]`
- `[OUT_OF_SCOPE_3 — e.g., Custom analytics charts with fake data]`

---

## 18. Open Questions & Assumptions

### Critical Questions to Ask Organizers / Team Before Coding
1. `[QUESTION_1 — e.g., Is user login required for the demo, or is a single workspace sufficient?]`
2. `[QUESTION_2 — e.g., Are sample datasets provided, or should we seed realistic demo inputs?]`

### Labeled Assumptions Log
- `[ASSUMPTION] [Assumption 1 — e.g., Single demo workspace without login is acceptable.]`
- `[ASSUMPTION] [Assumption 2 — Local SQLite / JSON persistence is acceptable if cloud DB isn't required.]`

---

## 19. Five-Hour Development Timeline

| Time Block | Milestone | Owner(s) | Done Criteria |
| --- | --- | --- | --- |
| `0:00 – 0:45` | Setup, Repo, DB Schema & UI Shell | `[Name]` | App boots locally + `/health` passes |
| `0:45 – 2:15` | Core Backend API & Main Logic/Integration | `[Name]` | Core endpoint + Safe Demo Fallback tested |
| `2:15 – 3:45` | Frontend Pages Wired to Real Backend | `[Name]` | Main user journey works end-to-end |
| `3:45 – 4:30` | Validation, Error/Empty States & Bug Fixes | `[Name]` | Mobile + desktop tested; zero console errors |
| `4:30 – 5:00` | Deploy / Local Backup, README & Pitch Rehearsal | `[All]` | Code frozen, GitHub clean, demo rehearsed |

---

## 20. Final Submission Checklist

- [ ] Core MVP user journey runs end-to-end without errors
- [ ] Safe local demo fallback tested (works even without live external APIs/Wi-Fi)
- [ ] Mobile & desktop views checked
- [ ] `.env` and secret keys excluded from GitHub (`.gitignore` + `.env.example` verified)
- [ ] `README.md` matches actual setup, run commands, and test results
- [ ] Live deployment URL (if applicable) and GitHub repo URL verified
- [ ] Demo pitch & 2-minute walkthrough rehearsed
