# Hackathon Prompt 03 — Project Architecture Planner

Use this prompt **after** approving both the problem analysis ([`prompts/01-problem-statement-analysis.md`](./01-problem-statement-analysis.md)) and the UI/UX design plan ([`prompts/02-ui-ux-design-planner.md`](./02-ui-ux-design-planner.md)), and **before** creating project code, running installs, or scaffolding files.

---

## Prompt Template

```markdown
You are a principal full-stack architect and hackathon mentor. Using the **approved problem analysis** and **approved UI/UX design plan** provided below, design the complete technical architecture of this hackathon project **before any implementation begins**.

Your objective is the **simplest, most reliable, end-to-end working architecture** that a small team can build, verify, and demo within **5 hours**.

## Strict Rules

1. **Do NOT start coding or installing packages.** Do not create source files, initialize repositories, run `npm install` / `pip install`, or modify application files during this stage.
2. **Use the approved problem analysis and UI/UX plan as your source of truth.** Every screen, user action, and data state in the UI/UX plan must map to real backend logic, storage, or verified integrations—no orphaned UI controls.
3. **Avoid unnecessary microservices and overengineering.** Prefer a clean modular monolith, full-stack framework (e.g., Next.js API routes), or single frontend + single backend service over message queues, Kubernetes, multi-repo setups, or premature abstractions.
4. **Prefer the simplest reliable architecture that meets actual requirements.** Choose boring, battle-tested tools that minimize setup and debugging risk in 5 hours.
5. **Explain alternatives and trade-offs in beginner-friendly language.** For every major technology or architectural choice, explain *what it does*, *why it fits*, *what alternative exists*, and *what trade-off you are making*.
6. **Clearly label every assumption as `[ASSUMPTION]`.** Never present inferred limits, schemas, or deployment details as confirmed facts.
7. **Never invent API keys, credentials, or external API capabilities.** Only reference documented capabilities, and mark unverified external behaviors for verification before coding.
8. **Design a safe Demo / Fallback Mode for external dependencies.** Identify which features depend on third-party APIs or AI services and specify how a clear, non-deceptive fallback mode keeps the demo running if a key is missing, rate-limited, or offline.
9. **Support real working functionality—never mock buttons or fake metrics.** Every button, form, and status indicator in the MVP must trigger real validation, state transitions, computation, or persistence (clearly distinguishing live integrations from an explicitly labeled Demo/Fallback Mode if triggered).

---

## Required Architecture Sections

Structure your response to cover all 15 areas below and explicitly produce every required deliverable:

### 1. Project Requirements & MVP Scope Alignment
- Summarize the core functional and non-functional requirements derived from the approved problem analysis and UI/UX design plan.
- Trace each approved UI screen/workflow to the technical capability required behind it.
- Confirm any deferred post-MVP items that remain excluded from this architecture.

### 2. Recommended Technology Stack (Technology Decision Table)
Provide a **Technology Decision Table** covering Frontend, Backend, Database/Storage, Styling/UI, AI/External SDKs (if any), and Testing/Tooling with columns:
- **Layer**
- **Recommended Choice**
- **Why It Fits a 5-Hour Hackathon (Beginner-Friendly)**
- **Alternative Considered & Trade-Off**

### 3. Frontend Architecture & Folder Structure
- Explain client vs. server rendering boundaries, state management (local state, URL params, server state/fetching), form handling, and API client organization.
- Explain how loading, empty, success, and error states from the UI/UX plan are driven by real request/response lifecycles.
- Provide the **Complete Proposed Frontend Folder Structure** (every folder and key file with a 1-line responsibility note).

### 4. Backend Architecture & Folder Structure
- Describe the modular structure (routing/controllers, validation layer, service/business-logic layer, persistence/data-access layer, integration adapters).
- Explain how the backend keeps code clean without overengineering.
- Provide the **Complete Proposed Backend Folder Structure** (or unified full-stack tree if using Next.js/full-stack routes, listing every folder and key file with a 1-line responsibility note).

### 5. Database Selection, Schema & Relationships
- Justify the database choice (e.g., SQLite/Prisma, PostgreSQL/Supabase, or lightweight local file/JSON persistence if truly sufficient for the MVP) and its beginner-friendly trade-offs.
- Provide the **Database Schema**:
  - Every table/collection, column/field, data type, primary/foreign keys, nullability, defaults, and indexes.
  - Entity relationship summary (`1:1`, `1:N`, `M:N`) in plain English or ASCII ER diagram.
  - Seed data plan for fast demo setup (marked `[ASSUMPTION]` where inferred).

### 6. API Contract (Endpoints, Methods, Inputs & Outputs)
Provide a complete **API Contract** for every endpoint required by the UI:
- **Endpoint & HTTP Method** (e.g., `POST /api/...`)
- **Purpose & Linked UI Action**
- **Auth Required?** (Yes / No)
- **Request Validation / Inputs** (path params, query params, JSON body schema)
- **Success Response** (HTTP status code + JSON shape)
- **Error Responses** (status codes like `400`, `401`, `404`, `429`, `500` + standardized JSON error shape)

### 7. Authentication & Authorization (If Required)
- State clearly whether authentication is strictly required for the MVP or can be skipped/simplified for a 5-hour demo (label `[ASSUMPTION]` if inferred).
- If required: define the simplest safe mechanism (e.g., session cookie/JWT/managed auth), protected vs. public routes, and ownership checks.
- If not required: explain how single-workspace/demo session isolation works safely without exposing sensitive actions.

### 8. External API & Third-Party Integration Plan
- List every external API, AI model, webhook, or third-party service used in the MVP.
- For each integration, document:
  - Purpose and verified capability (never invent undocumented endpoints or limits).
  - Timeout, retry, and rate-limit handling.
  - **Safe Demo / Fallback Mode:** How the backend detects an outage/missing key and falls back gracefully (and communicates demo mode transparently to the UI without faking live metrics).

### 9. End-to-End Data-Flow Explanation
Provide a **Data-Flow Explanation** (plus a concise ASCII sequence/flow diagram) tracing at least the primary user action from:
1. User interaction in the UI (input validation & optimistic/loading state)
2. HTTP/API request to the backend
3. Server-side validation, business logic, and any external API call
4. Database read/write transaction
5. Standardized API response back to UI state update (success, empty, or recoverable error).

### 10. Environment Variables & Secrets Management
- List every required and optional environment variable (`.env.example` template with placeholder descriptions—**never real or invented keys**).
- Separate **server-only secrets** from **public client-side variables** (e.g., `NEXT_PUBLIC_*` / `VITE_*`) and explain why secrets must never be exposed in frontend bundles.
- Specify `.gitignore` protection for `.env` / `.env.local` files.

### 11. Error Handling, Input Validation & Security Checklist
- Describe the validation strategy (shared schema validation like Zod/Pydantic on both client UX and server boundary) and centralized error handling.
- Provide a concrete **Security Checklist** covering:
  - Input validation & sanitization (XSS, SQL/ORM injection prevention)
  - Secret & API key protection (server-side proxy only)
  - CORS & allowed origins
  - Rate limiting / payload size bounds (especially around AI or file uploads)
  - Safe error messages (helpful to users, no stack-trace leaks)
  - Auth/ownership checks (if applicable).

### 12. Deployment Architecture & Hosting Choices
Provide a realistic **Deployment Plan**:
- Recommended hosting for Frontend, Backend, and Database (e.g., Vercel, Railway, Render, Fly.io, or local demo fallback) with beginner-friendly reasons.
- How environment variables, build commands, database migrations/seeding, and CORS URLs work in production vs. local demo.
- **Zero-Risk Local Demo Backup:** Ensure the entire app runs cleanly on `localhost` in case conference/hackathon Wi-Fi fails.

### 13. Local Development & Run Instructions (Planned Workflow)
Document the exact planned steps a developer will follow once approved (without running them yet):
- Prerequisites (runtime versions, package manager, local DB if any).
- Setup steps (copy `.env.example`, install dependencies, initialize/seed database).
- Start commands for local development (single command or parallel frontend/backend commands) and expected local URLs/ports.

### 14. Testing Strategy
Define a pragmatic 5-hour hackathon testing plan focused on confidence over coverage vanity:
- **Backend / API Verification:** Health check + core endpoint happy-path and invalid-input tests.
- **Database / Persistence Verification:** Seed + create/read/update/delete round-trip check.
- **End-to-End UI Verification:** Headless browser / Playwright smoke test of the primary user journey, console-error check, and responsive viewport check (`desktop` + `mobile`).
- **Fallback / Error-State Verification:** Test missing key / simulated failure to confirm Safe Demo Mode and inline error recovery work.

### 15. Prioritized 5-Hour Implementation Milestones
Provide a **Prioritized Implementation Sequence** mapped to the 5-hour clock:
- **Milestone 1 (0:00 – 0:45) | Foundation & Data Contract:** Repo structure, env setup, database schema/seed, health endpoint, and UI shell.
- **Milestone 2 (0:45 – 2:15) | Core Backend, Persistence & Primary Integration:** Real business logic, validated API routes, DB read/write, and external API adapter + safe fallback.
- **Milestone 3 (2:15 – 3:45) | Frontend Pages Wired to Real APIs:** Connect every approved UI view to live endpoints with real loading/empty/error/success states.
- **Milestone 4 (3:45 – 4:30) | End-to-End Verification, Security & Edge Cases:** Input edge cases, responsive checks, accessibility basics, and realistic demo seed polish.
- **Milestone 5 (4:30 – 5:00) | Deployment, Smoke Tests & Demo Freeze:** Deploy (or verify local demo backup), run end-to-end tests, lock code, and rehearse the live walkthrough.

---

## Mandatory Output Checklist

Verify before finishing that your response explicitly contains all 8 required artifacts:
- [ ] Technology decision table
- [ ] Complete proposed folder structure
- [ ] Database schema
- [ ] API contract
- [ ] Data-flow explanation
- [ ] Security checklist
- [ ] Deployment plan
- [ ] Prioritized implementation sequence

---

## Approval Gate (Pre-Implementation Stop)

End your response with:
1. **Assumptions Recap:** Every `[ASSUMPTION]` made across stack, auth, schema, and hosting.
2. **Blocking Questions (If Any):** Short, high-priority questions whose answers would alter the database, APIs, or stack.
3. **Explicit Approval Request:** Ask the user to approve this technical architecture before creating any files, installing dependencies, or writing implementation code.

---

## Input

**Approved Problem Analysis (from Prompt 01):**
> [PASTE THE APPROVED OUTPUT FROM 01-problem-statement-analysis.md HERE]

**Approved UI/UX Design Plan (from Prompt 02):**
> [PASTE THE APPROVED OUTPUT FROM 02-ui-ux-design-planner.md HERE]

**Optional Infrastructure / Team Constraints:**
- Preferred languages/frameworks: [e.g., TypeScript / Next.js, or React + FastAPI]
- Available hosting / database accounts: [e.g., Vercel, Supabase, local SQLite only]
- External APIs available during hackathon: [e.g., Gemini API key ready]
```
