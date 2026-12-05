# Final Hackathon Submission Checklist

> **Verification Rules (Read Before Checking Boxes):**
> - **Do NOT check any item automatically.** Only mark `- [x]` after someone on the team has directly tested or verified it.
> - **Never assume** a requirement, deployment, or submission rule is satisfied without checking the running app, live URL, GitHub repository, or official organizer instructions.
> - Items are grouped by priority: **`Required`**, **`Recommended`**, and **`If Applicable`**.

---

## Project Metadata

- **Project Name:** `[PROJECT_NAME]`
- **Hackathon Name:** `[HACKATHON_NAME]`
- **Official Submission Deadline:** `[YYYY-MM-DD HH:MM TZ — verified from official organizer rules]`
- **Final Verification Owner(s):** `[NAME(S)]`

---

## 1. Problem Statement Compliance

### Required
- [ ] Solution directly addresses the real-world problem stated in the official prompt.
- [ ] All mandatory requirements from the problem statement are implemented (verified feature by feature).
- [ ] Core MVP scope is complete and coherent without relying on unbuilt promises.

### Recommended
- [ ] Assumptions made during planning are documented clearly and do not contradict official rules.

### If Applicable
- [ ] Track-specific rules, datasets, or mandated APIs/models specified by organizers are integrated and verified.

---

## 2. Application Functionality

### Required
- [ ] Application starts cleanly from scratch using documented startup commands.
- [ ] Main user journey works end-to-end (UI input -> backend/logic -> persistence/output -> visible result).
- [ ] All visible buttons, forms, navigation links, APIs, and database operations perform real actions.
- [ ] Zero critical errors, dead buttons, disconnected forms, or misleading placeholder metrics.

### Recommended
- [ ] Seed / sample demo data loads cleanly so judges can test immediately without tedious setup.

### If Applicable
- [ ] Authentication and authorization flows (login, logout, protected routes) work reliably.
- [ ] External API / AI integrations work live, and Safe Demo / Fallback Mode activates gracefully if keys are missing or rate-limited.

---

## 3. UI/UX Quality

### Required
- [ ] Visual design is clean, intentional, consistent, and free of obvious layout breaks.
- [ ] Desktop, tablet, and mobile layouts are verified responsive without clipped controls or horizontal overflow.
- [ ] Loading, empty, success, and error states are implemented and verified across core workflows.
- [ ] Copy is readable, clear, and uses plain language for users and judges.

### Recommended
- [ ] Basic accessibility checks passed: visible keyboard focus rings, `Tab` navigation, semantic labels, and readable text contrast.

### If Applicable
- [ ] Domain-specific design system or brand guidelines (e.g., locked colors, typography, iconography) are followed consistently.

---

## 4. Testing and Quality Assurance

### Required
- [ ] Critical user journeys tested manually on the actual running application (post-final edit).
- [ ] Browser developer console and backend server logs inspected for uncaught exceptions, hydration errors, or unexpected `4xx`/`5xx` failures.
- [ ] Known bugs, edge cases, and current limitations are honestly documented.

### Recommended
- [ ] Existing automated tests (unit, API, and/or Playwright E2E checks) executed after the final edit with observed pass/fail results recorded.

### If Applicable
- [ ] Regression checks re-run after every late-stage bug fix without disabling features or relaxing assertions.

---

## 5. Deployment

### Required
- [ ] Production build (`npm run build` / equivalent) passes cleanly without build errors.
- [ ] Reliable local demo fallback (`localhost`) is preserved and verified in case live hosting or venue Wi-Fi fails.

### Recommended
- [ ] Public deployment URL opens cleanly and survives a live end-to-end walkthrough of the main user journey.
- [ ] Database persistence verified in the deployed environment (data survives page reload and server restart/re-query).

### If Applicable
- [ ] Production environment variables, CORS allowlists, and free-tier warm-up / cold-start checks verified on the hosting platform.

---

## 6. GitHub and Documentation

### Required
- [ ] `README.md` is complete, accurate, and matches the actual implemented codebase.
- [ ] Installation, environment setup, and local run instructions verified step-by-step.
- [ ] `.gitignore` checked to exclude `.env`, `.env.local`, `node_modules/`, `.venv/`, build outputs, and logs.
- [ ] Repository history and working tree scanned to confirm **zero secrets, API keys, passwords, or `.env` files** are committed.
- [ ] GitHub repository is accessible at the intended URL and visibility (`Public` if required by organizers).

### Recommended
- [ ] `.env.example` is up to date with all required variable names and safe placeholder descriptions.
- [ ] Screenshots or architecture diagram in `README.md` resolve cleanly with no broken links.

### If Applicable
- [ ] API documentation and an approved open-source `LICENSE` file are included.

---

## 7. Hackathon Submission Requirements

### Required
- [ ] Final GitHub repository URL copied and verified in an incognito/logged-out browser tab (if public).
- [ ] All required submission platform fields and forms completed accurately (title, summary, track, tags).
- [ ] Team member names, emails/handles, and roles entered accurately.
- [ ] Submission deadline and timezone verified directly against official organizer instructions.

### Recommended
- [ ] Submission confirmed and saved well ahead of the deadline buffer (avoid last-minute upload spikes).

### If Applicable
- [ ] Verified live demo URL submitted in the official portal.
- [ ] Demo video (recorded, audio checked, link permissions set to viewable) and/or screenshots uploaded if required by rules.
- [ ] Disposable demo credentials included **only** if auth is required and credentials are strictly non-sensitive.

---

## 8. Final Presentation

### Required
- [ ] Short, crisp explanation of the real-world problem (20–30 seconds).
- [ ] Live walkthrough of the core solution demonstration (main user journey).
- [ ] Clear unique value proposition explaining why this solution matters.
- [ ] Honest summary of real verified results and current limitations.
- [ ] Backup demo ready (verified `localhost` run and/or recorded walkthrough video ready to play).

### Recommended
- [ ] Brief, beginner-friendly technology stack & architecture explanation ready for Q&A.
- [ ] Live demo timed to fit strictly within the pitch slot (with 20–30 seconds buffer).

### If Applicable
- [ ] Pitch slide deck exported/cached locally (PDF + web backup) and tested on the presentation screen resolution.

---

## 9. Blockers & Remaining Work

> Record every unverified item, open bug, missing credential, or last-minute task here before submitting.

| Priority | Item / Blocker Description | Impact on Submission | Owner | Target Resolution / Fallback |
| --- | --- | --- | --- | --- |
| `[Critical / High / Medium]` | `[Describe exact blocker or unverified check]` | `[e.g., Live deployment URL blocked]` | `[Name]` | `[e.g., Use verified localhost fallback]` |
| `[Priority]` | `[Describe remaining task]` | `[Impact]` | `[Name]` | `[Action]` |

### Final Go / No-Go Sign-Off
- **Verified By:** `[Name(s)]`
- **Timestamp:** `[YYYY-MM-DD HH:MM TZ]`
- **Submission Status:** `[ ] Ready to Submit` / `[ ] Blocked (See Section 9)`
