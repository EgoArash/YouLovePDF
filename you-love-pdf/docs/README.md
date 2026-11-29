# Documentation

This directory holds the project's architecture, API, database, and operational documentation. Documentation is updated alongside implementation so that the repository remains the source of truth.

## Current documents

| Document | Description |
| --- | --- |
| [Architecture](architecture.md) | Proposed system design, module boundaries, data flow, security baseline, and open decisions |
| [Design system](design-system.md) | Brand identity, color and type tokens, component conventions, responsive behavior, and accessibility guidance |
| [Project README](../README.md) | Overview, technology stack, repository structure, and development roadmap |

## Planned documents

The following documents will be added when the corresponding work begins:

- **API reference** — endpoint contracts, request/response examples, and error codes.
- **Database guide** — entity model, schema conventions, and migration workflow.
- **Local development guide** — environment setup for the frontend, backend, and MySQL.
- **Deployment guide** — environment configuration, release process, and operational checks.
- **Architecture decision records (ADRs)** — significant, long-lived technical decisions and their trade-offs.
- **Security and privacy notes** — data retention, threat model, and handling rules for uploaded documents.

## Documentation rules

- Describe the current state accurately; mark future work as planned.
- Record decisions and their rationale, not only the final outcome.
- Update affected documents in the same change that modifies behavior.
- Keep examples free of real credentials, personal data, and uploaded document contents.
