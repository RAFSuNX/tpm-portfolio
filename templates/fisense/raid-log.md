# RAID Log - FiSense

**Project:** FiSense - AI-Powered Financial SMS Tracker  
**Last Updated:** 2026-04-29  
**Owner:** Product Manager  
**Review Cadence:** Weekly, every Monday standup

---

## Legend

| Status | Meaning |
|--------|---------|
| [Open] | Unresolved, needs action |
| [Monitoring] | Tracked, mitigation in place |
| [Closed] | Resolved |

---

## Risks

| ID | Risk | Probability | Impact | Mitigation | Owner | Status |
|----|------|-------------|--------|------------|-------|--------|
| R-01 | OpenRouter changes pricing or deprecates a model mid-sprint, breaking cloud LLM parsing for all users | Medium | High | Engineering has abstracted provider behind `LLM_PROVIDER` env var - team can switch to Groq/Cerebras/Fireworks without a client release | Engineering Lead | [Monitoring] |
| R-02 | Production VPS (960MB RAM, 1 OCPU) OOM-killed under traffic spike - all three containers go down | Medium | High | Docker memory limits enforced (256MB API); rate limiting on all endpoints; Redis caching reduces upstream calls | DevOps | [Monitoring] |
| R-03 | React Native old-arch dependency (`llama.rn`) blocks adoption of RN new architecture - accumulating tech debt | High | Medium | Version pins documented; cloud AI mode serves as full fallback if local model breaks; upgrade evaluated each quarter | Engineering Lead | [Monitoring] |
| R-04 | Google Play policy change requiring target SDK bump could revoke SMS read permission or background processing | Low | High | Monitor Android policy changelog monthly; GitHub Releases sideload path maintained as distribution fallback | PM | [Open] |
| R-05 | FastSpring webhook HMAC bypass could grant unauthorized premium access | Low | Critical | `timingSafeEqual` in place; secret never in codebase; webhook endpoint covered by automated tests | Engineering Lead | [Closed] |

---

## Assumptions

| ID | Assumption | Basis | Validation Date | Status |
|----|-----------|-------|-----------------|--------|
| A-01 | Bank SMS messages from target markets (BD, IN, UK) follow parseable patterns with amount and balance labeled separately | SMS samples collected from beta users | 2026-04-27 | [Monitoring] - lakh format and ambiguous wording edge cases found and addressed in prompt |
| A-02 | Android sandbox adequately protects local SQLite data on non-rooted devices | Android security model documentation | 2026-01-01 | [Validated] |
| A-03 | Cloud LLM p95 latency stays under 10s - client timeout is set to 20s | Observed in staging and production environments | 2026-04-01 | [Monitoring] |
| A-04 | Users will grant SMS read permission upon first launch | Core UX assumption - app value depends on it | Ongoing | [Monitoring] - SMS skip/defer flow implemented as graceful fallback |
| A-05 | AES-256-GCM client-side encryption with BIP39 seed phrase is sufficient for financial data at rest on server | Security design review with team | 2026-02-01 | [Validated] |

---

## Issues

| ID | Issue | Date Raised | Severity | Resolution | Status |
|----|-------|-------------|----------|------------|--------|
| I-01 | LLM returning amount=40 instead of 140,010 for BDT SMS formatted in lakh notation (`Tk. 1,40,010 Withdrawal / Tk. 40 Balance`) | 2026-04-29 | High | Engineering rewrote system prompt with numbered priority rules; explicit lakh number format conversion rule added | [Closed] |
| I-02 | Cash account balance drifting when user changed category of a loan transaction - no compensating update to `accounts` table | 2026-04-28 | High | Engineering wrapped all category-change DB functions in atomic transactions with delta compensation | [Closed] |
| I-03 | `LLM_PROVIDER` env var missing from `docker-compose.yml` - server silently rejected all LLM parse requests in production | 2026-04-29 | High | DevOps added `LLM_PROVIDER` to docker-compose environment block and both server `.env` files | [Closed] |
| I-04 | DB migration for `reparse_count` column inserted at wrong index - users already at DB version 22 skipped the migration entirely, causing app crash on launch | 2026-04-29 | High | Engineering added catch-up migration at correct position; SCHEMA constant updated for fresh installs | [Closed] |
| I-05 | Sign-out (`clearAllData`) did not clear `sms_daily_parse_count` - new user logging into a shared device could inherit previous user's daily parsing quota | 2026-04-28 | Medium | Engineering added `DELETE FROM sms_daily_parse_count` inside the atomic clear block | [Closed] |

---

## Dependencies

| ID | Dependency | Type | Provider | Required By | Risk if Unavailable | Fallback |
|----|-----------|------|----------|-------------|---------------------|---------|
| D-01 | OpenRouter API | External | OpenRouter.ai | Cloud LLM SMS parsing for all users | Parsing queue backs up; user transactions not extracted | Engineering switches `LLM_PROVIDER` to Groq or Cerebras |
| D-02 | Google Play Services (Auth) | Platform | Google | Google Sign-In on Android | Users cannot sign in with Google | Email OTP login path unaffected |
| D-03 | FastSpring | External | FastSpring Inc. | Premium subscription billing | Existing subscribers unaffected; no new purchases possible | PM manually adjusts tier in DB as temporary fix |
| D-04 | ExchangeRate-API (er-api.com) | External | ExchangeRate-API | FX rate conversion for foreign-currency transactions | Last cached rate used (24h TTL); transactions flagged `pending_fx` for auto-retry | Cached rate; pending_fx retry queue |
| D-05 | GitHub Actions | Internal CI/CD | GitHub | Signed APK builds and releases | Team builds APK locally with Gradle as manual fallback | `./gradlew assembleRelease` with local keystore |
