# Rollback Runbook - FiSense

**Document owner:** DevOps Engineer  
**Last reviewed:** 2026-04-29  
**Production server:** `servera` (`ssh servera`) - Oracle Cloud, 129.80.228.8  
**Dev server:** `serverb` (`ssh serverb`)  
**Rollback decision authority:** Product Manager

---

## Rollback Triggers

The PM should initiate rollback if any of the following occur within 60 minutes of a production deploy:

| Trigger | Threshold |
|---------|-----------|
| DB schema mismatch crash on app launch | Any occurrence |
| `/parse/cloud` returning 500 or "not configured" | >2 consecutive failures |
| App crash on launch reported by users | >2 reports |
| Cash account balance incorrect post-transaction | Any occurrence |
| JWT login broken - users cannot authenticate | Any occurrence |
| Server OOM / containers restarting in loop | Any occurrence |

---

## Decision Tree

```
Issue reported in production
          ↓
Is it server-side only?
  YES → Roll back server only (Step 1). No mobile action needed.
  NO → Is it a DB migration crash?
        YES → Server rollback + compensating migration (Step 2)
        NO → Server rollback + hotfix APK release (Step 3)
```

---

## Step 1 - Roll Back Server

**Owner:** DevOps Engineer  
**ETA:** 5–10 minutes

```bash
ssh servera
cd ~/fisense/server

# Find the last stable tag or commit
git log --oneline -10

# Check out the previous version
git checkout <previous-tag-or-commit-hash>

# Rebuild and redeploy
docker compose build api
docker compose up -d

# Verify all 3 containers are healthy
docker compose ps

# Tail logs to confirm clean startup
docker compose logs api --tail=30
```

**Health check:**
```bash
curl -sk https://api.fisense.cc/health
# Expected response: {"status":"ok"}
```

Notify PM when server is confirmed stable.

---

## Step 2 - Compensating DB Migration

**Owner:** Engineering Lead (advises DevOps on SQL)  
**When:** Server rollback done but a schema column was added and data written to it

> **Do NOT drop the new column.** The old server code will ignore it. Leave it in place.  
> The column will be correctly used when the fixed release ships.

**If data was corrupted (wrong values written):**

Take a snapshot first:
```bash
ssh servera
cd ~/fisense/server
docker compose exec postgres pg_dump -U fisense fisense > /tmp/backup-$(date +%Y%m%d-%H%M).sql
```

Connect and inspect:
```bash
docker compose exec postgres psql -U fisense -d fisense
```

Engineering Lead provides the corrective SQL. DevOps applies it. PM reviews before execution.

---

## Step 3 - Mobile APK Rollback

**Owner:** DevOps (distribution) + Engineering Lead (hotfix build)  
**Note:** APKs are immutable once installed. Options:

**Option A - Direct users to previous GitHub Release (fastest):**
1. PM posts in user communication channels with the previous APK download link
2. Link format: `https://github.com/RAFSuNX/FiSense/releases/tag/<previous-version>`
3. Users manually sideload the older APK

**Option B - Hotfix CI release (preferred when issue is reproducible):**
1. Engineering Lead reverts the bad commit on `main`
2. Push triggers GitHub Actions - CI auto-builds a new signed patch APK
3. PM announces the update in user channels once release is live

**Option C - Server-only fix (best when possible):**
- Engineering Lead fixes the issue server-side so the existing APK works again
- No user action required
- Ship mobile fix in the next standard release

---

## Step 4 - Post-Rollback Verification

**Owner:** QA Engineer  

```bash
# Server health
curl -sk https://api.fisense.cc/health

# Check logs for clean operation
ssh servera "cd ~/fisense/server && docker compose logs api --tail=50"
```

Manual device check:
- [ ] App opens without crash or schema mismatch error
- [ ] Login works (Google Sign-in and Email OTP)
- [ ] SMS parsing produces a valid transaction
- [ ] No ERROR-level logs appearing in logcat

QA Engineer signs off and notifies PM that rollback is stable.

---

## Step 5 - Incident Report

PM completes within 24 hours of incident resolution:

| Field | Detail |
|-------|--------|
| Incident detected at | [HH:MM UTC] |
| Rollback completed at | [HH:MM UTC] |
| Total downtime / user impact duration | |
| Root cause | |
| Users impacted (estimate) | |
| Data loss? | [ Yes / No ] - describe if yes |
| Immediate fix applied | |
| Permanent fix ETA | |
| Process improvement action | |
| RAID log updated? | [ Yes / No ] |

---

## Team Contacts During Incident

| Role | Responsibility During Rollback |
|------|-------------------------------|
| Product Manager | Declares rollback; user communication; signs off on incident report |
| Engineering Lead | Root cause diagnosis; compensating SQL; hotfix code |
| DevOps Engineer | Server rollback execution; health verification; APK distribution |
| QA Engineer | Post-rollback verification sign-off |
