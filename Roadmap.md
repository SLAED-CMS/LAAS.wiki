# LAAS CMS — Full Roadmap

## From Prototype to Production-Ready Mature Platform

This document describes the **complete development stages of LAAS CMS** — from initial framework to stable v2.0+ platform.

**Core focus:** Security, predictability, maintainability, architectural clarity.

---

# v0.x — Foundation & Architecture

## v0.1 — Project Skeleton

**Goal:** Minimal yet correct foundation.

- PHP 8.4+ with strict types
- MySQL/MariaDB database
- Framework-less, pure PHP architecture
- Request lifecycle: Kernel → Router → Controller → View
- Composer autoloading
- HTML strictly in themes/
- Initial routes: `/` and `/api/v1/ping`
- Directory structure foundations
- Nginx/Apache rewrite-ready

**Result:** Project runs with fixed architecture.

---

## v0.2 — Security Foundation

**Goal:** Establish secure baseline.

- Middleware pipeline processing
- Session hardening:
  - HttpOnly flag
  - SameSite=Lax policy
- Security headers:
  - Content Security Policy (CSP)
  - X-Frame-Options
  - X-Content-Type-Options
- Centralized error handling
- Monolog logging integration
- No stacktrace leaks in production

---


**Goal:** Protect against common attacks.

- CSRF middleware protection
- CSRF token refresh endpoint (`/csrf`)
- Rate limiting middleware
- Atomic file locking (flock)
- X-Forwarded-For distrust by default

---

## v0.4 — Template Engine (HTML-first)

**Goal:** Separate HTML from PHP logic completely.

- Custom template engine with:
  - Template inheritance (extends, blocks)
  - Conditional rendering (if/foreach)
  - Template inclusion
- Auto-escaping by default
- Raw output only when explicit
- Template caching and compile-once strategy
- CLI cache management commands

---

## v0.5 — i18n / L10n

**Goal:** Multilingual support without complexity.

- LocaleResolver for language detection
- Translator service
- Multi-level translation support:
  - Core translations
  - Module translations
  - Theme translations
- Key fallback mechanism
- Language selection via Cookie + URL parameter
- Support for 15+ languages (including non-Latin scripts)

---

## v0.6 — Database & Migrations

**Goal:** Controlled schema evolution.

- DatabaseManager with PDO abstraction
- Migration system with version tracking
- Migration status and execution commands
- SQLite compatibility for testing
- SettingsRepository for configuration storage
- Migration status / up

**Goal:** Flexible yet secure modularity.

- Module registry table
- Enable/disable modules via database
- Fallback to configuration when database unavailable
- Module metadata (module.json)
- Internal vs feature module distinction

---

## v0.8 — Users & Auth

**Goal:** Complete authentication system.

- Users module
- Password hashing
- Login / logout
- Auth middleware
- NullAuth fallback when database unavailable
- Safe admin user seeding

---

## v0.8.1 — Auth Security Hardening

**Goal:** Harden sessions and login security.

- Session regeneration on login
- Safe admin user seeding
- Login rate limiting
- Localized error messages

---

## v0.9 — RBAC

**Goal:** Role-based access control system.

- Roles management
- Permissions system
- Role-user and permission-role relationships
- RBAC middleware enforcement
- Admin permission seeding

---

# v1.x — CMS Features & Production Hardening

## v1.0 — Admin Shell

**Goal:** Unified admin panel interface.

- Admin module
- Admin layout template
- Navigation system
- RBAC enforcement in UI

---

## v1.1 — Users UI

**Goal:** User management interface.

- Admin UI for user management
- Forms with validation
- RBAC-aware actions
- Bootstrap 5 + HTMX

---

## v1.2 — Pages Module

**Goal:** Content management system.

- Pages database schema
- Slug-based URL routing
- Reserved slug protection
- Published/draft status
- Frontend rendering
- Admin CRUD interface

---

## v1.3 — Core Hardening

**Goal:** Core framework stability.

- Environment variable management (Dotenv)
- Configuration validation
- PHPUnit test setup
- Core framework tests
- Deterministic testing (no NOW() in tests)

