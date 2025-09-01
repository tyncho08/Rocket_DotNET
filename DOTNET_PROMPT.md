# Enterprise LendPro Mortgage Platform Backend Modernization: .NET Core 3.1 → .NET 8 LTS

I need you to **modernize the enterprise-grade mortgage lending platform backend** from **.NET Core 3.1** to **.NET 8 LTS**, producing a **completely isolated new project** for the backend (API + background jobs + database assets) with **API compatibility preserved**. The platform powers advanced calculators, multi-step workflows, and critical business logic; accuracy and stability are non-negotiable.

---

## Project Scope & Technical Complexity

### **Current Architecture (Source)**

* **Location**: `/Users/MartinGonella/Desktop/Demos/Rocket_Nextjs/MergedApp-LendPro/`
* **Backend**: ASP.NET Core 3.1 Web API, Entity Framework Core, JWT auth, PostgreSQL
* **Ports**: Backend (5001)
* **Database**: PostgreSQL (comprehensive mortgage lending schema)
* **Clients**: Existing Angular app and tools that depend on current endpoints/contracts

### **Modernization Objective — New Isolated Backend (API parity)**

1. **STEP 1**: Create a new **.NET 8 LTS** solution and **copy** the 3.1 codebase into `/backend-v8/`
2. **STEP 2**: Upgrade **target frameworks**, NuGet packages, and project structure for .NET 8
3. **STEP 3**: Preserve **public API surface** (routes, payloads, semantics) or provide a **compatibility layer**
4. **RESULT**: **Standalone** backend with CI-ready scripts, health checks, observability, and performance improvements

### **New Project Structure**

```
/LendPro-Backend-Modernized/
├── backend-v8/            # Upgraded ASP.NET Core 8 Web API (controllers retained)
├── database/              # Migrations, seeders, SQL scripts, migration runner
├── tests/
│   ├── LendPro.Api.Tests          # Integration + contract tests
│   └── LendPro.Domain.Tests       # Unit tests
├── ops/
│   ├── docker/            # Dockerfiles for api, worker, db
│   ├── k8s/               # (optional) manifests/helm
│   └── pipelines/         # CI workflows (yaml)
├── scripts/               # Start/stop/status/migrate/seed/check scripts
├── README.md              # Setup, modernization notes, runbooks
└── docker-compose.yml     # Local containers (api + db + observability)
```

---

## ⚠️ Common Upgrade Issues & Preventive Measures

### **1) EF Core 3.1 → 8 Breaking Differences (Critical)**

**Risks**: LINQ query behavior changes, lazy loading nuances, translated vs. client-eval differences, Npgsql provider updates.
**Mitigations**:

* Audit all LINQ queries for translation; add `.AsNoTracking()` where appropriate.
* Replace client-eval patterns; rewrite complex projections.
* Validate value converters, owned types, and shadow props.
* Recreate migrations on a scratch DB; compare to production schema diffs.

### **2) JWT & Auth Pipeline Differences**

**Risks**: Token validation defaults, signature/alg changes, clock skew, scheme names.
**Mitigations**:

* Centralize auth config; explicitly set `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`, `ValidateIssuerSigningKey`.
* Align `ClockSkew` to business tolerance; standardize claim types.
* Add **integration tests** for login → token → authorized calls.

### **3) Nullable Reference Types & Analyzers**

**Risks**: NRT warnings becoming runtime null refs; new analyzers.
**Mitigations**:

* Enable NRT gradually (`<Nullable>enable</Nullable>`), fix hotspots first.
* Add guard clauses, `required` members, and central **ProblemDetails** error handling.

### **4) Date/Time & Time Zone Correctness**

**Risks**: `DateTime` vs `DateTimeOffset`, UTC assumptions in EF/DB.
**Mitigations**:

* Normalize to UTC at boundaries; prefer `DateTimeOffset` for persisted timestamps.
* Validate Npgsql type mappings (`timestamptz`) and serializers.

### **5) CORS & Kestrel Config**

**Risks**: Clients blocked due to origin/headers changes.
**Mitigations**:

* Configure CORS for all known local dev ports.
* Add **/health** and **/ready** endpoints for liveness/readiness.

### **6) Swagger/OpenAPI & Versioning**

