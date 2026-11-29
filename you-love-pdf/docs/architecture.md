# Architecture Baseline

> **Status:** Backend bootstrap and frontend design system are implemented. The API shell runs with Spring Boot 4.2.0, Actuator health, and RFC 9457 error handling; the frontend has documented brand tokens and reusable CSS components. Database, PDF processing, authentication, and frontend pages remain unimplemented. Items marked *proposed* or *open* require confirmation before they become commitments.

## 1. Scope

You Love PDF will be a web application for common PDF workflows: uploading, organizing, optimizing, converting, and downloading documents. This document covers the high-level system shape, frontend and backend boundaries, data ownership, security expectations, and decisions that must be resolved before implementation.

## 2. Architectural goals

| Goal | Implication |
| --- | --- |
| Maintainability | Modular monolith, clear package boundaries, thin controllers, tested business logic |
| Security and privacy | Strict upload validation, randomized storage keys, short retention, minimal logging |
| Scalability | Stateless API instances, externalized file storage, database-backed job state |
| Responsiveness | Accessible static frontend, clear progress feedback, bounded request sizes |
| Operability | Health checks, structured logs, metrics, environment-based configuration |
| Simplicity | No microservices, message broker, or frontend framework until a measured need exists |

## 3. System context

```text
┌──────────────┐        HTTPS         ┌───────────────────────────┐
│   Browser    │ ───────────────────► │  Frontend static assets   │
│              │                      │  HTML / CSS / JavaScript  │
└──────┬───────┘                      └───────────────────────────┘
       │
       │ REST /api/v1 (JSON, multipart/form-data)
       ▼
┌───────────────────────────────────────────────────────────────┐
│                     Spring Boot backend                       │
│                                                               │
│  REST controllers → application services → domain model       │
│                              │                                │
│                    ┌─────────┴─────────┐                      │
│                    ▼                   ▼                      │
│             Apache PDFBox        Repositories                 │
│             (PDF processing)     (metadata, jobs)             │
└────────────────────┬──────────────────────────┬───────────────┘
                     │                          │
                     ▼                          ▼
              File storage                  MySQL 8.4
          (temporary documents)        (metadata and job state)
```

The frontend is a static client. It never connects to MySQL and never receives database credentials. All document operations are authorized and validated by the backend.

## 4. Frontend architecture

- **Technology:** semantic HTML5, CSS3, and modern JavaScript delivered as ES modules. No framework is required initially.
- **Hosting:** static files served by a web server or CDN, independently of the backend.
- **Structure:** shared assets under `frontend/assets`; secondary pages under `frontend/pages`. The future landing page will live at the frontend root.
- **API access:** a small API client module isolates `fetch` calls, base URL configuration, error normalization, and upload progress handling.
- **State:** page-local state only for the MVP. Shared state infrastructure will be added only if complexity justifies it.
- **Accessibility:** keyboard-operable controls, visible focus states, semantic landmarks, and reduced-motion support are requirements, not enhancements.
- **Security:** no secrets in frontend code; no direct database access; render user-supplied file names as text, never as HTML.
- **Build tooling:** intentionally absent. A bundler or package manager may be introduced later if module count or asset optimization requires it.
- **Design system:** centralized tokens and component conventions live in `frontend/assets/css/design-system.css` and are documented in [design-system.md](design-system.md).

The homepage and tool pages are not yet implemented. The frontend currently contains the shared design system and brand mark; no page templates or JavaScript exist yet.

## 5. Backend architecture

The backend starts as a **modular monolith** built with Spring Boot. Modules communicate through explicit application services rather than reaching into each other's repositories.

### 5.1 Target package layout

```text
com.youlovepdf
├── YouLovePdfApplication.java
├── config/                 Spring configuration, CORS, serialization, async settings
├── common/
│   ├── error/              Global exception handling and problem responses
│   └── validation/         Reusable upload and request validators
├── document/               Document metadata and lifecycle
│   ├── api/                Controllers and request/response DTOs
│   ├── application/        Use cases and transactional boundaries
│   ├── domain/             Entities, value objects, domain rules
│   └── infrastructure/     Persistence adapters
├── tool/                   PDF tool use cases (merge, split, rotate, compress, convert)
├── job/                    Processing job state and progress
├── storage/                File storage abstraction and implementations
└── security/               Authentication, authorization, and rate limiting (when required)
```

