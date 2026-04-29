# Delivery Dashboard KPI Framework - FiSense

**Last Updated:** 2026-04-29  
**Owner:** Product Manager  
**Data sources:** GitHub Actions, server logs, QA reports, RAID log  
**Review cadence:** Weekly standup - PM presents to team

---

## 1. Sprint Health

| KPI | How Measured | Target | Warning | Critical | Owner |
|-----|-------------|--------|---------|---------|-------|
| Mobile test pass rate | `npm test` output | 100% | <100% | Any failure | Engineering Lead |
| Server test pass rate | `npx vitest run` output | 100% | <100% | Any failure | Engineering Lead |
| TypeScript compile errors | `npx tsc --noEmit` | 0 | 1–3 | >3 | Engineering Lead |
| CI pipeline success rate | GitHub Actions (7-day) | 100% | <95% | <90% | DevOps |
| Planned vs delivered (%) | Story points | 85–100% | 70–84% | <70% | PM |
| Unplanned work (%) | Story points | <20% | 20–35% | >35% | PM |
| Cycle time (avg days) | Start to prod deploy | <5 days | 5–10 days | >10 days | PM |

---

## 2. Release Confidence

| KPI | How Measured | Target | Warning | Critical | Owner |
|-----|-------------|--------|---------|---------|-------|
| Go/No-Go pass rate | Deploys with all checks green / total | 100% | <100% | NO-GO bypassed | PM |
| Production rollbacks (30d) | Incident log | 0 | 1 | >1 | DevOps |
| Mean Time to Recovery (MTTR) | Incident to stable (minutes) | <30 min | 30–60 min | >60 min | DevOps |
| Deploy frequency | Prod deploys per week | 1–3 | <1 or >5 | >7 | DevOps |
| Change failure rate | Failed deploys / total deploys | <5% | 5–15% | >15% | Engineering Lead |
| DB migration success rate | Migrations without incident | 100% | - | Any failure | Engineering Lead |

---

## 3. Quality & Defects

| KPI | How Measured | Target | Warning | Critical | Owner |
|-----|-------------|--------|---------|---------|-------|
| Open CRITICAL bugs | RAID log count | 0 | - | >0 | PM |
| Open HIGH bugs | RAID log count | ≤2 | 3–5 | >5 | QA Engineer |
| Bug escape rate | Prod bugs / total bugs found | <10% | 10–25% | >25% | QA Engineer |
| Regression rate | Newly failing tests per sprint | 0% | <1% | >1% | Engineering Lead |
| Defect leakage (per sprint) | Post-release bugs / features shipped | 0 | 1–2 | >2 | QA Engineer |

---

## 4. LLM Parsing Quality

| KPI | How Measured | Target | Warning | Critical | Owner |
|-----|-------------|--------|---------|---------|-------|
| Parse success rate | Server logs - `is_transaction=true` / total | >90% | 85–90% | <85% | Engineering Lead |
| Cloud parse p95 latency | Server logs (weekly sample) | <10,000ms | 10–15k ms | >15k ms | Engineering Lead |
| `sms_parse_queue` depth | DB query on test device | <10 rows | 10–50 rows | >50 rows | Engineering Lead |
| `cloud_queue` depth | DB query on test device | <10 rows | 10–50 rows | >50 rows | Engineering Lead |
| Reparse requests per week | `reparse_count` column weekly sum | <20 | 20–50 | >50 - prompt issue | QA Engineer |
| Amount extraction accuracy | Manual spot-check (5 SMS/week) | 100% | <100% | <90% | QA Engineer |

---

## 5. Infrastructure Health

| KPI | How Measured | Target | Warning | Critical | Owner |
|-----|-------------|--------|---------|---------|-------|
| API uptime (prod) | `GET /health` monitoring | 99.9% | 99–99.9% | <99% | DevOps |
| API container memory | `docker stats server-api-1` | <200MB | 200–240MB | >250MB | DevOps |
| Redis hit rate (FX cache) | Redis `INFO stats` | >80% | 60–80% | <60% | DevOps |
| PostgreSQL query p95 latency | Server logs | <100ms | 100–300ms | >300ms | DevOps |
| `sync_queue` backlog | DB row count | 0 | 1–10 | >10 | Engineering Lead |

---

## 6. User Experience

| KPI | How Measured | Target | Warning | Critical | Owner |
|-----|-------------|--------|---------|---------|-------|
| Crash-free session rate | User reports + logcat | 100% | <100% | Any crash | QA Engineer |
| SMS auto-parse rate | Parsed / total financial SMS | >95% | 90–95% | <90% | Engineering Lead |
| Manual entry rate | MANUAL source / total transactions | <10% | 10–20% | >20% | QA Engineer |
| Cash account accuracy | `accounts.balance` vs manual ledger check | 100% | - | Any drift | QA Engineer |
| Subscription tier correctness | Sample check of user tiers | 100% | - | Any mismatch | Engineering Lead |

---

## Dashboard Update Process

1. **DevOps** pulls server metrics every Monday: `ssh servera "cd ~/fisense/server && docker compose logs api --since 7d"`
2. **QA Engineer** queries queue depths and runs LLM spot-check on test device
3. **PM** collates all inputs, updates this table, flags Warning/Critical items to RAID log
4. **PM** includes KPI summary in Weekly Executive Status Report
5. **Team** reviews at weekly standup - any Critical item becomes immediate action item

---

## Escalation Protocol

| Level | Condition | Action | Owner |
|-------|-----------|--------|-------|
| Watch | 1 metric in Warning | Monitor; add to next standup agenda | PM |
| Respond | 1 metric in Critical | Create RAID issue; assign owner; resolve within 2 days | PM |
| Escalate | 2+ Critical metrics simultaneously | Emergency standup; consider rollback or hotfix | PM + Engineering Lead |
