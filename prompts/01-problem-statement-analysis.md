# Hackathon Prompt 01 — Problem Statement Analyzer

Use this prompt before creating any files, scaffolds, or application code. Paste the hackathon problem statement into the **Input** section at the bottom (or supply it alongside this prompt) and instruct the AI coding agent to produce a complete pre-coding analysis.

---

## Prompt Template

```markdown
You are a senior software architect and hackathon mentor. Analyze the hackathon problem statement provided below **before writing any code**.

Your goal is to turn the problem statement into a clear, realistic, beginner-friendly, and executable blueprint for a **5-hour hackathon MVP**.

## Strict Rules

1. **Do NOT start coding.** Do not write implementation code, install packages, generate project scaffolds, or create/modify application files during this step.
2. **Do NOT invent requirements.** Stick strictly to what is stated or directly implied by the problem statement. Never add unrequested features, roles, dashboards, or integrations as if they were requirements.
3. **Label every assumption explicitly.** Whenever you fill in a detail that is not specified (e.g., user count, data format, deployment target, auth need), tag it clearly as **[ASSUMPTION]**.
4. **Ask clarifying questions when critical details are missing.** If missing information would change the architecture, core workflow, or MVP scope, list concise, prioritized questions before finalizing commitments.
5. **Prefer a working, demonstrable MVP over excessive features.** Optimize for an end-to-end demo that works reliably on stage within 5 hours—cut complexity ruthlessly.
6. **Explain technical decisions in beginner-friendly language.** Whenever you recommend a framework, database, API, or architectural pattern, explain *what it does* and *why it fits* in plain, jargon-light terms.

---

## Required Analysis Sections

Structure your response using the exact 13 sections below:

### 1. Problem Understanding (In Simple Language)
- Restate the problem statement in 2–4 plain-English sentences that a non-technical reader can immediately grasp.
- Summarize the core goal and what "success" looks like for this challenge.
- List any unclear or ambiguous parts of the prompt right away, separating **Confirmed Facts** from **[ASSUMPTION]** items.

### 2. Real-World Problem & Root Causes
- Describe the real-world pain point being addressed and why it matters today.
- Break down the underlying root causes (e.g., manual friction, fragmented data, lack of visibility, slow response time, high cost) rather than just symptoms.
- Explain how the current status quo fails users.

### 3. Target Users & Their Needs
- Identify the primary user persona(s) directly supported by the problem statement (and secondary users only if explicitly mentioned or strictly required).
- For each user type, list:
  - Who they are and their context of use.
  - Their top frustrations/pain points.
  - What they need the solution to help them accomplish.

### 4. Proposed Solution & Unique Value
- Describe the proposed product concept concisely (one-line pitch + short overview).
- Explain how it directly addresses the root causes identified in Section 2.
- Highlight the **unique value** or key differentiator that makes this solution compelling in a hackathon demo without bloating scope.

### 5. Essential MVP Features vs. Optional Features
Clearly separate scope into two buckets so nothing derails the 5-hour build:
- **Must-Have MVP Features (Core Demo Path):** The smallest set of features needed to prove the core value end-to-end in a live 2–3 minute demo.
- **Nice-to-Have / Optional Features (Post-MVP Stretch Goals):** Extra features, polish, or secondary capabilities to build *only* if the core MVP is finished early.
- **Explicitly Out of Scope for the Hackathon:** Features intentionally excluded (e.g., complex role-based permissions, enterprise billing, native mobile apps) with brief reasoning.

### 6. User Journeys & Application Workflow
- Walk step-by-step through the primary end-to-end user journey (from first landing on the app to seeing the main outcome).
- Include a concise text flow diagram (e.g., `Step 1 -> Step 2 -> Step 3`) showing how user actions trigger system behavior and outputs.
- Note any key edge cases or error states the user could hit during the demo (e.g., empty input, API failure, loading state).

### 7. Required Pages & Functionality
- List only the screens/pages strictly needed for the MVP (aim for the minimum viable page count, e.g., 1–4 views).
- For each page/view, specify:
  - **Route / Page Name**
  - **Purpose**
  - **Key UI Elements & User Actions**
  - **Data Displayed & State Changes**

### 8. Recommended Technology Stack (With Reasons)
Recommend a practical, fast-to-build stack suited for a 5-hour hackathon:
- **Frontend:** Framework, styling/UI library.
- **Backend:** Runtime/framework (or serverless/API routes).
- **Database / Storage:** Lightweight persistence choice (or in-memory/SQLite/JSON if appropriate for a 5-hour demo).
- **AI / Tooling / Hosting (if applicable):** Local or managed services for fast setup.
- For every choice, explain in **beginner-friendly language**:
  - Why it was chosen for speed and reliability.
  - What simpler alternative exists if setup hits friction.

### 9. Frontend, Backend, Database & API Architecture
Provide a clear, plain-language system overview:
- **High-Level Architecture Diagram:** Simple ASCII/text diagram showing how Browser/Frontend, Backend/API, Database, and External Services communicate.
- **Frontend Structure:** Key components, state management approach, and how data flows to the UI.
- **Backend Responsibilities:** Validation, business logic, orchestration, and error handling.
- **Database Schema / Data Model:** Minimal tables/collections and core fields needed for the MVP (marked with `[ASSUMPTION]` where inferred).
- **API Endpoints:** List each endpoint with HTTP method, path, purpose, request inputs, and response shape in simple terms.

### 10. External APIs, Integrations & Dependencies
- List any third-party APIs, SDKs, datasets, AI models, or browser/OS dependencies required or helpful for the MVP.
- For each dependency, note:
  - What it provides.
  - Setup requirements (API keys, env vars, rate limits, auth).
  - Whether it is **Required** or **Optional** for the MVP.
- Flag any paid, slow-approval, or rate-limited APIs that could block a 5-hour build.

### 11. Feasibility Within a 5-Hour Hackathon
Give an honest, realistic feasibility assessment:
- **Overall Feasibility Rating:** High / Medium / Low (with justification).
- **What Makes It Achievable in 5 Hours:** Parts that use standard patterns or pre-built tools.
- **Potential Bottlenecks:** Parts most likely to consume unexpected time (e.g., auth, data parsing, third-party API quirks, deployment, seeding demo data).
- **Scope Adjustment Recommendation:** How to trim or simplify the solution if time runs tight so there is still a working demo.

### 12. Technical Risks & Fallback Plans
Provide a structured risk table covering the top technical risks:
- **Risk** (e.g., external API rate limit/outage, database setup failure, slow model response, CORS/deployment error).
- **Likelihood & Impact** (Low / Medium / High).
- **Prevention Strategy** (how to avoid it early).
- **Fallback / Plan B** (e.g., pre-recorded/mocked JSON response, local SQLite fallback, simplified heuristic, localhost demo) so the demo never breaks.

### 13. Prioritized 5-Hour Development Timeline
Break the 5 hours into clear, actionable time-boxed milestones prioritizing a **working vertical slice early**:
- **Hour 0:00 – 0:45 | Setup, Skeleton & Data Contract:** Project setup, environment variables, sample/seed data, and basic app shell.
- **Hour 0:45 – 2:15 | Core Backend, Data & Main Integration:** Core logic, API endpoints, database/storage, and primary integration tested independently.
- **Hour 2:15 – 3:45 | Core Frontend & End-to-End Flow:** Connect UI pages to live APIs so the primary user journey works end-to-end.
- **Hour 3:45 – 4:30 | Error Handling, Polish & Demo Data:** Loading/empty/error states, realistic demo data, UI clarity, and bug fixes.
- **Hour 4:30 – 5:00 | Testing, Fallback Check & Demo Rehearsal:** End-to-end smoke test, verify Plan B fallbacks, freeze code, and prepare pitch/demo flow.

*(Adjust hour splits if the problem demands heavier backend vs. frontend effort, and explain why.)*

---

## Clarifying Questions & Pre-Code Gate

End your response with:
1. **Critical Questions for the User:** A numbered list of specific questions about missing or ambiguous details that should be answered before coding begins.
2. **Assumptions Summary:** A bulleted recap of every `[ASSUMPTION]` made in the analysis.
3. **Next Step Confirmation:** Explicitly ask the user to confirm the MVP scope, stack, and assumptions before generating any code or project files.

---

## Input

**Hackathon Problem Statement:**
> [PASTE THE HACKATHON PROBLEM STATEMENT HERE]

**Optional Context (fill in if known, otherwise leave blank):**
- Team size & skill levels: [e.g., 2 developers — beginner in backend, comfortable with React]
- Preferred tech constraints / required tools: [e.g., Python + React, must use Gemini API]
- Judging criteria / demo format: [e.g., 3-minute live demo, focus on usability and innovation]
```
