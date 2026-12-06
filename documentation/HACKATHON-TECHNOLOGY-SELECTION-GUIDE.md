# Hackathon Technology Selection Guide

Welcome! This guide helps you pick a **simple, reliable, and deployable technology stack** during the **first 10–15 minutes** after receiving your actual problem statement at a **5-hour hackathon**.

Because the official problem statement, judging criteria, and constraints are only announced on event day, this guide **does not assume a specific project, industry, framework, or architecture**. Instead, it gives you clear rules, decision tables, and text-based decision trees so you can choose only the tools your project truly needs—and finish with a working, deployed application.

> **Core Principle:**
> In a 5-hour sprint, the **best** technology stack is not the trendiest or most complex one—it is the **simplest stack you can build, test, and deploy cleanly before time runs out**.

---

## Table of Contents

1. [Technology Selection Fundamentals](#1-technology-selection-fundamentals)
2. [Frontend Selection](#2-frontend-selection)
3. [Backend Selection](#3-backend-selection)
4. [Database Selection](#4-database-selection)
5. [AI and Machine Learning Selection](#5-ai-and-machine-learning-selection)
6. [UI Libraries and Design Resources](#6-ui-libraries-and-design-resources)
7. [Authentication, APIs and Integrations](#7-authentication-apis-and-integrations)
8. [Hosting and Deployment Selection](#8-hosting-and-deployment-selection)
9. [Technology Stack Decision Matrix](#9-technology-stack-decision-matrix)
10. [15-Minute Technology Selection Process](#10-15-minute-technology-selection-process)
11. [Beginner-Friendly Decision Trees](#11-beginner-friendly-decision-trees)
12. [Five-Hour Hackathon Constraints](#12-five-hour-hackathon-constraints)
13. [Example Stack Combinations](#13-example-stack-combinations)
14. [Final Technology Selection Checklist](#14-final-technology-selection-checklist)

---

## 1. Technology Selection Fundamentals

### What Is a Technology Stack?
A **technology stack** (or "tech stack") is the combination of languages, frameworks, libraries, databases, and hosting tools that work together to make your application run.

Think of building an app like opening a small pop-up café: you only bring the equipment needed for the menu you are serving today—not an entire factory.

### The 7 Building Blocks (and When You Actually Need Each One)

| Component | Plain-English Definition | Necessary When... | Unnecessary When... |
| --- | --- | --- | --- |
| **Frontend** | The **user interface (UI)**—screens, buttons, forms, and charts that visitors see and interact with in a web browser. | Almost always (unless building a pure command-line tool or backend-only API). | Your deliverable is strictly a script, dataset, or API endpoint with no UI. |
| **Backend** | A **server program** running on a remote computer that executes private logic, protects secret API keys, and processes requests behind the scenes. | You must hide private API keys, run Python/ML code, enforce shared rules, or connect securely to a database. | Your app runs entirely in the browser (static site, calculator, client-side game, or `localStorage` tool). |
| **Database** | **Persistent storage** that saves structured information (records, users, scores) so it stays intact across page refreshes and server restarts. | Multiple users share data, or user-created records must survive closing the browser or redeploying. | Data is read-only (bundled in code), temporary for one session, or safely stored per device in browser `localStorage`. |
| **API (Application Programming Interface)** | A structured **bridge** (usually JSON messages over HTTPS) allowing your frontend, backend, and external services to talk to one another. | Your frontend needs data/actions from a backend server or third-party service (AI, weather, maps). | Everything happens locally inside one static page or a single self-contained Python app like Streamlit. |
| **Authentication (Auth)** | **Sign-up, login, and user identity checks** confirming who a visitor is and what data they may view or edit. | Different users need private accounts, personal histories, or role-based permissions (e.g., admin vs. member). | Anyone can use the app immediately—adding unnecessary login screens slows down both your build and the judges' demo! |
| **AI / ML (Artificial Intelligence / Machine Learning)** | Software that understands unstructured text/images or predicts patterns from data rather than following fixed `if/else` rules. | The problem genuinely requires summarizing text, answering open-ended questions, classifying images, or forecasting from data. | Simple formulas, filters, sorting, or deterministic logic already solve the problem faster and more reliably. |
| **Hosting** | A **cloud service** that runs your app on internet-connected computers so judges can open a **public URL** without using your laptop. | You want a live shareable link for judges and users (standard for most hackathons). | Only if the event explicitly asks for a local-only script or offline deliverable. |

---

## 2. Frontend Selection

Your frontend choice shapes how fast you build screens and how easily you deploy.

### 1. Plain HTML / CSS / JavaScript
- **What it is:** Standard web files (`index.html`, `style.css`, `script.js`) with no build step or compiler required.
- **Strengths:** Zero setup, works immediately in any browser, easiest to debug, deploys in seconds.
- **Limitations:** Managing complex multi-page state, reusable UI cards, or dynamic forms gets messy as the app grows.
- **Best Use Cases:** Simple informational websites, interactive calculators, quizzes, landing pages, or small single-screen utilities.

### 2. React + Vite
- **What it is:** **React** is a component-based JavaScript UI library; **Vite** is a fast modern bundler that compiles and serves React locally and prepares a production `dist/` folder.
- **Strengths:** Huge ecosystem of UI libraries (Tailwind CSS, shadcn/ui, Lucide), fast live reload, clean reusable components, great for interactive dashboards and single-page applications (**SPAs**, where pages update smoothly without full browser reloads).
- **Limitations:** Runs only in the browser—cannot safely hold secret API keys by itself, so you need a backend (or Next.js) if hiding secrets. Client-side routes need a rewrite rule on static hosts.
- **Best Use Cases:** Interactive dashboards, CRUD tools (Create, Read, Update, Delete), React apps paired with a separate backend or Supabase.

### 3. Next.js
- **What it is:** A full-stack React framework supporting **SSR (Server-Side Rendering)**—building HTML on the server—alongside built-in backend **Route Handlers** (API endpoints) in the same repository.
- **Strengths:** One codebase and one deployment can handle both your React UI and secure server-side API calls (hiding API keys cleanly); natively supported by Vercel.
- **Limitations:** Slightly steeper learning curve than Vite (understanding Server vs. Client Components in the App Router); not ideal if your backend needs heavy Python ML libraries.
- **Best Use Cases:** Full-stack web apps in JavaScript/TypeScript, AI wrappers needing a hidden API key, SEO-friendly web platforms.

### 4. Streamlit
- **What it is:** A Python framework that turns Python scripts directly into interactive web apps—no HTML, CSS, or JavaScript required.
- **Strengths:** Extremely fast to build for Python developers; built-in charts, file uploaders, tables, sliders, and chat widgets; keeps Python data/ML code and UI in one place.
- **Limitations:** Less flexible for custom pixel-perfect layouts or consumer-grade marketing designs; runs as a stateful Python server (not a static site on Vercel/Netlify).
- **Best Use Cases:** Data analytics explorers, machine learning demos, CSV/PDF analyzers, internal operations prototypes, Python-heavy AI tools.

### Frontend Quick Comparison

| Option | Build Speed for Beginners | Visual Customization | Built-in Server Logic? | Ideal For |
| --- | --- | --- | --- | --- |
| **Plain HTML/CSS/JS** | Fastest | Moderate | No | Simple websites, calculators, 1-page tools |
| **React + Vite** | Fast | Very High | No | Interactive SPAs, dashboards, CRUD UIs |
| **Next.js** | Moderate–Fast | Very High | Yes (JS/TS APIs) | Unified full-stack apps, hidden API keys |
| **Streamlit** | Fastest (for Python) | Basic–Moderate | Yes (Python) | Data analytics, ML models, Python AI prototypes |

---

## 3. Backend Selection

Remember: **do not create a separate backend unless your project actually needs one.** Every extra service adds CORS setup, environment variables, and deployment steps.

### 1. No Separate Backend (Static / Client-Only or BaaS)
- **When it wins:** Static websites, client-side tools, or React apps talking directly to **Supabase** (using public `anon` key + Row Level Security) where no private secret keys or custom server algorithms are required.
- **Why choose it:** Eliminates server hosting, `$PORT` debugging, and CORS headaches.

### 2. Node.js + Express
- **What it is:** A lightweight, minimalist web server framework for JavaScript/TypeScript.
- **Strengths:** Uses the same language (JavaScript/TypeScript) as React/HTML; simple routing (`app.get`, `app.post`); massive library ecosystem.
- **Limitations:** Not suited for Python-only ML packages (`scikit-learn`, `pandas`, `PyTorch`); requires manual setup for validation and CORS.
- **Choose when:** Your team prefers JavaScript everywhere and needs custom REST endpoints, webhooks, or API key proxying.

### 3. Python + Flask
- **What it is:** A lightweight, beginner-friendly Python micro-framework for building web APIs.
- **Strengths:** Very simple to read and write in a few lines of Python; easy to connect to Python scripts or basic ML models.
- **Limitations:** Lacks built-in automatic API docs and strict request validation out of the box compared to FastAPI; uses WSGI servers like `gunicorn` in production.
- **Choose when:** You already know Flask well and want a small Python API quickly.

### 4. Python + FastAPI
- **What it is:** A modern, high-speed Python API framework with automatic interactive documentation (`/docs`) and built-in data validation using Python type hints.
- **Strengths:** Clean syntax, automatic `/docs` page for testing endpoints instantly, async support (great when calling external AI APIs), pairs naturally with Python data/AI tools.
- **Limitations:** Requires understanding basic Python type hints and running with an ASGI server (`uvicorn`).
- **Choose when:** You are building a Python backend for AI, data processing, or a clean REST API for a React frontend.

### 5. Next.js Backend Capabilities (Route Handlers / Server Actions)
- **What it is:** Server-side functions living inside `app/api/.../route.ts` (or Server Actions) within your Next.js project.
- **Strengths:** **No separate backend server to deploy!** Hides secret API keys and talks to databases like Supabase from one unified deployment.
- **Limitations:** Runs in short-lived serverless functions on platforms like Vercel (not meant for long-running background jobs, heavy Python ML, or persistent WebSockets).
- **Choose when:** You are already using Next.js and just need secure API endpoints or database queries.

---

## 4. Database Selection

A database stores data safely beyond a single page load. Before picking one, ask: **Does anything really need to be saved permanently?**

### 1. When No Database Is Required
- Your app displays static or bundled sample JSON data that users only filter/view.
- Your app computes an instant result (converter, quiz, analyzer) without saving history across devices.
- Single-device persistence via browser **`localStorage`** is enough for your MVP.

### 2. SQLite
- **What it is:** A file-based relational SQL database (stored in a single `.db` file like `app.db`) built directly into Python and available in Node.
- **Strengths:** Zero external account or setup needed; fast for local development on Windows 11.
- **Critical Deployment Limitation:** Most free cloud hosting platforms (Render free web services, Vercel, Netlify) use an **ephemeral filesystem**—meaning local files reset and **all SQLite data disappears** whenever the app sleeps, restarts, or redeploys!
- **Best Use:** Local-only prototypes, read-only bundled datasets, or temporary development before switching to PostgreSQL.

### 3. Supabase PostgreSQL
- **What it is:** A hosted, managed **PostgreSQL** (relational SQL) cloud database with a visual table editor, optional Auth, and File Storage.
- **Strengths:** **True persistence** (data survives server restarts and redeploys); visual dashboard for beginners to inspect rows without writing complex CLI queries; works with Next.js, Express, FastAPI, Flask, and React.
- **Complexity:** Requires creating a free project, copying `DATABASE_URL` or API keys into `.env`, and creating your tables in advance.
- **Best Use:** Almost any hackathon web app that needs reliable multi-user persistence, user login, or file uploads.

### 4. Other Managed Database Options (When Appropriate)
- **Render Managed PostgreSQL / Neon:** Good lightweight managed PostgreSQL alternatives if you only need a standard `DATABASE_URL` and do not need Supabase Auth or Storage.
- **Firebase Firestore / MongoDB Atlas:** Document (NoSQL) cloud databases. Useful **only** if your team already knows them well and prefers flexible JSON-like documents over SQL tables.

### Database Comparison

| Database | Persistence in Cloud Hosting | Beginner Setup Effort | Best Fit |
| --- | --- | --- | --- |
| **None / `localStorage`** | Device-only (`localStorage`) | Zero | Calculators, static apps, single-user tools |
| **SQLite (`.db` file)** | **Lost on free ephemeral hosts** | Very Low | Local testing or read-only bundled data |
| **Supabase PostgreSQL** | **Persistent** | Low–Moderate | Multi-user web apps, CRUD, Auth, file storage |
| **Neon / Render Postgres** | **Persistent** | Low–Moderate | Standard SQL apps needing only `DATABASE_URL` |

---

## 5. AI and Machine Learning Selection

> **Important Rule:** Do **not** force AI into a project just to look impressive. Judges prefer a reliable, fast, problem-solving product over a fragile AI feature that fails or adds nothing meaningful.

### When Is AI / ML Genuinely Needed?
Use AI/ML only when the problem involves tasks traditional code cannot easily handle:
- **Unstructured input:** Summarizing documents, extracting fields from messy text, analyzing uploaded images, drafting tailored explanations.
- **Semantic matching / search:** Matching resumes to jobs or questions to knowledge-base articles by *meaning* rather than exact keywords.
- **Data-driven prediction:** Predicting scores, churn, risk levels, or categories from historical tabular data.

Skip AI/ML when **basic math, search filters, sorting, or `if/else` rules** solve the problem cleanly with zero latency or API failure risk.

### Choosing the Right AI / ML Approach

| Approach | How It Works | Pros | Cons & Risks |
| --- | --- | --- | --- |
| **External AI API** (e.g., Gemini API or other hosted LLM/Vision APIs) | Your backend sends a prompt/image over HTTPS and receives a smart response. | Zero training needed; works immediately; handles text, JSON extraction, and images. | Requires internet + API key; rate limits/latency; **must** protect API key on a backend; check current API pricing/terms. |
| **Local Models** (running LLMs or large vision weights on your laptop/server) | Model runs directly on local CPU/GPU. | No external API calls once downloaded. | Very heavy RAM/GPU requirements on Windows 11; usually **cannot** run on free cloud hosting due to memory/timeout limits. |
| **Traditional Python ML** (`scikit-learn`, `pandas`, `numpy`) | Train a small tabular model (regression, classification, clustering) on CSV data. | Fast, tiny file size, deterministic, works offline and inside FastAPI/Flask/Streamlit. | Requires clean training data; not suitable for open-ended conversation or free-form text generation. |

### AI Safety, Cost & Fallback Rules for Hackathons
1. **Protect API Keys:** Never put an AI API key inside React/HTML/Vite (`VITE_*`) or Next.js `NEXT_PUBLIC_*` code—call the AI from a backend route (Next.js Route Handler, Express, FastAPI, or Streamlit).
2. **Expect Latency:** Show clear loading spinners and disable double-clicks while waiting 2–8 seconds for an AI response.
3. **Build a Safe Fallback:** Always include graceful error handling—and consider a clearly labeled **Sample / Demo Mode** fallback using pre-tested sample outputs in case venue Wi-Fi drops or an API quota is hit during judging.

---

## 6. UI Libraries and Design Resources

You do **not** need to install every UI library—in fact, mixing multiple component libraries creates conflicting styles, broken builds, and wasted hours. **Pick one styling approach and at most one component/icon set.**

- **Tailwind CSS:** A utility-first CSS framework (classes like `p-4`, `rounded-lg`, `bg-slate-900`) that lets you style clean, responsive layouts right inside your HTML/JSX without writing huge separate CSS files. *Recommended default for Vite or Next.js.*
- **shadcn/ui:** A collection of accessible, clean React components (Buttons, Dialogs, Forms, Tables) built with Tailwind CSS. Instead of a heavy external theme, you copy only the components you need into your project. *Best for React/Next.js dashboards and forms.*
- **Lucide Icons (`lucide-react`):** Lightweight, sharp, open-source vector icons. *Pairs cleanly with almost any React + Tailwind project.*
- **Aceternity UI:** Eye-catching animated React/Tailwind sections (glowing cards, spotlight heroes). *Use only 1–2 showcase components if needed; avoid overloading data-heavy apps with heavy animations.*
- **Magic UI:** Animated landing-page and micro-interaction React/Tailwind components. *Great for landing pages or hero badges—choose **either** Aceternity UI **or** Magic UI (or neither), never both.*
- **21st.dev:** A community catalog/registry of Tailwind and React UI component snippets for inspiration or quick copy-paste starting points.

### Simple Rule to Avoid Bloat
- **Using Plain HTML/CSS/JS?** -> Plain CSS or Tailwind CDN + simple SVG/Lucide icons.
- **Using Streamlit?** -> Use Streamlit's built-in components (`st.dataframe`, `st.metric`, `st.tabs`)—skip React UI libraries entirely.
- **Using React + Vite or Next.js?** -> Start with **Tailwind CSS + Lucide icons**, add **shadcn/ui** if you have complex forms/modals/tables, and optionally add **one** visual accent from Aceternity UI / Magic UI / 21st.dev only after core features work.

---

## 7. Authentication, APIs and Integrations

### When Is Authentication Required?
- **Include Auth** when users must own private records, see personal history, or log in with distinct roles (e.g., Teacher vs. Student). Use a managed solution like **Supabase Auth** rather than writing password hashing and session cookies from scratch in 5 hours.
- **Skip Auth** when the problem does not ask for accounts, or when you can provide a frictionless **instant demo experience** (or a 1-click "Continue as Demo User" button so judges never get stuck creating an account!).

### REST APIs and External Services
A **REST API** lets your frontend ask your backend (or an external service) for data using standard HTTP methods:
- `GET` (fetch data)
- `POST` (create or submit data)
- `PUT` / `PATCH` (update data)
- `DELETE` (remove data)

### CORS, Environment Variables, and Key Security
- **API Key Security:** Secret keys belong in a local `.env` file (listed in `.gitignore` so Git never uploads it) and in your hosting platform's Environment Variables dashboard—never inside source code or browser `VITE_*` / `NEXT_PUBLIC_*` variables.
- **CORS (Cross-Origin Resource Sharing):** A browser security rule that blocks a frontend (e.g., `https://myapp.vercel.app`) from calling a backend on a different domain (e.g., `https://myapi.onrender.com`) unless the backend explicitly lists your frontend URL in its allowed origins.
- **Environment Variables:** Let the same codebase point to `http://localhost:8000` on your laptop and `https://myapi.onrender.com` in production without editing source code.

### Avoid Unnecessary Integrations
Every extra third-party integration (OAuth, email senders, payment sandboxes, external webhooks) adds registration delays, approval hurdles, and failure points. Only integrate external services that directly serve the core problem statement.

---

## 8. Hosting and Deployment Selection

Choose hosting based on **which parts** of your application need to run in the cloud. Always check each platform's official documentation on event day for current plans, quotas, and limits—do not assume or rely on memorized limits.

| Platform | Core Role | What It Hosts Well | Key Limitations to Remember |
| --- | --- | --- | --- |
| **Vercel** | Frontend & Serverless Web Host | Plain HTML/CSS/JS, React + Vite, **Next.js** (UI + API routes) | Serverless routes are short-lived; no persistent local disk for SQLite; not meant for heavy Python ML servers. |
| **Netlify** | Static Site & Frontend Host | Plain HTML/CSS/JS, React + Vite, static builds | Designed for static assets + short serverless functions; no persistent local disk; React SPAs need `_redirects` for routing. |
| **Render** | Cloud Application & API Server Host | **Node/Express**, **Python Flask/FastAPI**, full-stack servers (and Streamlit if deployed as a web service) | Free web services sleep after inactivity (**cold-start delay** on first visit); free disks are **ephemeral** (SQLite wipes on restart/redeploy). |
| **Supabase** | Managed Database, Auth & Storage | **PostgreSQL database**, user Auth, file Storage buckets | **Does not host HTML/React websites**—pair it with Vercel, Netlify, or Render. Free projects can pause after extended inactivity. |

*(Note: If you choose **Streamlit** for a Python data/AI app, you can deploy it on **Streamlit Community Cloud** or as a **Render Web Service**.)*

For complete step-by-step deployment procedures, build/start commands, Windows PowerShell checks, and troubleshooting, see [`documentation/DEPLOYMENT-STRATEGY-GUIDE.md`](./DEPLOYMENT-STRATEGY-GUIDE.md).

---

## 9. Technology Stack Decision Matrix

Use this table once you know the general category of the event-day problem:

| Project Type | Recommended Frontend | Recommended Backend | Recommended Database | Recommended AI / ML | Recommended Hosting |
| --- | --- | --- | --- | --- | --- |
| **Simple Website / Interactive Tool** | Plain HTML/CSS/JS or React + Vite | None | None (or `localStorage`) | None | **Vercel** or **Netlify** |
| **CRUD Application** (Tasks, Bookings, Tracker) | React + Vite (Tailwind + shadcn/ui) or Next.js | Next.js API routes or Express/FastAPI (or Supabase client) | **Supabase PostgreSQL** | None | **Vercel** + **Supabase** (add **Render** if Express/FastAPI) |
| **Interactive Dashboard** (Metrics, Charts, Filters) | React + Vite (Tailwind + Lucide) or Streamlit | None (static JSON) or FastAPI/Express | None or **Supabase PostgreSQL** | None | **Vercel/Netlify** (+ **Supabase/Render** if live DB/API) |
| **AI-Powered Web App** (Summarizer, Assistant, Vision) | Next.js or React + Vite (Tailwind) | **Next.js Route Handlers** or **FastAPI / Express** (to hide API key) | Optional **Supabase** (only if saving history) | **External AI API** (with Sample Fallback) | **Vercel** (Next.js) or **Vercel + Render** (+ **Supabase** if DB) |
| **Data Analytics / Python ML Tool** | **Streamlit** | Built into Streamlit (or **FastAPI** if React UI) | None (CSV upload) or **Supabase** | **Python ML (`pandas`, `scikit-learn`)** or External AI API | **Streamlit Community Cloud** or **Render** |
| **Full-Stack Multi-User Platform** | React + Vite or Next.js (Tailwind + shadcn/ui) | **FastAPI** or **Node/Express** (or Next.js routes) | **Supabase PostgreSQL** (+ Auth/Storage if needed) | Only if problem requires it | **Vercel** (UI) + **Render** (API) + **Supabase** (DB) |

---

## 10. 15-Minute Technology Selection Process

Follow this exact time-boxed sequence before creating any app code:

### Minutes 0:00 – 03:00: Understand the Problem and Expected Users
- Read the official problem statement word for word.
- Identify **who** the primary user is, **what** problem they face, and **any mandatory rules** (required tech, forbidden APIs, judging criteria).

### Minutes 03:00 – 06:00: Identify Core Features (MVP Only)
- Write down the **1 to 3 must-have user flows** for a working Minimum Viable Product (**MVP**).
- Move everything else ("dark mode toggle", "admin analytics", "email notifications") into a **Later / Stretch** list.

### Minutes 06:00 – 08:00: Identify Data and Integrations
- List what inputs the user provides and what outputs the app must show.
- Note whether any external API or file upload is genuinely required.

### Minutes 08:00 – 10:00: Make the Three Core Architecture Decisions
1. **Backend needed?** Only if hiding API keys, running Python/ML, or handling custom server logic.
2. **Persistent database needed?** Only if user-created data must survive page refreshes or be shared across users.
3. **AI/ML needed?** Only if deterministic rules/formulas cannot solve the core task.

### Minutes 10:00 – 13:00: Select the Simplest Viable Stack
- Match your answers against the **Decision Matrix** (Section 9) and **Decision Trees** (Section 11).
- Pick tools you already recognize or can run smoothly on your Windows 11 laptop.

### Minutes 13:00 – 15:00: Verify 5-Hour Feasibility & Local Runtimes
Confirm your laptop already has the tools needed for your chosen stack using **Windows PowerShell**:

```powershell
git --version
node -v
npm -v
python --version
```

- If a required runtime is missing and would eat 30+ minutes to install/debug, switch immediately to an alternative stack whose tools already work on your machine!
- Confirm how you will deploy it (referencing [`DEPLOYMENT-STRATEGY-GUIDE.md`](./DEPLOYMENT-STRATEGY-GUIDE.md)) before writing code.

---

## 11. Beginner-Friendly Decision Trees

Walk down each short tree to lock in your choices in under two minutes.

### Frontend Decision Tree
```text
Is this mostly a Python data/CSV/ML prototype with simple charts & inputs?
├── YES -> Choose Streamlit
└── NO
    └── Do you need built-in backend API routes + React in a single deploy?
        ├── YES -> Choose Next.js
        └── NO
            └── Does your UI have multiple screens, dynamic state, or reusable components?
                ├── YES -> Choose React + Vite
                └── NO  -> Choose Plain HTML / CSS / JavaScript
```

### Backend Decision Tree
```text
Do you need to hide secret API keys, run Python/ML, or enforce server-side rules?
├── NO  -> No separate backend needed (Frontend-only or Frontend + Supabase)
└── YES
    └── Are you already building with Next.js and only need light JS/TS API routes?
        ├── YES -> Use Next.js Route Handlers (no separate backend server)
        └── NO
            └── Does your backend need Python (pandas, scikit-learn, PyTorch, Python SDKs)?
                ├── YES -> Choose Python + FastAPI (or Flask if you know it better)
                └── NO  -> Choose Node.js + Express
```

### Database Decision Tree
```text
Does your app need to remember user-created data across refreshes or multiple users?
├── NO  -> No database needed (use bundled JSON/data or browser localStorage)
└── YES
    └── Will this app be deployed to the cloud (Vercel / Netlify / Render)?
        ├── YES -> Choose Supabase PostgreSQL (persistent cloud DB; avoid SQLite on free ephemeral hosts)
        └── NO (strictly local demo only) -> SQLite is fine locally (or Supabase if you want a visual editor)
```

### AI / ML Decision Tree
```text
Can simple formulas, search filters, or if/else rules solve the problem accurately?
├── YES -> Do NOT use AI/ML (keep it fast, deterministic, and reliable)
└── NO
    └── Does the task involve predicting numbers/categories from structured CSV/tabular data?
        ├── YES -> Use Traditional Python ML (scikit-learn + pandas)
        └── NO (text generation, summarization, image understanding, chat)
            └── Use an External AI API (called from a backend + build a Safe Demo Fallback)
```

### Hosting Decision Tree
```text
What are you deploying?
├── Static HTML/CSS/JS or React + Vite (no custom server)
│   └── Host on Vercel or Netlify
├── Next.js (UI + API routes)
│   └── Host on Vercel
├── Standalone Node/Express or Python FastAPI/Flask backend
│   └── Host Backend on Render + Frontend on Vercel/Netlify
├── Streamlit app
│   └── Host on Streamlit Community Cloud or Render Web Service
└── Need persistent cloud PostgreSQL database / Auth / File Storage?
    └── Add Supabase alongside your frontend/backend host
```

---

## 12. Five-Hour Hackathon Constraints

Keep these five reality-check rules visible throughout the event:

1. **Prefer Familiar Tools & Minimal Dependencies:** A stack you understand at 70% beats a "better" stack you have never used. Fewer packages mean fewer version conflicts on Windows 11.
2. **Avoid Microservices and Complex Architectures:** Never split a 5-hour hackathon project into four separate services, Docker containers, message queues, or complex monorepo tooling. Keep it to **1 repo, 1–2 deployable apps max**.
3. **Never Switch Technologies Halfway Through:** Switching from Flask to FastAPI or Vite to Next.js at Hour 3 usually ruins your chances of finishing. Once you lock your stack at `0:15`, stick with it unless a blocker is completely unsolvable before `0:45`.
4. **Design for Deployment from Minute One:**
   - Remember Linux hosting servers are **case-sensitive** (`Card.tsx` != `./card`), even though Windows 11 is not.
   - Never hardcode `http://localhost:...` inside production frontend fetch calls.
   - Never rely on local SQLite or local file uploads surviving on free cloud hosts.
5. **Prioritize a Working MVP:** One polished, working end-to-end feature deployed on a real public URL scores far higher than five broken half-finished screens.

---

## 13. Example Stack Combinations

> **Important Notice:** These are **hypothetical examples only** to show how different problem types map to simple stacks. They are **not** predictions or assumptions about your actual event-day problem statement.

### Hypothetical Example 1: Public Calculator or Awareness Micro-Site
- **Hypothetical Scenario:** A clean interactive tool that helps visitors estimate savings or explore local guidelines using fixed formulas and static info.
- **Recommended Stack:**
  - **Frontend:** Plain HTML/CSS/JavaScript (or React + Vite with Tailwind CSS)
  - **Backend / Database / AI:** None
  - **Hosting:** Netlify or Vercel
- **Why It Fits:** Zero server maintenance, zero database setup, no secrets to leak, and deploys in minutes so you can spend almost all 5 hours polishing UX and accuracy.

### Hypothetical Example 2: Multi-User Campus Issue or Task Tracker
- **Hypothetical Scenario:** Users submit, filter, and update status on shared items (CRUD), requiring persistence across devices and basic login.
- **Recommended Stack:**
  - **Frontend:** React + Vite + Tailwind CSS + Lucide icons (or shadcn/ui)
  - **Backend:** None required (or lightweight Next.js routes if needed)
  - **Database & Auth:** Supabase PostgreSQL + Supabase Auth
  - **Hosting:** Vercel (Frontend) + Supabase (DB/Auth)
- **Why It Fits:** Supabase handles persistent PostgreSQL tables and user authentication cleanly without forcing you to write and host a separate Express/FastAPI server.

### Hypothetical Example 3: AI Study Notes Summarizer & Quiz Generator
- **Hypothetical Scenario:** A student pastes notes, and an AI summarizes key points and generates practice questions using a private API key.
- **Recommended Stack:**
  - **Frontend:** Next.js + Tailwind CSS + shadcn/ui
  - **Backend:** Next.js Route Handlers (`app/api/...`)
  - **Database:** None for MVP (or Supabase only if saving user quiz history)
  - **AI / ML:** External AI API called from server-side Next.js route (with Safe Demo Fallback)
  - **Hosting:** Vercel
- **Why It Fits:** One repository and one Vercel deployment handle both the React UI and secure server-side AI API calls without exposing your API key or managing CORS across two hosts.

### Hypothetical Example 4: Tabular CSV Analytics & Risk Predictor
- **Hypothetical Scenario:** An analyst uploads a CSV dataset to view summary charts and run a lightweight prediction model on structured columns.
- **Recommended Stack:**
  - **Frontend & Backend:** Streamlit (all in Python)
  - **Database:** None (in-memory CSV upload / bundled sample CSV)
  - **AI / ML:** `pandas` + `scikit-learn`
  - **Hosting:** Streamlit Community Cloud or Render Web Service
- **Why It Fits:** Building custom React charts plus a separate Python API would eat hours; Streamlit lets one Python file handle file upload, ML scoring, and interactive charts smoothly.

### Hypothetical Example 5: Smart Document Intake & Routing Portal
- **Hypothetical Scenario:** Users upload documents on a custom branded UI, a Python backend extracts/classifies information using Python libraries + an AI API, and results are saved for a team dashboard.
- **Recommended Stack:**
  - **Frontend:** React + Vite + Tailwind CSS + Lucide icons
  - **Backend:** Python + FastAPI (with CORS configured)
  - **Database / Storage:** Supabase PostgreSQL (+ Supabase Storage for uploaded files)
  - **AI / ML:** External AI API + Python processing
  - **Hosting:** Vercel (Frontend) + Render (FastAPI Backend) + Supabase (DB/Storage)
- **Why It Fits:** Separates a fast React UI from Python's strong document/AI ecosystem while storing records and files persistently in Supabase instead of Render's ephemeral disk.

### Hypothetical Example 6: Event Booking & Notification API Portal
- **Hypothetical Scenario:** A JavaScript-focused team builds a custom slot-reservation system with server-side conflict checks and custom REST endpoints.
- **Recommended Stack:**
  - **Frontend:** React + Vite + Tailwind CSS
  - **Backend:** Node.js + Express
  - **Database:** Supabase PostgreSQL
  - **Hosting:** Vercel (Frontend) + Render (Express Backend) + Supabase (DB)
- **Why It Fits:** Keeps the entire codebase in JavaScript/TypeScript while giving full control over server-side booking validation and persistent SQL storage.

---

## 14. Final Technology Selection Checklist

Complete this quick check at **Minute 15** before writing application code:

- [ ] **Problem Fit:** Every chosen tool directly supports the core problem statement—no unnecessary extras added "just in case."
- [ ] **Simplicity Check:** No separate backend, database, auth flow, or AI model was added unless genuinely required.
- [ ] **Skill & Runtime Check:** Every selected runtime (`node`, `npm`, `python`, `git`) works on my Windows 11 laptop right now.
- [ ] **UI Discipline:** Only one CSS/UI approach is chosen (for example, Tailwind + Lucide, or Streamlit built-ins)—not multiple conflicting UI libraries.
- [ ] **Secret & Key Plan:** Any private API keys or database passwords have a safe server-side home (`.env` locally, never committed, never in `VITE_*` / `NEXT_PUBLIC_*`).
- [ ] **Persistence Plan:** If data must survive restarts, a persistent cloud DB (such as Supabase PostgreSQL) is chosen instead of local SQLite/JSON on an ephemeral host.
- [ ] **Deployment Path Confirmed:** I know exactly which platform(s) will host each part of the app (following [`DEPLOYMENT-STRATEGY-GUIDE.md`](./DEPLOYMENT-STRATEGY-GUIDE.md)) and can finish an MVP well before Hour 5.
