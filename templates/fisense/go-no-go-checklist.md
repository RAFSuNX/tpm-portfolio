# Go / No-Go Release Checklist - FiSense

**Release:** [vX.Y.Z]  
**Target date:** [YYYY-MM-DD]  
**PM (Decision owner):** [Name]  
**Engineering Lead:** [Name]  
**QA Engineer:** [Name]  
**DevOps:** [Name]

> All items must be  before the PM declares GO. Any single  is a NO-GO until resolved.

---

### Section 1 - Code Quality _(Engineering Lead sign-off)_

- [ ] All mobile Jest tests passing (`npm test -- --no-coverage --ci`)
- [ ] All server Vitest tests passing (`cd server && npm test`)
- [ ] TypeScript compile clean - zero errors (`npx tsc --noEmit`)
- [ ] No unresolved CRITICAL or HIGH bugs in RAID log
- [ ] PR/commit history reviewed - no debug code, no hardcoded secrets

**Sign-off:** Engineering Lead - [ ] Approved / [ ] Blocked  
**Notes:** ___

---

### Section 2 - Database & Migrations _(Engineering Lead sign-off)_

- [ ] New DB migrations appended to END of `MIGRATIONS` array - not inserted in the middle
- [ ] `SCHEMA` constant updated with new columns for fresh install path
- [ ] Migration smoke-tested on upgrade from previous version (existing data intact)
- [ ] Migration smoke-tested on fresh install
- [ ] `verifySchema` updated with all new required columns
- [ ] No destructive operations (DROP COLUMN, DELETE without WHERE) in this release

**Sign-off:** Engineering Lead - [ ] Approved / [ ] Blocked  
**Notes:** ___

---

### Section 3 - Server Readiness _(DevOps sign-off)_

- [ ] All commits pushed to `main` on GitHub
- [ ] Dev server (`serverb`) deployed and verified healthy: `docker compose ps`
- [ ] `GET https://api.fisense.pp.ua/health` returns `{"status":"ok"}`
- [ ] `POST /parse/cloud` returns correct amount from real SMS sample on dev server
- [ ] All required env vars confirmed present in prod `.env` on `servera`:
  - [ ] `LLM_PROVIDER`
  - [ ] `OPENROUTER_API_KEY`
  - [ ] `JWT_SECRET`
  - [ ] `APP_SECRET_KEY`
  - [ ] `GOOGLE_CLIENT_ID`
  - [ ] `SMTP_HOST` / `SMTP_PORT` / `SMTP_SECURE` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM`
  - [ ] `ALLOWED_ORIGINS`
  - [ ] `APP_CERT_SHA256`
- [ ] `docker-compose.yml` environment block matches `.env.example`
- [ ] Cloudflare proxy active and SSL certificate valid

**Sign-off:** DevOps - [ ] Approved / [ ] Blocked  
**Notes:** ___

---

### Section 4 - Mobile APK _(QA Engineer sign-off)_

- [ ] GitHub Actions CI pipeline passed - all 4 jobs green
- [ ] Signed APK verified with `apksigner verify`
- [ ] Tested on physical Android device (not emulator)
- [ ] App opens without DB schema mismatch error
- [ ] Google Sign-in functional on the production keystore build
- [ ] Email OTP login functional
- [ ] SMS auto-parsing produces correct transaction (amount, type, merchant)
- [ ] Cash account balance updates correctly after Loan / Lend transaction
- [ ] Reparse SMS button functional; disabled after 2 uses per transaction

**Sign-off:** QA Engineer - [ ] Approved / [ ] Blocked  
**Notes:** ___

---

### Section 5 - Feature-Specific Checks _(QA Engineer)_

| Feature | Test | Result |
|---------|------|--------|
| Cash Account | Balance correct after insert / delete | [ ] Pass / [ ] Fail |
| Cash Account | Balance recomputed after server pull (multi-device) | [ ] Pass / [ ] Fail |
| Cash Account | Category change on loan transaction updates balance atomically | [ ] Pass / [ ] Fail |
| Reparse SMS | Sends `raw_sms` to `/parse/cloud`; applies result to transaction | [ ] Pass / [ ] Fail |
| Reparse SMS | Button disabled and shows "limit reached" after 2 uses | [ ] Pass / [ ] Fail |
| LLM Parsing | BDT lakh format parses correctly: `Tk. 1,40,010` → 140010 | [ ] Pass / [ ] Fail |
| LLM Parsing | Balance-labeled amounts never used as transaction amount | [ ] Pass / [ ] Fail |
| Sync | `pullFromServer` skips rows with invalid amount or date | [ ] Pass / [ ] Fail |

---

### Section 6 - Rollback Readiness _(DevOps)_

- [ ] Previous version APK available on GitHub Releases
- [ ] Previous server image can be rebuilt from previous git tag within 10 minutes
- [ ] All DB migrations in this release are additive only - no destructive changes
- [ ] Rollback runbook reviewed and accessible to team

---

## Final Decision

| | |
|-|-|
| **GO** | All sections approved - proceed with production deployment |
| **NO-GO** | One or more sections blocked - document below, reschedule |

**Decision:** [ GO / NO-GO ]  
**Declared by (PM):** [Name]  
**Time (UTC):** [HH:MM]  
**Deployment window:** [HH:MM – HH:MM UTC]

---

## Blockers (if NO-GO)

| # | Blocker | Owner | ETA |
|---|---------|-------|-----|
| 1 | | | |
