---
name: atlaslog
description: Live timestamped AI & Development Logger synced across devices via https://github.com/certifiedtechidiot/atlasskill for ATLAS Hackathon 2026 (TC3 Accessible Everything). Call /atlaslog at the end of any build prompt to pull latest logs, append a blind-review-safe IST timestamped entry (prompt, changes, verification, error/fix), update PROJECT_STATE.md, commit, and push to GitHub.
---

# ATLAS Live AI & Development Logger (`/atlaslog`)

> **PURPOSE:** Maintain a **live, authentic, timestamped `AI_DEV_LOG.md`** synced to GitHub (`https://github.com/certifiedtechidiot/atlasskill`) so switching devices never breaks logging and the log is never retrospective.

## HARD RULES (NEVER VIOLATE)
1. **Blind Review Clean:** NEVER write any student name, school name, city, OS account username (`C:\Users\<name>`), phone number, API key, or personal data inside `AI_DEV_LOG.md`, `PROJECT_STATE.md`, or commit messages. Sanitize/redact those details if they appear in a prompt.
2. **Real IST Timestamps Only:** Fetch the real current **IST (`UTC+05:30`)** time via system clock (`YYYY-MM-DD HH:MM IST`), never local server UTC and never estimated or backdated.
3. **Log Honestly:** Record only what was *actually* executed and observed in the current turn. If something was not tested yet, write `"Not yet tested"` instead of claiming it passed.
4. **Pull Before Edit:** Always pull remote commits *before* editing `AI_DEV_LOG.md` so logs from another device are never overwritten.

## EXECUTION PROTOCOL (Run Whenever `/atlaslog` Is Called)

### Step 1 — Locate & Sync the Repo
Check if the current skill directory itself is a git clone of `atlasskill`, else check `D:\atlasskill` or `$HOME/atlasskill` (if missing anywhere, clone `https://github.com/certifiedtechidiot/atlasskill.git`). Run before editing:
```bash
git pull --rebase --autostash origin main
```
*(If a push is later rejected because another device pushed concurrently, run `git pull --rebase --autostash origin main`, keep both chronological entries without deleting either, and push cleanly. Never force-push.)*

### Step 2 — Get Exact Current IST Timestamp
Run this timezone-safe command (works even if the host/container clock defaults to UTC):
```bash
python -c "from datetime import datetime, timezone, timedelta; print(datetime.now(timezone(timedelta(hours=5,minutes=30))).strftime('%Y-%m-%d %H:%M IST'))"
```

### Step 3 — Append Live Entry to `AI_DEV_LOG.md`
Append to `AI_DEV_LOG.md` inside the `atlasskill` repo using this exact concise format (sanitized for blind review):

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
