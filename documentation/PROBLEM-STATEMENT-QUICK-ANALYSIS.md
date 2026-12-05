# Problem Statement Quick Analysis Worksheet

Use this worksheet during the **first 25 minutes** of the **Nutan Vibe Coding Hackathon** as soon as the official problem statement is announced. Fill out every section cleanly **before** asking Google Antigravity to write any application code.

> **Beginner Tip:** Keep your answers short (1–3 lines per field). Pair this worksheet with [`prompts/01-problem-statement-analysis.md`](../prompts/01-problem-statement-analysis.md) to get a complete review from Antigravity.

---

## Short Worked Example (EXAMPLE ONLY — Completely Fictional Problem)

> **NOTICE:** Everything inside this example box is **100% fictional** and shown **only** to illustrate how to fill out this worksheet quickly. Do **not** treat this as your hackathon topic.

- **Fictional Problem:** *"Students at a fictional university lose water bottles and chargers every week, and campus lost-and-found desks rely on messy paper logbooks that nobody checks."*
- **Problem in Simple Words:** Students cannot easily check if a lost item was turned in, and desk staff waste time flipping through paper notes.
- **Target Users:** Students who lost an item; campus desk staff logging found items.
- **Essential MVP:** One simple web form for staff to log a found item (name, category, pickup desk) + one searchable page for students to filter and find matching items.
- **Cut for 5-Hour Feasibility:** Native mobile app, student university SSO login, and automated email alerts *(moved to Optional/Out of Scope)*.

---

## 1. Official Problem Statement

> Paste the **exact, unedited** official problem statement here so you never drift away from what organizers asked for.

```text
[PASTE THE EXACT OFFICIAL PROBLEM STATEMENT TEXT HERE]
```

- **Event / Track Name:** `________________________________________`
- **Official Submission Deadline & Timezone:** `________________________________________`

---

## 2. Problem in Simple Words

Explain what needs to be solved as if you are telling a friend in 2–3 plain sentences:

- **Summary:**
  `________________________________________________________________________________`
  `________________________________________________________________________________`

---

## 3. Target Users

Who directly faces this problem? *(Only list user types supported by the official prompt—mark `[ASSUMPTION]` if inferred.)*

| User Type | Official or `[ASSUMPTION]`? | Who They Are | What They Need Most |
| --- | --- | --- | --- |
| Primary User: `_______________` | `[ ] Official` / `[ ] ASSUMPTION` | `_________________________` | `_________________________` |
| Secondary User (if any): `______` | `[ ] Official` / `[ ] ASSUMPTION` | `_________________________` | `_________________________` |

---

## 4. Current Pain Points

What is slow, frustrating, error-prone, or inefficient right now?

1. `________________________________________________________________________________`
2. `________________________________________________________________________________`
3. `________________________________________________________________________________`

---

## 5. Expected Outcome

What should our application achieve for the user when it works properly?

- **Main Input (What the user puts in):** `___________________________________________`
- **Main Output (What helpful result they get):** `____________________________________`
- **Success Signal (How judges see it works):** `______________________________________`

---

## 6. Mandatory Requirements

List every requirement **explicitly stated** in the official problem statement:

- [ ] `Mandatory Requirement 1: _______________________________________________________`
- [ ] `Mandatory Requirement 2: _______________________________________________________`
- [ ] `Mandatory Requirement 3: _______________________________________________________`
- [ ] `Mandatory Requirement 4: _______________________________________________________`

---

## 7. Optional Features (Only If Time Permits)

> **Rule:** Do **not** build any item below until your Essential MVP works end-to-end and is tested.

- [ ] `Optional Feature 1: ___________________________________________________________`
- [ ] `Optional Feature 2: ___________________________________________________________`
- [ ] `Optional Feature 3: ___________________________________________________________`

---

## 8. Constraints & Event Rules

Record only real constraints from organizers or your team setup. Write `"Not specified"` if unknown—never invent rules.

| Constraint Category | Official Rule or Real Limit |
| --- | --- |
| **Time Limit** | `~5 hours (include testing, deployment & demo prep)` |
| **Required / Restricted Technologies** | `___________________________________________________` |
| **APIs / Keys Available** | `___________________________________________________` |
| **Budget / Free-Tier Limits** | `___________________________________________________` |
| **Internet / Offline Demo Rules** | `___________________________________________________` |
| **Deliverables / Judging Rules** | `___________________________________________________` |

---

## 9. Assumptions (`[ASSUMPTION]` Log)

Anything not explicitly confirmed by organizers belongs here so you remember to verify or disclose it honestly:

- `[ASSUMPTION] 1: __________________________________________________________________`
- `[ASSUMPTION] 2: __________________________________________________________________`
- `[ASSUMPTION] 3: __________________________________________________________________`
- **Questions to Ask Organizers Right Now:**
  - `Question 1: _____________________________________________________________________`
  - `Question 2: _____________________________________________________________________`

