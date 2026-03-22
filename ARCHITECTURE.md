# Silog Backend Architecture

## Intent

Silog backend is a NestJS service that should scale through feature-oriented modules, explicit dependency boundaries, and predictable operational behavior.

## Structural Principles

- Build by domain or feature, not by technical layer.
- Keep modules cohesive and avoid circular dependencies.
- Encapsulate data access behind repositories or similarly narrow abstractions.
- Use events to decouple side effects and background workflows.
- Share providers through exported modules instead of duplicating providers across modules.

## Runtime Principles

- Use DTOs, pipes, guards, interceptors, and exception filters consistently.
- Prefer asynchronous boundaries for slow or retryable work.
- Protect external interfaces with validation, authentication, rate limiting, and safe serialization.
- Design for observability, graceful shutdown, and migration-safe schema changes.

## Doc Pointers

- Design rationale: `docs/design-docs/`
- Product behavior and flows: `docs/product-specs/`
- Active and completed delivery plans: `docs/exec-plans/`
- Generated technical snapshots: `docs/generated/`
- External references and implementation notes: `docs/references/`