---

## v1.4 — Validation Layer

**Goal:** Unified input validation.

- Validator service
- ValidationResult object
- Validation rules
- Localized error messages
- HTTP 422 responses for HTMX

---

## v1.5 — Menu / Navigation

**Goal:** Managed navigation system.

- Menu management database
- Menu items with hierarchy
- RBAC integration
- Template menu helper
- Admin UI

---

## v1.6 — Menu Polish + Audit Log

**Goal:** Admin panel maturity.

- Menu UX improvements
- Audit module (internal)
- Audit event viewer UI
- Audit filtering
- Read-only audit access

---

## v1.7 — DevTools

**Goal:** Safe developer experience.

- DevTools debug panel
- Request inspection
- Database query logging
- Sensitive data masking
- Debug-only access control

### v1.7.1 — DevTools Polish
- X-Request-Id
- Log correlation
- Top slow queries
- Unified messages + spinners
- DEVTOOLS.md

---

## v1.8 — Media / Uploads

**Goal:** Secure file management.

### v1.8.0 — Media Security Core
- Media module
- Storage abstraction (local)
- Hardened upload pipeline
- Quarantine flow
- MIME allowlist + sniffing
- SHA-256 deduplication
- Secure serving headers
- RBAC permissions (media.view/upload/delete)
- Audit integration

### v1.8.1 — Media UX + Polish
- Bootstrap 5 + HTMX admin UI refinements
- Preview badges
- Row flash highlight
- HTMX loading polish
- Updated documentation

### v1.8.2 — Upload Protections
- Upload rate limiting (per-IP/per-user)
- Early Content-Length checks
- Slow upload protection
- Size validation hardening
- Localized errors

### v1.8.3 — Media Hardening Final
- ClamAV scan (feature flag, fail-closed)
- Per-MIME size limits
- Upload rate limit (media_upload bucket)
- ZIP-bomb protection
- Media DevTools panel

---

## v1.9 — Media Transforms

**Goal:** Professional image handling.

### v1.9.0 — Thumbnails
- Pre-generated image thumbnails (sm/md/lg)
- Secure thumb serve endpoint
- Cache headers
- CLI sync command for missing variants

### v1.9.1 — Media Picker
- Reusable HTMX modal picker
- Thumbnail preview
- Selection event
- Admin integration

### v1.9.2 — Image Hardening
- Max pixels guard
- Decode safety
- Deterministic thumbnail output
- Metadata stripping
- DevTools thumb visibility

---

## v1.10 — Advanced Storage

**Goal:** Enterprise-grade cloud storage.

### v1.10.0 — Public Media + Signed URLs
- Public access modes (private/all/signed)
- Signed URLs for media/thumbnails
- Admin public toggle
- Signed URL issuance

### v1.10.1 — S3-Compatible Storage
- S3/MinIO disk support (SigV4)
- Proxy serving
- Media uploads and thumbs on selected disk
- DevTools storage metrics
- Masked object keys

---

## v1.11 — Stability & Ops

**Goal:** Production readiness.

### v1.11.0 — Foundation
- `/health` endpoint
- Read-only maintenance mode
- Backup/restore CLI
- Config sanity checks
- Ops documentation

### v1.11.1 — Ops Safety Polish
- Health safe mode + write-check flag
- Read-only whitelist
- HTMX handling for read-only mode
- Anti-spam logging for health/config errors

### v1.11.2 — Backup/Restore Hardening
- Backup inspect command
- Checksum validation
- Double-confirm restore
- Production safety guard
- mysqldump + PDO backup drivers
- Rollback on failure

### v1.11.3 — Production Docs & Upgrade Path
- Production checklist
- Ops guidance
- Upgrade path documentation
- Rollback strategy
- Known limitations document

---

## v1.12 — CI / QA / Release Engineering

**Goal:** Quality automation.

- GitHub Actions CI/CD
- PHPUnit test framework
- Code linting
- Smoke testing
- Release automation

---

## v1.13 — Performance & Cache

**Goal:** Consistent performance.

- Menu caching
- Settings caching
- Template warmup
- Cache invalidation

