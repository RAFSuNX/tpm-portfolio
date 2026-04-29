# Vendor / API Integration Tracker - FiSense

**Last Updated:** 2026-04-29  
**Document Owner:** Product Manager  
**Technical Owner:** Engineering Lead  
**Review Cadence:** Monthly, or when an integration incident occurs

---

## Integration Registry

### 1. OpenRouter (Primary LLM Provider)

| Field | Detail |
|-------|--------|
| **Purpose** | Cloud LLM proxy - routes SMS parsing requests to AI models |
| **Endpoint** | `https://openrouter.ai/api/v1/chat/completions` |
| **Auth method** | Bearer token - stored in `OPENROUTER_API_KEY` (server env only) |
| **Configured via** | `LLM_PROVIDER=openrouter` in server `.env` and `docker-compose.yml` |
| **Request timeout** | 12s (client) / 15s (server) |
| **Rate limiting** | Per-model limits; 429 responses handled with exponential backoff |
| **SLA** | No formal SLA - best effort |
| **Monitoring** | Server error logs; LLM parse latency tracked weekly |
| **Fallback** | Team switches `LLM_PROVIDER` to `groq` or `cerebras` - no client release required |
| **Escalation path** | openrouter.ai status page → Discord community |
| **Cost model** | Per-token; team monitors usage monthly |
| **Technical owner** | Engineering Lead |
| **Status** | [Active] - Primary provider |

---

### 2. Groq (Secondary LLM Provider)

| Field | Detail |
|-------|--------|
| **Purpose** | High-speed inference fallback when OpenRouter is degraded |
| **Auth method** | Bearer token - `GROQ_API_KEY` |
| **Configured via** | `LLM_PROVIDER=groq` |
| **SLA** | No formal SLA |
| **Fallback** | Switch to OpenRouter or Cerebras |
| **Technical owner** | Engineering Lead |
| **Status** | [Standby] - activated by DevOps on request |

---

### 3. Cerebras (Tertiary LLM Provider)

| Field | Detail |
|-------|--------|
| **Purpose** | Ultra-fast inference - tertiary fallback |
| **Auth method** | Bearer token - `CEREBRAS_API_KEY` |
| **Configured via** | `LLM_PROVIDER=cerebras` |
| **Technical owner** | Engineering Lead |
| **Status** | [Standby] |

---

### 4. Fireworks AI (Tertiary LLM Provider)

| Field | Detail |
|-------|--------|
| **Purpose** | Additional LLM provider option |
| **Auth method** | Bearer token - `FIREWORKS_API_KEY` |
| **Configured via** | `LLM_PROVIDER=fireworks` |
| **Technical owner** | Engineering Lead |
| **Status** | [Standby] |

---

### 5. Google Identity Platform (OAuth)

| Field | Detail |
|-------|--------|
| **Purpose** | Google Sign-In authentication for mobile users |
| **Server usage** | ID token verification via `google-auth-library` |
| **Mobile usage** | `@react-native-google-signin/google-signin` - Credential Manager API |
| **Auth method** | `GOOGLE_CLIENT_ID` env var on server; web client ID in mobile BuildConfig |
| **GCP project** | `fisense-493008` |
| **SLA** | Google Cloud - 99.95% uptime |
| **Fallback** | Email OTP login remains fully functional |
| **Escalation path** | Google Cloud Console → Support → Account Manager |
| **Technical owner** | Engineering Lead |
| **Business owner** | PM |
| **Status** | [Active] |

---

### 6. ExchangeRate-API (FX Rates)

| Field | Detail |
|-------|--------|
| **Purpose** | Live exchange rates for foreign-currency transaction conversion |
| **Endpoint** | `https://open.er-api.com/v6/latest/{base}` |
| **Auth method** | None (public free API) |
| **Caching** | 24-hour Redis cache per base currency - minimizes upstream calls |
| **SLA** | No formal SLA |
| **Failure behavior** | Last cached rate served; transaction flagged `pending_fx` for background retry |
| **Escalation path** | er-api.com support email |
| **Technical owner** | Engineering Lead |
| **Status** | [Active] |

---

### 7. FastSpring (Subscription Billing)

| Field | Detail |
|-------|--------|
| **Purpose** | Premium subscription purchase and lifecycle management |
| **Integration type** | Webhook - `POST /webhooks/fastspring` |
| **Auth method** | HMAC-SHA256 signature verification - `FASTSPRING_WEBHOOK_SECRET` |
| **Events handled** | `subscription.activated`, `subscription.charge.completed`, `subscription.deactivated`, `subscription.charge.failed` |
| **SLA** | FastSpring merchant agreement SLA |
| **Escalation path** | FastSpring merchant dashboard → Support ticket → Account Manager |
| **Business owner** | PM |
| **Technical owner** | Engineering Lead |
| **Status** | [Active] |

---

### 8. SMTP Provider (Email OTP)

| Field | Detail |
|-------|--------|
| **Purpose** | Deliver 6-digit OTP login codes to users |
| **Config** | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` |
| **OTP TTL** | 10 minutes |
| **Max failed attempts** | 5 (enforced atomically via Redis Lua script) |
| **Fallback** | Google Sign-in remains available |
| **Escalation path** | SMTP provider support portal |
| **Technical owner** | Engineering Lead |
| **Business owner** | PM |
| **Status** | [Active] |

---

### 9. NuExtract GGUF (On-Device AI Model)

| Field | Detail |
|-------|--------|
| **Purpose** | Privacy-first on-device SMS parsing - raw SMS never leaves the device |
| **Model** | NuExtract-1.5-tiny Q4_K_M (~491MB) |
| **Distribution** | CDN (`cdn.fisense.cc/model/llm.gguf`) - user downloads on first use |
| **Update mechanism** | `GET /model/version` - app polls for new version; prompts user to re-download |
| **Feature gate** | Opt-in beta - user enables in Settings |
| **Fallback** | Cloud LLM (`/parse/cloud`) handles incomplete local extractions |
| **Technical owner** | Engineering Lead |
| **Status** | [Beta] |

---

### 10. Oracle Cloud (VPS Hosting)

| Field | Detail |
|-------|--------|
| **Purpose** | Hosts both production and dev server containers (Fastify + PostgreSQL + Redis) |
| **Prod server** | `servera` - `ssh servera` - 129.80.228.8 |
| **Dev server** | `serverb` - `ssh serverb` |
| **Spec** | 960MB RAM, 1 OCPU (Always Free tier) |
| **Proxy** | Cloudflare - Full SSL, A record → 129.80.228.8 |
| **Known ops debt** | iptables rules don't persist on reboot; Docker Compose not set to auto-start on reboot |
| **SLA** | Oracle Always Free - best effort; no uptime guarantee |
| **Escalation path** | Oracle Cloud Console → Support Request |
| **DevOps owner** | DevOps Engineer |
| **Status** | [Active] |

---

## Integration Health Summary

| Integration | Status | Last Incident | Next Review |
|-------------|--------|--------------|-------------|
| OpenRouter | [Active] | Apr 2026 - `LLM_PROVIDER` missing from docker-compose | May 2026 |
| Groq | [Standby] | None | May 2026 |
| Google OAuth | [Active] | None | May 2026 |
| ExchangeRate-API | [Active] | None | May 2026 |
| FastSpring | [Active] | None | May 2026 |
| SMTP | [Active] | None | May 2026 |
| NuExtract CDN | [Beta] | None | May 2026 |
| Oracle Cloud VPS | [Active] | None | May 2026 |
