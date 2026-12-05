<!--
  REUSABLE HACKATHON API DOCUMENTATION TEMPLATE
  Rules before publishing:
  1. Replace every [PLACEHOLDER] with verified endpoints, fields, and behavior from your actual codebase.
  2. All JSON examples and endpoints below (GET, POST, PUT/PATCH, DELETE) are ILLUSTRATIVE EXAMPLES to adapt—never leave unimplemented sample endpoints in your final docs.
  3. NEVER include real API keys, passwords, database strings, or personal tokens.
-->

# [PROJECT_NAME] — API Documentation

> **Overview:** [API_OVERVIEW — Explain in 2–3 beginner-friendly sentences what this API does, what kind of data it handles, and which frontend/client consumes it.]

- **API Version:** `[v1 or "MVP"]`
- **Data Format:** `application/json` (UTF-8)
- **Last Verified Against Codebase:** `[YYYY-MM-DD]`

---

## Table of Contents

1. [Base URLs & Environments](#1-base-urls--environments)
2. [Authentication Method (If Applicable)](#2-authentication-method-if-applicable)
3. [Common Request & Response Headers](#3-common-request--response-headers)
4. [Standard Response Format](#4-standard-response-format)
5. [Error Response Format & HTTP Status Codes](#5-error-response-format--http-status-codes)
6. [Endpoint Documentation (Illustrative Examples to Adapt)](#6-endpoint-documentation-illustrative-examples-to-adapt)
7. [Database Operations Per Endpoint](#7-database-operations-per-endpoint)
8. [Rate Limits & External API Dependencies](#8-rate-limits--external-api-dependencies)
9. [Testing Examples (PowerShell & curl)](#9-testing-examples-powershell--curl)
10. [Known API Limitations](#10-known-api-limitations)

---

## 1. Base URLs & Environments

| Environment | Base URL | Notes |
| --- | --- | --- |
| **Local Development** | `http://localhost:[BACKEND_PORT]` *(e.g., `8000` or `3000`)* | `[Runs locally during development and fallback demo]` |
| **Staging (Optional)** | `[STAGING_API_URL or "Not used for hackathon"]` | `[Pre-demo testing environment]` |
| **Production (Live)** | `[PRODUCTION_API_URL or "Local demo only"]` | `[Hosted on Render / Vercel / Railway]` |

---

## 2. Authentication Method (If Applicable)

> Remove or simplify this section if your hackathon MVP does not require authentication.

- **Auth Required?** `[Yes — Bearer JWT / Session Cookie | No — Single public demo workspace]`
- **Header / Cookie Name:** `[e.g., Authorization: Bearer <SESSION_TOKEN> or "None"]`
- **How Clients Obtain Access:** `[e.g., POST /api/auth/login returns a short-lived token — never hardcode real credentials here]`

---

## 3. Common Request & Response Headers

### Request Headers
| Header | Required? | Value / Purpose |
| --- | --- | --- |
| `Content-Type` | Required for `POST` / `PUT` / `PATCH` | `application/json` |
| `Accept` | Optional | `application/json` |
| `Authorization` | Only if auth is enabled | `Bearer [PLACEHOLDER_TOKEN]` *(never put real tokens in docs)* |

### Response Headers
| Header | Example Value | Purpose |
| --- | --- | --- |
| `Content-Type` | `application/json; charset=utf-8` | Confirms JSON payload |
| `Access-Control-Allow-Origin` | `[FRONTEND_ORIGIN]` | Enables browser requests from the approved frontend URL |

---

## 4. Standard Response Format

> Adapt this shape to match your actual backend framework (e.g., FastAPI, Express, Next.js). The JSON below is **illustrative**.

```json
{
  "success": true,
  "data": {
    "message": "Illustrative payload — replace with your actual response fields"
  },
  "meta": {
    "mode": "live"
  }
}
```

---

## 5. Error Response Format & HTTP Status Codes

### Standard Error Shape *(Illustrative)*
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Plain-language explanation of what went wrong and how to fix it.",
    "details": [
      {
        "field": "title",
        "issue": "Title is required"
      }
    ]
  }
}
```

### Common HTTP Status Codes
| Status Code | Meaning (Beginner-Friendly) | When This API Returns It |
| --- | --- | --- |
| `200 OK` | Request succeeded | Successful `GET`, `PUT`, `PATCH`, or `DELETE` |
| `201 Created` | New record created | Successful `POST` creating a new item |
| `400 Bad Request` / `422` | Input validation failed | Missing required fields or invalid input format |
| `401 Unauthorized` | Authentication missing/invalid | Protected endpoint called without valid session/token |
| `404 Not Found` | Resource does not exist | Requested ID was not found in the database |
| `429 Too Many Requests` | Rate limit reached | External AI/API or backend throttle triggered |
| `500 Internal Server Error` | Unexpected server failure | Unhandled backend/database exception (safe message only, no stack trace) |

---

## 6. Endpoint Documentation (Illustrative Examples to Adapt)

> **IMPORTANT:** The four endpoints below (`GET`, `POST`, `PUT`/`PATCH`, `DELETE`) are **illustrative templates to adapt** to your actual project—not existing endpoints. Replace every path, parameter, and JSON example with your verified routes, and remove unused methods.

---

### Endpoint A (Example `GET`): List or Fetch `[RESOURCE_PLURAL]`
- **Purpose:** `[e.g., Retrieve all saved items or filter by status]` *(Illustrative example — adapt to your route)*
- **Method:** `GET`
- **Path:** `/api/[resources]`
- **Authentication:** `[None / Bearer Token Required]`
- **Path Parameters:** `None` (or for single-item fetch `/api/[resources]/{id}`: `id` — string/UUID/integer identifier)
- **Query Parameters:**
  - `status` *(optional, string)*: `[e.g., "pending" | "completed"]`
  - `limit` *(optional, integer, default `20`)*: `[Maximum items returned]`
- **Request Headers:** `Accept: application/json`
- **Request Body:** `None` (`GET` requests do not send a JSON body)
- **Successful Response (`200 OK` — Illustrative JSON):**
  ```json
  {
    "success": true,
    "items": [
      {
        "id": "example-item-001",
        "title": "Illustrative sample item",
        "status": "active",
        "createdAt": "2026-12-05T12:00:00Z"
      }
    ]
  }
  ```
- **Possible Error Responses:**
  - `400 Bad Request`: Invalid query parameter (e.g., negative `limit`).
  - `500 Internal Server Error`: Database read error.

---

### Endpoint B (Example `POST`): Create or Process `[RESOURCE_SINGULAR]`
- **Purpose:** `[e.g., Validate input, run core logic/AI analysis, and save a new record]` *(Illustrative example — adapt to your route)*
- **Method:** `POST`
- **Path:** `/api/[resources]`
- **Authentication:** `[None / Bearer Token Required]`
- **Path Parameters:** `None`
- **Query Parameters:** `None`
- **Request Headers:**
  - `Content-Type: application/json`
- **Request Body (Illustrative JSON):**
  ```json
  {
    "title": "Illustrative input title",
    "description": "Illustrative details submitted from the UI form",
    "priority": "high"
  }
  ```
- **Successful Response (`201 Created` — Illustrative JSON):**
  ```json
  {
    "success": true,
    "data": {
      "id": "example-item-002",
      "title": "Illustrative input title",
      "status": "created",
      "mode": "live"
    }
  }
  ```
- **Possible Error Responses:**
  - `400 Bad Request` / `422 Unprocessable Entity`: Missing or invalid fields (`title` empty, payload too large).
  - `401 Unauthorized`: Missing/invalid auth token (if auth enabled).
  - `502 Bad Gateway` / Safe Fallback: External API failed (returns documented fallback or safe error).

---

### Endpoint C (Example `PUT` / `PATCH`): Update `[RESOURCE_SINGULAR]`
- **Purpose:** `[e.g., Partially update status/fields of an existing record (use PATCH for partial updates or PUT for full replacement)]` *(Illustrative example — adapt to your route)*
- **Method:** `[PATCH or PUT]`
- **Path:** `/api/[resources]/{id}`
- **Authentication:** `[None / Bearer Token Required]`
- **Path Parameters:**
  - `id` *(required, string/integer)*: `[Unique ID of the record to update]`
- **Query Parameters:** `None`
- **Request Headers:**
  - `Content-Type: application/json`
- **Request Body (Illustrative JSON):**
  ```json
  {
    "status": "completed",
    "notes": "Illustrative updated note"
  }
  ```
- **Successful Response (`200 OK` — Illustrative JSON):**
  ```json
  {
    "success": true,
    "data": {
      "id": "example-item-002",
      "status": "completed",
      "notes": "Illustrative updated note",
      "updatedAt": "2026-12-05T12:30:00Z"
    }
  }
  ```
- **Possible Error Responses:**
  - `400 Bad Request`: Invalid status value or empty update payload.
  - `404 Not Found`: No record exists with `{id}`.

---

### Endpoint D (Example `DELETE`): Delete `[RESOURCE_SINGULAR]`
- **Purpose:** `[e.g., Remove a record by ID]` *(Illustrative example — adapt to your route)*
- **Method:** `DELETE`
- **Path:** `/api/[resources]/{id}`
- **Authentication:** `[None / Bearer Token Required]`
- **Path Parameters:**
  - `id` *(required, string/integer)*: `[Unique ID of the record to delete]`
- **Query Parameters:** `None`
- **Request Headers:** `Accept: application/json`
- **Request Body:** `None`
- **Successful Response (`200 OK` — Illustrative JSON):**
  ```json
  {
    "success": true,
    "deletedId": "example-item-002"
  }
  ```
- **Possible Error Responses:**
  - `401 Unauthorized` / `403 Forbidden`: Caller lacks permission (if auth enabled).
  - `404 Not Found`: Record `{id}` does not exist.

---

## 7. Database Operations Per Endpoint

> Document how each real endpoint reads or writes your database (remove or adjust rows to match your schema).

| Endpoint | Table / Collection | Operation Type | Key Behavior / Constraints |
| --- | --- | --- | --- |
| `GET /api/[resources]` | `[table_name]` | `SELECT` (Read) | `[Ordered by created_at DESC; optional status filter]` |
| `POST /api/[resources]` | `[table_name]` | `INSERT` (Create) | `[Generates ID/timestamp; validates required foreign keys]` |
| `PATCH /api/[resources]/{id}` | `[table_name]` | `UPDATE` | `[Updates allowed fields only; returns 404 if missing]` |
| `DELETE /api/[resources]/{id}` | `[table_name]` | `DELETE` | `[Deletes record or cascades related child rows]` |

---

## 8. Rate Limits & External API Dependencies

- **Backend Rate Limiting / Bounds:** `[e.g., Max request size 1 MB; max 20 AI requests/min per IP, or "None configured in MVP"]`
- **External API Dependencies:**
  - **[EXTERNAL_SERVICE_NAME — e.g., Gemini API / Supabase / None]:** `[What endpoint calls it, timeout setting (e.g., 15s), and rate-limit notes]`
  - **Safe Demo / Fallback Mode:** `[Explain what the API returns if the external API key is absent or rate-limited—labeled transparently with e.g. "mode": "demo"]`

---

## 9. Testing Examples (`curl` & PowerShell)

> Replace placeholders and illustrative paths with your actual running server URL and endpoints. **Never commit real tokens in test commands.**

### Windows PowerShell (`Invoke-RestMethod`)

```powershell
# 1. GET example (Illustrative)
Invoke-RestMethod -Method Get -Uri "http://localhost:[BACKEND_PORT]/api/[resources]"

# 2. POST example (Illustrative)
$body = @{
    title = "Illustrative input title"
    description = "Testing POST endpoint"
} | ConvertTo-Json

Invoke-RestMethod -Method Post `
    -Uri "http://localhost:[BACKEND_PORT]/api/[resources]" `
    -ContentType "application/json" `
    -Body $body

# 3. PATCH example (Illustrative)
$patchBody = @{ status = "completed" } | ConvertTo-Json
Invoke-RestMethod -Method Patch `
    -Uri "http://localhost:[BACKEND_PORT]/api/[resources]/example-item-001" `
    -ContentType "application/json" `
    -Body $patchBody

# 4. DELETE example (Illustrative)
Invoke-RestMethod -Method Delete `
    -Uri "http://localhost:[BACKEND_PORT]/api/[resources]/example-item-001"
```

### `curl` (macOS / Linux / Git Bash)

```bash
# 1. GET example (Illustrative)
curl -s "http://localhost:[BACKEND_PORT]/api/[resources]"

# 2. POST example (Illustrative)
curl -s -X POST "http://localhost:[BACKEND_PORT]/api/[resources]" \
  -H "Content-Type: application/json" \
  -d '{"title":"Illustrative input title","description":"Testing POST endpoint"}'

# 3. PATCH example (Illustrative)
curl -s -X PATCH "http://localhost:[BACKEND_PORT]/api/[resources]/example-item-001" \
  -H "Content-Type: application/json" \
  -d '{"status":"completed"}'

# 4. DELETE example (Illustrative)
curl -s -X DELETE "http://localhost:[BACKEND_PORT]/api/[resources]/example-item-001"
```

---

## 10. Known API Limitations

- [LIMITATION_1 — e.g., Pagination defaults to 20 items; cursor pagination is not yet implemented.]
- [LIMITATION_2 — e.g., File uploads or bulk batch endpoints are excluded from the 5-hour MVP.]
- [LIMITATION_3 — e.g., Free-tier hosted backend may take ~30s on cold start after inactivity.]
