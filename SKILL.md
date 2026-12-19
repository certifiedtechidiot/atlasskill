---
name: atlaslog
description: Live timestamped AI & Development Logger synced across devices via https://github.com/certifiedtechidiot/atlasskill for ATLAS Hackathon 2026 (TC3 Accessible Everything). Call /atlaslog at the end of any build prompt to pull latest logs, append a blind-review-safe IST timestamped entry (prompt, changes, verification, error/fix), update PROJECT_STATE.md, commit, and push to GitHub.
---

# ATLAS Live AI & Development Logger (`/atlaslog`)

> **PURPOSE:** Maintain a **live, authentic, timestamped `AI_DEV_LOG.md`** synced to GitHub (`https://github.com/certifiedtechidiot/atlasskill`) so switching devices never breaks logging and the log is never retrospective.

## HARD RULES (NEVER VIOLATE)
1. **Blind Review Clean:** NEVER write any student name, school name, city, phone number, API key, or personal data inside `AI_DEV_LOG.md`, `PROJECT_STATE.md`, or commit messages.
2. **Real Timestamps Only:** Fetch the real current **IST (`UTC+05:30`)** time via system clock (`YYYY-MM-DD HH:MM IST`). Never estimate or backdate timestamps.
3. **Log Honestly:** Record what was *actually* executed and tested in the current turn. If something was not tested yet, write `"Not yet tested"` instead of claiming it passed.
4. **Sync First, Push Immediately:** Always pull remote commits before appending so logs from another device are never overwritten.

## EXECUTION PROTOCOL (Run Whenever `/atlaslog` Is Called)

### Step 1 — Locate & Sync the Sync Repo
Find the local clone of `https://github.com/certifiedtechidiot/atlasskill.git` (check `D:\atlasskill`, `$HOME/atlasskill`, or current workspace; if missing, clone it to a clean path).
```bash
git pull --rebase origin main
```
*(If the remote branch is ahead or diverged, pull/rebase cleanly and never force-push.)*

### Step 2 — Get Current IST Timestamp
Use PowerShell / Python / Bash to read the real current time in `IST (UTC+05:30)` formatted as `YYYY-MM-DD HH:MM IST`.

### Step 3 — Append Live Entry to `AI_DEV_LOG.md`
Append to `AI_DEV_LOG.md` inside the `atlasskill` repo using this exact concise format:

```markdown
### [YYYY-MM-DD HH:MM IST] — <Short Step Title>
- **Prompt / Goal:** <exact key prompt or task goal from this turn>
- **Changes Made:** <exact files/components created or modified>
- **Verification Check:** <real build/test/edge-case check performed, or "Not yet tested">
- **Error Caught & Fix:** <real error/issue found and how it was fixed, or "None in this step">
```

### Step 4 — Update `PROJECT_STATE.md`
Briefly update `PROJECT_STATE.md` inside the `atlasskill` repo so the next device/session knows:
- Current phase (`Phase 1: Web App` / `Phase 2: Raspberry Pi 4 Bridge` / `Docs & Pitch`)
- Latest completed step
- Current build status & known bugs
- Single immediate next action

### Step 5 — Commit & Push to GitHub
```bash
git add AI_DEV_LOG.md PROJECT_STATE.md
git commit -m "log(atlas): [YYYY-MM-DD HH:MM IST] <short step title>"
git push origin main
```
Report the short commit hash and timestamp in **1 concise line** back to the user.

## Optional: Mirror to Active Project Folder
If the active project directory (e.g., `D:\atlas_tc3\`) exists, copy `AI_DEV_LOG.md` and `PROJECT_STATE.md` into it after pulling/appending so the local project and GitHub sync repo stay identical.