**Risks**: Clients depend on current shapes.
**Mitigations**:

* Keep **controller-based APIs** and routes intact.
* Add **API versioning** attributes but default to v1 preserving current paths.
* Generate OpenAPI spec and use **contract tests** to prevent breaking changes.

---

## 🚀 Recommended Development Workflow

### **Phase 0: Pre-Flight (NEW CRITICAL PHASE)**

1. **Baseline Contract**: Export current OpenAPI (or generate), capture sample requests/responses.
2. **Smoke Tests**: Build Postman collection or integration tests against the 3.1 API.
3. **DB Snapshot**: Create a redacted schema/data snapshot for reproduction.

### **Essential Scripts (Create These First)**

#### `scripts/start-api.sh`

* Verify **.NET 8** installed, free port 5001, export env vars, start API with structured logs.

#### `scripts/stop-api.sh`

* Graceful shutdown; kill process on 5001; clean temp artifacts.

#### `scripts/status-api.sh`

* Check port 5001, call `/health` and `/ready`, print summaries.

#### `scripts/migrate-db.sh`

* Run EF Core migrations against local Docker PostgreSQL; idempotent.

#### `scripts/seed-db.sh`

* Deterministic seed for dev (users, roles, sample loans); safe re-runs.

**Why**: Repeatable ops prevent drift and speed up debugging.

---

## Technical Architecture Requirements (Modernized)

### **Target Stack**

* **.NET 8 LTS**, ASP.NET Core 8 (keep **Controllers** for API parity)
* **EF Core 8** + **Npgsql 8** for PostgreSQL
* **JWT Bearer** auth; optional ASP.NET Identity if present in source
* **FluentValidation** (or built-in validation) + **ProblemDetails** (RFC 7807)
* **Serilog** (structured logging) + **OpenTelemetry** (traces/metrics/logs)
* **HealthChecks** (`/health`, `/ready`) + **Rate Limiting** middleware
* **Caching** (Memory + optional Redis), **Response Caching** where safe
* **BackgroundService** (for scheduled tasks); optional **Hangfire**/**Quartz**
* **API Versioning**, **CORS**, **Swagger/Swashbuckle**

### **Program & Middleware (Minimal, Robust)**

* Central **Exception Handling** → ProblemDetails
* **Request Logging** (Serilog) with correlation IDs
* **Authentication/Authorization** before MVC
* **Rate Limiting** on sensitive endpoints
* **Compression** + sensible **Kestrel** limits

### **Data Layer**

* DbContext tuned with `EnableSensitiveDataLogging(false)` in prod
* Npgsql mappings verified; transactions around multi-step writes
* Migrations regenerated/validated; **Flyway-style** SQL optional for ops

### **Observability**

* **OpenAPI** generated on build
* **/metrics** (Prometheus via OpenTelemetry exporter, optional)
* Distributed tracing exporters configurable (OTLP)

---

## Backend Compatibility & Contract Protection

* **Preserve Routes** and payloads; avoid breaking changes.
* Add **contract tests**: deserialize 3.1 sample responses with 8.0 models.
* If change is unavoidable, provide **compat endpoints** or **tolerant readers** (extra fields ignored).

---

## Database Migration Strategy

1. Recreate EF **migrations** under .NET 8; compare to current schema.
2. Validate **seed data** and reference tables.
3. Provide **backfill scripts** for computed columns/denormalizations.
4. Add **idempotent** SQL for CI/CD environments.

---

## Security Hardening (Added)

* Enforce **HTTPS only**; HSTS in prod.
* Strong **JWT** validation; explicit algorithms; short-lived tokens + refresh logic (if applicable).
* Secrets via **User Secrets** (dev) and **env vars/KeyVault** (prod).
* Validate uploads; size limits; content-type checks.

---

## Testing Strategy (Strengthened)

* **Unit Tests** for domain/services
* **Integration Tests** using `WebApplicationFactory` and Testcontainers (PostgreSQL)
* **Contract Tests** (OpenAPI schema + golden JSON samples)
* **Performance Tests** (k6/locust/gatling)—focus on heavy calculators & loan workflows
* **Auth Tests**: token issuance, expiry, roles/claims

---