---

## 10. Proposed Solution

Explain your application idea in simple, beginner-friendly language:

- **One-Line Pitch:**
  *"Our app helps `[Target User]` solve `[Core Problem]` by `[Simple Mechanism]`."*
  `________________________________________________________________________________`
- **How It Solves the Root Cause:**
  `________________________________________________________________________________`

---

## 11. Unique Value

Why is this solution genuinely useful, memorable, or different—without adding unnecessary complexity?

- **Key Differentiator:**
  `________________________________________________________________________________`

---

## 12. Essential MVP (Smallest Working Solution)

Identify the **bare minimum** end-to-end product that proves your solution works in a 2-minute live demo:

- **Core Capability 1:** `____________________________________________________________`
- **Core Capability 2:** `____________________________________________________________`
- **Core Capability 3:** `____________________________________________________________`
- **Explicitly Cut / Out of Scope for Today:**
  - `Cut 1: ________________________________________________________________________`
  - `Cut 2: ________________________________________________________________________`

---

## 13. Main User Journey

Describe the exact step-by-step path a user (and a judge) follows from opening the app to seeing the real result:

1. **Start / Land:** `_______________________________________________________________`
2. **User Action / Input:** `________________________________________________________`
3. **System Action (API / Logic / DB):** `___________________________________________`
4. **Visible Result / Saved State:** `_______________________________________________`

---

## 14. Required Pages & Features

List **only** the pages/views strictly required for the MVP (aim for 1–4 views max):

| Page / View Name | Route (e.g., `/`) | Purpose | Main Buttons / Forms / Output |
| --- | --- | --- | --- |
| `___________________` | `_____________` | `_________________________` | `___________________________________` |
| `___________________` | `_____________` | `_________________________` | `___________________________________` |
| `___________________` | `_____________` | `_________________________` | `___________________________________` |

---

## 15. Data & Integrations

Identify what real data, storage, and external services are needed:

- **Data Stored (Tables / Fields):** `________________________________________________`
- **Where Data Is Stored:** `[ ] None needed` / `[ ] Local SQLite or JSON` / `[ ] Cloud DB (e.g., Supabase)`
- **External APIs / AI Models Required:** `__________________________________________`
- **Sample / Synthetic Demo Data Needed?** `[ ] Yes (label clearly as synthetic)` / `[ ] No`
- **Safe Demo / Fallback Plan (if an external API key or Wi-Fi fails):**
  `________________________________________________________________________________`

---

## 16. Technology Stack (Chosen After Analyzing Requirements)

> Fill this out **only after** finishing Sections 1–15. Pick the simplest reliable tools that fit the actual requirements.

| Layer | Chosen Tool | Why It Fits These Requirements (Simple Reason) |
| --- | --- | --- |
| **Frontend** | `_____________________` | `___________________________________________________` |
| **Backend / API** | `_____________________` | `___________________________________________________` |
| **Database** | `_____________________` | `___________________________________________________` |
| **AI / External SDK** | `_____________________` | `___________________________________________________` |
| **Hosting (Optional)** | `_____________________` | `___________________________________________________` |

---

## 17. Five-Hour Feasibility Check

Be brutally honest before starting: what could slow you down, and what will you cut if behind schedule?

| Risk / Bottleneck | Likelihood (`L/M/H`) | How We Avoid or Simplify It Now | Fallback If It Breaks |
| --- | --- | --- | --- |
| `_________________________` | `_____` | `______________________________________` | `___________________________` |
| `_________________________` | `_____` | `______________________________________` | `___________________________` |
| `_________________________` | `_____` | `______________________________________` | `___________________________` |

- **What I Will Cut First If Running Behind Schedule:** `_____________________________`

---

## 18. Final Approval Gate (Complete Before Coding)

Check every box below before asking Antigravity to plan UI/architecture or write a single line of code:

- [ ] I pasted and read the **entire official problem statement** without skipping constraints.
- [ ] I can explain the **problem, target user, and expected outcome** in plain English.
- [ ] Mandatory requirements are separated from `[ASSUMPTION]` items and Optional features.
- [ ] My **Essential MVP** is realistic to build, test, and demo within **5 hours**.
- [ ] My technology stack was chosen *after* understanding the requirements—not guessed blindly.
- [ ] I have a **Safe Demo / Fallback Plan** if external APIs or deployment hit issues.
- [ ] **Problem Understood & MVP Approved:** Ready to move to `prompts/02-ui-ux-design-planner.md` and `prompts/03-project-architecture-planner.md` before coding!

**Approved By:** `_____________________` | **Time:** `_____________`
