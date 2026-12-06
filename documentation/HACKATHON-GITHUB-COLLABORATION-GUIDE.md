# Hackathon GitHub Collaboration, Version Control, and Submission Workflow Guide

Welcome! This beginner-friendly guide shows you how to use **Git** and **GitHub** safely inside your `C:\NUTAN-HACKATHON` workspace using **Windows PowerShell 5.1** during a **5-hour hackathon**.

Whether you are competing **solo** or in a **team**, this guide explains every concept in plain English, warns you before any risky command, and gives you a step-by-step submission verification routine so you never lose code or scramble at the final deadline.

> **Golden Rule of Hackathon Git:**
> **Commit small working milestones early, verify `.gitignore` before every push, never commit `.env` or API keys, and never wait until the final 10 minutes to push to GitHub.**

---

## Table of Contents

1. [Git and GitHub Fundamentals](#1-git-and-github-fundamentals)
2. [Initial Project Repository Setup](#2-initial-project-repository-setup)
3. [Essential Git Commands](#3-essential-git-commands)
4. [Recommended Hackathon Git Workflow](#4-recommended-hackathon-git-workflow)
5. [Working with Branches](#5-working-with-branches)
6. [Working in a Team](#6-working-in-a-team)
7. [Merge Conflicts and Recovery](#7-merge-conflicts-and-recovery)
8. [GitHub CLI](#8-github-cli)
9. [`.gitignore` and Repository Hygiene](#9-gitignore-and-repository-hygiene)
10. [Professional GitHub Repository](#10-professional-github-repository)
11. [Hackathon Submission Checklist](#11-hackathon-submission-checklist)
12. [Five-Hour Git Timeline](#12-five-hour-git-timeline)
13. [Common Git Errors and Troubleshooting](#13-common-git-errors-and-troubleshooting)
14. [Practical PowerShell Command Reference](#14-practical-powershell-command-reference)
15. [Final GitHub Submission Verification](#15-final-github-submission-verification)

---

## 1. Git and GitHub Fundamentals

### Git vs. GitHub
- **Git** is a free tool installed on your Windows 11 laptop that saves snapshots ("versions") of your project folder over time so you can undo mistakes or work with teammates.
- **GitHub** is an online website that stores your Git snapshots in the cloud, lets teammates share changes, and gives you a link to submit to hackathon judges.

### Key Terms in Plain English
- **Repository (`repo`):** Your project folder plus its hidden `.git` history tracker.
- **Commit:** One saved snapshot of your project at a point in time, with a short message describing what changed.
- **Branch:** An independent line of commits (the main timeline is usually called `main`).
- **Remote (`origin`):** The cloud copy of your repository hosted on GitHub.
- **Clone:** Downloading a complete copy of a GitHub repository onto your laptop for the first time.
- **Push:** Uploading your local commits to GitHub.
- **Pull:** Downloading new commits from GitHub into your local folder.

### The Three Local Areas in Git
Every Git project on your laptop works across three stages:

```text
[Working Directory]  --- git add --->  [Staging Area]  --- git commit --->  [Commit History]  --- git push --->  [GitHub (origin)]
  (Your edited files)                  (Selected changes)                    (Saved snapshots)                    (Cloud backup)
```

---

## 2. Initial Project Repository Setup

Open **Windows PowerShell** inside your workspace:
```powershell
cd C:\NUTAN-HACKATHON
```

### 1. Check If Git Is Already Initialized and Configured
```powershell
git --version
git status
git config user.name
git config user.email
```
- If `git status` says `not a git repository`, initialize one with `main` as the default branch:
  ```powershell
  git init -b main
  ```
- If `user.name` or `user.email` is blank, set them once (use your GitHub name and email):
  ```powershell
  git config --global user.name "Your Name"
  git config --global user.email "you@example.com"
  ```

### 2. Create a GitHub Repository (Check Event Rules for Public vs. Private!)
**Do not assume every hackathon requires a public repository**—check the official event rules first!
- **Option A — Using GitHub Website:**
  1. Sign in at `github.com` and click **New repository**.
  2. Choose a short, clear name (e.g., `nutan-hackathon-project`).
  3. Select **Public** or **Private** based on the official event rules.
  4. **Important:** Leave *"Add a README"*, *".gitignore"*, and *"license"* **unchecked** if you already have files locally—an empty GitHub repo prevents immediate conflicts.
  5. Copy the HTTPS repository URL (example: `https://github.com/YOUR-USERNAME/YOUR-REPO.git`).
  6. Connect and push from PowerShell:
     ```powershell
     git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
     git branch -M main
     git push -u origin main
     ```
- **Option B — Using GitHub CLI (`gh`):**
  ```powershell
  gh repo create YOUR-REPO --public --source=. --remote=origin
  ```
  *(Replace `--public` with `--private` if the event rules specify private repositories.)*

### 3. Verify Your Remote and Default Branch
```powershell
git remote -v
git branch --show-current
```
Expected output shows `origin` pointing to your `https://github.com/...` URL for `(fetch)` and `(push)`, and current branch `main`.

---

## 3. Essential Git Commands

*(All examples below assume you are inside `C:\NUTAN-HACKATHON` in Windows PowerShell.)*

| Command | What It Does | Safe PowerShell Example | Typical Output Clue |
| --- | --- | --- | --- |
| **`git status`** | Shows modified, untracked, and staged files. | `git status` | Lists `modified:` or `Untracked files:` |
| **`git add`** | Moves changes into the Staging Area before committing. | `git add README.md` or `git add .` | Silent on success; verify with `git status` |
| **`git commit`** | Saves staged changes as a local snapshot. | `git commit -m "Add login form validation"` | `[main abc1234] Add login form validation` |
| **`git push`** | Uploads local commits to GitHub. | `git push origin main` | `main -> main` |
| **`git pull`** | Fetches and merges latest GitHub commits into your folder. | `git pull origin main` | `Already up to date.` or updated file list |
| **`git log`** | Shows recent commit history. | `git log --oneline -n 5` | Short hashes and commit messages |
| **`git diff`** | Shows line-by-line edits not yet staged. | `git diff` | `+` green added lines, `-` red removed lines |
| **`git branch`** | Lists local branches (current branch has `*`). | `git branch` | `* main` |
| **`git switch`** | Switches to an existing branch (or `-c` creates a new one). | `git switch -c feat/dashboard` | `Switched to a new branch 'feat/dashboard'` |
| **`git remote -v`** | Displays linked GitHub URLs. | `git remote -v` | `origin https://github.com/... (fetch/push)` |

---

## 4. Recommended Hackathon Git Workflow

1. **Commit at Working Milestones — Not Half-Broken Code:** Commit whenever a small feature works (e.g., initial skeleton runs, API endpoint tested, UI form connects to DB).
2. **Keep Commits Small & Meaningful:** Small commits make bugs easy to undo. Avoid waiting 4 hours and making a single giant `"final"` commit.
3. **Write Clear Commit Messages:**
   - **Good:** `"Set up FastAPI health endpoint and CORS"`, `"Build responsive task card UI"`, `"Fix empty form crash on submit"`.
   - **Avoid:** `"stuff"`, `"fix"`, `"asdf"`, `"final final v2"`.
4. **Push After Every Milestone:** Running `git push` every 30–45 minutes backs up your work to GitHub—if your laptop crashes or freezes, your code is safe!
5. **Verify Pushes Immediately:** Confirm `git push` exits without errors and `git status` reports your branch is up to date with `origin/main`.
6. **Never Leave Git for the Final 10 Minutes:** Merge conflicts or auth issues at `4:55` can cause missed submission deadlines.

---

## 5. Working with Branches

A **branch** lets you build or experiment on a copy of your code without breaking `main`.

- **Create & switch to a new branch:**
  ```powershell
  git switch -c feat/search-filter
  ```
- **Switch back to `main` and merge:**
  ```powershell
  git switch main
  git merge feat/search-filter
  ```
- **Solo Hackathon Tip:** If you are **working alone** in a 5-hour hackathon, committing steady working milestones directly on `main` is usually fastest and avoids unnecessary branch confusion. Only create a short feature branch if you want to try a risky refactor without touching your working `main` demo.

---

## 6. Working in a Team

When 2–4 teammates share one repository, follow these rules to prevent overwriting each other's code:

1. **Clone the Shared Repository Once:**
   ```powershell
   git clone https://github.com/OWNER/TEAM-REPO.git
   cd TEAM-REPO
   ```
2. **Divide Files Clearly:** Assign ownership so two people don't edit the exact same file at the same time (for example, Teammate 1 works in `frontend/`, Teammate 2 works in `backend/`).
3. **Always Pull Before Starting Work:**
   ```powershell
   git pull origin main
   ```
4. **Use Short Feature Branches + Pull Requests (PRs):**
   - Teammate creates `git switch -c feat/api-routes`, commits, and runs `git push -u origin feat/api-routes`.
   - On GitHub, click **Compare & pull request**, let a teammate quickly review the diff, and click **Merge pull request** into `main`.
   - Everyone runs `git switch main; git pull origin main` afterward so their laptops stay in sync.
5. **What Causes Merge Conflicts:** If Teammate A and Teammate B both edit line 24 of `App.jsx` and merge into `main`, Git pauses and asks a human to choose which version to keep.

---

## 7. Merge Conflicts and Recovery

### How a Merge Conflict Looks
When Git detects conflicting edits, it marks the file like this:

```text
<<<<<<< HEAD
const title = "Smart Campus Tracker";
=======
const title = "Campus Issue Portal";
>>>>>>> feat/header-update
```

### Step-by-Step Conflict Resolution
1. Run `git status` to see which file(s) say `both modified:`.
2. Open each marked file, decide which code to keep (or combine both), and **delete all three marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. **Test the app** to make sure your edit didn't break syntax or builds!
4. Stage and commit the resolved file:
   ```powershell
   git add path\to\file
   git commit -m "Resolve merge conflict in file"
   ```

### Safe vs. Risky Recovery Commands

| Command | What It Does | Risk Level | When to Use |
| --- | --- | --- | --- |
| **`git restore --staged <file>`** | Unstages a file without deleting your edits. | **Safe** | You ran `git add .` and accidentally staged something unwanted. |
| **`git revert <commit-hash>`** | Creates a *new* commit that cleanly undoes an older commit. | **Safe** | You already pushed a buggy commit to GitHub and want to undo it safely. |
| **`git restore <file>`** | Discards **uncommitted** edits in `<file>` back to the last commit. | **Caution** | You broke a file locally and want to throw away unsaved local edits in that file. |
| **`git reset --soft HEAD~1`** | Undoes the last local commit, keeping your file changes staged. | **Caution** | You want to reword or add a forgotten file to a commit not pushed yet. |
| **`git reset --hard <target>`** | **Permanently deletes** uncommitted changes and moves branch pointer. | **Dangerous** | **Avoid** unless you are 100% sure you want to throw away local work! |

> **Never Use `git push --force` as a Routine Fix:** Force-pushing rewrites GitHub history and can permanently erase teammates' commits. If a push is rejected, `git pull` and merge cleanly instead—or use `git revert` to undo a pushed commit.

---

## 8. GitHub CLI (`gh`)

The **GitHub CLI (`gh`)** lets you manage GitHub repositories straight from Windows PowerShell.

- **Verify Installation & Login:**
  ```powershell
  gh --version
  gh auth status
  ```
  *(If not signed in, run `gh auth login` and follow the browser prompts.)*
- **Create a Repository from Current Folder:**
  ```powershell
  gh repo create my-hackathon-app --public --source=. --remote=origin
  ```
- **View Repository Info & Open in Browser:**
  ```powershell
  gh repo view
  gh repo view --web
  ```
- **Common `gh` Errors & Fixes:**
  - *`gh` is not recognized:* Install GitHub CLI (`winget install GitHub.cli`) or open a new PowerShell window after installing, or use the GitHub website instead.
  - *Not logged in / token expired:* Run `gh auth login`.
  - *Repository name already exists:* Pick a more specific name or connect to the existing repo with `git remote add origin ...`.

---

## 9. `.gitignore` and Repository Hygiene

A **`.gitignore`** file tells Git which folders and secret files to skip automatically.

### What Must Always Be Ignored
- **Secrets:** `.env`, `.env.local`, `.env.*.local`, `*.pem`, `credentials.json`
- **Dependencies:** `node_modules/`, `.venv/`, `venv/` (these contain thousands of files—teammates reinstall them from `package.json` or `requirements.txt`!)
- **Build Outputs & Caches:** `dist/`, `build/`, `.next/`, `__pycache__/`, `.pytest_cache/`, `*.log`

### `.env.example` vs. `.env`
- **Commit `.env.example`:** Contains variable **names and safe placeholders only** (`API_KEY=your_key_here`), helping judges/teammates set up the project.
- **Never commit `.env`:** Contains your real API keys and database passwords.

### Check Whether Sensitive Files Are Tracked (PowerShell)
```powershell
git check-ignore -v .env
git status --short
git ls-files | Select-String -Pattern "\.env$|node_modules|\.venv"
```
- `git check-ignore -v .env` should print a matching `.gitignore` rule.
- `git ls-files` with that filter should return **nothing** (except `.env.example` if checked separately).

### What If You Accidentally Committed a Secret?
1. **Immediately revoke / rotate the exposed credential** in that service's dashboard—deleting the line in a second Git commit does **not** remove it from GitHub history!
2. Stop tracking the secret file locally (`git rm --cached .env`) and ensure `.env` is listed in `.gitignore`.
3. Clean commit history (or recreate a clean repo before pushing) so the secret does not remain exposed.

---

## 10. Professional GitHub Repository

A clear `README.md` helps judges understand and run your project in 30 seconds. Include:
1. **Project Title & Short Description:** What problem it solves and who it helps.
2. **Key Features & Screenshots:** 3–5 bullet points plus 1–3 screenshots (or a demo video link).
3. **Technology Stack:** Frontend, backend, database, AI/APIs, and hosting used.
4. **Live Demo URL:** Direct clickable link to your deployed app (if applicable).
5. **Local Installation & Run Steps (PowerShell):** Exact commands to install dependencies and run locally.
6. **Environment Variables:** List required variable **names** from `.env.example` (never real values!).
7. **Contributors & License:** Team member names/GitHub handles and license if appropriate.

---

## 11. Hackathon Submission Checklist

**Always verify every item against the official event rules before submitting:**

- [ ] **Repository Visibility Matches Rules:** Confirmed whether organizers require a **public** or **private** repo.
- [ ] **Exact Repository URL:** Submitted URL opens the right repository (verified in an Incognito window if public).
- [ ] **`main` Branch Has Working Code:** All final changes are merged and pushed to `main` (not left on an unmerged feature branch).
- [ ] **Complete `README.md`:** Includes problem summary, tech stack, setup steps, env var names, and live URL.
- [ ] **Working Deployment URL:** Live link loads cleanly without crashing (if live deployment is required).
- [ ] **Zero Secrets Committed:** No `.env`, API keys, or database passwords anywhere in the repo.
- [ ] **Required Media Attached:** Screenshots, slide deck, or demo video uploaded/linked if requested by organizers.
- [ ] **Submission Form Double-Checked:** Every required field filled accurately and submitted **before** the deadline.

---

## 12. Five-Hour Git Timeline

| Time Window | Git Milestone | What to Do |
| --- | --- | --- |
| **0:00 – 0:15** | **Initial Repo Setup** | Verify `git` & `.gitignore`, connect GitHub `origin`, confirm `main` branch. |
| **1:00 – 1:45** | **First Working Milestone** | Commit & push basic working app skeleton (`"Initial working MVP scaffold"`). |
| **1:45 – 3:25** | **Mid-Development Checkpoints** | Commit & push every 30–45 min as each core feature works. |
| **3:25 – 4:05** | **Testing Checkpoint** | Commit & push bug fixes after local QA & API/DB verification. |
| **4:05 – 4:40** | **Deployment Checkpoint** | Commit any small production config fixes (`PORT`, CORS) & push to trigger final deploy. |
| **4:40 – 4:50** | **Final README & Push** | Update `README.md` with live URL & screenshots, run final verification, push to `main`. |
| **4:50 – 5:00** | **Submit & Freeze** | Verify repo in browser, submit form, and stop editing code. |

---

## 13. Common Git Errors and Troubleshooting

| Error / Problem | Likely Cause | Fix in Windows PowerShell |
| --- | --- | --- |
| **Authentication failed (`403` / denied)** | Wrong GitHub account cached in Windows Credential Manager or expired token. | Run `gh auth login` or update GitHub credentials in Windows Credential Manager. |
| **`error: remote origin already exists`** | `origin` was already configured earlier. | Check with `git remote -v`; update URL with `git remote set-url origin <URL>`. |
| **Rejected push / Non-fast-forward error** | GitHub has newer commits (from a teammate or web edit) that you don't have locally. | Run `git pull --rebase origin main` (or `git pull origin main`), resolve any conflicts, then `git push`. |
| **Uncommitted changes block `pull` or `switch`** | Local modified files would be overwritten by switching/pulling. | Commit your work first (`git add .` -> `git commit`) or temporarily save with `git stash push -m "wip"`. |
| **Merge conflict markers in code** | Same lines edited differently on two branches. | Open file, keep desired lines, delete `<<<<<<<` / `=======` / `>>>>>>>`, test, then `git add` & `git commit`. |
| **Accidentally staged/committed `node_modules/` or `.venv/`** | Missing `.gitignore` rule before `git add .`. | Add folder to `.gitignore`, run `git rm -r --cached node_modules` (keeps files on disk!), then commit. |
| **Committed on wrong branch / `HEAD detached`** | Forgot to switch back to `main` before committing. | Check `git branch`; create/switch cleanly or merge your branch into `main`. |
| **Repository not found (`404`)** | Typo in `origin` URL, or private repo accessed with wrong GitHub account. | Verify exact URL via `git remote -v` and verify active user with `gh auth status`. |

---

## 14. Practical PowerShell Command Reference

### Safe Read & Inspection Commands (Never Modify Files)
```powershell
cd C:\NUTAN-HACKATHON
git status --short
git branch --show-current
git remote -v
git log -n 5 --oneline
git diff
git check-ignore -v .env
```

### Standard Solo Hackathon Save & Sync Workflow
```powershell
# 1. Inspect what changed (make sure .env, node_modules, .venv are NOT listed!)
git status

# 2. Stage your verified files
git add .

# 3. Save a clear snapshot
git commit -m "Describe the working feature or fix"

# 4. Upload to GitHub (if teammates also push, run `git pull origin main` first)
git push origin main
```

### Caution Commands (Know Before Running)
- `git restore <file>` -> **Overwrites unsaved local changes** in `<file>` with the last committed version.
- `git reset --hard` -> **Permanently deletes uncommitted changes** across the repo (avoid unless certain).
- `git push --force` -> **Overwrites remote GitHub history** (never use as a routine workaround).

---

## 15. Final GitHub Submission Verification

Run these 5 checks in Windows PowerShell inside `C:\NUTAN-HACKATHON` before submitting your form:

```powershell
# 1. Confirm you are on main (or your intended submission branch)
git branch --show-current

# 2. Confirm origin points to the exact GitHub repository URL
git remote -v

# 3. Confirm your latest commit message is present
git log -n 3 --oneline

# 4. Confirm working tree is clean (no forgotten uncommitted edits)
git status --short

# 5. Confirm local branch is synced with origin/main (not ahead or behind)
git fetch origin
git status -sb
```
*(In `git status -sb`, `## main...origin/main` with **no** `[ahead ...]` or `[behind ...]` means everything is pushed!)*

### Browser Verification (Final 60-Second Check)
1. Open your GitHub repository URL in a browser (**Incognito / Private window** if the repo is public).
2. Confirm the **latest commit message and timestamp** appear at the top of the file list on `main`.
3. Scroll down to verify **`README.md` renders cleanly** with working links and screenshots.
4. Scan the file list to confirm **no `.env`, `node_modules/`, or `.venv/`** folders were uploaded.
5. Click your **Live Deployment URL** in the README (if deployed) to verify it opens properly.
