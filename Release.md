# LAAS CMS — Release History
## v0.1 → v2.4.0 (For Humans, Not Robots)

This document is the **story of LAAS CMS growing up**:
from early prototype to mature, production-ready platform with enterprise-grade security.

No marketing. No fluff. About what **really appeared and why**.

---

## 🌱 v0.x — Birth of an Idea

### v0.1 – v0.9 (Prehistory)
**Status:** prototype / research

- Kernel → Router → Controller → View
- Framework-free philosophy (intentionally)
- Modular architecture
- HTML-first approach
- Bootstrap as UI foundation
- First admin screens

📌 *Goal:* Prove that a simple CMS without frameworks is viable.

---

## 🚧 v1.0 – v1.6 — System Foundation

### Key Milestones
- RBAC (roles and access control)
- Audit Log (activity logging)
- i18n (internationalization)
- Admin / Frontend separation
- DevTools (development only)
- Validation layer
- CLI and migrations

📌 *System became usable as a CMS, not just a demo.*

---

## 🖼 v1.7 – v1.9 — Media as Full Feature

### v1.7.x
- DevTools polish
- Admin UI improvements

### v1.8.x — Media Uploads
- Secure uploads:
  - MIME sniffing (type detection)
  - Quarantine flow
  - Size restrictions
  - ClamAV integration (antivirus)
- SHA-256 hashing + deduplication
- RBAC + Audit for media
- HTMX interface

### v1.9.x — Media Processing
- Pre-generated thumbnails (sm/md/lg)
- Deterministic output
- Image protection (metadata stripping, pixel limit)
- Media Picker (reusable HTMX component)

📌 *Media stopped being a "bolted-on feature" — became a strong point of CMS.*

---

## ⚙️ v1.10 – v1.11 — Production Readiness

### v1.10.x — Cloud Storage
- Public media mode
- Signed URLs (temporary access to private files)
- S3 / MinIO driver
- SigV4 authentication

### v1.11.0 — Operational Stability
- `/health` endpoint
- Read-only mode (for maintenance)
- Backup / Restore via CLI
- Configuration validation
- Parallel restore protection

### v1.11.1 – v1.11.3 — Production Hardening
- Security operations polish (dry-run, confirmations)
- Backup/restore hardening (checksums, rollback)
- Production documentation (deployment checklist)
- Update path (versioning, migrations)
- Known limitations (honest about boundaries)

📌 *System became safe for real production.*

---

## 🤖 v1.12 — CI / QA / Release Automation

**Code quality automation and control.**

- GitHub Actions CI
  - PHPUnit tests
  - PHP-CS-Fixer linter
  - SQLite smoke tests
- CLI command `ops:check`
- Release automation from git tags
- Auto-generated release notes from VERSIONS.md

📌 *Manual releases and "forgot to run tests" became history.*

---

## 🚀 v1.13 – v1.15 — Platform Maturity

### v1.13 — Performance and Caching
- File cache for settings and menu
- Cache invalidation hooks
- Per-request i18n caching
- CLI for template warmup (`templates:warmup`)
- Performance became predictable

### v1.14 — Search (Admin + Frontend)
- Page search (frontend + admin)
- Media search (admin)
- User search (admin)
- HTMX live search with debouncing
- Safe highlighting (XSS protection)
- Performance indexes

### v1.15 — RBAC and Audit Maturity
- Permission groups (module organization)
- Role cloning (quick creation)
- RBAC change audit
- Audit UI filters (user/action/dates)

📌 *CMS became convenient not just for users, but for administrators.*

---

## 🏁 v2.0.0 — Stable CMS Release

**Project milestone.**

### What v2.0 Means
- Architecture is **locked**
- Contracts are stable
- Backward compatibility guaranteed
- Debug features excluded from prod (`DevTools` only with `APP_DEBUG`)
- Release checks (CLI command `release:check`)

### Readiness Criteria
- Production-ready operations
- Backup/restore tested
- CI passing
- Full documentation
- No technical debt

📌 *From this moment, LAAS is a platform, not an experiment.*

---

## 🔧 v2.1.x — UX and Operational Transparency

### v2.1.0 — Configuration Snapshot
- CLI command `config:export`
- Safe JSON snapshot of runtime configuration
- Secret redaction (tokens, passwords)
- Useful for support and environment comparison
- Included storage/media/security flags

### v2.1.1 — Global Admin Search
- Unified search in admin (`/admin/search`):
  - Pages (title/content)
  - Media (filename/MIME)
  - Users (username/email)
- HTMX UX with live results
- Respects RBAC permissions
- Hides inaccessible sections

📌 *Admin work became faster and calmer.*

---

## 🛡 v2.2.x — Control, Guarantees and Stability