---

## v1.14 — Search

**Goal:** Improved user experience.

- Page content search
- Media file search
- Admin panel search
- HTMX live search

---

## v1.15 — RBAC & Audit Maturity

**Goal:** Enterprise-grade access control.

- Permission grouping
- Role cloning
- Advanced audit filtering
- Audit data export

---

# v2.0 — Stable Release

## v2.0.0 — Stable CMS Release

**Project milestone: Stable release.**

### Definition of Done
- Production-ready operations
- Comprehensive operational documentation
- All CI/CD tests passing
- No architectural debt
- No debug features in production
- Tested backup and restore
- Predictable upgrade path

### v2.0.0 Guarantees
- Architecture is locked
- API contracts are stable
- Backward compatibility guaranteed
- Debug features excluded from production

---

# v2.x — Mature Platform

## v2.1 — UX & Operational Transparency

**Goal:** Enhanced administration experience.

### v2.1.0 — Config Snapshot
- `config:export` CLI command
- Safe JSON export of runtime configuration
- Sensitive data redaction
- Storage, media, and security flags included
- Useful for support and environment comparison

### v2.1.1 — Global Admin Search
- Unified search across admin panel
- Pages, Media, and Users search
- HTMX live search with debouncing
- Safe HTML highlighting
- Permission-aware results
- Quick navigation for administrators

---

## v2.2 — Control & Guarantees

**Goal:** Architecture control and protection.

### v2.2.0 — RBAC Diagnostics
- Permission introspection tools
- Permission diagnostics: who, why, which roles
- Admin diagnostics page
- Effective permissions display with explanations
- Audit events for diagnostics access
- Clear permission diagnostics

### v2.2.1 — Contract Tests
- Contract test base for module discovery
- Storage and media contract tests
- Core invariant protection
- Foundation for third-party modules
- v2.0 architecture protection

---

## v2.3 — API & Security Hardening

**Goal:** REST API, security review, DevTools maturity.

### v2.3.0-10 — API v1 & Changelog Module
- REST API v1 with Bearer token authentication
- API token management UI (`/admin/api/tokens`)
- Token rotation with audit trail
- CORS allowlist for API
- Dedicated API rate limiting
- Git-based changelog module (GitHub API or local git)
- Changelog admin UI

### v2.3.11-18 — Security Hardening
- **v2.3.11**: Stored XSS protection (server-side HTML sanitization)
- **v2.3.12-14**: RBAC hardening (`users.manage`, `admin.modules.manage`, `admin.settings.manage`)
- **v2.3.15**: SSRF protection for GitHub changelog
- **v2.3.16-18**: Menu URL injection prevention (scheme allowlist validation)
- **v2.3.17**: Final security audit closure

### v2.3.19-28 — DevTools & Performance
- Request-scope caching for current user and modules
- DevTools duplicate query detector
- Terminal UI with Bluloco theme
- Compact profiler layouts
- Performance optimization (duplicate query reduction)
- Overview-first profiler design

---

## v2.4 — Complete Security Stack

**Goal:** Enterprise-grade authentication and complete security audit closure.

### v2.4.0 — Security Implementation

**Release Date:** January 2026

**Key Features:**

- **2FA/TOTP** — RFC 6238 time-based one-time passwords
  - 30-second time windows with 6-digit codes
  - QR code enrollment with secret display
  - 10 single-use backup codes (bcrypt hashed)
  - Backup code regeneration
  - Grace period for clock skew
  - User-controlled opt-in

- **Self-Service Password Reset** — Secure email token flow
  - 32-byte cryptographically secure tokens
  - 1-hour token expiry with automatic cleanup
  - Rate limiting: 3 requests per 15 minutes per email
  - Single-use tokens (deleted on reset)
  - Email validation

- **Session Timeout Enforcement**
  - Configurable inactivity timeout (default: 30 minutes)
  - Automatic logout with flash message
  - Session regeneration on login
  - Last activity tracking

