# Design Risk Brief - FiSense

**Purpose:** Flag integration complexity and technical risk during design reviews, before engineering begins implementation.  
**When to complete:** Any feature touching external APIs, DB schema, LLM prompt, encryption, or sync payload.  
**Owner:** Engineering Lead (completes) + PM (reviews and gates)

---

## Brief Header

| Field | Detail |
|-------|--------|
| **Feature name** | [e.g. Cash Account, Reparse SMS Button] |
| **Author** | [Engineering Lead name] |
| **Date** | [YYYY-MM-DD] |
| **Reviewed by** | [PM name] |
| **Review type** | [ Design Review / Pre-implementation / Pre-deploy ] |
| **Overall risk level** | [ Low / Medium / High / Critical ] |

---

## 1. Feature Summary

_What does this feature do and what problem does it solve? Two to three sentences._

---

## 2. Integration Touch Points

List every system this feature reads from, writes to, or depends on:

| Touch Point | Type | Change Type | Risk if wrong |
|-------------|------|-------------|---------------|
| `transactions` SQLite table | Internal DB | New column added | Migration ordering error → app crash on launch for all users |
| `accounts` SQLite table | Internal DB | Balance mutation | Non-atomic write → cash balance drift across sessions |
| `/parse/cloud` server endpoint | External LLM API | Prompt change | Regression in existing SMS parsing accuracy |
| `SyncPayload` (server pull) | Internal sync protocol | New field | Server/client version mismatch → missing or corrupted data on sync |
| [Add your own] | | | |

---

## 3. DB Migration Risk _(Engineering Lead completes)_

| Question | Answer |
|----------|--------|
| Does this release add a new DB column? | [ Yes / No ] |
| Is the column nullable or has a DEFAULT value? | [ Yes - safe / No - risky on upgrade ] |
| Is the new migration entry at the END of the MIGRATIONS array? | [ Yes / No ] |
| Is the SCHEMA constant updated for fresh install? | [ Yes / No ] |
| Is `verifySchema` updated with the new column? | [ Yes / No ] |
| Tested on upgrade from previous installed version? | [ Yes / No / Pending ] |
| Tested on clean fresh install? | [ Yes / No / Pending ] |

**Known failure mode:** Inserting a migration at the wrong array index causes users at the current DB version to skip it entirely. Result: app crashes with "DB schema mismatch" on next launch. Always append to the end of the array.

**Engineering sign-off:** [ ] All migration risks addressed

---

## 4. LLM Prompt Risk _(Engineering Lead completes)_

_Skip if this feature does not change the system prompt or SMS parsing logic._

| Question | Answer |
|----------|--------|
| Does this change `buildSystemPrompt`? | [ Yes / No ] |
| Does this change `buildUserPayload`? | [ Yes / No ] |
| Does the new rule conflict with or override an existing rule? | [ Yes - describe / No ] |
| Tested with real SMS samples that previously parsed correctly? | [ Yes / No ] |
| Regression tested - existing passing SMS samples still parse correctly? | [ Yes / No ] |
| LLM provider tested (OpenRouter + Groq)? | [ Yes / No ] |

**Known failure mode:** Prose-style prompt rules are interpreted inconsistently. Use numbered priority lists. Ambiguous wording causes models to pick balance-labeled amounts or bank sender IDs as transaction amounts/merchants.

**Engineering sign-off:** [ ] Prompt changes tested and regression-clean

---

## 5. Sync & Encryption Risk _(Engineering Lead completes)_

_Skip if this feature does not change SyncPayload, encryption, or multi-device sync._

| Question | Answer |
|----------|--------|
| Does this change the `SyncPayload` schema? | [ Yes / No ] |
| Is any new field optional (backward compatible with older clients)? | [ Yes / No ] |
| Are server-side normalize functions updated (`normalizeCategory`, `normalizeTransactionType`)? | [ Yes / No ] |
| Does this change anything in the `encrypt`/`decrypt` path? | [ Yes / No ] |
| Multi-device sync tested (sign in on second device, verify data is consistent)? | [ Yes / No / Pending ] |

**Engineering sign-off:** [ ] Sync risks addressed

---

## 6. Cash Account Integrity Risk _(Engineering Lead completes)_

_Complete if this feature creates, modifies, or deletes `Loan`, `LoanRepay`, `Lend`, or `LendReturn` transactions._

| Question | Answer |
|----------|--------|
| Are all cash balance mutations inside a `BEGIN/COMMIT` atomic block? | [ Yes / No ] |
| Is `cashDeltaForCategory` used for every category-aware DB mutation? | [ Yes / No ] |
| Does `upsertTransactionBatch` (server pull path) trigger `recomputeCashBalance`? | [ Yes / No ] |
| Tested: changing a loan transaction's category correctly adjusts cash balance? | [ Yes / No / Pending ] |
| Tested: deleting a loan transaction correctly reverses the cash delta? | [ Yes / No / Pending ] |

**Engineering sign-off:** [ ] Cash account integrity verified

---

## 7. Risk Summary

| # | Risk | Severity | Mitigation | Owner |
|---|------|----------|------------|-------|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

---

## 8. PM Go / Hold Decision

**Engineering Lead assessment:** [ Go / Hold ]  
**PM decision:** [ Go / Hold ]  
**Condition to proceed (if Hold):** ___  
**Date cleared:** ___