This layout is a guide, not a mandate. Packages are created only when their first real responsibility exists.

### 5.2 Layering rules

1. Controllers validate transport-level input and delegate to application services.
2. Application services own transactions, orchestration, and business rules.
3. Domain objects do not depend on Spring, PDFBox, or persistence APIs.
4. PDFBox usage is isolated behind a processing interface so it can be tested and replaced.
5. Persistence entities are never returned directly from controllers.
6. Cross-module access goes through public application services, not internal repositories.
7. Errors are translated centrally into a consistent API response.

### 5.3 Processing model

The MVP can execute short operations synchronously with strict time and size limits. The job model is introduced early enough that long-running operations can move to background workers without changing the public API contract. A message broker is not justified until load testing demonstrates the need.

### 5.4 Current implementation (Task 02)

Implemented under `backend/`:

- `YouLovePdfApplication` — Spring Boot entry point.
- `application.yml` — environment-based port, graceful shutdown, Problem Details enabled, and only Actuator health exposed with details hidden.
- `GlobalExceptionHandler` — RFC 9457 responses for validation, binding, malformed JSON, unsupported method or media type, missing resources, and unexpected failures. Problem types use the `urn:you-love-pdf:problem:*` namespace.
- Tests — application startup, health endpoint, unknown-route, and error-handler coverage.

The application starts without MySQL, PDFBox, or authentication. No business controller exists yet; `/api/v1` endpoints remain planned.

## 6. Data and file storage

### 6.1 MySQL

MySQL stores metadata, not document bytes:

- document identifier and generated storage key
- original file name (sanitized, display only)
- content type, size, page count, and checksum
- processing status, tool type, and timestamps
- expiration time and deletion state
- ownership or anonymous session reference, if applicable

Identifiers should be UUIDs to avoid exposing sequential record counts. All timestamps are stored in UTC.

### 6.2 File storage

- A `storage` abstraction hides the concrete provider.
- Local filesystem storage is acceptable for development.
- Production should use private object storage or a dedicated volume, never a public directory.
- Files are written under randomized keys; original names are never used as paths.
- Uploaded input and generated output are deleted after a short retention window.
- Database rows are retained only as long as operationally necessary.

### 6.3 Schema changes

Versioned SQL migrations live under `database/migrations` and are applied as a controlled deployment step. The application should not rely on automatic schema mutation in production. Seed data under `database/seeds` is for local development only and must never run in production.

## 7. API conventions

| Concern | Convention |
| --- | --- |
| Base path | `/api/v1` |
| Metadata format | JSON with UTF-8 |
| Uploads | `multipart/form-data` |
| Downloads | Streamed response with `Content-Disposition: attachment` |
| Identifiers | UUIDs |
| Timestamps | ISO 8601 in UTC |
| Errors | RFC 9457 Problem Details (`application/problem+json`) |
| Long operations | `202 Accepted` with a job resource and polling endpoint |
| Pagination | Explicit `page` and bounded `size` parameters |

Implemented operational endpoint (outside `/api/v1`):

- `GET /actuator/health` — reports `UP` and is the only exposed management endpoint. Actuator details are hidden.

Planned endpoint groups (not implemented):

- `POST /api/v1/documents` — upload and validate a document.
- `GET /api/v1/documents/{id}` — retrieve metadata.
- `POST /api/v1/tools/{tool}` — request a processing operation.
- `GET /api/v1/jobs/{id}` — check job status.
- `GET /api/v1/jobs/{id}/result` — download a completed result.
- `DELETE /api/v1/documents/{id}` — request early deletion.

## 8. PDF processing lifecycle

```text
Upload → Quarantine → Validate → Create job → Process (PDFBox)
       → Store result → Download → Scheduled deletion
```

1. Enforce request size limits at the reverse proxy and application boundary.
2. Stream the upload to private temporary storage using a randomized key.
3. Validate the file signature, structure, encryption state, page count, and configured limits. Do not trust the file extension or client-provided content type.
4. Record a job with an explicit status: `QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`, or `EXPIRED`.
5. Process the document with PDFBox in a bounded worker.
6. Write the result to private storage and mark the job complete.
7. Serve downloads through an authorization-checked endpoint.
8. Delete input and output files after the retention period; record only the minimum operational metadata.