- **S3 Endpoint SSRF Protection**
  - HTTPS-only requirement (except localhost)
  - Private IP blocking (10.x, 172.16-31.x, 192.168.x, 169.254.x)
  - Link-local blocking (169.254.x - AWS metadata)
  - DNS rebinding protection
  - Direct IP detection before DNS resolution
  - Private IP validation first, then HTTPS

**Database migrations:**
- `password_reset_tokens` table
- New `users` columns: `totp_secret`, `totp_enabled`, `backup_codes`

**Security Score:**
- **99/100 (Outstanding)**
- All High and Medium findings resolved
- Full audit report: [docs/IMPROVEMENTS.md](IMPROVEMENTS.md)

**Test Coverage:**
- 283/283 tests passing
- 681 assertions
- 100% security-critical code coverage

**Backward Compatibility:**
- Full backward compatibility maintained
- 2FA opt-in per user (not globally enforced)
- Session timeout is configurable
- No breaking changes

---

# v3.x — Frontend-Agnostic Architecture

## v3.0.0 — Frontend-Agnostic Platform

**Goal:** Decouple backend and UI without breaking v2.x compatibility.

- **RenderAdapter v1** — Unified rendering layer for HTML and JSON
- **Content negotiation** — Accept header and ?format parameter
- **Headless mode** — JSON by default for API-first applications
- **Problem Details (RFC 7807)** — Structured JSON error responses
- **ViewModels** — Data normalization for consistent presentation
- **Redis sessions** — Optional Redis session support with fallback
- **Trust proxy configuration** — Secure proxy handling

**Status:** Released (v3.0.0)

---

# v4.x — AI Runtime & Safety

## v4.0.0 — Safe AI Integration

**Goal:** Human-in-the-loop AI workflows without compromising security.

- **SanitizedHtml Trust Marker** — Raw output control with audit events
- **AI Proposal/Plan Workflows** — Read-only UI, CLI apply
- **Template Raw Guard** — strict/escape/allow modes
- **Centralized Security Allowlists**
- **Diff Viewer & Dev Autopilot Preview**

**Status:** Released (v4.0.0)

## v4.0.20 — Service Layer & DI Container

- **DI Container MVP** — Explicit bindings, no autowiring
- **Service Layer** — PagesService, MediaService, UsersService, etc.
- **Admin UX tools** — Command Palette, Blocks Studio MVP

**Status:** Released (v4.0.20)

## v4.0.40+ — Core Infrastructure

- **Route Cache** — FastRoute cached dispatcher with fingerprint invalidation
- **Cache Interface** — CacheInterface + FileCache
- **Event Dispatcher** — SimpleEventDispatcher with RequestEvent/ResponseEvent
- **Theme API v2** — ThemeRegistry + TemplateResolver

**Status:** Released (v4.0.59)

## v4.0.60+ — Bootstrap Pipeline

- **Bootstrap Pipeline** — Security → Observability → Modules → Routing → View (opt-in)
- **Module Lifecycle Takeover** — ModuleLifecycleInterface for advanced modules
- **CLI Tools** — boot:dump, boot:check for bootstrap inspection

**Status:** Released (v4.0.81)

---

## Summary

LAAS CMS journey from v0.1 to v4.0.81:
- From concept
- To working CMS
- To stable v2.0
- To **reliable, predictable, maintainable platform**
- To **enterprise-grade security with 99/100 score**

### Development Principles:
- Framework-free
- No chaos
- No magic
- Security and operations first
- Control over automation
- Honest limitations
- Respect for administrators and DevOps teams

### What Distinguishes LAAS CMS:
- Minimal magic
- Predictable behavior
- Architectural guarantees (contract tests)
- Transparent diagnostics
- Production-first approach
- Enterprise-grade security (2FA, password reset, session timeout, SSRF protection)
- Outstanding security score: 99/100

**v2.4.0 — A mature, secure, enterprise-level CMS platform confident to maintain for years.**
**v3.0.0 — Frontend-agnostic architecture allowing UI evolution independent of backend.**
**v4.0.0 — Safe AI runtime with human-in-the-loop workflows and audit trails.**
**v4.0.81 — Bootstrap pipeline, event system, route cache, Theme API v2.**

**Last updated:** January 23, 2026
