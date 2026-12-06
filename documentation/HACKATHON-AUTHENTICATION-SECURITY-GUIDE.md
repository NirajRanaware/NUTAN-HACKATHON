# Hackathon Authentication and Security Guide

Welcome! This beginner-friendly guide explains **authentication, authorization, secret management, and practical web security** for a **5-hour hackathon** on **Windows 11**.

Because the actual hackathon problem statement is not yet known, **do not assume your app needs login, user accounts, or complex roles**. Security requirements depend on what your application actually stores and does. This guide helps you decide *whether* you need authentication, choose the simplest safe option if you do, and protect every app from common beginner security mistakes.

> **Golden Rule of Hackathon Security:**
> **Keep secrets on the server, enforce permissions on the server (never only in the frontend), validate every input, and use a managed auth provider instead of building custom login from scratch whenever possible.**

---

## Table of Contents

1. [Security Fundamentals](#1-security-fundamentals)
2. [When Authentication Is Necessary](#2-when-authentication-is-necessary)
3. [Authentication Methods](#3-authentication-methods)
4. [Login and Registration Workflow](#4-login-and-registration-workflow)
5. [Password and Credential Security](#5-password-and-credential-security)
6. [Session, Cookie and JWT Security](#6-session-cookie-and-jwt-security)
7. [Authorization and Role-Based Access Control](#7-authorization-and-role-based-access-control)
8. [Security by Application Stack](#8-security-by-application-stack)
9. [API and Secret Security](#9-api-and-secret-security)
10. [Common Web Application Vulnerabilities](#10-common-web-application-vulnerabilities)
11. [Input Validation and Data Protection](#11-input-validation-and-data-protection)
12. [CORS, HTTPS and Deployment Security](#12-cors-https-and-deployment-security)
13. [Security Testing Checklist](#13-security-testing-checklist)
14. [Common Security Mistakes and Fixes](#14-common-security-mistakes-and-fixes)
15. [Five-Hour Hackathon Security Strategy](#15-five-hour-hackathon-security-strategy)
16. [Hypothetical Security Examples](#16-hypothetical-security-examples)
17. [Final Authentication and Security Checklist](#17-final-authentication-and-security-checklist)

---

## 1. Security Fundamentals

### What Is Application Security?
**Application security** means building your software so that unauthorized people cannot steal secrets, read private user data, break your database, or pretend to be someone else.

### Authentication vs. Authorization
Beginners often mix up these two terms, yet they do completely different jobs:

| Concept | Question It Answers | Plain-English Example | HTTP Error When It Fails |
| --- | --- | --- | --- |
| **Authentication (AuthN)** | *"Who are you?"* | Showing your ID card at a building entrance (logging in). | **`401 Unauthorized`** (not logged in / bad credentials) |
| **Authorization (AuthZ)** | *"What are you allowed to do?"* | Your ID badge opens the study room, but **not** the finance office (role or ownership check). | **`403 Forbidden`** (logged in, but not allowed) |

### Confidentiality, Integrity, and Availability (The CIA Triad)
- **Confidentiality:** Private data (passwords, API keys, personal records) stays visible only to authorized people.
- **Integrity:** Data cannot be silently tampered with or deleted by unauthorized users.
- **Availability:** Your live app stays online and responsive for legitimate users and judges (no easy crashes or infinite loops).

### Why Consider Security from the Start?
Adding security in the last 10 minutes almost always fails. If you wait until Hour 4 to think about API keys, CORS, or ownership checks, you may discover your frontend exposes secrets or your database lets any visitor delete everyone's records. Good security habits take **minutes** when planned upfront.

---

## 2. When Authentication Is Necessary

**Do not add login screens automatically.** Ask what the problem statement actually requires:

| Scenario | Authentication Needed? | Practical Recommendation |
| --- | --- | --- |
| **Public tools, calculators, static info, open dashboards** | **No** | Skip login completely so visitors and judges reach the value immediately. |
| **Simple demo / single-device prototype** | **Usually No** | Use browser `localStorage` or a frictionless instant session instead of building accounts. |
| **Multi-user app with shared public items** | **Often Optional** | Consider lightweight nicknames or a 1-click **"Demo User"** button if accounts aren't required. |
| **Personal user data (notes, medical/financial info, private history)** | **Yes** | Use managed auth (such as **Supabase Auth**) + strict per-user server/database checks. |
| **Admin-only actions (approve/delete others' posts, manage settings)** | **Yes** | Require server-verified admin authentication + role checks. |

### Risks of Adding Unnecessary Login
- Wastes **45–90 minutes** of your 5-hour build window on registration forms, cookies, and bug fixes.
- Blocks judges behind a mandatory sign-up form (many judges move on if login fails or takes too long!).
- Increases the risk of weak custom password or session bugs.

---

## 3. Authentication Methods

| Method | How It Works | Complexity | Key Security Considerations | Suitable Use Cases |
| --- | --- | --- | --- | --- |
| **Username / Email + Password** | User submits credentials; server verifies against stored password hash. | Moderate (high if built manually) | Must hash passwords properly (Argon2id/bcrypt), enforce HTTPS, and rate-limit guesses. | Standard user accounts when managed auth isn't used. |
| **Email-Based Auth (Magic Link / OTP)** | User enters email; receives a one-time login link or code. | Low (with managed service) | Avoids password leaks, but requires a working email provider and short code expiry. | Managed auth apps (e.g., Supabase Auth) when email delivery works reliably. |
| **Session-Based Auth (Cookies)** | Server creates a random session ID stored on the server/DB and sends it in an `HttpOnly` cookie. | Low–Moderate | Very easy to revoke on logout; protect cookie with `HttpOnly`, `Secure`, `SameSite`, and CSRF checks. | Traditional server-rendered apps, Flask, Express, Next.js. |
| **Token-Based Auth / JWT** | Server signs a **JWT (JSON Web Token)** containing user ID & expiry; client sends it in `Authorization: Bearer ...` header (or cookie). | Moderate | **JWT is NOT automatically more secure than sessions!** Hard to revoke before expiry; dangerous if stored in `localStorage` on XSS-prone pages. | Stateless APIs calling across separate frontend/backend domains when short-lived. |
| **OAuth / Third-Party Sign-In** | User signs in via Google/GitHub and your app receives a verified identity token. | Low (managed) / High (manual) | Avoid hand-rolling OAuth in 5 hours; use a managed wrapper if you want social login. | Apps wanting "Sign in with Google/GitHub" via Supabase Auth. |
| **Managed Auth (e.g., Supabase Auth)** | Cloud service handles sign-up, hashing, tokens, password resets, and OAuth out of the box. | **Lowest (Fastest)** | Keep `service_role` key strictly on the server; pair with database Row Level Security (RLS). | **Recommended default** whenever a 5-hour hackathon app genuinely needs login. |

---

## 4. Login and Registration Workflow

Here is the complete lifecycle of secure authentication from sign-up to logout:

```text
[1. Registration]
   User submits email + password (over HTTPS)
        |
        v
[2. Input Validation & Hashing]
   Server validates format -> Hashes password with Argon2id / bcrypt -> Saves user (never plaintext!)
        |
        v
[3. Login & Verification]
   User submits email + password -> Server compares password against stored hash
        |
        +--> Mismatch -> Return generic 401 ("Invalid email or password")
        |
        v Match
[4. Session / Token Creation]
   Server creates session ID (HttpOnly cookie) OR short-lived signed token
        |
        v
[5. Protected Requests]
   Client sends cookie or Bearer token -> Server verifies identity + checks permissions (AuthZ)
        |
        v
[6. Logout]
   Server invalidates session (if stateful) + Client/Server clears cookie or token
```

### Password Reset Considerations
- Never email a user's old password back to them (you shouldn't even be able to read it!).
- Generate a random, **single-use, short-lived reset token** (or let Supabase Auth handle resets).
- Show a generic confirmation message (*"If an account exists for that email, reset instructions were sent"*) so attackers cannot probe which emails are registered.

---

## 5. Password and Credential Security

If you ever handle passwords yourself (rather than using Supabase Auth), follow these non-negotiable rules:

- **Hashing vs. Encryption:**
  - **Encryption** is *two-way* (you can decrypt it back with a key).
  - **Hashing** is *one-way* (scrambled irreversibly—you verify a login by hashing the new attempt and comparing hashes). **Passwords must always be hashed, never encrypted or stored in plaintext.**
- **Use Purpose-Built Slow Password Hashers:**
  - Recommended algorithms: **Argon2id** (modern top choice), **bcrypt**, or **scrypt**.
  - They automatically add a unique random **salt** (so identical passwords look completely different in the DB) and intentionally take milliseconds to compute, slowing down attackers.
- **Why Plain `SHA-256` (or `MD5` / `SHA-1`) Is Unsuitable for Passwords:**
  - `SHA-256` is built for speed (file checksums), not passwords. Modern graphics cards can test **billions** of `SHA-256` password guesses per second!
- **Never Log Secrets:**
  - Never `print()` or `console.log()` raw passwords, password hashes, session IDs, JWTs, or request `Authorization` headers in terminal logs or error trackers.

---

## 6. Session, Cookie and JWT Security

### Secure Session Storage & Cookies
- **Session Storage:** In local dev, in-memory sessions disappear whenever the server restarts. In production, store sessions in your database or signed/managed store.
- **Essential Cookie Flags:**
  - **`HttpOnly`:** Prevents browser JavaScript (`document.cookie`) from reading the cookie—critical protection if an XSS bug ever happens.
  - **`Secure`:** Ensures the browser sends the cookie **only over HTTPS** (never unencrypted HTTP in production).
  - **`SameSite=Lax` (or `Strict`):** Stops most cross-site request forgery (**CSRF**) attacks by controlling when cookies are sent from external sites.

### JWT & Token Security Rules
- **Short Expiration (`exp`):** Keep access tokens short-lived so a stolen token cannot be abused forever.
- **Refresh Token Care:** If using refresh tokens, store them securely (such as `HttpOnly` cookies or server-side) and rotate/revoke them on logout.
- **Logout & Invalidation:** Simply deleting a JWT from React state does **not** invalidate it if someone copied the string. Stateful sessions can be deleted immediately on the server during logout; with pure JWTs, keep lifetimes short or maintain a server-side revocation check for sensitive actions.
- **Common JWT Misconceptions:**
  1. *"JWT payloads are secret."* **False!** Standard JWTs are only Base64-encoded, not encrypted—anyone can decode and read the payload. Never put secrets inside a JWT payload!
  2. *"localStorage is completely safe for JWTs."* **False!** Any XSS script on your page can read `localStorage`. `HttpOnly` cookies (with CSRF protection) are safer against script theft.

---

## 7. Authorization and Role-Based Access Control

**Role-Based Access Control (RBAC)** assigns roles (like `user` or `admin`) and checks permissions before allowing actions.

### Hypothetical Permissions Table (Illustrative Only)

| Action / Endpoint | Guest (Not Logged In) | Normal User (`user`) | Admin (`admin`) |
| --- | --- | --- | --- |
| View public home page | Allowed | Allowed | Allowed |
| Create own record (`POST /api/items`) | Denied (`401`) | Allowed | Allowed |
| Edit own record (`PATCH /api/items/:id`) | Denied (`401`) | Allowed (only if `owner_id == user.id`) | Allowed |
| Edit someone else's record | Denied (`401`) | **Denied (`403`)** | Allowed (if policy permits) |
| Delete any user / view admin stats | Denied (`401`) | **Denied (`403`)** | Allowed |

### Two Critical Rules Beginners Miss
1. **Hiding a Button in React/HTML Does NOT Secure Anything:**
   If you hide the "Delete All" button for normal users in React, an attacker can still open Windows PowerShell and send `DELETE /api/items/5` directly to your backend! **Every authorization check must run on the server.**
2. **Object-Level Access Control (Ownership Checks):**
   Checking *"Is the user logged in?"* is not enough. Your backend query must also check *"Does this item belong to the logged-in user?"* (e.g., `WHERE id = $1 AND user_id = $2`).

---

## 8. Security by Application Stack

*(All short snippets below are illustrative patterns—do not assume they are tested or drop-in production code without adapting to your project.)*

- **React Frontend:**
  - Route guards (`if (!user) return <Navigate to="/login" />`) are for **user experience only**, never real security.
  - Never put private API keys or admin secrets in `VITE_*` variables.
- **Node.js + Express:**
  - Attach an auth middleware (`requireAuth`) before protected routes that verifies the session/token and sets `req.user`.
  - Check roles (`if (req.user.role !== "admin") return res.status(403).json(...)`) and record ownership in database queries.
- **Python Flask:**
  - Set `app.config["SECRET_KEY"] = os.environ["FLASK_SECRET_KEY"]` from `.env`, enable `SESSION_COOKIE_HTTPONLY = True` and `SESSION_COOKIE_SECURE = True` in production, and enforce auth/role checks inside route decorators.
- **Python FastAPI:**
  - Use dependency injection (`current_user = Depends(get_current_user)`) on protected routes so FastAPI automatically rejects unauthenticated callers with `401` before route logic runs.
  ```python
  # Illustrative FastAPI authorization pattern
  @app.delete("/api/items/{item_id}")
  def delete_item(item_id: int, current_user: dict = Depends(get_current_user)):
      # Verify ownership in DB: WHERE id = %s AND owner_id = %s
      ...
  ```
- **Next.js:**
  - **Important:** Do not rely only on UI checks or client components! Re-verify the user's session and permissions **inside every `app/api/.../route.ts` Route Handler and every Server Action**.
- **Supabase Auth:**
  - Enable **Row Level Security (RLS)** on every PostgreSQL table in Supabase so database policies enforce `auth.uid() = user_id` even when queried via the public `anon` key.
  - Keep `SUPABASE_SERVICE_ROLE_KEY` strictly on a trusted backend server (it bypasses RLS!).

---

## 9. API and Secret Security

- **Environment Variables:** Store all credentials (`DATABASE_URL`, `JWT_SECRET`, `AI_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`) in environment variables—never hardcoded in `.js`, `.ts`, or `.py` files.
- **`.env`, `.env.example`, and `.gitignore`:**
  - Keep real secrets in `.env` (never committed).
  - Keep variable names and safe placeholders in `.env.example` (committed).
  - Ensure `.gitignore` ignores `.env`, `.env.local`, `.env.*.local`, and service account JSON files.
- **Server-Only vs. Public Variables:** Any variable prefixed with `VITE_` or `NEXT_PUBLIC_` is embedded into browser JavaScript—use those **only** for non-secret values (like your public backend URL).
- **API Key Restrictions & Rotation:** Restrict external keys where supported (domain/referrer or minimal scopes). If a key is ever committed to Git or shown on screen, **revoke it immediately** in the provider dashboard and generate a new one—merely deleting it in a later Git commit leaves it visible in commit history!
- **Windows PowerShell Verification Commands:**
  ```powershell
  git check-ignore -v .env
  git status
  Select-String -Path src\*, backend\* -Pattern "SECRET|API_KEY|PASSWORD|SERVICE_ROLE" -Recurse -ErrorAction SilentlyContinue
  ```

---

## 10. Common Web Application Vulnerabilities

| Vulnerability | What It Means in Plain English | Basic Prevention Strategy |
| --- | --- | --- |
| **SQL Injection (SQLi)** | Attacker types SQL commands into an input box to read or destroy your database. | Always use **parameterized queries** (`$1`, `%s`, `?`) or an ORM—never string-concatenate user input into SQL. |
| **Cross-Site Scripting (XSS)** | Attacker injects malicious JavaScript (e.g., via a comment field) that runs inside other users' browsers. | Rely on React/template auto-escaping; avoid `innerHTML` / `dangerouslySetInnerHTML` with untrusted text; use `HttpOnly` cookies. |
| **Cross-Site Request Forgery (CSRF)** | A malicious website tricks a logged-in user's browser into silently submitting a request to your site. | Use `SameSite=Lax`/`Strict` cookies, anti-CSRF tokens on cookie-based state-changing forms, and safe CORS rules. |
| **Broken Access Control** | A normal user accesses admin routes or actions meant for privileged roles. | Enforce role checks (`admin` vs `user`) on the server for **every** protected API route. |
| **Insecure Direct Object References (IDOR)** | User changes `/api/invoices/10` to `/api/invoices/11` and views someone else's private record. | Always check record ownership on the server (`WHERE id = $1 AND user_id = $2`). |
| **Weak Authentication** | Plaintext passwords, tiny predictable secrets, or unlimited brute-force login attempts. | Use managed auth or Argon2id/bcrypt, strong random secrets, and basic rate limiting on `/login`. |
| **Sensitive Data Exposure** | Returning `password_hash`, internal stack traces, or `.env` keys in API JSON or Git repos. | Explicitly select only safe fields (`id, name, email`) in queries; keep `.env` ignored; turn off debug traces. |
| **Insecure File Uploads** | Allowing users to upload huge files, executable scripts, or `../../` path-traversal filenames. | Validate file extension & MIME type via allowlist, cap max size, generate random UUID filenames, and store in safe object storage (e.g., Supabase Storage). |

---

## 11. Input Validation and Data Protection

- **Client-Side vs. Server-Side Validation:**
  - **Client-side** (`required`, `type="email"`, React form checks) improves **usability** by giving fast feedback.
  - **Server-side** (Pydantic in FastAPI, Zod/Joi in Express, manual checks in Flask) is the **real security boundary**, because anyone can bypass the browser using PowerShell.
- **Allowlist Validation:** Define explicitly what *is* allowed (e.g., `status in ("open", "closed")`, allowed file types `[".png", ".jpg", ".pdf"]`, max length `500`) instead of trying to list every possible "bad" character.
- **File Type & Size Limits:** Reject oversized uploads early (`413 Payload Too Large` / `400`) and verify actual file types.
- **Parameterized Queries:** Required on every database query involving user input.
- **Safe Error Messages:** Return clean JSON errors (`{"error": "Invalid request"}`) to users while keeping detailed technical diagnostics safely in server logs (without printing passwords or keys).
- **Data Minimization:** In a 5-hour hackathon, **avoid collecting sensitive personal data** (home addresses, government IDs, phone numbers, dates of birth) unless the problem statement explicitly requires them. Data you don't collect cannot be leaked!

---

## 12. CORS, HTTPS and Deployment Security

- **CORS (Cross-Origin Resource Sharing):** Configure your backend to allow **only** your exact local and deployed frontend origins (e.g., `http://localhost:5173` and `https://your-app.vercel.app`). **Avoid `Access-Control-Allow-Origin: *` (wildcard)** for authenticated or sensitive endpoints.
- **HTTPS:** Encrypts traffic between browser and server so Wi-Fi eavesdroppers cannot steal passwords, cookies, or tokens. Hosting platforms like Vercel, Netlify, and Render provide HTTPS automatically.
- **Production vs. Development Settings:**
  - **Never expose debug mode publicly!** Disable Flask `debug=True`, FastAPI verbose tracebacks to clients, or Express stack-trace responses in production.
  - Set `Secure` cookies in production (HTTPS) while keeping `localhost` development working cleanly.
- **Hosting Platform Secrets:** Add all production secrets through your host's Environment Variables dashboard—never commit them to your repo.

For complete hosting, environment variable, and deployment steps, see [`documentation/DEPLOYMENT-STRATEGY-GUIDE.md`](./DEPLOYMENT-STRATEGY-GUIDE.md).

---

## 13. Security Testing Checklist

Run these practical checks before your final demo (many can be tested quickly from Windows PowerShell or Browser DevTools):

1. **Invalid Login:** Submit a wrong password -> confirm `401` with a generic error (doesn't reveal whether the email exists).
2. **Missing Credentials:** Call a protected endpoint in PowerShell without any token/cookie -> confirm `401` (not `200` or `500`!):
   ```powershell
   Invoke-WebRequest -Uri "http://localhost:8000/api/protected-items" -Method Get
   ```
3. **Expired Sessions / Tokens:** Test with an invalid or expired token -> confirm rejection (`401`).
4. **Unauthorized Role Access:** Log in as a normal user and call an admin endpoint -> confirm `403 Forbidden`.
5. **IDOR (Accessing Another User's Data):** Log in as User A and request User B's record ID -> confirm `403` or `404` (never User B's data!).
6. **Invalid Input:** Send empty fields, overly long text, or disallowed file types -> confirm clean `400` / `422`.
7. **Secret Leakage Check:** Inspect Browser DevTools (`F12` -> **Network** & **Sources**) and run PowerShell `git status` -> confirm zero secrets appear in browser bundles or Git.
8. **Protected Endpoints Audit:** List every `POST`, `PUT`, `PATCH`, `DELETE`, and private `GET` route and confirm each one checks auth/ownership.
9. **Logout Behavior:** Click Logout, then press Browser Back or re-run the protected request -> confirm access is blocked.
10. **Production Configuration:** Verify HTTPS URL, `DEBUG` disabled, non-wildcard CORS, and all env vars configured on the host.

---

## 14. Common Security Mistakes and Fixes

| Mistake | Why It Is Dangerous | Quick Fix |
| --- | --- | --- |
| **Plaintext password storage** | Any DB leak exposes every user's password immediately. | Hash with **Argon2id** or **bcrypt** (or use **Supabase Auth**). |
| **Hardcoded API keys** | Anyone reading GitHub or browser JS steals your key. | Move keys to `.env` (server-side) and hosting Environment Variables; revoke leaked keys. |
| **Frontend-only route protection** | Attackers bypass UI checks in seconds using PowerShell or DevTools. | Enforce auth and role checks on every backend route / Next.js Route Handler. |
| **Missing server authorization (IDOR)** | Any logged-in user can view/delete another user's records by changing an ID. | Check `owner_id == current_user.id` on the server (or Supabase RLS). |
| **Overly permissive CORS (`*`)** | Weakens origin isolation on sensitive or credentialed endpoints. | Restrict `allow_origins` to exact known frontend URLs. |
| **Debug mode in production** | Exposes internal file paths, library versions, or interactive debuggers. | Turn off `DEBUG` / stack traces in production builds. |
| **Missing CSRF protection on cookies** | External malicious sites can trigger unwanted actions from a logged-in browser. | Use `SameSite=Lax`/`Strict` cookies and CSRF tokens for cookie-based forms. |
| **Long-lived tokens** | Stolen tokens stay valid for days or weeks. | Use short token lifetimes and proper logout invalidation. |
| **Unsafe file uploads** | Attackers can upload huge files, scripts, or overwrite server files. | Allowlist types/sizes, rename files with random UUIDs, and use managed object storage. |
| **Exposed error traces** | Raw SQL/code errors help attackers map your database and code structure. | Return generic user-safe messages and log technical details safely on the server. |

---

## 15. Five-Hour Hackathon Security Strategy

1. **Minute 0–15 — Decide If Auth Is Needed:** Skip login if the problem doesn't need personal accounts or roles.
2. **Pick the Simplest Secure Option:** If login *is* needed, prefer **Supabase Auth** (or built-in framework session cookies) over writing custom JWT/password-reset systems from scratch.
3. **Avoid Custom Crypto or Homegrown Security:** Never invent your own hashing, token format, or encryption.
4. **Protect Minimum Required Endpoints:** Lock down every private read/write route on the server from the moment you create it.
5. **Keep Secrets Out of Git & Frontend from Minute 1:** Set up `.gitignore` and `.env.example` before coding.
6. **Reserve 15 Minutes Before Code Freeze (`~3:45`) for Security Testing:** Test `401`, `403`, IDOR, invalid input, and DevTools/Git secret scans.
7. **Verify Production Config After Deploy (`~4:30`):** Confirm HTTPS, non-wildcard CORS, debug off, and RLS/env vars active on the live Public URL.

---

## 16. Hypothetical Security Examples

> **Hypothetical Notice:** All four examples below are **illustrative scenarios only**—they are **not** predictions of your event-day problem statement.

### Hypothetical Example 1: Public Information Website
- **Scenario:** A local community resource finder where anyone searches public clinics/shelters and views hours on a map.
- **Appropriate Security:** **No login required.** Protect any optional third-party API key on the server (or apply strict HTTP referrer restrictions to a public map tile key), validate search inputs, and serve over HTTPS.

### Hypothetical Example 2: Student Management Application
- **Scenario:** Teachers log in to view student rosters and record grades/attendance; students log in to see only their *own* attendance.
- **Appropriate Security:** **Managed Auth (Supabase Auth) + RBAC + Object-Level Access Control.** Verify `role == 'teacher'` on roster/grading endpoints, and enforce `student_id == current_user.id` so a student cannot inspect another student's grades.

### Hypothetical Example 3: Admin Dashboard
- **Scenario:** A public submission form collects community reports, and only event organizers can log in to approve, edit, or delete reports.
- **Appropriate Security:** **Public `POST` (with strict input validation & size caps) + Authenticated Admin Routes.** Every `PATCH`/`DELETE` or admin stats endpoint must enforce server-side admin verification—hiding the admin link in React is not enough.

### Hypothetical Example 4: Multi-User Application with Private Records
- **Scenario:** Users upload personal study notes or expense receipts and summarize them privately.
- **Appropriate Security:** **Authentication + Strict Ownership Isolation + Safe Uploads + Server-Side AI Proxy.** Enforce per-user ownership (`user_id`) on every note/file, store uploaded files with allowlisted types/sizes in private object storage, keep AI API keys strictly on the backend, and use HTTPS + `HttpOnly` cookies or short-lived tokens.

---

## 17. Final Authentication and Security Checklist

Complete this sign-off before submitting your project:

### Scope & Authentication
- [ ] Authentication is included **only** if the application genuinely requires accounts or restricted access (no unnecessary login walls blocking judges).
- [ ] If auth is used, a reliable method (such as Supabase Auth or secure server sessions) is properly configured.

### Authorization & Access Control
- [ ] Every protected backend route (and Next.js Route Handler/Server Action) verifies identity on the server.
- [ ] Role checks (`403`) and record ownership checks (preventing IDOR) are enforced on the server—not just hidden in frontend UI.

### Passwords & Sessions
- [ ] Zero plaintext or fast-hashed (`SHA-256`/`MD5`) passwords anywhere—only Argon2id/bcrypt/scrypt or managed auth.
- [ ] Production cookies use `HttpOnly`, `Secure`, and `SameSite`; tokens expire cleanly and logout invalidates access.

### API, Secrets & Validation
- [ ] `.env` is ignored by `.gitignore` (`git check-ignore -v .env`) and zero secrets appear in Git or browser `VITE_*` / `NEXT_PUBLIC_*` bundles.
- [ ] All database queries use parameterized placeholders (`$1`, `%s`, `?`).
- [ ] Server-side allowlist validation, file size/type checks, and generic safe error messages are in place.

### Deployment & Security Testing
- [ ] HTTPS active, `DEBUG` disabled, and CORS restricted to exact known origins (no wildcard `*` on sensitive routes).
- [ ] Tested invalid login (`401`), unauthorized role (`403`), cross-user IDOR attempt, logout, and DevTools Network tab for secret leaks.
