# You Love PDF

**A secure, modern online PDF toolkit for everyday document workflows.**

> **Project status:** Backend foundation and frontend design system are in place. The Spring Boot API shell builds and runs, and the frontend has a documented brand identity and reusable stylesheet. No PDF functionality, database integration, or homepage has been implemented yet.

## Overview

You Love PDF is a planned web application for uploading, converting, organizing, compressing, and managing PDF documents in the browser. It is inspired by the convenience of established online PDF tools, but its branding, interface, and implementation are original.

The project is organized as a monorepo with a static frontend and a Java REST API. The long-term goal is a maintainable, privacy-conscious service that handles documents predictably and gives users clear feedback at every step.

## Objectives

- Provide a fast, responsive experience on desktop, tablet, and mobile.
- Process documents securely, with strict validation, size limits, and short-lived file retention.
- Keep the frontend and backend independently deployable and clearly separated by a REST contract.
- Build a modular monolith that can evolve without premature distributed-system complexity.
- Document architecture, APIs, and operational decisions as the product grows.
- Protect quality with automated tests around PDF processing and business rules.

## Planned capabilities

> The features below are planned, not implemented. Scope will be confirmed phase by phase.

| Area | Planned tools |
| --- | --- |
| Organize | Merge, split, reorder, remove, and rotate pages |
| Optimize | Compress PDF files |
| Convert | PDF to images and images to PDF; additional formats subject to a separate technical decision |
| Edit | Add watermarks and page numbers |
| Secure | Password protection and permission controls, subject to policy review |
| Manage | Temporary job history and download links |

## Technology stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Frontend | HTML5, CSS3, JavaScript (ES modules) | Responsive, accessible browser interface |
| Frontend API access | Fetch API | Communication with the backend REST API |
| Backend | Java 21 target, Spring Boot 4.2.0 | REST API, validation, orchestration |
| Build | Apache Maven 3.10.2 via committed wrapper | Dependency management and reproducible builds |
| PDF processing | Apache PDFBox 3.x (planned) | Server-side PDF reading, writing, and manipulation |
| Database | MySQL 8.4 LTS (planned) | Document metadata, job state, and operational records |
| Persistence | Spring Data JPA (planned) | Database access through repositories |
| Schema management | Versioned SQL migrations (planned) | Controlled, reviewable database changes |
| Testing | JUnit Jupiter, Spring Boot Test, MockMvc | Backend unit and integration tests |
| Version control | Git | Source history and collaboration |

No frontend framework or build step is required at this stage. Tooling will be introduced only when it solves a concrete problem.

## Architecture at a glance

```text
Browser
  │  HTTPS
  ▼
frontend/                 Static HTML5 / CSS3 / JavaScript
  │  REST API (/api/v1, JSON + multipart)
  ▼
backend/                  Spring Boot application
  ├── REST controllers
  ├── Application services
  ├── PDF processing (Apache PDFBox)
  └── Persistence
        │
        ├── MySQL          Document metadata and job state
        └── File storage   Uploaded and generated documents
```

Core principles:

- The frontend is a static client and never accesses the database directly.
- The backend owns validation, document processing, and persistence.
- Documents are processed server-side; browsers receive only the data they need.
- File contents and metadata are stored separately. Binary documents do not belong in MySQL.
- The initial backend will be a modular monolith, not a set of microservices.

**Currently implemented:** Spring Boot application bootstrap, Actuator health endpoint, RFC 9457 Problem Details error handling, backend tests, and a frontend design system with an original brand mark and reusable CSS components. Controllers, services, PDFBox processing, authentication, MySQL persistence, and frontend pages are future work.

See [docs/architecture.md](docs/architecture.md) for the proposed design and open decisions.

## Repository structure

```text
you-love-pdf/
├── frontend/                         Static web client
│   ├── assets/
│   │   ├── css/design-system.css     Brand tokens and reusable component styles
│   │   ├── js/                       ES modules and API client (future)
│   │   └── images/logo-mark.svg      Original brand mark
│   └── pages/                        Secondary HTML pages (future)
├── backend/                          Spring Boot REST API
│   ├── .mvn/wrapper/                 Maven Wrapper configuration
│   ├── mvnw                          Maven Wrapper (Unix)
│   ├── mvnw.cmd                      Maven Wrapper (Windows)
│   ├── pom.xml                       Maven build and dependencies
│   └── src/
│       ├── main/
│       │   ├── java/com/youlovepdf/
│       │   │   ├── YouLovePdfApplication.java
│       │   │   └── common/error/GlobalExceptionHandler.java
│       │   └── resources/application.yml
│       └── test/
│           ├── java/com/youlovepdf/
│           │   ├── ApplicationSmokeTest.java
│           │   └── common/error/GlobalExceptionHandlerTest.java
│           └── resources/.gitkeep
├── database/                         MySQL schema assets
│   ├── migrations/                   Versioned schema changes
│   └── seeds/                        Development-only seed data
├── docs/                             Architecture and project documentation
├── .gitignore
└── README.md
```