Failures must produce a stable, user-safe error code. Stack traces and internal paths are never returned to clients.

## 9. Security and privacy baseline

- Validate file signatures (magic bytes) and parse structure before processing.
- Enforce maximum file size, page count, and processing time.
- Use random storage keys and reject path traversal attempts.
- Keep storage private; never serve uploaded files directly from a public web root.
- Set `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff` on downloads.
- Restrict CORS to known frontend origins per environment.
- Apply rate limiting to upload and processing endpoints.
- Use HTTPS in every non-local environment.
- Keep secrets in environment variables or a secret manager, never in Git.
- Do not log document contents, extracted text, or original file names at normal log levels.
- Scan dependencies and keep PDFBox and Spring Boot patched.
- Define a retention policy and a deletion job before handling real user documents.
- Treat password-protected PDF handling as a policy decision: never attempt to bypass encryption.

Authentication is **not** decided. Guest processing with short-lived jobs may be sufficient for the MVP; accounts would add history and quotas but also personal-data obligations.

## 10. Configuration and environments

- Configuration is supplied through environment variables; `application.yml` provides safe defaults.
- `SERVER_PORT` overrides the default port `8080`.
- Graceful shutdown uses a 20-second timeout.
- Problem Details are enabled, the default whitelabel error page is disabled, and exception messages or stack traces are not exposed.
- Only the Actuator health endpoint is exposed, with health details hidden.
- Local development, test, and production profiles will be separated as new dependencies require them.
- Production requires externally managed database credentials and storage credentials.
- Default profiles must never point to production resources.
- Feature limits (file size, page count, retention) are configurable, not hard-coded.

## 11. Deployment view

| Component | Proposed deployment |
| --- | --- |
| Frontend | Static hosting or CDN |
| Backend | Container or executable JAR behind a reverse proxy |
| Database | Managed MySQL with backups |
| File storage | Private object storage or dedicated volume |
| Observability | Health checks, structured logs, metrics, and alerts |

The API remains stateless so additional instances can be added behind a load balancer. Shared file storage and MySQL are external to the application process.

## 12. Key decisions

| Decision | Rationale | Status |
| --- | --- | --- |
| Monorepo with `frontend/` and `backend/` | Simple coordination while preserving deployable boundaries | Accepted |
| Maven build | Predictable, widely supported Spring Boot tooling | Accepted |
| Spring Boot 4.2.0 with Java 21 target | Current stable Spring Boot line with broadly deployable LTS bytecode | Accepted |
| Committed Maven Wrapper | Reproducible builds without requiring a global Maven installation | Accepted |
| RFC 9457 Problem Details | Standard, machine-readable API errors | Accepted |
| Vanilla frontend, no framework | Matches the stated stack and avoids premature complexity | Accepted |
| REST API under `/api/v1` | Stable contract and clear versioning | Accepted |
| MySQL for metadata, external storage for files | Avoids large binaries in the database and supports scaling | Accepted |
| Server-side PDFBox processing | Consistent output and centralized validation | Accepted |
| Modular monolith | Lower operational cost than microservices at current scale | Accepted |
| UUID public identifiers | Prevents enumeration of document and job records | Proposed |
| Standalone SQL migrations | Reviewable schema changes independent of app startup | Proposed |
| Background job execution | Needed for large files; deferred until limits are measured | Proposed |
| Authentication model | Guest-first vs accounts affects data retention and scope | Open |
| Production storage provider | Local vs object storage affects deployment | Open |
| Format conversion scope | Office conversion needs an additional engine and licensing review | Open |

## 13. Open questions

1. Should the MVP allow anonymous processing only, or require accounts?
2. What are the maximum file size, page count, and retention period?
3. Will production use local persistent storage or S3-compatible object storage?
4. Which conversion formats are in scope, and is an external conversion engine acceptable?
5. What is the deployment target and expected traffic profile?
6. Which license will the project use?

These questions should be resolved before the affected features are implemented, not assumed in code.