## CI/CD & Local Dev

* **Dockerfile** for API, **docker-compose** with PostgreSQL + pgAdmin + otel-collector
* CI: build, test, migrations dry-run, publish artifacts, push images
* Pre-commit hooks: format, analyzers, test fast suite

---

## Implementation Priorities & Success Criteria

### **Phase 1: Solution & Build (Critical)**

1. New `.sln` + projects targeting `net8.0`
2. Upgrade NuGets (EFCore, Npgsql, Serilog, Swashbuckle, FluentValidation)
3. Compile; fix API surface **without** changing routes/contracts

### **Phase 2: Infrastructure (Critical)**

1. Exception handling → ProblemDetails
2. Serilog + OTEL wiring; correlation IDs
3. Health checks `/health`, `/ready`; CORS; Rate limiting
4. Swagger/OpenAPI generation; static file for CI validation

### **Phase 3: Data & Auth (Critical)**

1. EF Core 8 updates; migrations validated
2. JWT Bearer auth verified end-to-end (login → protected endpoints)
3. Seeders and migration runner stable

### **Phase 4: Business Logic Parity (Critical)**

1. Mortgage calculators & loan workflows produce **identical results**
2. All side effects (emails, documents, status updates) verified
3. Background jobs (if any) ported to `BackgroundService`/scheduler

### **Phase 5: Performance & Hardening (Important)**

1. Hot paths profiled (LINQ, allocations); add caching where safe
2. Database indices reviewed; N+1 eliminated
3. Rate limits and input validation enforced

### **Phase 6: Docs & Operability (Important)**

1. README with runbooks (local/prod), env vars, troubleshooting
2. Scripts finalized (start/stop/status/migrate/seed)
3. OpenAPI published; Postman collection regenerated

---

## ✅ Final Success Validation (Updated)

### **API & Contract** ✅

* [ ] All endpoints present; routes & verbs unchanged
* [ ] Request/response shapes compatible (tolerant to extra fields)
* [ ] OpenAPI validated; contract tests green

### **Auth & Security** ✅

* [ ] JWT flow works (issue/validate/refresh if applicable)
* [ ] HTTPS enforced; CORS configured correctly
* [ ] Inputs validated; ProblemDetails returned on errors

### **Data Integrity** ✅

* [ ] EF Core 8 migrations match target schema
* [ ] Key calculators/workflows return **identical results** to 3.1
* [ ] No data loss/regression in persisted entities

### **Reliability & Ops** ✅

* [ ] `/health` and `/ready` return correct status
* [ ] Structured logs, traces, and metrics emitted
* [ ] Scripts & docker-compose boot end-to-end locally

### **Performance** ✅

* [ ] Hot endpoints faster or equal vs. 3.1
* [ ] No significant memory regressions
* [ ] DB queries optimized; indices validated

### **Project Isolation** ✅

* [ ] Runs from **/LendPro-Backend-Modernized/** with no dependency on source
* [ ] Clear env configuration; reproducible scripts
* [ ] CI pipeline builds/tests/packages images

---

## Implementation Notes

This is a **high-stakes backend upgrade**, not a cosmetic refactor. Priority is **API parity, correctness, observability, and operability**. Treat calculators and loan workflows as **regulated-grade** logic: any change must be justified and tested.

---

## CRITICAL: Project Isolation Requirements

**Final deliverable must be a self-contained backend project that includes:**

1. **backend-v8/**: ASP.NET Core 8 API (controllers), auth, data, jobs
2. **database/**: migrations, seeds, SQL scripts, migration runner
3. **tests/**: unit, integration, contract
4. **ops/** & **scripts/**: docker, CI, start/stop/status/migrate/seed
5. **Independence**: Runs on **localhost:5001** without depending on original 3.1 repo

**File Copy & Setup Instructions**:

* Copy from `/Users/MartinGonella/Desktop/Demos/Rocket_Nextjs/MergedApp-LendPro/backend/` → `./backend-v8/` and retarget to `net8.0`
* Copy DB assets from `/Users/MartinGonella/.../database/` → `./database/` (validate migrations)
* Create `./scripts/` and `./ops/` as detailed above
* Provide comprehensive **README.md** with environment variables, run commands, and troubleshooting
