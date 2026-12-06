# Hackathon Testing and Quality Assurance Guide

Welcome! This beginner-friendly guide teaches you how to **test, debug, validate, and polish a hackathon application** within a **5-hour development window** on **Windows 11**.

Because the actual problem statement and technology stack will only be known on event day, this guide **does not assume a specific framework, language, or database**. Every command and code snippet uses safe placeholders, and any illustrative test scripts are clearly marked as **not executed**.

### Your Existing Windows 11 Testing Setup
- **Operating System & Shell:** Windows 11 with **Windows PowerShell 5.1**.
- **Python Virtual Environment:** `C:\NUTAN-HACKATHON\.venv`
- **Browser Automation Already Installed:** **Playwright 1.65.3** and **Chromium** are already installed inside that `.venv`.
- **Existing Skill Available:** `.agents/skills/webapp-testing` (includes helper utilities like `scripts/with_server.py`).
- **Important:** **Do not reinstall Playwright or Chromium or modify `.venv`** unless Chromium is genuinely missing!

> **Golden Rule of Hackathon QA:**
> **Test small pieces early instead of waiting until Hour 4, prioritize your #1 judge demo journey over 100% test coverage, and always re-verify after fixing a bug.**

---

## Table of Contents

1. [Testing Fundamentals](#1-testing-fundamentals)
2. [Types of Testing](#2-types-of-testing)
3. [Planning Test Cases](#3-planning-test-cases)
4. [Frontend Testing](#4-frontend-testing)
5. [Backend and API Testing](#5-backend-and-api-testing)
6. [Database Testing](#6-database-testing)
7. [Browser Automation with Playwright](#7-browser-automation-with-playwright)
8. [Python and JavaScript Testing](#8-python-and-javascript-testing)
9. [Debugging and Bug Reporting](#9-debugging-and-bug-reporting)
10. [Responsive and Cross-Browser Testing](#10-responsive-and-cross-browser-testing)
11. [Performance and Security Checks](#11-performance-and-security-checks)
12. [Testing Common Application Scenarios](#12-testing-common-application-scenarios)
13. [Five-Hour Hackathon Testing Strategy](#13-five-hour-hackathon-testing-strategy)
14. [Common Testing Problems and Fixes](#14-common-testing-problems-and-fixes)
15. [Final Demo-Readiness Checklist](#15-final-demo-readiness-checklist)

---

## 1. Testing Fundamentals

### What Is Software Testing?
**Software testing** is the process of checking whether your application actually works as intended—and finding broken buttons, error screens, missing data, or layout glitches **before** judges see them.

### Why Testing Matters in a 5-Hour Hackathon
In a short sprint, there is no time for long post-mortems during judging. A single uncaught bug (like a submit button that crashes when a field is empty, or a database row that disappears on refresh) can derail a 2-minute demo. Spending **5 minutes testing each feature as you build it** prevents an emergency scramble at `4:45`.

### Verification vs. Validation
- **Verification (*"Did we build it right?"*):** Checking that code runs cleanly without crashes, syntax errors, console errors, or broken API responses.
- **Validation (*"Did we build the right thing?"*):** Checking that the finished app actually solves the problem statement and feels clear to a first-time user.

### Test Cases, Expected Results, and Actual Results
- **Test Case:** A specific small check with steps to follow (e.g., *"Submit task form with empty title"*).
- **Expected Result:** What **should** happen (e.g., *"Shows friendly error message 'Title is required' and does not crash"*).
- **Actual Result:** What **actually** happened when you tried it. If Actual != Expected, you found a bug!

### Functional vs. Non-Functional Testing
- **Functional Testing:** Checks **what** the app does (clicking buttons, saving records, calculating totals, calling APIs).
- **Non-Functional Testing:** Checks **how well** it behaves (loading speed, mobile layout, security, handling slow networks).

### Test Early Instead of Waiting Until the End
Test immediately after building each slice (UI loads -> API returns data -> DB saves data -> full flow works). Fixing a bug when you just wrote those 20 lines takes 2 minutes; fixing five interacting bugs at Hour 4 takes 40 minutes.

---

## 2. Types of Testing

| Testing Type | Plain-English Meaning | Simple Example | When Useful in a 5-Hour Hackathon |
| --- | --- | --- | --- |
| **Manual Testing** | Clicking through the app yourself like a real user. | Filling a form, clicking Submit, refreshing the page. | **Every phase**—fast, practical, catches visual issues. |
| **Smoke Testing** | A quick 60-second check to confirm the app starts and opens without crashing. | Opening `http://localhost:PORT` and seeing the home page render. | Right after setup and right after deployment. |
| **Unit Testing** | Testing one small isolated function (math, formatter, validator). | Checking `calculateDiscount(100, 20)` returns `80`. | Useful for tricky calculations or parsing logic. |
| **Integration Testing** | Checking two parts working together (Backend <-> Database, Frontend <-> API). | `POST /api/items` writes to DB and `GET /api/items` returns it. | As soon as API + DB or Frontend + API are connected. |
| **End-to-End (E2E) Testing** | Testing a full real-user journey from UI click to saved output in a real browser. | User fills form in Chromium -> API saves -> reload still shows item. | Before code freeze and on the live Public URL (manual or Playwright). |
| **Regression Testing** | Re-testing old working features after you fix a bug or add something new. | Confirming login still works after editing the dashboard code. | After every significant fix in Hours 3–4. |
| **Acceptance Testing** | Checking the app against the official problem statement and judging rules. | Verifying every required deliverable and user flow works cleanly. | Around `3:45` and `4:40` before submission. |
| **Performance Testing** | Checking loading speed, asset sizes, and unnecessary repeated calls. | Checking Network tab so pages/APIs load smoothly without hanging. | During final QA (`~3:45`). |
| **Security Testing** | Checking secrets, auth, permissions, validation, and HTTPS config. | Verifying protected routes reject unauthenticated calls (`401`). | Before pushing to GitHub and after deployment. |

---

## 3. Planning Test Cases

Spend 5 minutes listing your core **user journeys** (the exact steps a judge will click through during your demo), then turn each journey into small test cases covering both:
- **Positive Scenarios:** Valid, normal inputs succeed cleanly.
- **Negative Scenarios:** Blank fields, wrong formats, duplicate items, or unreachable APIs fail gracefully without crashing.

Prioritize **P0 (Demo-Blocking Core Flow)** first, then **P1 (Important Edge Cases)**.

### Reusable Test-Case Table Template

| ID | Feature | Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- |
| `TC-01` | Initial Page Load | Open app URL in browser (`Ctrl + Shift + N` Incognito) | Page renders cleanly with HTTP `200`, zero console errors | *(Fill on test)* | `Pending` |
| `TC-02` | Core Create Flow (Positive) | Fill required fields with valid sample data and click Submit | Loading indicator appears, item saves, UI updates | *(Fill on test)* | `Pending` |
| `TC-03` | Empty Form Submit (Negative) | Leave required field blank and click Submit | Friendly inline validation error shown; no `500` crash | *(Fill on test)* | `Pending` |
| `TC-04` | Persistence Check | Refresh browser (`Ctrl + R`) after creating an item | Created item remains visible (if persistence is required) | *(Fill on test)* | `Pending` |
| `TC-05` | Mobile Layout | Resize browser to `375 x 812` width | Buttons/forms fit cleanly; zero horizontal scrollbar | *(Fill on test)* | `Pending` |

---

## 4. Frontend Testing

Open your running app in a browser, press **`F12`** to open Developer Tools (**Console** and **Network** tabs), and verify:

- **Page Rendering:** Styles, Tailwind classes, fonts, icons, and images load properly (no broken image icons or unstyled plain HTML).
- **Navigation:** Every navbar link, tab, and back button loads the right view—including pressing **Browser Refresh (`Ctrl + R`)** on sub-pages!
- **Buttons & Links:** Every visible button either performs an action or is clearly disabled with a tooltip/reason—never leave dead placeholder buttons in the final demo.
- **Forms & Validation:** Test empty submissions, extra spaces, long text, and invalid numbers/emails. Confirm the submit button disables briefly during submission to prevent duplicate clicks.
- **UI States (All 4):**
  - *Loading state:* Spinner or `"Saving..."` label while waiting.
  - *Success state:* Clear confirmation or updated list.
  - *Empty state:* Friendly message when `0` items exist (e.g., `"No items yet—create your first one!"`), not a blank void or crash.
  - *Error state:* Clear readable alert if an API fails, plus a retry option.
- **Browser Console Errors:** Console tab shows zero red uncaught exceptions (`TypeError`, `ReferenceError`) and zero CORS errors.
- **Accessibility Basics:**
  - Press `Tab` across the page—can you reach inputs and buttons in logical order with a visible focus outline?
  - Are text colors readable against the background?
  - Do inputs have clear labels and images have `alt` text?

---

## 5. Backend and API Testing

If your project includes a backend API, test endpoints directly from **Windows PowerShell 5.1** before blaming the frontend! *(Replace `http://localhost:8000` and `YOUR_TOKEN_HERE` with your actual local server URL and test credentials.)*

- **Endpoint Availability (Health Check):**
  ```powershell
  Invoke-WebRequest -Uri "http://localhost:8000/health" -Method Get | Select-Object StatusCode, Content
  ```
- **Successful `GET` & `POST` (`200` / `201`):**
  ```powershell
  $body = @{ title = "Sample test item" } | ConvertTo-Json
  Invoke-RestMethod -Uri "http://localhost:8000/api/items" -Method Post -ContentType "application/json" -Body $body
  ```
- **Request Validation (`400` / `422`):** Send an empty `{}` body and confirm the backend returns a clean `400` or `422` error JSON instead of crashing with `500`.
- **Authentication & Authorization (`401` / `403`):** If routes are protected, call them *without* an `Authorization` header and confirm `401` is returned; test with a placeholder header (`"Authorization" = "Bearer YOUR_TOKEN_HERE"`) for authorized access.
- **Error Handling Safety:** Confirm error replies contain friendly JSON messages (`{"error": "..."}`) and never raw database passwords or full code stack traces.

---

## 6. Database Testing

If your application uses a database, test these 8 checks using **disposable sample data** (never test destructive deletes on carefully prepared demo data right before judging!):

1. **Insert, Retrieve, Update, Delete (CRUD):** Verify each operation succeeds end-to-end.
2. **Required Fields:** Try inserting a record missing a required field—confirm clean rejection (`400`/`422`).
3. **Duplicate Records:** Try inserting a duplicate unique email/code—confirm clean `409` or validation message.
4. **Foreign Key Constraints:** Confirm invalid parent IDs are rejected cleanly instead of leaving orphan records.
5. **Empty Database Behavior:** Clear test rows (`0` records) and verify `GET` returns `[]` with HTTP `200` and the UI displays an empty state gracefully.
6. **Persistence After Restart:** Stop your local server (`Ctrl + C`), start it again, reload the browser, and confirm saved records remain intact.
7. **Data Integrity:** Check numbers, dates, and text formatting match what the user submitted.
8. **Cleanup:** Reset disposable test records afterward so your demo starts with clean, realistic sample data.

---

## 7. Browser Automation with Playwright

### What Playwright Does
**Playwright** launches a real **Chromium** browser programmatically from Python so you can automatically open pages, wait for JavaScript to finish rendering, click buttons, fill forms, read browser console errors, and take screenshots as visual proof.

### Using Your Existing `.venv` (Windows PowerShell 5.1)
Playwright `1.65.3` and Chromium are **already installed** in `C:\NUTAN-HACKATHON\.venv`. Activate the environment and verify the installed version:

```powershell
cd C:\NUTAN-HACKATHON
.\.venv\Scripts\Activate.ps1
python -m playwright --version
```

### Checking Chromium Availability (Without Reinstalling)
Before touching any installation command, verify that Chromium launches cleanly using a quick read-only check inside your activated `.venv`:

```powershell
python -c "from playwright.sync_api import sync_playwright; p = sync_playwright().start(); b = p.chromium.launch(headless=True); print('Chromium OK'); b.close(); p.stop()"
```

> **Important Rule:** **Only** attempt browser installation (`python -m playwright install chromium`) if that check reports that the Chromium executable is actually missing. Do not reinstall tools that already work!

### Using the Existing `webapp-testing` Skill
Your workspace already includes `.agents/skills/webapp-testing`:
- It provides `scripts/with_server.py` to automatically start your local server(s), wait for ports to open, run your Python Playwright script, and shut servers down cleanly.
- To see its options first, run:
  ```powershell
  python .agents/skills/webapp-testing/scripts/with_server.py --help
  ```
- It follows a **Reconnaissance-Then-Action** pattern:
  1. Navigate to the URL and wait for readiness (`page.wait_for_load_state("networkidle")`).
  2. Capture a screenshot or inspect rendered elements (`page.screenshot(...)`, `page.locator("button").all()`).
  3. Identify reliable selectors from the actual rendered page.
  4. Click, fill forms, and assert expected results.

### Best Practices for Reliable Playwright Scripts
- **Wait for Readiness:** Always wait for `page.wait_for_load_state("networkidle")` or `expect(locator).to_be_visible()` before inspecting content—never read the DOM before React/Vite finishes mounting!
- **Avoid Fragile Selectors & Fixed Sleeps:** Prefer semantic locators (`page.get_by_role("button", name="Submit")`, `page.get_by_label("Email")`, `page.get_by_text(...)`, or `data-testid`) over long brittle CSS chains like `div > div:nth-child(3) > span`. Avoid arbitrary `time.sleep(5)` calls—let Playwright's built-in auto-waiting handle timing.
- **Capture Failure Evidence:** Save screenshots (`page.screenshot(path="screenshot.png", full_page=True)`) and listen to console errors (`page.on("console", ...)`) whenever a check fails.

### Small Illustrative Python Playwright Example
> **Illustrative Example Only — Not Executed:** Replace `http://localhost:PORT` with your running app's actual local URL (for example, `http://localhost:5173` or `http://localhost:3000`) and replace `"h1"` / `"Expected Heading"` with a real element from your page.

```python
from playwright.sync_api import sync_playwright, expect

APP_URL = "http://localhost:PORT"  # Replace PORT with your app's local port

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page(viewport={"width": 1280, "height": 800})

    console_errors = []
    page.on("console", lambda msg: console_errors.append(msg.text) if msg.type == "error" else None)

    page.goto(APP_URL)
    page.wait_for_load_state("networkidle")

    # Verify page title is non-empty and main heading is visible
    print("Page title:", page.title())
    heading = page.locator("h1").first
    expect(heading).to_be_visible()

    page.screenshot(path="smoke-check.png", full_page=True)
    print("Console errors found:", len(console_errors))
    browser.close()
```

---

## 8. Python and JavaScript Testing

Choose lightweight unit/API tests **only according to your actual stack and remaining time**—do not install heavy frameworks you won't use:

- **Python (`pytest` or built-in `unittest`):**
  - `unittest` is built into Python (zero installation).
  - `pytest` (if installed in your project environment) is great for quick tests of pure helper functions or FastAPI (`TestClient`) / Flask (`app.test_client()`) routes.
- **JavaScript / TypeScript (`Vitest` or `Jest`):**
  - **Vitest** fits naturally with Vite/React projects for testing utility calculations, data formatters, or component rendering (React Testing Library).
  - **Jest** is common in Node.js or older React setups.
- **Framework-Specific Helpers:**
  - **FastAPI:** Interactive `/docs` UI + `fastapi.testclient.TestClient`.
  - **Next.js / Vite:** Production build check (`npm run build`) catches TypeScript and bundling mistakes across the entire frontend before you even deploy!

---

## 9. Debugging and Bug Reporting

When something breaks, follow this calm 8-step debugging loop instead of randomly editing code:

1. **Reproduce the Bug:** Find the exact sequence of clicks/inputs that makes it happen every time.
2. **Read Terminal Output:** Check the backend PowerShell window for red Python tracebacks or Node stack traces—the bottom-most lines usually tell you the exact file and line number.
3. **Read Browser Console Errors (`F12` -> Console):** Look for red JS errors, `undefined` property reads, or CORS blocks.
4. **Inspect Network Requests (`F12` -> Network):** Click the failing request and inspect **Status Code**, **Request Payload**, and **Response** body.
5. **Check Environment Variables:** Verify `.env` exists in the right folder, has the exact variable name, and the server was restarted after editing `.env`.
6. **Narrow Down the Layer:** Test the backend endpoint directly in PowerShell. If PowerShell succeeds, the bug is in the frontend; if PowerShell fails, the bug is in the backend or database.
7. **Fix One Problem at a Time:** Change one thing, save, and test—never rewrite three files at once while guessing.
8. **Re-Test After Fixing:** Verify the bug is gone **and** run a quick regression check on the rest of the main user journey.

### Simple Bug-Report Template (For Notes or Google Antigravity)
```markdown
- **Bug Title:** [Short summary, e.g., Submitting empty task returns 500]
- **Where Found:** [Localhost / Deployed URL, page or endpoint]
- **Steps to Reproduce:** 1. ... 2. ... 3. ...
- **Expected Result:** [...]
- **Actual Result / Exact Error:** [Paste exact console/terminal error]
- **Screenshot / Status Code:** [e.g., HTTP 500 on POST /api/tasks]
```

---

## 10. Responsive and Cross-Browser Testing

Never assume your layout works just because it looks good on a wide 16:9 Windows laptop screen!

- **Three Key Viewports to Check (in DevTools `Ctrl + Shift + M`):**
  - **Desktop:** `1280 x 800`
  - **Tablet:** `768 x 1024`
  - **Mobile:** `375 x 812`
- **What to Check at Each Size:**
  - Zero horizontal scrolling (`scrollWidth <= clientWidth`).
  - Navigation menus collapse cleanly (no overlapping links or hidden logo).
  - Tables, charts, and code/JSON blocks wrap or scroll inside their own container rather than breaking the page width.
  - Forms and primary submit buttons fit comfortably and remain easy to tap.
- **Cross-Browser Check:** Test in at least **two browsers/devices** available to you (for example, Microsoft Edge or Google Chrome on Windows 11, headless Chromium via Playwright, and your own smartphone on mobile/Wi-Fi).

---

## 11. Performance and Security Checks

### Basic Performance Checks
- **Slow Page Loading:** Check the Browser **Network** tab (`F12`) sorted by **Time** or **Size** to spot sluggish requests.
- **Large Assets:** Compress or resize multi-megabyte images/videos so the page loads quickly on venue Wi-Fi.
- **Unnecessary API Requests:** Watch the Network tab while idle—if your app fires the same `GET` request dozens of times per second, you likely have a missing dependency array in a React `useEffect`!

### Essential Security Checks
- **No Exposed Secrets:** Check Browser DevTools (`Network` & `Sources`) and `git status` in PowerShell to confirm zero API keys or `.env` files are leaked.
- **Auth & Role Checks:** Verify protected endpoints return `401`/`403` when accessed without valid permissions.
- **Input Validation & Safe Errors:** Send bad input and verify clean error messages without raw SQL or internal file paths.
- **HTTPS & Production Config:** Confirm `DEBUG` mode is off and CORS allows only your exact origins on the deployed site.

For full security and authentication checklists, see [`documentation/HACKATHON-AUTHENTICATION-SECURITY-GUIDE.md`](./HACKATHON-AUTHENTICATION-SECURITY-GUIDE.md).

---

## 12. Testing Common Application Scenarios

> **Hypothetical Notice:** The six scenarios below are **hypothetical examples only**—they are **not** predictions of your event-day problem statement.

- **Simple Websites:** Test every navigation link, external link, image load, console error check, and mobile layout (`375 x 812`).
- **CRUD Applications:** Test Create -> Read -> Update -> Delete -> Reload persistence, blank/invalid input rejection, duplicate handling, and empty-list UI.
- **Dashboard Applications:** Test empty data, large numbers/long labels in cards, filter/sort resets, chart resizing on mobile, and clean formatting (`0` vs `NaN` vs `undefined`).
- **AI-Powered Applications:** Test normal prompt -> loading spinner -> formatted result, empty prompt rejection, long prompt handling, timeout/error UI, and labeled Safe Demo Fallback if API is unavailable.
- **Apps Using External APIs:** Test PowerShell endpoint reachability, missing/invalid API key error handling, timeout behavior, and rate-limit (`429`) UI message.
- **Multi-User Applications:** Test two separate accounts (Incognito + normal window), verify User A cannot edit/view User B's private items (IDOR check), and test logout behavior.

---

## 13. Five-Hour Hackathon Testing Strategy

| Time Window | Testing Focus | What to Do |
| --- | --- | --- |
| **1:00 – 3:25** (During Build) | **Smoke & Feature Checks** | Run a 60-second smoke test after each milestone (page loads, API responds, DB writes). Run `npm run build` once mid-build if using JS/TS. |
| **3:25 – 4:05** (Dedicated QA Window) | **Critical Journey, API, DB & Mobile** | Test the #1 judge demo journey end-to-end, negative inputs, API/DB CRUD + restart persistence, responsive viewports (`375 x 812`), and regression after fixes. |
| **4:05 – 4:40** (Deployment Window) | **Live Public URL Verification** | Open the deployed URL in **Incognito**, re-run the #1 user journey, check console errors, check persistence on reload, and verify mobile view. |
| **4:40 – 5:00** (Code Freeze) | **Demo Rehearsal Only** | **Stop editing code!** Pre-warm sleeping backends and rehearse your exact 2-minute live click-through + local fallback. |

### When Time Is Running Out
If you only have 15 minutes left:
1. Test **only** your #1 judge demo journey from start to finish.
2. Hide or remove broken half-finished secondary buttons instead of trying to debug them at `4:45`.
3. Verify your local `localhost` backup works cleanly.

---

## 14. Common Testing Problems and Fixes

| Problem / Symptom | Likely Cause | How to Fix It |
| --- | --- | --- |
| **Application does not start** | Missing dependency, syntax error, wrong folder, or `.venv` not activated. | Activate `.venv` or run `npm install`; read the first error line in PowerShell carefully. |
| **Wrong URL or port** | Frontend tries `localhost:3000` while backend runs on `localhost:8000`, or Vite chose `5174`. | Check the exact URL printed in terminal output and update `.env` / `VITE_API_URL`. |
| **Button does nothing** | Missing `onClick`/`onSubmit` handler, JS error earlier in file, or form `type="button"` vs `"submit"` mismatch. | Open Browser DevTools (`F12` -> Console) to inspect errors and verify handler wiring. |
| **Form submission fails** | Validation mismatch, missing `Content-Type: application/json`, or blocked CORS. | Inspect **Network** tab -> click failing request -> read exact status code and response JSON. |
| **API returns an error (`4xx`/`5xx`)** | Wrong JSON field names, missing `.env` variable, or unhandled server exception. | Test the endpoint directly in PowerShell (`Invoke-RestMethod`) and read backend terminal logs. |
| **Database changes are not saved** | Forgot `conn.commit()` (in raw Python DB code), writing to temporary state, or ephemeral cloud SQLite. | Commit transactions / use context managers, and use persistent cloud PostgreSQL in production. |
| **Playwright cannot find Chromium** | Running global `python` instead of `C:\NUTAN-HACKATHON\.venv` Python. | Activate `.\.venv\Scripts\Activate.ps1` first; only run `playwright install chromium` if actually missing. |
| **Browser test times out** | Server isn't running on that port, or script waits for a selector that never renders. | Verify server is running locally first, wait for `networkidle`, and inspect a screenshot. |
| **Selector cannot find an element** | Typo in text/ID, element is inside an unopened tab/modal, or page wasn't finished loading. | Wait for `networkidle`, take a debug screenshot, and verify exact visible text/attributes. |
| **Works locally, fails after deployment** | Missing host env var, CORS blocking live domain, case-sensitive Linux import, or sleeping Render server. | Inspect host build/runtime logs, check env vars & CORS, and test live URL in Incognito. |

---

## 15. Final Demo-Readiness Checklist

Complete this final check before presenting to judges:

- [ ] **Reliable Startup:** Application starts cleanly every time (and production build passes without errors).
- [ ] **Critical User Journey Verified:** The #1 demo flow works smoothly end-to-end from initial input to final output.
- [ ] **Controls & Forms Verified:** Every visible button, link, and form works cleanly (no dead buttons; validation handles empty/bad input).
- [ ] **API & Database Verified:** All key API calls succeed and database records persist across browser refresh (`Ctrl + R`).
- [ ] **Zero Console Errors:** Browser DevTools Console shows zero uncaught red errors or failed `5xx` network requests.
- [ ] **Mobile Layout Usable:** Verified at `375 x 812` viewport with no broken overflow or unreachable buttons.
- [ ] **Demo Data Ready:** Sample inputs, realistic seed data, and any demo credentials are copied and ready to paste smoothly.
- [ ] **Zero Exposed Secrets:** `.env` is ignored by Git (`git status` clean) and no private keys appear in browser network/source tabs.
- [ ] **Public Deployment Tested:** Live URL tested in an Incognito window (and any free-tier sleeping server pre-warmed 3–5 minutes early).
- [ ] **Backup Local Demo Ready:** Local `localhost` version still runs cleanly (plus backup screenshots / short screen recording saved).
- [ ] **Presentation Rehearsed:** Walked through the full 2-minute pitch and live click-through at least once without errors.