### v2.2.0 — RBAC Diagnostics
- Permission introspection (`/admin/diagnostics`):
  - Who has permissions
  - Why (through which roles)
  - Effective permissions with explanations
- Clear diagnostics without guessing
- Diagnostics access is audited

### v2.2.1 — Contract Tests
- Contract tests for:
  - Module discovery (JSON schema)
  - Storage contract (put/get/delete)
  - Media contract (serving, signed URLs)
- Protects v2.0 architecture from regression
- Foundation for third-party modules
- Guards architectural invariants

### v2.2.2 — Critical Performance
- Performance indexes:
  - Pages (slug, published_at)
  - Media (sha256, created_at)
  - Audit (user_id, created_at)
- N+1 query fixes (role batching in user list)
- Basic request caching for:
  - Settings (TTL + invalidation)
  - RBAC permissions (cache)
  - Menu (with locale awareness)
- Query count control in tests

### v2.2.3 — OPcache Documentation + Deployment Process
- OPcache recommendations for production (`docs/OPCACHE.md`)
- Secure PHP-FPM deployment process (`docs/DEPLOY.md`)
- Reload guide (graceful vs hard restart)
- OPcache reset() security notes
- Production deployment best practices

### v2.2.4 — Coverage Reports + CI Threshold
- PHPUnit coverage reports:
  - Clover XML (machine-readable)
  - HTML report (for humans)
- CI coverage threshold (minimum 17% line coverage)
- Coverage artifacts in GitHub Actions
- Extended tests for core and critical paths
- Coverage visualization for team

### v2.2.5 — Security Regression Test Suite
- Dedicated PHPUnit security group (`@group security`)
- Security regression tests:
  - Auth session security (rotation, rate limit)
  - CSRF protection (token validation)
  - Path traversal (media, thumbnails)
  - SQL injection (search escaping)
  - XSS (content, highlighting)
  - Upload security (MIME substitution, size limits)
  - SSRF (S3 endpoint validation)
  - Open redirect (login/logout)
  - Rate limiting (login, API)
  - RBAC compliance
  - Signed URL security (signature, expiry, scope)
  - Operations security (read-only, backup validation)
- CI task for security tests
- Security testing documentation (`docs/TESTING.md`)

### v2.2.6 — Session Abstraction
- `SessionInterface` — session contract
- `PhpSession` — production implementation
- `InMemorySession` — test implementation
- `Request::session()` — dependency injection
- Removed direct `$_SESSION` usage
- Improved testability (isolated unit tests)
- Future-ready for Redis/Memcached backends
- Migration: 46 files, +676/-393 lines

📌 *System is protected from "accidental degradation" and ready to grow.*

---

## 🎨 v2.3.x — Showcase and Feature Demonstration

### v2.3.0 — Homepage Showcase (Integration Demo)

**Homepage as full feature system demonstration.**

#### What Changed
Homepage (`/`) became a **read-only showcase** of all system capabilities:

**Demo Blocks:**
1. **System/Operations Status**
   - Version, APP_ENV, read-only mode
   - Storage driver (Local/S3)
   - Cache status
   - Media mode (private/public/signed)

2. **Pages Module**
   - Recent pages (title, slug, excerpt)
   - HTMX live search
   - Real data from PagesRepository

3. **Media Library**
   - Latest 6 media files
   - Image thumbnails
   - Badges for non-images
   - Public/private indicators

4. **Menu**
   - Real menu rendering (active state)
   - Locale awareness (i18n integration)
   - MenuService integration

5. **Search**
   - Unified frontend search
   - Results by pages + media
   - HTMX live search
   - Safe highlighting

6. **Auth/RBAC Snapshot**
   - State: guest/authorized
   - List of roles
   - Permission count
   - Action buttons (with RBAC)

7. **Audit Log**
   - Latest 5 audit events
   - Action + Actor + Time
   - Access by permission (`audit.view`)

8. **Performance Panel** (DEVELOPMENT ONLY)
   - Query count
   - Cache hits/misses
   - Render time
   - Visible only on `APP_DEBUG=true`

#### Technical Details
- **HomeController** — data aggregation through services
- **Template partials** — `home/_system.html`, `home/_pages.html`, etc.
- **Bootstrap 5 + HTMX** — responsive cards, live updates
- **RBAC compliance** — blocks hidden without permissions
- **Configuration toggles** — blocks can be disabled
- **100% read-only** — no write operations
- **No fake data** — only real modules and content

#### Why This Matters
- **Demonstration:** new users immediately see capabilities
- **Integration Test:** homepage as UX test of all modules
- **Onboarding:** quick understanding of CMS structure
- **Production Showcase:** can show clients "what's inside"

📌 *LAAS CMS now demonstrates itself without external demo pages.*

---

### v2.3.1 — Homepage UX Polish

