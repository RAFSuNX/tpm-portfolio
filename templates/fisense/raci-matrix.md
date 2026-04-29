# RACI Matrix - FiSense Feature Release Cycle

**Project:** FiSense  
**Scope:** Typical feature release (e.g. Cash Account, Reparse SMS, LLM prompt improvement)  
**Last Updated:** 2026-04-29  
**Owner:** Product Manager

---

## Team Roles

| Role | Responsibilities |
|------|----------------|
| **PM** | Product Manager - owns scope, prioritization, release decisions, stakeholder communication |
| **ENG** | Engineering Lead - mobile (React Native), server (Fastify/Node), DB (SQLite/PostgreSQL) |
| **QA** | QA Engineer - test planning, manual device testing, regression verification |
| **OPS** | DevOps Engineer - CI/CD pipelines, VPS management, server deployments, monitoring |
| **DES** | Product Designer - UX flows, design specs, UI review |

> **R** = Responsible (does the work) | **A** = Accountable (final decision) | **C** = Consulted | **I** = Informed

---

## RACI Table

| Activity | PM | ENG | QA | OPS | DES |
|----------|----|-----|----|-----|-----|
| **Discovery & Scoping** | | | | | |
| User problem identification | A | C | C | I | C |
| Feature scoping and acceptance criteria | R/A | C | C | I | C |
| UX flow design | C | C | I | I | R/A |
| Technical feasibility assessment | C | R/A | I | C | I |
| **Design & Planning** | | | | | |
| Design spec creation | C | R/A | I | I | C |
| Implementation plan creation | I | R/A | C | C | I |
| Design Risk Brief (DB, LLM, sync risk) | C | R/A | C | C | I |
| Sprint planning and estimation | A | R | C | C | I |
| **Development** | | | | | |
| Mobile feature development (React Native) | I | R/A | I | I | I |
| Server-side development (Fastify/Node) | I | R/A | I | I | I |
| DB schema migration | I | R/A | C | I | I |
| LLM prompt engineering | C | R/A | I | I | I |
| Unit test authoring | I | R/A | C | I | I |
| **Testing & Validation** | | | | | |
| Test plan creation | C | C | R/A | I | I |
| Manual QA on physical Android device | I | C | R/A | I | I |
| Regression testing | I | C | R/A | I | I |
| SMS parsing accuracy spot-check | C | C | R/A | I | I |
| Staging environment smoke test | C | C | R/A | R | I |
| **CI/CD & Deployment** | | | | | |
| GitHub Actions pipeline configuration | I | C | I | R/A | I |
| Dev server deployment (`serverb`) | I | C | I | R/A | I |
| Go/No-Go decision | A | C | C | C | I |
| Production server deployment (`servera`) | I | C | I | R/A | I |
| Signed APK build and GitHub Release | I | C | I | R/A | I |
| **Post-Launch** | | | | | |
| Production log monitoring (30 min) | I | C | I | R/A | I |
| Rollback decision | A | C | C | C | I |
| Rollback execution | I | C | I | R/A | I |
| Release notes and user communication | R/A | C | I | I | I |
| Sprint retrospective facilitation | R/A | C | C | C | C |
| RAID log update | R/A | C | I | C | I |

---

## Notes

- Go/No-Go is a formal gate owned by PM - requires QA sign-off and OPS confirmation that all env vars and infrastructure checks pass
- Engineering is sole implementer of DB migrations - any schema change must be reviewed in Design Risk Brief before development starts
- DevOps owns both server environments; no direct production deployment happens without OPS involvement
