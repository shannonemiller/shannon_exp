# Claude Instructions - Shannon Exp

## Project Overview
Building an online portal. Front-end designs come from Claude Design. Back-end code needs to be built to make it functional. Deploying to Google Cloud.

## Current Status
- [ ] Front-end design files loaded
- [ ] Back-end architecture decided
- [ ] Back-end implemented
- [ ] Deployed to Google Cloud

## Session Start
When starting a new session, read this file to understand where we left off.

## Notes

### Session: 2026-05-11

**Setup completed:**
- Created slash command `/review` at `~/.claude/commands/review.md`
- This command tells Claude to read this instructions file and familiarize with recent work

**Claude Design workflow research:**
- Exports from Claude Design are one-way (no sync back to Claude Design)
- Can import files into Claude Design (images, docs, codebase) but not push local edits back
- If design exports as HTML/CSS/React, can edit code directly in Claude Code

**Recommended workflow:**
- Keep Claude Design as source of truth for *visual/design* changes
- Use Claude Code for *functional* changes (back-end, logic, wiring)
- Re-export from Claude Design when visual design changes

**Next steps:**
- Bring in Claude Design front-end files
- Decide on back-end architecture
- Start building back-end functionality

### Session: 2026-06-03

**GCP Setup completed:**
- Google Cloud project: `shannon-experiments`
- Service account: `shannon-exp-01@shannon-experiments.iam.gserviceaccount.com`
- Service account has **Editor** role (can enable APIs, create resources)
- Credentials stored locally: `~/shannon_exp/.secrets/service-account.json`

**APIs enabled:**
- Cloud Run
- Cloud Functions
- Artifact Registry
- Cloud Build
- Secret Manager
- Logging

**Repo status:**
- `shannon_exp` is your fresh repo for this project
- Old work in `project-phoenix` (feature/shannon-dcs-prompt-modules) is separate and untouched

**Next steps:**
- Create feature branch for development
- Bring in Claude Design front-end files
- Build back-end for Cloud Run deployment
