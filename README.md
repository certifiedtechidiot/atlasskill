# `atlaslog` — Cross-Device Live AI & Development Logger

Live timestamped logging skill for **ATLAS Hackathon 2026 (`TC3: Accessible Everything`)**. Keeps `AI_DEV_LOG.md` and `PROJECT_STATE.md` synced to GitHub so logs stay live, blind-review clean, and continuous across devices.

## Install on Any Device

### Windows (PowerShell)
```powershell
git clone https://github.com/certifiedtechidiot/atlasskill.git D:\atlasskill
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\antigravity\skills\atlaslog"
Copy-Item D:\atlasskill\SKILL.md "$env:USERPROFILE\.gemini\antigravity\skills\atlaslog\SKILL.md" -Force
```

### Linux / macOS
```bash
git clone https://github.com/certifiedtechidiot/atlasskill.git ~/atlasskill
mkdir -p ~/.gemini/antigravity/skills/atlaslog
cp ~/atlasskill/SKILL.md ~/.gemini/antigravity/skills/atlaslog/SKILL.md
```

## Usage
Just add `/atlaslog` (or *"run atlaslog"*) at the end of any build prompt:
```text
Build the See->Hear safety-first image reader with TTS controls. /atlaslog
```

The agent will automatically:
1. Pull latest `main` from GitHub (`git pull --rebase origin main`).
2. Append a real IST-timestamped entry (`Prompt / Goal`, `Changes Made`, `Verification Check`, `Error Caught & Fix`) to `AI_DEV_LOG.md` (with zero personal/school/city identifiers).
3. Update `PROJECT_STATE.md` for seamless device/session handoff.
4. Commit and push to `origin main`.

## Repo Files
- `SKILL.md` — Installable skill instructions
- `AI_DEV_LOG.md` — Live append-only development & AI prompt log
- `PROJECT_STATE.md` — Current project status & single next action
