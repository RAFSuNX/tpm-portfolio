# Sprint Retrospective Template - FiSense

**Sprint:** [Sprint # / Date Range e.g. Sprint 12 - Apr 21–May 2]  
**Facilitator:** Product Manager  
**Attendees:** PM, Engineering Lead, QA Engineer, DevOps  
**Date:** [YYYY-MM-DD]  
**Duration:** 45 minutes

---

## Sprint Summary

| Item | Detail |
|------|--------|
| Sprint goal | [e.g. Ship Cash Account feature + address high-severity bugs from code review] |
| Planned story points | [N] |
| Delivered story points | [N] |
| Features shipped | [e.g. Cash Account, Reparse SMS button, LLM prompt improvements] |
| Bugs fixed | [e.g. 6 high/medium severity - cash balance drift, silent DB errors, staleness guard] |
| Tests added | [e.g. 53 new unit tests across mobile and server] |
| CI build status | [ All green / N failing ] |
| Prod deployments | [N] |
| Rollbacks | [N] |

---

## What Went Well _(15 min - round robin, each person contributes)_

- [ ] _Example (ENG): Abstracting LLM providers behind a single env var meant we could swap OpenRouter for Groq without touching client code_
- [ ] _Example (QA): Catching the lakh number format bug on the dev server before it reached production users_
- [ ] _Example (OPS): Docker Compose environment block audit caught a missing env var that would have silently broken all LLM calls_
- [ ] _Example (PM): Design Risk Brief process flagged the DB migration ordering risk before dev started_
- [ ] [Team member 1]:
- [ ] [Team member 2]:
- [ ] [Team member 3]:

---

## What Could Be Improved _(15 min - round robin)_

- [ ] _Example (ENG): DB migration inserted at wrong index - we need a checklist item specifically for migration positioning_
- [ ] _Example (QA): `RETURNING` clause on a `SELECT` query only failed at runtime - SQL linting would have caught this at PR review_
- [ ] _Example (OPS): Dev server `.env` and `docker-compose.yml` were out of sync - env var documentation needs to be a deployment gate_
- [ ] _Example (PM): Design spec didn't explicitly cover the multi-device sync impact of the cash account - caused a late fix_
- [ ] [Team member 1]:
- [ ] [Team member 2]:

---

## Action Items _(10 min - assign owners)_

| # | Action | Owner | Due | Status |
|---|--------|-------|-----|--------|
| 1 | Add "migration at END of array" as an explicit checklist item in Design Risk Brief | Engineering Lead | Next sprint start | [Open] |
| 2 | Add SQL linting rule (or PR checklist item) to catch `RETURNING` on `SELECT` | Engineering Lead | Next sprint | [Open] |
| 3 | Add post-deploy smoke test: `POST /parse/cloud` with a real SMS sample as part of release checklist | QA | Next sprint | [Open] |
| 4 | Sync `docker-compose.yml` env block with `.env.example` - make it a Go/No-Go gate item | DevOps | This week | [In Progress] |
| 5 | Add multi-device sync impact section to Design Risk Brief template | PM | Next sprint | [Open] |

---

## Quality Health Check _(QA Engineer completes before meeting)_

| Check | Status |
|-------|--------|
| All mobile unit tests passing | [ ] |
| All server unit tests passing | [ ] |
| TypeScript compile clean | [ ] |
| DB migration tested on upgrade path | [ ] |
| DB migration tested on fresh install | [ ] |
| Manual test on physical Android device | [ ] |
| LLM parsing spot-checked with real SMS samples | [ ] |
| Cash account balance correct after loan/lend operations | [ ] |
| No ERROR-level logs in production post-deploy | [ ] |

---

## Metrics Review

| Metric | This Sprint | Last Sprint | Trend | Owner |
|--------|-------------|-------------|-------|-------|
| Tests passing (total) | | | | ENG |
| Open HIGH/CRITICAL bugs | | | | QA |
| Features delivered vs planned | | | | PM |
| CI pipeline success rate | | | | OPS |
| Prod rollbacks | | | | OPS |
| LLM parse p95 latency (ms) | | | | ENG |
| Unplanned work (%) | | | | PM |

---

## Team Mood Check _(anonymous - PM collects)_

Rate the sprint 1–5 (1 = rough, 5 = great):

- Engineering Lead: ___
- QA Engineer: ___
- DevOps: ___
- PM: ___
- Designer: ___

**Average:** ___ / 5
