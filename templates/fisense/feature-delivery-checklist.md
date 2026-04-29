# Feature Delivery Checklist - FiSense

**Feature:** [Feature name]  
**PM:** [Name]  
**Engineering Lead:** [Name]  
**QA Engineer:** [Name]  
**DevOps:** [Name]  
**Target release:** [vX.Y.Z - YYYY-MM-DD]

---

## Phase 1 - Intake & Design _(PM + Engineering Lead)_

- [ ] Problem statement written - what breaks or is missing for users
- [ ] User story defined with clear acceptance criteria
- [ ] Designer has produced UX flow / wireframes (if UI-facing)
- [ ] Engineering Lead has assessed technical feasibility
- [ ] Design spec committed: `docs/superpowers/specs/YYYY-MM-DD-<name>-design.md`
- [ ] Design Risk Brief completed - DB migration, LLM, sync, cash account sections all reviewed
- [ ] PM has reviewed and approved design spec
- [ ] Implementation plan committed: `docs/superpowers/plans/YYYY-MM-DD-<name>.md`
- [ ] Added to sprint backlog and estimated

**Phase gate:** PM signs off before engineering starts development.

---

## Phase 2 - Development _(Engineering Lead)_

- [ ] Working on `main` branch (FiSense development convention)
- [ ] DB schema updated - new column in SCHEMA constant
- [ ] DB migration appended to END of MIGRATIONS array - not inserted in the middle
- [ ] `verifySchema` updated with all new required columns
- [ ] TypeScript types updated in `src/types/index.ts` - new fields made optional where appropriate
- [ ] Cash-relevant mutations use `BEGIN/COMMIT` with `cashDeltaForCategory` compensation
- [ ] Unit tests written alongside implementation
- [ ] Server-side changes deployed to dev server (`serverb`) first - tested before mobile work continues

**Daily check:** Engineering Lead updates PM on blockers at standup.

---

## Phase 3 - Testing _(QA Engineer)_

- [ ] Test plan written covering happy path, edge cases, and regression
- [ ] All mobile Jest tests passing: `npm test -- --no-coverage --ci`
- [ ] All server Vitest tests passing: `cd server && npm test`
- [ ] TypeScript compile clean: `npx tsc --noEmit`
- [ ] Manual test on physical Android device (not emulator)
- [ ] Happy path tested end-to-end (SMS → transaction in app)
- [ ] Edge cases tested: null merchant, negative cash, offline mode, reparse at limit
- [ ] DB migration tested: upgrade from previous installed version
- [ ] DB migration tested: clean fresh install
- [ ] Multi-device sync tested if feature affects sync payload
- [ ] LLM parsing tested with real SMS samples if prompt was changed

**Phase gate:** QA Engineer signs off before Go/No-Go is called.

---

## Phase 4 - Pre-Release _(PM + DevOps)_

- [ ] Go/No-Go checklist completed - all sections green
- [ ] RAID log updated - new risks added, resolved issues closed
- [ ] `CLAUDE.md` updated with any new env vars, architecture decisions, or rules
- [ ] All commits pushed to `main` on GitHub
- [ ] GitHub Actions CI pipeline fully green - all 4 jobs passed
- [ ] Dev server smoke test: `POST /parse/cloud` returns correct result
- [ ] PM declares GO

---

## Phase 5 - Release _(DevOps)_

- [ ] Production server (`servera`) deployed:
  ```
  ssh servera → cd ~/fisense/server → git pull → docker compose build api → docker compose up -d
  ```
- [ ] `docker compose ps` - all 3 containers healthy
- [ ] `GET https://api.fisense.cc/health` returns `{"status":"ok"}`
- [ ] GitHub Release created with signed APK attached
- [ ] Release notes written - changelog from `git log` since last release
- [ ] PM announces release in user channels

---

## Phase 6 - Post-Launch _(DevOps + QA + PM)_

- [ ] DevOps monitors server logs for 30 minutes: `docker compose logs api -f`
- [ ] No ERROR-level logs related to new feature
- [ ] No crash reports from users in first hour
- [ ] QA verifies feature working in production build (not dev)
- [ ] RAID log issues marked closed
- [ ] Sprint retrospective notes updated
- [ ] PM updates Executive Status Report with shipped feature