**Visual hierarchy improvements:**
- Improved above-the-fold layout
- Status panel (health, cache, media mode)
- Pages/media blocks with live search
- Unified global search (pages + media)
- Interactive media showcase with hover effects
- Audit log with colored action badges
- Performance panel (debug only)
- Empty states for all content blocks
- Feature maturity matrix

📌 *Homepage became full system showcase.*

---

### v2.3.2 — Changelog Module

**Git integration for change history:**
- Frontend changelog feed with pagination (`/changelog`)
- Admin settings, test source, preview, cache clear
- GitHub API and local git provider with caching
- Configurable git binary path
- Improved error logging

**Why:**
- User transparency (see update history)
- Change documentation automation
- Source selection (GitHub API or local git)

📌 *Development history now available in interface.*

---

### v2.3.3-v2.3.10 — API v1 and Security

**Headless CMS and API-first approach.**

#### v2.3.3 — REST API v1 (Base Version)
- REST API v1 with unified response format
- Bearer tokens + RBAC + audit
- API rate limit bucket and CORS allowlist
- Admin UI for API token management
- Settings cache race condition fix

#### v2.3.4 — Token Revocation and Expiry
- Column `revoked_at`
- Expiry check
- Endpoint `/api/v1/auth/revoke`
- Status badges in admin

#### v2.3.5 — Authentication Audit with Spam Protection
- Audit events for token create/revoke
- Failed login attempt audit (with flood protection)
- Rate-limiting by IP/token prefix

#### v2.3.6 — Dedicated API Rate Limit Policy
- Buckets by token/IP
- Per-minute + burst configuration
- Header `Retry-After` on 429
- Headers: `X-RateLimit-Limit/Remaining/Reset`

#### v2.3.7 — Strict CORS Allowlist
- Deny by default
- Allowed origins/methods/headers, max-age
- Preflight validation (Origin + method + headers)
- Wildcard ban with Authorization

#### v2.3.8 — Secret Hygiene
- Ban logging Authorization headers
- Token masking in DevTools
- Admin token list hides hashes/plaintext (show once on create/rotate)

#### v2.3.9 — Token Rotation
- Admin action for token rotation (copy-once, optional revoke old)
- Rotation/revoke guide in API/PRODUCTION docs

#### v2.3.10 — API/Security Test Suites + CI
- PHPUnit group `@group api` (tokens, auth-errors, rate limits, CORS)
- GitHub Actions task `api-tests` (junit-api artifact)
- Updated API/security group testing documentation

**Technical Details:**
- **Authentication:** SHA-256 token hashing
- **RBAC:** Permissions `api.tokens.view`, `api.tokens.manage`, `api.tokens.revoke`
- **Rate Limiting:** 60 req/min (configurable), burst 10
- **CORS:** Strict allowlist, preflight support
- **Audit:** All token operations + failed login attempts
- **Security:** Masking, revocation, expiry, rotation

**Why This Matters:**
- **Headless CMS:** Frontend/backend separation
- **Integrations:** API for mobile apps, SPA, external services
- **Security:** Access control, audit, abuse prevention
- **Transparency:** Change history via Changelog
- **DevOps:** Monitoring, logging, health checks via API

📌 *LAAS CMS is now a full headless CMS with production-ready API.*

---

## 🛡️ v2.4.0 — Complete Security Stack (99/100)

**Enterprise-grade security: Final security audit.**

### v2.4.0 — Complete Security Findings Closure

**Status:** All High and Medium findings closed. **Security Score: 99/100 (Outstanding).**

**Core Security Features:**

#### 1. **2FA/TOTP** — Two-Factor Authentication
- RFC 6238 time-based one-time passwords
- QR code for enrollment (shows secret in Base32)
- 30-second time windows, 6-digit codes
- Grace period (±1 window) for clock skew
- 10 single-use backup codes (bcrypt-hashed)
- Backup code regeneration with old invalidation
- User-controlled opt-in (not globally enforced)
- Audit: enrollment, verification, backup code usage

**Technically:**
- `TotpService` with RFC 6238 algorithm
- QR URL for Google Authenticator/Authy
- Verification after successful password login
- Backup codes in JSON with bcrypt hashes in DB
- New columns: `totp_secret`, `totp_enabled`, `backup_codes`

#### 2. **Self-Service Password Reset** — Email-based Password Reset
- Secure email-token flow
- 32-byte cryptographically secure tokens (`random_bytes()`, hex-encoded = 64 chars)
- 1-hour token expiry with automatic cleanup
- Rate limiting: 3 requests per 15 minutes per email
- Single-use tokens (deleted on successful reset)
- Email validation before token generation
- Secure comparison via `hash_equals()`

**Technically:**
- `PasswordResetRepository` for token management
- New table `password_reset_tokens` (token, user_id, expires_at)
- `PasswordResetController` with `/password/forgot` and `/password/reset/{token}`
- `PhpMailer` for reset email sending
- Rate limiter with flock-based bucket

