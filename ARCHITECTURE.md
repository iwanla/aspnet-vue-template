# Application Architecture

This document maps the implemented application: component ownership, dependency
directions, and runtime guarantees. Use the linked references for implementation
recipes and mechanism details.

## Application model

```text
Browser SPA -- HTTP/JSON --> API endpoint --> Application handler
                                               |-- Domain behavior
                                               |-- PostgreSQL persistence
                                               `-- Integration services
```

The server uses vertical slices: an operation's endpoint, messages, handler,
validator, and response live together under `Features/{Domain}/{UseCase}/`.
Endpoints, handlers, domain types, and infrastructure share one server assembly.
Handlers use `ApplicationDbContext` and `HybridCache` directly where needed; there
is no mandatory repository layer or mediator. Commands express write intent;
queries project reads. Both use the same persistence infrastructure.

## Dependency boundaries

```text
Composition root --> Features and shared infrastructure registrations
Features         --> Authentication, Authorization, Database, Integrations, Common
Authentication   --> Database, Common
Authorization    --> Authentication, Database, Common
Database         --> Common
```

Features do not reference each other. `Authentication`, `Authorization`, `Database`,
and `Common` do not reference `Features`. `Common` is organized by capability and
does not depend on other server areas. Integration adapters are feature-independent.
Shared infrastructure discovers endpoints, handlers, mappings, and permission
catalogs through generic contracts and assembly scanning.

| Area | Ownership |
| --- | --- |
| `Program.cs`, `DependencyInjection.cs`, `Hosting/` | Host wiring, routes and middleware, lifetimes, and cross-area composition. Capability-specific registrations stay with their capability. |
| `Features/{Domain}/{UseCase}/` | HTTP contracts and metadata at the endpoint; operation orchestration and state-dependent checks in the handler or domain. Validators handle input. |
| `Features/{Domain}/` | Domain-owned entities, mappings beside entities, events, errors, cache keys, and localization resources. |
| `Database/Entities/Identity/` | Shared identity/access entities. Feature-owned user data is keyed by user ID in its own feature. |
| `Common/` | Feature-independent foundations such as messaging, results, events, and time. Cross-feature errors live in `Common/Errors/`. |
| `Integrations/` | Provider adapters and configuration. The application handler supplies business inputs and decides when to call them. |

An ordinary feature fits these boundaries without feature-specific startup wiring.
A new cross-feature collaboration, dependency direction, deployment boundary, or
execution guarantee is an architectural change. For the ordinary implementation
flow, see the [Feature Development Guide](docs/references/feature-development.md).

## HTTP, identity, and access

Endpoints bind HTTP input, declare routes and access requirements, and call handler
interfaces directly. Handlers return `Result` or `Result<T>`; endpoints map expected
failures to HTTP responses. The global exception handler handles unexpected errors;
the framework handles authentication challenges and authorization failures.

Business endpoints currently use `/api/v1`. Health stays at `/api/health`.
Unknown API routes return JSON 404s; SPA history fallback applies to non-API routes.

Application code obtains caller identity through `IUserContext`. JWTs carry
identity, while authorization resolves endpoint permissions from database-backed
roles and grants. Endpoints check permissions rather than role names. Permission
lookup failures deny access. Permission decisions are
cached and invalidated on membership or grant changes. Record ownership and other
business preconditions are evaluated by the application after endpoint permission.
See [Authentication and Authorization](docs/references/authentication-authorization.md)
for policy resolution, seeding, and deployment initialization.

## Persistence and integration guarantees

- PostgreSQL is the durable source of truth. `ApplicationDbContext` owns persistence,
  mapping discovery, and event dispatch. It accesses feature entities generically.
  Persistence applies auditing and soft delete: normal reads hide deleted audited
  rows, whose unique values can be reused. Access joins hard-delete and follow
  the visibility of the identity and access records they reference.
- Domain events dispatch in-process after save, outside the originating unit of
  work. A dispatch failure does not roll back the save, and delivery and retries
  are not guaranteed. See [Persistence](docs/references/persistence.md).
- HybridCache uses memory with optional Redis backing. The data owner manages cache
  keys, access scope, and invalidation. The cache is not authoritative storage.
- The opt-in idempotency filter writes its cache marker before the operation
  completes. It rejects duplicates without response replay or durable exactly-once
  processing.
- Email goes through `IEmailSender`. Logging delivery does not guarantee an external
  message was sent. Rate limiting protects request capacity; logging and telemetry
  observe execution.

## Client and deployment

The browser uses HTTP contracts. `src/main.ts` installs shared plugins, `src/app/`
owns the shell and routing, `src/features/` owns feature UI and presentation state,
and `src/shared/` provides feature-independent utilities. Client permissions affect
presentation; the server remains authoritative. Typed contracts do not validate
response JSON at runtime.

The shared [HTTP transport](docs/references/client-http.md) handles serialization,
timeouts, and cancellation. Session management and navigation sit with their
application owners. Server resource content belongs to its owning feature;
shared infrastructure selects request culture, while the client owns UI translations.
Request culture is not a persisted preference, and this localization mechanism
does not translate API error codes or descriptions.
See [Server Localization](docs/references/server-localization.md).

During development, the SPA dev server proxies `/api` to the server. In production,
the server serves SPA assets from `wwwroot` in the same deployment artifact.
Publishing the server does not build the SPA; `wwwroot` is generated output.

## Verification

Architecture tests enforce dependency and type-shape rules, with an explicit
feature list for isolation coverage. Unit tests verify isolated behavior;
PostgreSQL integration tests verify persistence semantics and HTTP/security wiring.
The SPA is checked separately from the .NET solution.
