# Coding Standards

Use this document when reviewing a change. It covers decisions that require reading
the diff in context. See [Application Architecture](ARCHITECTURE.md) for component
boundaries and runtime guarantees. Executable checks cover mechanical rules.

## Feature and slice boundaries

**Share code that changes for the same reason. Keep code that changes for different
reasons separate.** A feature owns a domain under `Features/{Domain}/`; a slice owns
one use case under `Features/{Domain}/{UseCase}/`.

### What a feature may share across its slices

- Domain entities, value objects, aggregates, invariants, and business rules.
- Entity configuration and aggregate mappings. Keep mappings with their feature;
  the shared `ApplicationDbContext` discovers them without referencing feature types.
- Feature-owned constants and enums (such as statuses, error codes, and policy
  names), authorization policies that apply across the feature, cache keys, and
  localization resources.
- Domain services only when the business behavior is identical across use cases.
- Small, stable helpers, such as query extensions or mappers, only after at least
  three use cases in the feature demonstrate the same need.

### What stays in each slice

- Requests, responses, and DTOs belong to one use case. Each query owns its read
  model and projects the data its screen or endpoint needs.
- Each use case owns its handler and validator. An identical validation rule may
  be extracted as a small rule; do not share whole validators.
- Keep orchestration in the use case. Do not move the flow into a shared service
  or funnel queries through a shared service layer or generic repository.

### Across features

- Do not access another feature's internals. Collaboration requires an explicit
  contract and dependency decision, for example a shared event contract or a public
  interface that does not require a direct feature-to-feature reference. The
  current architecture does not use a mediator.
- Keep `Common/` minimal: feature-independent mechanisms such as logging, results,
  pagination, and the behavior pipeline, plus genuinely common domain primitives.
  Keep extensions with their capability and general type helpers free of service
  wiring and business rules. Keep feature workflows and service location out.
- Keep feature-specific user data in a feature-owned entity keyed by user ID. Add to
  the shared identity entity only when authentication or authorization owns the data.

### Review before extracting shared code

1. Would the callers change together for the same reason? If not, keep the code local.
2. Does the abstraction need flags or parameters solely to handle differences between
   use cases? If so, keep the divergent behavior in its slice.
3. Is the shared behavior a domain rule or use-case orchestration? Share the rule
   within its feature; keep orchestration in its slice.

Prefer duplication to a premature abstraction. Extract only once the shared pattern
is repeated and stable.

## Composition

- An ordinary slice should fit the existing discovery and composition patterns.
  Keep business workflows out of startup and provider details in integration
  adapters. Question feature-specific startup branches and new repositories or
  services that only wrap behavior the handler can already use directly.

## HTTP, business rules, and access

- When an endpoint or handler changes, check where each new decision lives. Keep
  persistence and business decisions in handlers or domain behavior, and keep HTTP
  response construction, header parsing, and UI decisions out of handlers.
- Keep domain behavior independent of HTTP context, client components, and
  provider-specific integration details.
- Check input shape in the operation validator. Check record ownership and
  state-dependent invariants where the operation executes, even when endpoint
  permission and input validation have already passed.
- When changing a role membership or permission grant, verify that the change
  invalidates affected [cached decisions](docs/references/authentication-authorization.md#permission-cache).
  Expiration alone is insufficient.

## Persistence and integrations

- Check whether a handler duplicates audit stamping or soft-delete behavior and
  whether a business read bypasses the normal soft-delete filters.
- When a change uses a [domain event](docs/references/persistence.md#domain-event-dispatch),
  check whether it assumes atomicity with the save or guaranteed retries. When it
  uses [idempotency](docs/references/feature-development.md#6-add-optional-mechanisms-only-when-needed),
  check whether it relies on the key as proof of completion or for response replay.
- Review cache keys and invalidation together: the data owner must scope keys so
  callers cannot receive data they are not authorized to see and invalidate affected
  entries when their source data changes.

## Client

- Keep presentation state near its owning UI. Lift it only when consumers across
  component boundaries need to share it.
- Treat client permission checks as presentation. Verify the server still enforces
  access and business rules for the operation.
- Keep server-generated text and UI translations with their respective owners.
  Similar wording alone does not justify sharing resources across that boundary.
- Keep session handling, navigation, retry decisions, and business error presentation
  with their owners rather than putting them in the shared HTTP transport.
