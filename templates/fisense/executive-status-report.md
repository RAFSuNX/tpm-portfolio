# Weekly Executive Status Report - FiSense

**Week ending:** [YYYY-MM-DD]  
**Prepared by:** Product Manager  
**Distribution:** [Stakeholders / Portfolio reviewers / Leadership]  
**Next report:** [YYYY-MM-DD]

---

## Overall Project Status

| Dimension | Status | Summary |
|-----------|--------|---------|
| Delivery | [On Track] | [One sentence] |
| Quality | [On Track] | [One sentence] |
| Infrastructure | [On Track] | [One sentence] |
| Security | [On Track] | [One sentence] |

---

## KPI Snapshot

| Metric | This Week | Last Week | Target | Trend |
|--------|-----------|-----------|--------|-------|
| Mobile test pass rate | | | 100% | |
| Server test pass rate | | | 100% | |
| Open CRITICAL bugs | | | 0 | |
| Open HIGH bugs | | | ≤2 | |
| CI pipeline success rate | | | 100% | |
| Prod deployments (week) | | | 1–3 | |
| Production rollbacks | | | 0 | |
| LLM parse p95 latency (ms) | | | <10,000 | |
| Server uptime (%) | | | 99.9% | |

---

## Shipped This Week

| Deliverable | Type | Business Impact |
|-------------|------|----------------|
| [e.g. Cash Account - virtual wallet tracking loan/lend balance against portfolio total] | Feature | High - users can now track cash loans without balance distortion |
| [e.g. LLM prompt rewrite - fixed BDT lakh format, balance vs transaction disambiguation] | Quality fix | High - incorrect transaction amounts no longer stored |
| [e.g. Reparse SMS - users can trigger fresh cloud parse on a transaction, max 2 per item] | Feature | Medium - enables self-service correction without deleting transactions |
| [e.g. 6 reliability fixes from code review - cash drift, silent errors, staleness guard] | Reliability | High - prevents data corruption across sign-out and multi-device sync |

---

## Top Risks

| # | Risk | Impact | Mitigation in Place | Owner | Status |
|---|------|--------|---------------------|-------|--------|
| 1 | React Native old-arch lock - `llama.rn` blocks upgrade path | Medium | Version pins documented; cloud AI fully functional as fallback | Engineering Lead | [Monitoring] |
| 2 | Oracle Cloud Always Free VPS memory pressure under load spike | High | Rate limiting active; Docker memory limits set; Redis caching | DevOps | [Monitoring] |
| 3 | Android policy change could restrict SMS read permission | High | Sideload distribution path maintained; monitoring policy changelog | PM | [Open] |

---

## Blockers

| # | Blocker | Owner | Impact | ETA to Resolve |
|---|---------|-------|--------|----------------|
| 1 | [None this week] | - | - | - |

---

## Asks / Decisions Needed

| # | Ask | From | Urgency | Context |
|---|-----|------|---------|---------|
| 1 | [e.g. Decision: add push notification for failed transaction parse? Adds value but requires notification permission from user] | PM | Low | - |
| 2 | [e.g. Approval: upgrade Oracle VPS to paid tier? Current free spec is a reliability risk at scale] | PM | Medium | Risk R-02 in RAID log |

---

## Next Week Plan

| Priority | Item | Owner | Type |
|----------|------|-------|------|
| P0 | [e.g. Deploy prompt fix + reparse feature to production] | DevOps | Release |
| P1 | [e.g. Fix Oracle VPS iptables persistence on reboot] | DevOps | Ops debt |
| P2 | [e.g. Add post-deploy smoke test for `/parse/cloud` to release checklist] | QA | Quality |
| P3 | [e.g. Investigate notification permission flow for parse failure alerts] | Engineering Lead | Discovery |

---

## Infrastructure Health

| Service | Status | Notes |
|---------|--------|-------|
| Production API (`api.fisense.cc`) | [Up] | |
| Dev API (`api.fisense.pp.ua`) | [Up] | |
| PostgreSQL | [Healthy] | |
| Redis | [Healthy] | |
| Cloudflare proxy | [Active] | SSL valid |
| GitHub Actions CI | [Passing] | |

---

## Team Availability Next Week

| Team Member | Role | Availability |
|-------------|------|-------------|
| [Name] | Engineering Lead | [Full / Partial - note] |
| [Name] | QA Engineer | [Full / Partial - note] |
| [Name] | DevOps | [Full / Partial - note] |
| [Name] | Designer | [Full / Partial - note] |
| [Name] | PM | [Full / Partial - note] |
