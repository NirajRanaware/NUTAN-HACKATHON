# Hackathon Database Design and Management Guide

Welcome! This beginner-friendly guide explains how to **decide whether your hackathon app needs a database, pick the right one, design clean tables, connect it securely to your code, and verify persistence after deployment** within a **5-hour hackathon** on **Windows 11**.

Because the official problem statement is not yet known, this guide **does not assume a specific application, domain, or database technology**. All schemas, connection strings, and code snippets are **illustrative placeholders** that you can adapt safely on event day.

> **Golden Rule of Hackathon Databases:**
> **Keep your schema as small as possible, never store private database credentials in frontend code, always use parameterized queries, and never trust local SQLite files to survive on free ephemeral cloud hosts.**

---

## Table of Contents

1. [Database Fundamentals](#1-database-fundamentals)
2. [Database Technology Comparison](#2-database-technology-comparison)
3. [Choosing the Right Database](#3-choosing-the-right-database)
4. [Database Design Fundamentals](#4-database-design-fundamentals)
5. [Planning a Database Schema](#5-planning-a-database-schema)
6. [SQL Essentials and CRUD Operations](#6-sql-essentials-and-crud-operations)
7. [Database Integration with Application Stacks](#7-database-integration-with-application-stacks)
8. [Environment Variables and Database Security](#8-environment-variables-and-database-security)
9. [Database Migrations and Initialization](#9-database-migrations-and-initialization)
10. [Testing and Data Validation](#10-testing-and-data-validation)
11. [Deployment and Persistence](#11-deployment-and-persistence)
12. [Common Database Problems and Fixes](#12-common-database-problems-and-fixes)
13. [Five-Hour Hackathon Database Strategy](#13-five-hour-hackathon-database-strategy)
14. [Hypothetical Database Examples](#14-hypothetical-database-examples)
15. [Final Database Implementation Checklist](#15-final-database-implementation-checklist)

---

## 1. Database Fundamentals

### What Is a Database?
A **database** is an organized system for storing, searching, updating, and protecting data so information stays intact even after a user closes their browser or a server restarts (**persistent storage**).

### Database vs. Spreadsheet vs. JSON File

| Feature | Plain JSON File (`data.json`) | Spreadsheet (Excel / Google Sheets) | Real Database (PostgreSQL / SQLite / MongoDB) |
| --- | --- | --- | --- |
| **Best For** | Small read-only sample data | Manual human editing and small lists | Multi-user apps reading and writing live data |
| **Simultaneous Users** | Risky—two writes at once can corrupt the file | Limited for programmatic web apps | Built for safe concurrent reads and writes |
| **Data Validation** | None unless you write it all yourself | Basic cell rules | Enforces types, required fields, unique values, and links |
| **Searching & Filtering** | Must load the whole file into memory | Manual/slow via API | Fast indexed queries (`WHERE`, `ORDER BY`, `JOIN`) |
| **Cloud Host Persistence** | Often wiped on free hosts | External sheet API needed | Persistent when using a managed cloud DB |

### Tables, Rows, Columns, Records, and Fields
- **Table:** A collection of one type of thing (like a single sheet in Excel—for example, `users` or `tasks`).
- **Row / Record:** One single item inside a table (for example, one specific task).
- **Column / Field:** One property describing every item in that table (for example, `title`, `status`, `created_at`).

### SQL vs. NoSQL Explained Simply
- **SQL (Relational Databases — e.g., PostgreSQL, SQLite):** Store data in strict tables with defined columns and connect tables using IDs. Great when data has clear structure and relationships (users owning tasks, orders containing items).
- **NoSQL (Non-Relational / Document Databases — e.g., MongoDB):** Store data as flexible JSON-like documents inside collections instead of rigid tables. Useful when items have varying shapes, though beginners often find relational links harder to keep consistent without discipline.

### When Persistent Storage Is Necessary vs. Unnecessary
- **Necessary when:** Users create, edit, or delete records that must survive a page refresh or server restart; multiple users share data; or you track history/analytics over time.
- **Unnecessary when:** Your app is a calculator, converter, quiz, or static dashboard reading fixed bundled JSON/CSV data—or a single-user tool where browser **`localStorage`** is completely sufficient.

---

## 2. Database Technology Comparison

Do **not** invent current prices or free-tier limits—always verify each provider's official documentation on event day.

| Technology | Type | Strengths | Limitations | Setup Complexity | Cloud Deployment Compatibility | Best Hackathon Use Cases |
| --- | --- | --- | --- | --- | --- | --- |
| **SQLite** | File-based SQL | Zero external account; single `.db` file; built into Python | Only one writer at a time; **lost on free ephemeral cloud hosts** | Very Low | Poor for writable data on Vercel/Netlify/Render free tiers | Local-only prototypes or read-only bundled datasets |
| **PostgreSQL** (Self-hosted or Managed) | Relational SQL | Industry-standard, reliable, strong constraints, handles concurrency | Installing locally on Windows adds extra setup vs. cloud DB | Low (managed) / High (local install) | Excellent when hosted as a managed cloud service | Any structured multi-user web app |
| **Supabase PostgreSQL** | Managed Cloud PostgreSQL + Auth/Storage | Persistent cloud Postgres, visual Table Editor, built-in Auth & Storage | Requires internet + account; free projects can pause when idle | Low | Works smoothly with Vercel, Netlify, and Render | Most full-stack or CRUD hackathon web apps |
| **MongoDB** (e.g., Atlas) | Managed NoSQL Document DB | Flexible JSON-like documents; easy for nested unfixed shapes | Easy to accidentally store inconsistent data; cross-collection joins are less natural | Low–Moderate | Good via cloud connection string | Apps with unstructured/varying document schemas when team already knows MongoDB |
| **JSON / Local File Storage** | Flat file (`data.json`) | Zero dependencies; instant to inspect in an editor | Corrupts under concurrent writes; wiped on ephemeral cloud hosts | Zero | **Read-only** bundled files work everywhere; writable files fail on free hosts | Static reference lists or mock fallback data |

---

## 3. Choosing the Right Database

Use this decision matrix on event day to pick the simplest database that fits your real constraints:

| Factor | Choose **No DB / `localStorage`** | Choose **SQLite** | Choose **Supabase PostgreSQL** (or Managed Postgres) | Choose **MongoDB** |
| --- | --- | --- | --- | --- |
| **App Complexity** | Static info, calculator, 1-session tool | Simple local prototype or read-only dataset | Most real multi-page / CRUD apps | Flexible document-heavy app |
| **Users** | Single visitor on one browser | Single user / local demo | Multiple users or public live demo | Multiple users (if team prefers NoSQL) |
| **Data Relationships** | None | Simple tables | Clear relationships (users -> items -> tags) | Mostly self-contained nested objects |
| **Concurrent Access** | Single device | Low (one writer at a time) | High / safe concurrent writes | High / safe concurrent writes |
| **Persistence Needed?** | No (or browser-only) | Local disk only (or read-only) | **Yes — must survive cloud restarts/redeploys** | **Yes — managed cloud persistence** |
| **Hosting Platform** | Vercel / Netlify | Local laptop only (not free Vercel/Render writes) | Vercel / Netlify / Render | Vercel / Netlify / Render |
| **5-Hour Time Fit** | Fastest (0 min DB setup) | Fast locally, risky if deployed writable | Fast once schema is created in dashboard | Fast only if already familiar |

---

## 4. Database Design Fundamentals

### Core Concepts (Using a Simple Hypothetical Example)
Imagine a hypothetical project tracker with **Users**, **Projects**, and **Tags**:

- **Primary Key (`id`):** A unique identifier for every row in a table (never reused, never empty). Often an auto-incrementing integer or a UUID string.
- **Foreign Key (`owner_id`, `project_id`):** A column in Table B that points to the Primary Key of Table A, linking them together and preventing orphan references.
- **Unique Constraint (`UNIQUE`):** Guarantees no two rows share the same value (for example, `email` in `users`).
- **Required vs. Optional Fields:**
  - **Required (`NOT NULL`):** Must always have a value (e.g., `title`).
  - **Optional (`NULL` allowed):** Can be left blank (e.g., `description`, `due_date`).
- **Common SQL Data Types:**
  - `INTEGER` / `BIGINT`: Whole numbers (`1`, `42`)
  - `TEXT` / `VARCHAR(n)`: Strings (`"Build MVP"`)
  - `BOOLEAN`: `TRUE` or `FALSE`
  - `NUMERIC` / `DECIMAL`: Exact decimal numbers (use for money instead of `FLOAT`!)
  - `TIMESTAMPTZ` / `TIMESTAMP`: Dates and times

### The Three Relationship Types

1. **One-to-One (`1:1`):** One user has one profile record (`profiles.user_id` is both a Foreign Key and `UNIQUE`).
2. **One-to-Many (`1:N` — Most Common):** One user owns many projects (`projects.owner_id` points to `users.id`).
3. **Many-to-Many (`M:N`):** One project can have many tags, and one tag can belong to many projects. Solved with a small middle **junction table** (`project_tags(project_id, tag_id)`).

---

## 5. Planning a Database Schema

Follow this 6-step process in 10 minutes before writing backend code:

1. **Identify Entities (Nouns):** Circle the main "things" in the problem statement (e.g., *User*, *Request*, *Category*). Each major noun becomes a table.
2. **List Only Required Fields:** Write down the smallest set of columns needed for your MVP.
3. **Avoid Unnecessary Columns:** Skip `"middle_name"`, `"profile_banner_url"`, or `"last_login_ip"` unless a core feature uses them.
4. **Define Relationships:** Add Foreign Keys (`owner_id`, `category_id`) where one item belongs to another.
5. **Prevent Duplicate Records:** Put `UNIQUE` on emails, usernames, or external codes—and use `ON CONFLICT` / validation checks.
6. **Plan Validation & Future Changes:** Add sensible defaults (`DEFAULT 'open'`, `DEFAULT NOW()`) and `CHECK` rules so bad states cannot sneak in.

### Hypothetical Illustrative Schema (Example Only)

> **Notice:** This is a **hypothetical illustrative schema** for a generic task tracker—do not assume this matches your event-day problem.

```sql
CREATE TABLE users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE tasks (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'todo' CHECK (status IN ('todo', 'in_progress', 'done')),
    due_date DATE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 6. SQL Essentials and CRUD Operations

**CRUD** stands for the four basic actions every data app performs: **Create, Read, Update, Delete**. Using our consistent hypothetical `users` and `tasks` tables:

```sql
-- 1. CREATE (Table already defined in Section 5)

-- 2. INSERT (Create new records)
INSERT INTO users (name, email)
VALUES ('Asha Patel', 'asha@example.com');

INSERT INTO tasks (user_id, title, status)
VALUES (1, 'Draft pitch slides', 'todo'),
       (1, 'Test deployment URL', 'in_progress');

-- 3. SELECT + WHERE + ORDER BY (Read records)
SELECT id, title, status, created_at
FROM tasks
WHERE user_id = 1 AND status <> 'done'
ORDER BY created_at DESC;

-- 4. JOIN (Combine data from two related tables)
SELECT tasks.id, tasks.title, tasks.status, users.name AS owner_name
FROM tasks
INNER JOIN users ON tasks.user_id = users.id
ORDER BY tasks.id ASC;

-- 5. UPDATE (Modify specific records — ALWAYS include WHERE!)
UPDATE tasks
SET status = 'done'
WHERE id = 1;

-- 6. DELETE (Remove specific records — ALWAYS include WHERE!)
DELETE FROM tasks
WHERE id = 2;
```

> **Beginner Warning:** Never run `UPDATE` or `DELETE` without a `WHERE` clause unless you intentionally want to modify or erase **every single row** in the table!

---

## 7. Database Integration with Application Stacks

> **Core Security Principle:** Frontend applications (React, plain HTML/JS) must **never** hold private database passwords, `DATABASE_URL` strings, or Supabase `service_role` keys. Put database queries in a backend API—or use Supabase's public `anon` key *only* when Row Level Security (**RLS**) policies strictly protect every table.

*(All snippets below are illustrative patterns using placeholders.)*

### 1. Python Flask (Parameterized Query Pattern)
```python
import os
import psycopg
from flask import Flask, request, jsonify
from dotenv import load_dotenv

load_dotenv()
app = Flask(__name__)

def get_conn():
    return psycopg.connect(os.environ["DATABASE_URL"])

@app.post("/api/tasks")
def create_task():
    data = request.get_json(silent=True) or {}
    title = (data.get("title") or "").strip()
    if not title:
        return jsonify({"error": "Title is required"}), 400

    with get_conn() as conn:
        with conn.cursor() as cur:
            cur.execute(
                "INSERT INTO tasks (user_id, title) VALUES (%s, %s) RETURNING id, title, status",
                (1, title),
            )
            row = cur.fetchone()
    return jsonify({"id": row[0], "title": row[1], "status": row[2]}), 201
```

### 2. Python FastAPI (Parameterized Query Pattern)
```python
import os
import psycopg
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from dotenv import load_dotenv

load_dotenv()
app = FastAPI()

class TaskCreate(BaseModel):
    title: str

@app.get("/api/tasks")
def list_tasks():
    db_url = os.getenv("DATABASE_URL")
    if not db_url:
        raise HTTPException(status_code=500, detail="Database config missing")

    with psycopg.connect(db_url) as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT id, title, status FROM tasks ORDER BY id DESC")
            rows = cur.fetchall()
    return [{"id": r[0], "title": r[1], "status": r[2]} for r in rows]
```

### 3. Node.js + Express (`pg` Connection Pool)
```javascript
import express from "express";
import pg from "pg";
import dotenv from "dotenv";

dotenv.config();
const app = express();
app.use(express.json());

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

app.get("/api/tasks", async (_req, res) => {
  try {
    const result = await pool.query(
      "SELECT id, title, status FROM tasks ORDER BY id DESC"
    );
    res.json(result.rows);
  } catch (err) {
    res.status(500).json({ error: "Database query failed" });
  }
});

app.post("/api/tasks", async (req, res) => {
  const title = (req.body?.title || "").trim();
  if (!title) return res.status(400).json({ error: "Title is required" });

  try {
    const result = await pool.query(
      "INSERT INTO tasks (user_id, title) VALUES ($1, $2) RETURNING id, title, status",
      [1, title]
    );
    res.status(201).json(result.rows[0]);
  } catch (err) {
    res.status(500).json({ error: "Failed to save task" });
  }
});
```

### 4. React Frontend Calling Your Backend API
React **never** imports `pg` or connects directly to PostgreSQL—it sends standard `fetch()` requests to your Express or FastAPI server:

```jsx
const API_URL = import.meta.env.VITE_API_URL || "http://localhost:8000";

async function loadTasks() {
  const res = await fetch(`${API_URL}/api/tasks`);
  if (!res.ok) throw new Error("Failed to load tasks");
  return res.json();
}
```

### 5. Supabase Client Integration
- **From a Backend / Next.js Server Route:** You can use `DATABASE_URL` or `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` safely (kept strictly on the server).
- **Directly from React (No Separate Backend):** Use *only* `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, **and enable Row Level Security (RLS)** on every Supabase table so visitors cannot read or delete other users' rows!

---

## 8. Environment Variables and Database Security

### Anatomy of a Database Connection String (Placeholder Example)
```text
postgresql://DB_USER:YOUR_PASSWORD@db.example-host.com:5432/postgres?sslmode=require
```
- **Never** paste a real password into code, Markdown files, screenshots, or GitHub commits.

### `.env`, `.env.example`, and `.gitignore`
- **`.env` (never committed):** Holds your real `DATABASE_URL` locally.
- **`.env.example` (safe to commit):** Lists variable names and placeholder syntax only.
- **`.gitignore`:** Must ignore `.env`, `.env.local`, `.db` / `.sqlite` files (if holding private data), and local database exports.

### Verify Secret Safety in Windows PowerShell
Run these commands before `git add` or `git push`:

```powershell
git check-ignore -v .env
git status
Select-String -Path src\*, backend\* -Pattern "postgresql://|postgres://|SERVICE_ROLE" -Recurse -ErrorAction SilentlyContinue
```

### Critical Security Rules for Beginners
1. **Server-Only Secrets:** Keep `DATABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` strictly in server environment variables—never in `VITE_*` or `NEXT_PUBLIC_*`.
2. **Least-Privilege Access:** Only grant the minimum permissions needed (for example, enable RLS policies in Supabase instead of leaving tables wide open).
3. **Prevent SQL Injection with Parameterized Queries:**
   - **DANGEROUS (never do this!):** `f"SELECT * FROM users WHERE email = '{user_input}'"` — an attacker can type `' OR '1'='1` to read or destroy your database!
   - **SAFE (always use placeholders):** `cur.execute("SELECT * FROM users WHERE email = %s", (user_input,))` in Python, or `pool.query("SELECT * FROM users WHERE email = $1", [userInput])` in Node `pg`.
4. **Password Hashing:** If you build custom login (instead of using Supabase Auth), **never** store plain-text passwords! Always hash passwords using a dedicated password-hashing library such as `bcrypt` or `argon2`.
5. **Backups & Exports:** Never commit `.sql` or `.csv` database dumps containing real people's emails, phone numbers, or tokens to a public GitHub repository.

---

## 9. Database Migrations and Initialization

- **What Are Migrations?** Versioned, repeatable scripts (such as `001_init.sql`, `002_add_priority.sql`) that create or update database tables cleanly instead of clicking around randomly and forgetting what changed.
- **Creating Initial Tables:** Put your initial `CREATE TABLE IF NOT EXISTS ...` SQL into a `schema.sql` file in your repo so you can run it identically on both local and production databases.
- **Updating Schemas Safely:** Prefer additive `ALTER TABLE tasks ADD COLUMN priority TEXT DEFAULT 'medium';` over `DROP TABLE` once you have data you want to keep.
- **Seeding Sample Data (`seed.sql`):**
  - Keep a small `seed.sql` script with realistic non-sensitive sample records (e.g., 3 demo tasks) using `ON CONFLICT DO NOTHING` so running it twice does not crash.
  - Clearly separate **demo/sample data** from any real user data.
- **Dev vs. Deployment Initialization:**
  - **Local (Windows 11):** Run your schema and seed once when setting up locally.
  - **Deployment:** Run `schema.sql` (and `seed.sql` if helpful for the demo) against your cloud PostgreSQL database (for example, via Supabase SQL Editor) **before** verifying the live URL!

---

## 10. Testing and Data Validation

Before deploying, test these 8 behaviors locally against your real database:

1. **Successful Insert & Retrieval:** Create a record via your UI/API, refresh the page, and confirm the saved row appears from the database.
2. **Invalid & Missing Fields:** Submit a blank title or bad type; confirm your backend returns `400` or `422` with a clear message instead of a database crash.
3. **Duplicate Records:** Try inserting the same unique value (like a duplicate email) twice; confirm a clean `409 Conflict` message appears.
4. **Foreign Key Violations:** Try creating a child record pointing to a non-existent parent ID (`user_id = 99999`); confirm your API handles the error gracefully (`400`/`404`) rather than leaking raw SQL stack traces.
5. **Empty Database Behavior:** Start with `0` rows in a table and open the app; confirm it displays a clean empty-state UI (`"No tasks yet"`) instead of crashing on `rows[0]`.
6. **Persistence Across Restart:** Stop your local backend server (`Ctrl + C`), start it again, and reload the browser—the data must still be there.
7. **Concurrent Updates (Where Relevant):** Submit two requests quickly or update counters atomically in SQL (`SET count = count + 1`) rather than reading in JS/Python and writing back stale values.
8. **Protect Real Data During Testing:** Test destructive delete/reset scripts only against local/sample records—never against live demo data right before judging!

---

## 11. Deployment and Persistence

Deploying your app changes how your database behaves:

- **Why Local Databases Disappear in the Cloud:** Your deployed Render/Vercel server cannot reach `localhost:5432` on your Windows 11 laptop, and any local `app.db` SQLite file lives on an **ephemeral filesystem** that wipes clean whenever free-tier services sleep, restart, or redeploy.
- **Use Persistent Cloud Storage for Production:** Pair your deployed backend/frontend with a managed cloud database such as **Supabase PostgreSQL** (or Render Managed PostgreSQL / Neon) so user data survives restarts and redeploys.
- **Connection Configuration & SSL:** Cloud PostgreSQL hosts typically require TLS/SSL (`?sslmode=require` in `DATABASE_URL`) and, for serverless apps (like Next.js on Vercel), benefit from using the provider's **connection pooler URL** so requests don't exhaust database connections.
- **Network Access & Environment Variables:** Add `DATABASE_URL` (and any server keys) inside your hosting provider's **Environment Variables** settings—never commit them to GitHub.
- **Backups & Recovery:** Before running any major `ALTER TABLE` or cleanup during the hackathon, export a quick backup of your schema/sample data locally (outside Git-tracked folders or without sensitive data).

For complete step-by-step hosting instructions across Vercel, Netlify, Render, and Supabase, see [`documentation/DEPLOYMENT-STRATEGY-GUIDE.md`](./DEPLOYMENT-STRATEGY-GUIDE.md).

---

## 12. Common Database Problems and Fixes

| Problem / Error | Most Likely Cause | How to Fix It |
| --- | --- | --- |
| **Connection Refused** | Local DB service isn't running, or wrong host/port in `DATABASE_URL`. | Start local DB or verify cloud host/port in `DATABASE_URL`. |
| **Incorrect Connection String** | Missing password, unescaped special characters (`@`, `#`, `%`) in password, or missing `?sslmode=require`. | Re-copy connection string from provider dashboard; URL-encode special characters in passwords. |
| **Missing Environment Variables** | `.env` not loaded (`load_dotenv()` / `dotenv.config()` missing) or `DATABASE_URL` not added to host dashboard. | Load `.env` at app startup locally and verify variable exists in Vercel/Render settings. |
| **Missing Tables (`relation "..." does not exist`)** | You created tables locally, but forgot to run `schema.sql` on the production cloud database. | Run your `CREATE TABLE` SQL in the cloud database SQL editor (e.g., Supabase). |
| **Duplicate Key Error (`unique constraint`)** | Trying to insert a duplicate `email` or manually forcing an existing `id`. | Let the database auto-generate `id`; handle duplicates cleanly and return `409 Conflict`. |
| **Foreign Key Error** | Inserting a child row (`tasks.user_id = 1`) before parent row (`users.id = 1`) exists. | Seed or create the parent record first, or validate parent existence in backend. |
| **SQL Syntax Error** | Typo in SQL keyword, trailing comma before `FROM`, or using a reserved word (`order`, `user`) unquoted. | Rename tables cleanly (`orders`, `users`, `app_users`) and test the SQL query directly first. |
| **SQL Injection Risk** | Building SQL strings with `+` or f-strings (`f"... {val}"`). | Immediately replace with parameterized placeholders (`$1`, `%s`, `?`). |
| **Database File Path Mistakes** | Relative SQLite path (`./data/app.db`) fails when run from a different working directory or case-sensitive Linux host. | Use absolute path resolution or switch to managed cloud PostgreSQL (`DATABASE_URL`). |
| **Data Disappears After Deployment** | App uses local SQLite or `data.json` on an ephemeral cloud filesystem. | Switch production persistence to managed PostgreSQL (e.g., Supabase). |
| **Database Permission Errors** | Wrong DB user permissions, or **Supabase RLS** enabled with no `SELECT`/`INSERT` policy for `anon` users. | Either query via backend with server credentials or add explicit Supabase RLS policies. |

---

## 13. Five-Hour Hackathon Database Strategy

1. **Confirm Persistence Need (`0:00–0:15`):** If your app doesn't need shared or saved state across refreshes, skip the database entirely.
2. **Identify Core Entities (`5 min`):** Pick the smallest possible set of tables (ideally **1 to 3 tables** for a 5-hour MVP).
3. **Select the Simplest Persistent Option:** Use **Supabase PostgreSQL** (or existing managed Postgres) whenever cloud persistence is needed.
4. **Create Minimum Viable Schema:** Write clean `schema.sql` + `seed.sql` and run them right away.
5. **Connect Backend Safely:** Wire `DATABASE_URL` via `.env` using parameterized queries.
6. **Test Essential CRUD Locally:** Verify Create, Read, Update, Delete, and empty-state behavior before building fancy UI extras.
7. **Verify Live Persistence Early:** After deploying, create one record on the live URL, reload the browser, and confirm it persists.
8. **Avoid Unnecessary Complexity:** Skip microservices, complex triggers, database sharding, or 10-table schemas.

---

## 14. Hypothetical Database Examples

> **Hypothetical Notice:** All four examples below are **illustrative scenarios** to demonstrate database reasoning—they are **not** predictions of the event-day problem statement.

### Hypothetical Example 1: Simple Task Management Application
- **Scenario:** Users create tasks, assign statuses (`todo`, `in_progress`, `done`), and filter by due date across devices.
- **Suitable Database:** **Supabase PostgreSQL** (or local SQLite only if strictly local demo).
- **Why It Fits:** Simple 1–2 table relational schema (`users`, `tasks`), clear `CHECK` constraints for status, fast `WHERE` / `ORDER BY` queries, and instant cloud persistence across restarts.

### Hypothetical Example 2: Student or Attendance Management Application
- **Scenario:** Teachers manage courses, enroll students, and mark daily attendance records per date without duplicate entries for the same student on the same day.
- **Suitable Database:** **PostgreSQL / Supabase PostgreSQL**.
- **Why It Fits:** Strong relational integrity (`students`, `courses`, `attendance_records`) and a composite `UNIQUE (course_id, student_id, attendance_date)` constraint prevent duplicate attendance logs automatically.

### Hypothetical Example 3: E-Commerce-Style Application
- **Scenario:** Visitors browse products, place orders containing multiple line items, and track order totals accurately.
- **Suitable Database:** **PostgreSQL / Supabase PostgreSQL**.
- **Why It Fits:** Relational tables (`products`, `orders`, `order_items`) keep inventory and order totals accurate using `NUMERIC` decimal types and database transactions so partial failed orders don't corrupt records.

### Hypothetical Example 4: AI / Data Analytics Application
- **Scenario:** Users upload structured data or submit prompts and view saved analysis history and summary metrics.
- **Suitable Database:** **No database** (if stateless/single-session CSV upload) **OR Supabase PostgreSQL** (if saving user analysis history and metadata, plus Supabase Storage for uploaded files).
- **Why It Fits:** Keeps uploaded files off ephemeral backend disks while storing structured analysis metadata (`analysis_runs` table) cleanly for fast dashboard retrieval.

---

## 15. Final Database Implementation Checklist

Complete this check before final submission:

### Selection & Schema
- [ ] Database is genuinely needed (not added unnecessarily).
- [ ] Schema uses the minimum viable tables, primary keys, foreign keys, and `UNIQUE` / `NOT NULL` rules.

### Security & Integration
- [ ] All queries use parameterized placeholders (zero string-concatenated SQL).
- [ ] `DATABASE_URL` and admin/`service_role` keys live only on the server (`.env` locally, host env vars in production).
- [ ] `.env` is ignored by `.gitignore` (`git check-ignore -v .env`) and `.env.example` holds placeholders only.
- [ ] Passwords (if any custom auth exists) are properly hashed—never plain text.

### Testing, Persistence & Backups
- [ ] Empty state, valid CRUD, invalid input, duplicate records, and restart persistence tested.
- [ ] Production schema (`schema.sql`) applied to the live cloud database (not relying on ephemeral SQLite/JSON).
- [ ] Live Public URL persistence verified (create record -> refresh page -> record still visible).
- [ ] Safe schema/sample backup kept outside public Git history.
