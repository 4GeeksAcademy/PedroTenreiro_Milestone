# Nexova Backend Architecture Proposal

**Status:** Proposal for discussion; no backend or integration is implemented
by this document.

## Architectural pattern

Nexova should start with a **domain-organized layered monolith**: one FastAPI
application, divided into business domains, with separate HTTP, business logic
and data-access responsibilities inside each domain.

This fits Nexova's recruitment, training and outsourced support businesses:
each has different rules and sensitive data, but all need a consistent API and
eventually reliable reporting. A single application is easier for the
six-person technology team to deploy and monitor than several separate
services. Domain boundaries make it possible to extend one workflow without
mixing its rules into another.

The disadvantage is a shared deployment and infrastructure: a faulty release or
database outage could affect multiple domains. Clear module boundaries,
monitoring and tested recovery are important. Extract a separate service or
worker only when a specific operational or scaling need justifies it.

### Alternatives considered

| Approach | Separation and benefits | Drawbacks for Nexova |
| --- | --- | --- |
| MVC | Separates models, views and controllers; familiar for presentation-oriented applications. The separate frontend supplies much of the view layer. | Less explicit about integration and business-workflow boundaries; controllers or models can become overloaded. |
| Layered | Separates HTTP handling, business rules and data access; straightforward to extend by domain. | Boundaries can erode if routes bypass services or domains directly modify each other's data. |
| Hexagonal | Keeps business logic behind interfaces, with adapters for HTTP, databases and external systems; makes integrations replaceable and testable. | More interfaces and indirection than an early backend necessarily needs. |
| Serverless | Runs functions on demand under a managed platform; may reduce server management and scale individual workloads. | Distributed functions, monitoring, vendor dependency and cold starts add complexity. It is a deployment model, not a replacement for internal separation. |

Use hexagonal ideas selectively at integration boundaries, such as the
home-built ATS, HubSpot and legacy Zendesk. These are existing business systems,
not integrations already delivered by this repository.

## Folder structure and domain responsibilities

The existing monorepo keeps human-facing applications in `uis/` and backend
services in `services/`. The following is an illustrative future structure;
create modules only as their workflows are approved and prioritized.

```text
services/
└── api/
    ├── README.md
    └── app/
        ├── __init__.py
        ├── main.py                 # Application and router registration
        ├── dependencies.py         # Shared request dependencies
        ├── core/
        │   └── config.py           # Validated settings
        └── domains/
            ├── recruitment/
            │   ├── router.py
            │   ├── schemas.py
            │   ├── service.py
            │   ├── repository.py
            │   └── models.py
            ├── training/           # Equivalent files as needed
            ├── support/
            └── reporting/
```

- **Recruitment** owns application and selection-process rules and authorized
  status views.
- **Training** owns programmes and enrolment rules.
- **Support** owns incident workflows and their status.
- **Reporting** assembles approved metrics from domain-owned sources; it does
  not become the owner of their underlying business data.
- **Sales and internal HR** can receive their own domains when their workflows
  are prioritized.

Within a domain, the router handles HTTP and delegates to a service. Schemas
define validated API inputs and outputs, services implement use cases,
repositories handle data access, and models represent domain or stored data.
Storage models should not automatically become public responses. Other domains
should use defined service interfaces rather than modify another domain's data
directly.

