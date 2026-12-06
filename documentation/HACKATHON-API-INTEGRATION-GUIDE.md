# Hackathon API Integration Guide

Welcome! This practical, beginner-friendly guide teaches you how to **understand, choose, test, connect, secure, and troubleshoot external APIs** during a **5-hour hackathon** on **Windows 11**.

Because the actual hackathon problem statement is not yet known, this guide **does not assume a specific API, industry, project, or tech stack**. All URLs, tokens, and code snippets use **illustrative placeholders** so you can adapt the patterns safely to whatever challenge you receive on event day.

> **Golden Rule of Hackathon APIs:**
> **Test one endpoint in Windows PowerShell first**, **never put secret API keys in frontend code**, and **always build clean error handling and an honest fallback**.

---

## Table of Contents

1. [API Fundamentals](#1-api-fundamentals)
2. [Understanding API Documentation](#2-understanding-api-documentation)
3. [Selecting the Right API](#3-selecting-the-right-api)
4. [Testing APIs Before Integration](#4-testing-apis-before-integration)
5. [HTTP Methods and Status Codes](#5-http-methods-and-status-codes)
6. [Connecting APIs to an Application](#6-connecting-apis-to-an-application)
7. [API Key and Secret Security](#7-api-key-and-secret-security)
8. [CORS and Browser Security](#8-cors-and-browser-security)
9. [Error Handling and Reliability](#9-error-handling-and-reliability)
10. [Mock Data and Fallback Strategies](#10-mock-data-and-fallback-strategies)
11. [API Integration Testing](#11-api-integration-testing)
12. [Common API Integration Problems](#12-common-api-integration-problems)
13. [Five-Hour Hackathon API Integration Strategy](#13-five-hour-hackathon-api-integration-strategy)
14. [Practical Examples](#14-practical-examples)
15. [Final API Integration Checklist](#15-final-api-integration-checklist)

---

## 1. API Fundamentals

### What Is an API?
An **API (Application Programming Interface)** is a structured way for two pieces of software to talk to each other. Just like a restaurant waiter takes your order to the kitchen and brings back your food, an API takes your app's request to another server and brings back data or an action.

### What Is REST?
**REST (Representational State Transfer)** is the most common style for web APIs. A REST API organizes features around **URLs** (called **endpoints**) and uses standard **HTTP methods** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) to read or update data over the internet.

### Core Building Blocks of an HTTP Request & Response

| Term | Plain-English Meaning | Illustrative Example |
| --- | --- | --- |
| **Base URL** | The main web address of the API service. | `https://api.example.com/v1` |
| **Endpoint** | A specific path on the Base URL for one resource or action. | `/items` or `/summarize` |
| **HTTP Method** | The action you want to perform (read, create, update, delete). | `GET`, `POST` |
| **Query Parameters** | Key-value filters added after `?` in the URL. | `?city=Pune&limit=5` |
| **Headers** | Extra metadata sent alongside a request (data format, auth token). | `Content-Type: application/json`<br>`Authorization: Bearer YOUR_TOKEN` |
| **Request Body** | The data payload you send to the API (mainly with `POST`, `PUT`, `PATCH`). | `{"text": "Hello world"}` |
| **JSON** | **JavaScript Object Notation**—a lightweight text format using `{"key": "value"}` pairs that almost all web APIs speak. | `{"id": 101, "status": "ready"}` |
| **Status Code** | A 3-digit number in the server's reply telling you if the call succeeded or failed. | `200` (OK), `401` (Unauthorized), `404` (Not Found) |
| **Authentication** | Proof of identity (usually an **API key** or **token**) required so the API knows who is calling. | `x-api-key: YOUR_API_KEY_HERE` |

---

## 2. Understanding API Documentation

Before writing a single line of app code, spend 5 minutes reading the **official API documentation** for the service you plan to use. Avoid copying outdated code from random blog posts.

### How to Read Official Docs Quickly
1. **Locate Official Docs:** Search for the official developer portal (usually `docs.<provider>.com` or `developers.<provider>.com`).
2. **Find the Base URL:** Look in the "Getting Started" or "Quickstart" section (for example, `https://api.example.com/v1`).
3. **Check Authentication First:**
   - Does it require an **API key**, a **Bearer token**, or **OAuth** (user login redirect)?
   - Where must the key be sent? (`Authorization: Bearer ...` header, a custom header like `x-api-key`, or a query parameter?)
   - *Hackathon Tip:* If an API requires a multi-day review, company verification, or complex OAuth approval before giving you a key, skip it!
4. **Pick Your Target Endpoint(s):** Note:
   - Exact HTTP method (`GET`, `POST`, etc.)
   - Exact URL path (`/v1/forecast`, `/v1/generate`)
   - Required vs. optional **parameters** and **headers** (`Content-Type: application/json`)
   - Exact **request body** field names and types (string, number, array)
   - Exact **response JSON** shape (so you know which property holds the result you want to display)
5. **Check Limits, Pricing, and Restrictions:**
   - Look for sections titled **"Rate Limits"**, **"Quotas"**, **"Pricing"**, or **"Terms of Use"**.
   - Never assume an API is unlimited or free for commercial/heavy traffic—read what the official documentation actually states on event day. **Never guess or invent limits.**

---

## 3. Selecting the Right API

First ask: **Do we even need an external API?**
If a small static JSON dataset, simple math, or browser storage (`localStorage`) solves the problem reliably, adding an external API only introduces internet latency, rate-limit risks, and credential setup.

When an external API *is* genuinely needed, evaluate categories carefully:

| API Category | Common Use Cases | Hackathon Considerations |
| --- | --- | --- |
| **AI & Language Model APIs** | Summarizing text, classifying inputs, extracting structured JSON, analyzing images. | Require secret API keys (must call from a backend!), have per-request latency (a few seconds), and enforce rate/usage limits. |
| **Maps & Location APIs** | Interactive maps, address autocomplete, distance/routing, geocoding. | Some features use browser map keys restricted by domain (**HTTP referrer restrictions**), while server-side routing/geocoding keys belong on the backend. |
| **Weather & Public Data APIs** | Forecasts, air quality, currency rates, public government/open datasets. | Often great for quick prototypes; check if a key is required and verify update frequency and rate limits. |
| **Payment APIs** | Checkout flows, test subscriptions. | Usually overkill for a 5-hour hackathon unless explicitly requested; if used, strictly use official **sandbox/test mode**—never live payments. |
| **Email & Messaging APIs** | Sending notifications, SMS alerts, transactional emails. | Many providers restrict unverified domains or unverified recipient phone numbers on starter accounts—test early or simulate notifications clearly in UI. |
| **Authentication Services** | User sign-up, login, session tokens (e.g., managed Auth). | Skip unless multi-user accounts are essential; if needed, use a managed service rather than building password auth from scratch. |
| **File Storage & Database Services** | Persistent records, image/PDF uploads. | Essential when data must survive page reloads or cloud server restarts; keep admin/`service_role` keys strictly on the backend. |

### 5-Point Evaluation Checklist Before Picking an API
- **Documentation Quality:** Clear examples and JSON responses?
- **Instant Access:** Can you get a working key in under 5 minutes without manual approval?
- **Reliability & Speed:** Does it respond fast enough for a live 2-minute judge demo?
- **Cost & Quotas:** Does the official free/trial tier cover development + judging without surprise lockouts?
- **Hackathon Fit:** Does it solve a *core* requirement of the problem statement rather than being decorative?

---

## 4. Testing APIs Before Integration

**Rule:** Never write frontend or backend code for an API until you have proved the endpoint works from your Windows 11 terminal!

*(In all examples below, replace `https://api.example.com/...` and `YOUR_API_KEY_HERE` with the real values from your chosen API's official documentation.)*

### 1. Windows PowerShell `Invoke-RestMethod` (Recommended First Test)
`Invoke-RestMethod` sends an HTTP request and automatically converts JSON responses into readable PowerShell objects.

**Illustrative `GET` request with a header:**
```powershell
$headers = @{
    "Authorization" = "Bearer YOUR_API_KEY_HERE"
    "Accept"        = "application/json"
}

Invoke-RestMethod -Uri "https://api.example.com/v1/items?limit=3" -Method Get -Headers $headers
```

**Illustrative `POST` request with a JSON body:**
```powershell
$headers = @{
    "Authorization" = "Bearer YOUR_API_KEY_HERE"
    "Content-Type"  = "application/json"
}

$body = @{
    query = "sample input"
    limit = 3
} | ConvertTo-Json

Invoke-RestMethod -Uri "https://api.example.com/v1/analyze" -Method Post -Headers $headers -Body $body
```

### 2. Windows PowerShell `Invoke-WebRequest` (Inspect Status Code & Headers)
Use `Invoke-WebRequest` when you want to see the exact HTTP **StatusCode**, response **Headers**, and raw text body:

```powershell
$response = Invoke-WebRequest -Uri "https://api.example.com/v1/health" -Method Get
$response.StatusCode
$response.Content
```

### 3. Browser-Based Testing (Simple Public `GET` Endpoints Only)
- If an endpoint is a **public `GET` URL that needs no secret headers**, you can paste it directly into your browser address bar to inspect the raw JSON.
- **Never** paste secret API keys into browser URLs while sharing your screen or saving bookmarks.

### 4. API Testing Tools
- Tools like **Postman**, **Insomnia**, or VS Code extensions (**Thunder Client** / **REST Client**) are helpful if you are testing many endpoints visually.
- If you build your own **FastAPI** backend, it automatically gives you an interactive test page at `http://localhost:8000/docs`!

---

## 5. HTTP Methods and Status Codes

### HTTP Methods

| Method | Purpose | Typical Request Body? | Example Use |
| --- | --- | --- | --- |
| **`GET`** | Read/fetch data without changing anything on the server. | No | Fetch a list of items or search results |
| **`POST`** | Send new data to create a resource or trigger processing (like AI). | Yes (JSON) | Create a task, submit a form, analyze text |
| **`PUT`** | Replace an existing record completely. | Yes (JSON) | Overwrite all fields of profile #12 |
| **`PATCH`** | Update only specific fields of an existing record. | Yes (JSON) | Mark task #12 as `"completed": true` |
| **`DELETE`** | Remove an existing record. | Usually No | Delete task #12 |

### Common HTTP Status Codes & What to Investigate

#### 2xx — Success
| Code | Meaning | What It Tells You |
| --- | --- | --- |
| **`200 OK`** | Request succeeded. | Response body contains the requested data or result. |
| **`201 Created`** | New resource was successfully created. | Common reply to a `POST` request creating a database item. |
| **`204 No Content`** | Succeeded, with no response body returned. | Common reply to `DELETE`—do **not** try to call `response.json()` on a `204`! |

#### 4xx — Client / Caller Error (Usually Something in Your Request)
| Code | Meaning | What to Investigate First |
| --- | --- | --- |
| **`400 Bad Request`** | Server could not understand the request. | Check JSON formatting, missing required fields, or wrong query parameter names. |
| **`401 Unauthorized`** | Missing, expired, or invalid credentials. | Check if your API key is loaded from `.env`, spelled right, and uses the exact header format (`Bearer ...` vs `x-api-key`). |
| **`403 Forbidden`** | Credentials were recognized, but permission is denied. | Check API key permissions/scopes, account activation, or domain restrictions. |
| **`404 Not Found`** | The URL path or requested ID does not exist. | Check Base URL, trailing slashes, endpoint spelling, and HTTP method (`GET` vs `POST`). |
| **`409 Conflict`** | Request conflicts with current server state. | Example: trying to register an email or unique ID that already exists. |
| **`422 Unprocessable Entity`** | Syntax is valid JSON, but field values fail validation. | Check field data types (e.g., sent `"123"` string when API expected number `123`). |
| **`429 Too Many Requests`** | You hit the API's rate limit / quota. | Slow down requests, check for accidental loops in `useEffect`, or wait before retrying. |

#### 5xx — Server / Upstream Error (Problem on the Remote Server)
| Code | Meaning | What to Investigate First |
| --- | --- | --- |
| **`500 Internal Server Error`** | Something crashed inside the API server. | If it's *your* backend, check terminal/Render logs; if external, check if your payload triggered an edge case. |
| **`502 Bad Gateway`** | Proxy/gateway received an invalid response from upstream. | Common when a backend crashed on startup or is still restarting. |
| **`503 Service Unavailable`** | Server is overloaded, down for maintenance, or waking from sleep. | Wait a moment and retry once; switch to fallback if third-party outage persists. |
| **`504 Gateway Timeout`** | Upstream server took too long to answer. | Request may be too large/slow; shorten payload or add timeout handling. |

---

## 6. Connecting APIs to an Application

### Why Secret API Keys Must NEVER Live in Frontend Code
Anything inside frontend HTML, CSS, or JavaScript (including React, Vite, or Next.js browser bundles) is downloaded directly to the user's computer. Anyone can press **`F12` -> Network** or **Sources** in their browser and copy your secret API key in seconds.
- **Public APIs with no secret key:** Can be called directly from the frontend (if CORS allows it).
- **APIs requiring a secret key:** Must be called from a **backend server** (Node/Express, Python Flask/FastAPI, or Next.js server routes), while your frontend calls *your* backend.

*(All snippets below are illustrative patterns using placeholder URLs and variable names.)*

---

### Pattern 1: Plain JavaScript Frontend (Public Endpoint or Your Own Backend)

```javascript
async function fetchItems() {
  const statusEl = document.getElementById("status");
  statusEl.textContent = "Loading...";

  try {
    const response = await fetch("https://api.example.com/v1/public-items");
    if (!response.ok) {
      throw new Error(`Request failed with status ${response.status}`);
    }
    const data = await response.json();
    statusEl.textContent = `Loaded ${data.items?.length ?? 0} items.`;
    return data;
  } catch (error) {
    statusEl.textContent = "Could not load data. Please try again.";
    console.error("Fetch error:", error.message);
  }
}
```

---

### Pattern 2: React Frontend (Calling Your Backend Proxy)

```jsx
import { useState } from "react";

const API_BASE_URL = import.meta.env.VITE_API_URL || "http://localhost:8000";

export function AnalyzerBox() {
  const [text, setText] = useState("");
  const [result, setResult] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  async function handleSubmit(e) {
    e.preventDefault();
    setLoading(true);
    setError("");

    try {
      const res = await fetch(`${API_BASE_URL}/api/analyze`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ text }),
      });

      const payload = await res.json();
      if (!res.ok) {
        throw new Error(payload.error || "Analysis failed");
      }
      setResult(payload);
    } catch (err) {
      setError(err.message || "Network error occurred");
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <textarea value={text} onChange={(e) => setText(e.target.value)} required />
      <button type="submit" disabled={loading}>
        {loading ? "Analyzing..." : "Analyze"}
      </button>
      {error && <p role="alert">{error}</p>}
      {result && <pre>{JSON.stringify(result, null, 2)}</pre>}
    </form>
  );
}
```

---

### Pattern 3: Node.js + Express Backend (Secure Server-Side Call)

```javascript
import express from "express";
import dotenv from "dotenv";

dotenv.config();
const app = express();
app.use(express.json());

app.post("/api/analyze", async (req, res) => {
  const apiKey = process.env.EXTERNAL_API_KEY;
  if (!apiKey) {
    return res.status(500).json({ error: "Server configuration missing" });
  }

  try {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), 10000);

    const upstream = await fetch("https://api.example.com/v1/analyze", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${apiKey}`,
      },
      body: JSON.stringify({ text: req.body.text }),
      signal: controller.signal,
    });

    clearTimeout(timer);

    if (!upstream.ok) {
      return res.status(upstream.status).json({ error: "Upstream API error" });
    }

    const data = await upstream.json();
    return res.json(data);
  } catch (err) {
    return res.status(502).json({ error: "Failed to reach external service" });
  }
});
```

---

### Pattern 4: Python Flask Backend (Secure Server-Side Call)

```python
import os
import requests
from flask import Flask, request, jsonify
from dotenv import load_dotenv

load_dotenv()
app = Flask(__name__)

@app.post("/api/analyze")
def analyze():
    api_key = os.getenv("EXTERNAL_API_KEY")
    if not api_key:
        return jsonify({"error": "Server configuration missing"}), 500

    payload = request.get_json(silent=True) or {}
    user_text = payload.get("text", "").strip()
    if not user_text:
        return jsonify({"error": "Text input is required"}), 400

    try:
        resp = requests.post(
            "https://api.example.com/v1/analyze",
            headers={
                "Authorization": f"Bearer {api_key}",
                "Content-Type": "application/json",
            },
            json={"text": user_text},
            timeout=10,
        )
        if not resp.ok:
            return jsonify({"error": "Upstream API error"}), resp.status_code
        return jsonify(resp.json()), 200
    except requests.Timeout:
        return jsonify({"error": "External API timed out"}), 504
    except requests.RequestException:
        return jsonify({"error": "Could not connect to external API"}), 502
```

---

### Pattern 5: Python FastAPI Backend (Secure Server-Side Call)

```python
import os
import httpx
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from dotenv import load_dotenv

load_dotenv()
app = FastAPI()

class AnalyzeRequest(BaseModel):
    text: str

@app.post("/api/analyze")
async def analyze(body: AnalyzeRequest):
    api_key = os.getenv("EXTERNAL_API_KEY")
    if not api_key:
        raise HTTPException(status_code=500, detail="Server configuration missing")

    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            resp = await client.post(
                "https://api.example.com/v1/analyze",
                headers={
                    "Authorization": f"Bearer {api_key}",
                    "Content-Type": "application/json",
                },
                json={"text": body.text},
            )
    except httpx.TimeoutException:
        raise HTTPException(status_code=504, detail="External API timed out")
    except httpx.RequestError:
        raise HTTPException(status_code=502, detail="Could not connect to external API")

    if resp.status_code >= 400:
        raise HTTPException(status_code=resp.status_code, detail="Upstream API error")

    return resp.json()
```

---

## 7. API Key and Secret Security

1. **Use Environment Variables:** Store secrets outside your source code in environment variables (`EXTERNAL_API_KEY=...`).
2. **Separate `.env` and `.env.example`:**
   - **`.env`**: Holds your real secrets on your Windows 11 laptop. **NEVER commit this file.**
   - **`.env.example`**: Holds **variable names and safe placeholder descriptions only** (for example, `EXTERNAL_API_KEY=your_api_key_here`). Safe to commit so teammates/judges know which variables are required.
3. **Protect with `.gitignore`:** Ensure `.gitignore` includes `.env`, `.env.local`, `.env.*.local`, and credential files before running `git add .`.
4. **Public vs. Private Environment Variables:**
   - **Public (`VITE_*` / `NEXT_PUBLIC_*`):** Embedded directly into browser JavaScript—use **only** for public URLs or intentionally public client keys.
   - **Private (plain names like `EXTERNAL_API_KEY`, `DATABASE_URL`):** Accessible only on your backend server or Next.js server routes.
5. **Verify Ignored Secret Files in Windows PowerShell:**
   ```powershell
   git check-ignore -v .env
   git status
   ```
   - `git check-ignore -v .env` should print the matching `.gitignore` rule.
   - `git status` must **never** show `.env` under untracked or staged files.
   - You can also scan tracked files before pushing:
     ```powershell
     Select-String -Path src\*, backend\* -Pattern "API_KEY\s*=\s*[`"'][A-Za-z0-9]" -Recurse -ErrorAction SilentlyContinue
     ```
6. **What If You Accidentally Committed a Secret?**
   - **Never rely on making a second commit to "delete" the key**—anyone can still view it in your Git commit history!
   - **Rotate and revoke immediately:**
     1. Log into the API provider's dashboard right away and **revoke / delete** the leaked key.
     2. Generate a **brand-new key** (key rotation).
     3. Put the new key only in your local `.env` and hosting platform's Environment Variables dashboard.

---

## 8. CORS and Browser Security

### What Is CORS in Simple Terms?
**CORS (Cross-Origin Resource Sharing)** is a browser security rule. An **origin** is the combination of `protocol + domain + port` (for example, `http://localhost:5173` and `http://localhost:8000` are **two different origins** because their ports differ!).

By default, browsers block JavaScript on Origin A from reading responses from Origin B unless Origin B sends special `Access-Control-Allow-Origin` headers granting permission.

### Why an API Works in PowerShell Yet Fails in a Browser
**Windows PowerShell (`Invoke-RestMethod`), Python, and Node.js do NOT enforce CORS**—CORS is strictly a **browser** rule! So an external API without browser CORS headers (or one that rejects browser preflight requests) will succeed in PowerShell and fail with a red CORS error in Chrome/Edge.

### Safe Backend Proxy Pattern
If a third-party API blocks browser requests—or requires a secret key—route calls like this:
`Browser (Frontend) -> Your Backend (Node/Express or Python FastAPI/Flask) -> External API`

### Configuring CORS Safely on Your Own Backend
Configure CORS on **your** backend to allow only **known frontend origins** (your local dev URL and your live deployed URL, with no trailing slash):

- **Express (`cors` package) example:**
  ```javascript
  import cors from "cors";

  const allowedOrigins = [
    "http://localhost:5173",
    process.env.FRONTEND_URL,
  ].filter(Boolean);

  app.use(cors({ origin: allowedOrigins }));
  ```
- **FastAPI (`CORSMiddleware`) example:**
  ```python
  import os
  from fastapi.middleware.cors import CORSMiddleware

  allowed_origins = ["http://localhost:5173"]
  if os.getenv("FRONTEND_URL"):
      allowed_origins.append(os.getenv("FRONTEND_URL").rstrip("/"))

  app.add_middleware(
      CORSMiddleware,
      allow_origins=allowed_origins,
      allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
      allow_headers=["Content-Type", "Authorization"],
  )
  ```

> **Security Warning:** Avoid `Access-Control-Allow-Origin: *` (wildcard) on any backend endpoint that handles authentication, cookies, user sessions, or sensitive user data.

---

## 9. Error Handling and Reliability

Real networks glitch during demos. Handle these failure modes cleanly:

1. **Network Errors:** Wrap `fetch` / `requests` / `httpx` in `try/catch` (`try/except`) and show a calm message like *"Unable to reach the service. Check your connection and try again."*
2. **Invalid Responses:** Sometimes an API returns an HTML error page instead of JSON. Always check `if (!response.ok)` **before** calling `response.json()`, or catch JSON parsing errors safely.
3. **Timeouts:** Never let a hung API freeze your UI forever. Set a sensible timeout (e.g., `10` seconds using `AbortController` in JS or `timeout=10` in Python).
4. **Authentication Failures (`401`/`403`):** Log a generic diagnostic note on the server (never print the secret key!) and return a clean user-friendly error message.
5. **Rate Limits (`429`):** Respect `Retry-After` headers when present, show *"Too many requests—please wait a moment"*, and avoid rapid-fire calls inside React `useEffect` hooks without dependency arrays!
6. **Sensible Retries with Backoff (No Infinite Loops!):**
   - Retry **only** temporary failures (`429`, `503`, or transient network drops) at most **2 times**, waiting slightly longer each try (e.g., 1 second, then 2 seconds).
   - **Never** retry `400`, `401`, `403`, or `404` errors, and **never** write an infinite `while (true)` retry loop.
7. **Clear UI Loading & Error States:**
   - Show a loading indicator and **disable the submit button** while a request is in flight (prevents accidental double billing/duplicate submissions).
   - Provide a clear **"Try Again"** button when an error occurs.

---

## 10. Mock Data and Fallback Strategies

Hackathon demos happen under tight time and venue Wi-Fi constraints. Planning a fallback keeps your demo alive if a third-party service goes down.

- **When Mock / Synthetic Data Is Appropriate:**
  - Early UI prototyping while waiting to wire up the real API.
  - Testing edge cases (empty lists, long text) locally.
  - As a **Safe Demo Fallback** if a third-party API fails or hits a rate limit during judging.
- **Be 100% Honest — Never Misrepresent Mock Data as Live:**
  - **Never** secretly swap in hardcoded fake answers and pretend they came from a live API.
  - Whenever demo or sample data is shown, display a clear UI banner or badge such as: **`Demo Mode: Showing Sample Data (Live API Unavailable)`**.
- **Clean Switch Between Live and Demo Modes:**
  - Use an explicit environment flag such as `DEMO_MODE=false` (default live) vs. `DEMO_MODE=true` (demo fallback), or return `{ "source": "demo_fallback", "data": ... }` from your backend when a live call fails so the UI knows to show the Demo badge accurately.

---

## 11. API Integration Testing

Before declaring an integration "done," test all six checks below:

1. **Happy Path (Valid Input):** Send normal realistic input and verify the UI renders the returned data cleanly.
2. **Invalid / Empty Input:** Submit empty text, extreme values, or bad types; confirm your app shows a helpful message (`400`/`422`) instead of crashing.
3. **Missing Credentials Check:** Temporarily unset an env var locally to confirm your server returns a safe generic error (`500`/`503`) without crashing or leaking secrets in the response.
4. **Failure & Timeout Check:** Test with an unreachable placeholder URL or tiny timeout to confirm the UI stops loading and shows a clean retry message.
5. **UI Error Rendering:** Confirm error messages look clean and readable on both desktop and mobile screens.
6. **Secret Inspection (DevTools + Logs):**
   - Open Browser DevTools (`F12`) -> **Network** tab -> click your API request -> inspect **Request Headers** and **Payload**. Verify **no** private API keys appear anywhere in browser requests!
   - Check terminal and server logs to make sure secrets are never printed via `console.log(process.env)` or `print(api_key)`.

---

## 12. Common API Integration Problems

| Problem / Symptom | Likely Cause | How to Fix It |
| --- | --- | --- |
| **`401 Unauthorized` / `403 Forbidden`** | Missing, misspelled, or expired API key; wrong header format (`Bearer` missing); restricted key permissions. | Verify exact variable name in `.env`, restart server, and match the header format in official docs. |
| **`404 Not Found`** | Typo in Base URL or endpoint path, wrong HTTP method (`GET` vs `POST`), or stale route. | Compare URL character-by-character against official docs and test in PowerShell first. |
| **`429 Too Many Requests`** | Exceeded provider rate limit or accidental infinite loop in frontend `useEffect`. | Check React `useEffect` dependencies, add request throttling/caching, and wait before retrying. |
| **CORS Error in Browser Console** | Frontend calls an API directly without CORS headers, or backend allowlist misses frontend origin. | Proxy external APIs through your own backend; add exact frontend origin (no trailing `/`) to backend CORS. |
| **Invalid JSON Error (`Unexpected token '<'`)** | Server returned an HTML error/login page instead of JSON (often after a `404` or `500`). | Check `response.status` and inspect raw text (`response.text()`) or Network tab preview to see the real error. |
| **Incorrect Request Body** | JSON property names don't match what the API expects (e.g., `prompt` vs `text`). | Check official docs schema and test exact JSON payload in PowerShell `Invoke-RestMethod`. |
| **Wrong `Content-Type`** | Sent JSON text without `Content-Type: application/json`, or sent JSON when API expected `multipart/form-data`. | Explicitly set the exact `Content-Type` header required by the endpoint (omit it when sending browser `FormData` for files). |
| **Request Timeout** | External AI/data API is slow, payload is too large, or server is asleep. | Set an explicit timeout (`10s`–`15s`), show a loading state, keep inputs concise, and pre-warm sleeping backends. |
| **Environment Variable Not Loaded (`undefined` / `None`)** | Forgot `dotenv.config()` / `load_dotenv()`, `.env` is in the wrong folder, or server wasn't restarted after editing `.env`. | Put `.env` in the service root folder, call `load_dotenv()` / `dotenv.config()` at startup, and restart the server. |
| **Works on `localhost`, Fails After Deployment** | Missing env var in Vercel/Render dashboard, CORS still only allows `localhost`, or frontend still calls `http://localhost:...`. | Add all env vars to hosting dashboard, update backend CORS with live URL, and trigger a fresh frontend redeploy. |

---

## 13. Five-Hour Hackathon API Integration Strategy

Follow this disciplined sequence to avoid losing hours to broken integrations:

1. **Confirm Necessity (`0:00–0:15`):** Only pick an external API if it directly powers a core requirement.
2. **Skim Official Docs (`5 min`):** Find Base URL, Auth header format, 1 target endpoint, and request/response JSON structure.
3. **PowerShell Smoke Test (`5 min`):** Verify 1 real request works with `Invoke-RestMethod` *before* writing React/Express/FastAPI code.
4. **Build Only Required Endpoints:** Integrate the 1–2 endpoints your MVP needs—ignore extra bells and whistles.
5. **Keep an Honest Fallback Ready:** Add clear error UI and an optional labeled Demo Mode fallback early.
6. **Test Full User Journey:** Verify UI -> Backend -> External API -> UI -> Error states -> DevTools secret check.
7. **Stop Adding Integrations Before Code Freeze:** In the final hour, do **not** add brand-new external APIs—focus on stabilizing and deploying what already works!

---

## 14. Practical Examples

> **Illustrative Notice:** The four examples below are **hypothetical patterns using placeholder endpoints (`https://api.example.com/...`) and placeholder keys (`YOUR_API_KEY_HERE`)**. They are **not** guaranteed live endpoints—always replace them with exact URLs, field names, and authentication formats from the official documentation of the real service you choose.

### Example 1: Calling a Public Data API (Windows PowerShell Test + Display)
Suppose you choose a public weather or open-data `GET` API that requires a query parameter.
- **Step 1 — Test in PowerShell:**
  ```powershell
  Invoke-RestMethod -Uri "https://api.example.com/v1/public-weather?city=Pune" -Method Get
  ```
- **Step 2 — Use in App:** Check if the public API allows browser CORS and requires no secret key. If safe and key-free, call it from your frontend with `try/catch` and `if (!res.ok)`; otherwise route it through your backend.

### Example 2: Calling an AI API Through a Backend Proxy
Suppose your app summarizes user-submitted notes using a hosted AI text API.
- **Why Backend Proxy:** The AI API requires a secret `AI_API_KEY`. Placing it in React would leak your key to every visitor.
- **Architecture:**
  1. React frontend sends `POST https://your-backend.example.com/api/summarize` with `{"text": "..."}`.
  2. Express or FastAPI backend reads `AI_API_KEY` from `.env`, calls `POST https://api.example.com/v1/generate` with a 15-second timeout, extracts only the summary text, and sends `{"summary": "..."}` back to React.
  3. If the AI API fails or times out, the backend returns a clean `502`/`504` message (or an explicitly labeled `demo_fallback` response if Demo Mode is enabled).

### Example 3: Integrating a Managed Database Service
Suppose users submit records that must persist across page reloads.
- **Architecture:**
  - Store `DATABASE_URL` (or service admin key) strictly in server environment variables.
  - On backend startup or request, connect via the official driver/client library, validate user inputs (`400`/`422` on invalid fields), and test both `POST` (create) and `GET` (list after page reload).
  - *Tip:* If using a client-side BaaS SDK directly from React, use only its intended public `anon` key and enable strict database access policies (such as Row Level Security).

### Example 4: Integrating a Maps or Location API
Suppose users enter a city or address to look up coordinates (`geocoding`) and view pins on a map.
- **Split Security Correctly:**
  - **Server-side Geocoding / Routing (`REST` call with secret key):** Call from your backend (`GET https://api.example.com/v1/geocode?q=...` with server key) and return `{ lat, lng }` to the frontend.
  - **Client-side Map Tiles (if using a browser map SDK):** Follow the provider's official rules to restrict the public map token strictly to your own domain/HTTP referrer so strangers cannot reuse it on other websites.

---

## 15. Final API Integration Checklist

Complete this quick verification before moving to final submission:

### Documentation & Scope
- [ ] Official documentation consulted for exact Base URL, endpoint path, method, headers, and limits.
- [ ] Only essential endpoints for the MVP were integrated.

### Security & Secrets
- [ ] All secret API keys and database credentials live only in `.env` (local) and hosting Environment Variables (production)—never in code or frontend `VITE_*` / `NEXT_PUBLIC_*` vars.
- [ ] `git check-ignore -v .env` confirms `.env` is ignored and `git status` shows zero secret files tracked.
- [ ] `.env.example` lists variable names and placeholders only.
- [ ] Browser DevTools (`F12` -> Network & Sources) confirms zero secret keys appear in client requests.

### Implementation, Error Handling & Testing
- [ ] Endpoint tested in Windows PowerShell (`Invoke-RestMethod` / `Invoke-WebRequest`) or verified before UI wiring.
- [ ] CORS configured safely for known origins (no wildcard `*` on sensitive/authenticated routes).
- [ ] Explicit timeouts, loading states, and user-friendly error messages implemented (no infinite retry loops).
- [ ] Happy path, invalid input, missing key, and timeout/failure cases tested.

### Deployment & Fallback
- [ ] Production environment variables and deployed frontend API URL updated and tested on the live Public URL.
- [ ] Any mock or fallback data is clearly and honestly labeled in the UI (never disguised as live API output).