Directories that do not yet contain source files use a `.gitkeep` placeholder so Git preserves the intended structure. These files carry no application logic.

## Getting started

### Current state

The backend is runnable and was verified with Spring Boot 4.2.0, Maven 3.10.2, and JDK 25, compiling to Java 21 bytecode. It currently exposes only the operational health endpoint. There are no business endpoints, database connection, or PDF processing yet.

### Prerequisites

| Tool | Version | Needed for |
| --- | --- | --- |
| Git | 2.40+ | Version control |
| JDK | 21 or newer | Backend development |
| Apache Maven | 3.9+ (optional) | Backend build; the committed Maven Wrapper downloads Maven 3.10.2 |
| MySQL | 8.4 LTS | Persistence (not required yet) |
| Modern browser | Current Chrome, Firefox, Edge, or Safari | Frontend development |
| IntelliJ IDEA | Current stable (optional) | Recommended Java IDE |

Node.js is not required for the vanilla frontend. It may be added later only if a concrete tooling need arises.

### Run the backend

From the repository root:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

macOS or Linux:

```bash
cd backend
./mvnw spring-boot:run
```

The API starts on port `8080` by default. Verify it at:

```text
http://localhost:8080/actuator/health
```

Expected response:

```json
{"groups":["liveness","readiness"],"status":"UP"}
```

Override the port when needed:

```powershell
$env:SERVER_PORT = "9090"
.\mvnw.cmd spring-boot:run
```

```bash
SERVER_PORT=9090 ./mvnw spring-boot:run
```

No database or additional environment variables are required at this stage. A global Maven installation is optional because the wrapper pins Maven 3.10.2.

### Test and build

```powershell
cd backend
.\mvnw.cmd test
.\mvnw.cmd clean verify
```

The build produces a runnable JAR under `backend/target/`.

### Error responses

API errors use RFC 9457 Problem Details with the `application/problem+json` media type. The current handler covers validation failures, malformed request bodies, missing parameters or headers, invalid parameter types, unsupported methods or media types, unknown resources, and unexpected server errors. Business-specific error codes will be added with their features.

## Development roadmap

- [x] **Phase 0 — Foundation (Task 01):** repository layout, frontend/backend separation, documentation, and ignore rules.
- [ ] **Phase 1 — Backend and data foundation:**
  - [x] **Backend bootstrap (Task 02):** Spring Boot 4.2 project, Maven Wrapper, environment-based configuration, health endpoint, RFC 9457 error handling, and tests.
  - [ ] **Data foundation (Task 03):** MySQL connectivity, persistence model, and migration workflow.
- [ ] **Phase 2 — Document lifecycle:** upload validation, temporary storage, metadata model, retention rules, and cleanup jobs.
- [ ] **Phase 3 — Core PDF tools:** merge, split, rotate, organize, and compress, each backed by tests.
- [ ] **Phase 4 — Frontend application:**
  - [x] **Design system foundation:** brand identity, design tokens, reusable component styles, and documentation.
  - [ ] **Homepage and tool pages:** responsive layouts, upload and progress feedback, results, and accessibility review.
- [ ] **Phase 5 — Optional accounts:** authentication, job history, and usage limits, only if product validation supports them.
- [ ] **Phase 6 — Hardening and release:** security review, performance testing, observability, CI/CD, and deployment documentation.

Each phase is reviewed before the next one begins. Planned features are not considered delivered until they are implemented, tested, and documented.

## Documentation

- [Documentation index](docs/README.md)
- [Architecture baseline](docs/architecture.md)
- [Design system](docs/design-system.md)

## Engineering conventions

- REST endpoints are versioned under `/api/v1`.
- API errors use RFC 9457 Problem Details and stable problem-type identifiers.
- The backend base package is `com.youlovepdf`.
- Controllers stay thin; business rules live in application services.
- Frontend styles use the central design system tokens and component classes.
- DTOs are kept separate from persistence entities.
- Secrets and environment-specific credentials are never committed.
- Significant architectural decisions are recorded in the documentation.
- Tests are required for document-processing logic and business rules.
- Uploaded documents are treated as sensitive data and are never logged.

## License

A license has not been selected yet. No license is granted until one is added to the repository.