#### 3. **Session Timeout Enforcement** — Inactivity Timeout
- Configurable inactivity timeout (default: 30 minutes)
- Automatic logout with flash message on timeout
- Session regeneration on login (fixation prevention)
- Last activity timestamp tracking (`$_SESSION['last_activity']`)
- Config via `.env`: `SESSION_LIFETIME=1800`

**Technically:**
- Check in `SessionMiddleware`
- `last_activity` tracking on each request
- Graceful logout redirect with `session_timeout` message

#### 4. **S3 Endpoint SSRF Protection** — SSRF Defense
- HTTPS-only requirement (except localhost for dev)
- Private IP blocking:
  - 10.x.x.x (RFC 1918)
  - 172.16-31.x.x (RFC 1918)
  - 192.168.x.x (RFC 1918)
  - 169.254.x.x (AWS metadata service)
- DNS rebinding protection (resolved IP validation)
- Direct IP address detection before DNS resolution
- Validation order: private IPs first, then HTTPS

**Technically:**
- `S3Storage::validateEndpoint()` with comprehensive validation
- `filter_var()` with `FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE`
- `gethostbyname()` for DNS resolution
- Fail-closed on validation errors

---

### v2.4.0 Results

**Security Score: 99/100 (Outstanding)**
- All High findings: ✅ Closed
- All Medium findings: ✅ Closed
- Full audit report: `docs/IMPROVEMENTS.md`

**Test Coverage:**
- **283/283 tests passing** (100% success)
- **681 assertions**
- 100% security-critical code coverage

**Database Migrations:**
- 2 new migrations:
  - `20260107_000001_create_password_reset_tokens_table`
  - `20260107_000002_add_2fa_to_users_table`

**Backward Compatibility:**
- ✅ Full backward compatibility
- 2FA opt-in per user (not enforced)
- Session timeout configurable
- No breaking changes

**Why This Matters:**
- **Enterprise Ready:** Complete security stack for production
- **Compliance:** OWASP, RFC 6238 best practices
- **User Protection:** 2FA defends against credential stuffing
- **Self-Service:** Users can reset passwords without admin
- **Infrastructure Security:** SSRF protection for cloud-native deployments
- **Audit Trail:** Full security event audit

📌 *LAAS CMS now has enterprise-grade security with Outstanding 99/100 score.*

---

## 🧭 Summary: v0.1 → v2.4.0

LAAS CMS has grown from idea to mature platform:
- **65+ releases** from prototype to production
- **v0.x:** Research and proof-of-concept
- **v1.x:** Production hardening and feature maturity
- **v2.0:** Stable platform with guarantees
- **v2.1-2.2:** UX, performance, security, quality
- **v2.3:** Feature showcase + headless API + integrations
- **v2.4:** Complete security stack, 99/100 score, enterprise-ready

### What Distinguishes LAAS CMS

**Philosophy:**
- Minimal magic, maximum predictability
- Honest limitations (documented in `docs/LIMITATIONS.md`)
- Respect for admins and DevOps
- Control over chaos

**Technical Principles:**
- Framework-free (PHP 8.4+, PDO, no ORM)
- HTML-first templates (compiled to cache)
- Security first (CSRF, rate limit, RBAC, audit)
- Contract-based architecture (protected by tests)
- Read-only operations where possible
- Graceful degradation (DB/cache fallbacks)

**Operational Maturity:**
- CI/CD (GitHub Actions)
- Health checks (`/health`)
- Backup/Restore (tested and documented)
- Read-only mode (maintenance windows)
- Performance monitoring (DevTools)
- Security regression tests
- Contract tests (architectural guarantees)

**Developer Experience:**
- No build step (Bootstrap 5 + HTMX)
- Progressive HTMX enhancement
- i18n (15+ languages)
- CLI tools for all operations
- Comprehensive documentation
- Clear upgrade paths

### Who LAAS CMS Is For

✅ **Good Fit:**
- Small to medium projects
- Teams valuing simplicity and control
- Long-term projects (years)
- Admins without PHP knowledge
- DevOps wanting peace of mind

❌ **Not Suitable:**
- Enterprise with legacy requirements
- Projects needing horizontal scaling across dozens of servers (see `docs/LIMITATIONS.md`)
- Teams dependent on specific framework

### What's Next

LAAS CMS has reached maturity. Further development:
- UX improvements for existing features
- Extended security testing
- Performance optimization
- Community modules (based on contract tests)

**This is a CMS you're not afraid to maintain for years.**

---

- **Last Updated:** January 2026
- **Current Version:** v2.4.0
- **License:** MIT
- **Author:** Eduard Laas
- **E-Mail:** info@laas-cms.org
- **Website:** https://laas-cms.org