FastAPI's [Bigger Applications guide](https://fastapi.tiangolo.com/tutorial/bigger-applications/)
illustrates a main application, separate router modules, shared dependencies and
`APIRouter` registration. The structure above adapts that example to Nexova's
domains; FastAPI does not require this exact layout. Its
[request-body guide](https://fastapi.tiangolo.com/tutorial/body/) shows how
Pydantic models validate inputs and contribute to generated API schemas.

## Routers, endpoints and authentication

Use a common `/api/v1` prefix and a separate `APIRouter` for each domain.
Register them in the main application, with descriptive tags and shared
dependencies where appropriate. Example routes are **proposals**, not existing
endpoints:

| Domain | Example routes | Purpose |
| --- | --- | --- |
| Recruitment | `POST /api/v1/recruitment/applications`; `GET /api/v1/recruitment/applications/{id}` | Submit an application and retrieve an authorized status or view. |
| Training | `GET /api/v1/training/programmes`; `POST /api/v1/training/enrolments` | Browse the catalogue and request enrolment. |
| Support | `POST /api/v1/support/tickets`; `GET /api/v1/support/tickets/{id}` | Create and retrieve authorized incidents. |
| Reporting | `GET /api/v1/reporting/recruitment`; `GET /api/v1/reporting/support` | View authorized aggregates with clear sources and freshness. |

Authentication and authorization must be designed before sensitive routes are
exposed. The identity mechanism remains undecided. Use shared FastAPI
dependencies where appropriate to identify callers, then enforce role, client
and record-level permissions in the relevant service. Public application
submission, if approved, needs separate safeguards; knowing an application ID
must not grant access to its status.

Document request and response schemas, consistent errors, status codes and
pagination. FastAPI can generate an OpenAPI contract from the routes and
schemas. Decide the first workflow before implementing any route.

## Frontend and backend separation

The frontend and backend remain separate systems within the same monorepo:
the existing website lives under `uis/`, and the proposed API under `services/`.
They can be run and deployed independently; sharing a repository does not mean
sharing a runtime or release.

The browser would communicate with the API over HTTPS using JSON and its
documented contract. Configure the frontend's API base URL per environment.
Browser configuration is public and must never contain secrets. Backend
settings, including allowed origins and any future database connection, belong
in validated environment-specific configuration; keep credentials server-side
and out of version control. FastAPI's
[settings guide](https://fastapi.tiangolo.com/advanced/settings/) describes
environment-based configuration and validation.

If frontend and API origins differ by protocol, host or port, configure CORS
for the specific approved origins, methods and headers. If credentialed requests
are chosen, configure them explicitly rather than relying on wildcards. CORS
controls browser access; it does not replace authentication or authorization.
See the [FastAPI CORS guide](https://fastapi.tiangolo.com/tutorial/cors/).

The current talent-registration form is a local demonstration: it does not
persist or submit applications. Connecting it to a backend and processing real
candidate data require separate approval.

## Technical risks and prevention strategies

| Risk | Consequence | Prevention |
| --- | --- | --- |
| A recruitment endpoint checks a role but not client or record access. | Consultants or clients could see another client's candidate information. | Enforce client- and record-level authorization in the service layer and verify each access path. |
| Reporting treats ATS or Zendesk data as current without tracking synchronization. | Leadership could see misleading recruitment or support metrics and miss SLA breaches. | Define each metric's authoritative source, track successful updates and show stale-data warnings. |
| Recruiters update both the proposed API and ATS without clear ownership. | Application statuses diverge, undermining candidate and client visibility. | Agree on the source of truth and synchronization rules before enabling writes; make failures visible for reconciliation. |
| Candidate details appear in shared logs or error responses. | Sensitive information becomes accessible to people who only need operational diagnostics. | Exclude personal values from logs, restrict log access and return sanitized errors. |
| A shared database or configuration failure affects the monolith. | Recruitment, training and support could become unavailable together. | Validate configuration at startup, monitor dependencies, maintain tested backups and isolate domain failures where practical. |
| Future candidate scoring produces rankings without explanation or human review. | Recruiters may make consequential decisions based on opaque or biased output. | Require explainable results, evaluation and documented human review before operational use. |

## Decisions before implementation

Agree on the first workflow and its users, the authoritative data source, and
the identity, access, privacy and retention requirements before processing
real data. A relational database is a reasonable candidate for related
applications, enrolments and tickets, but the product, hosting and migration
approach remain open. Define integration ownership and failure handling before
connecting external systems. Use synthetic data for development and do not
assume existing telemetry, persistence or integrations.
