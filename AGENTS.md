# Silog Backend Agent Guide

This repository keeps durable implementation guidance in `.agents/rules/` and uses `.agents/scripts/` to compile or maintain agent-facing docs.

## Source Of Truth

- Architecture and delivery expectations live in [ARCHITECTURE.md](/Users/kwonminseok/silog/silog-backend/ARCHITECTURE.md).
- Detailed implementation rules live in `.agents/rules/*.md`.
- Prefer linking to `docs/references/index.md` for rule discovery instead of maintaining a large compiled duplicate.

## Working Agreement

- Organize NestJS code by feature modules.
- Prefer constructor injection, explicit provider tokens, and clean module boundaries.
- Validate all input, serialize all output, and centralize cross-cutting concerns with pipes, guards, filters, and interceptors.
- Treat security, reliability, and observability as baseline requirements rather than optional polish.

## Documentation Map

- Product and design context lives under `docs/`.
- Execution planning lives under `docs/exec-plans/`.
- Generated reference material belongs in `docs/generated/`.
- External implementation references belong in `docs/references/`.

## Maintenance

- When adding or changing rules, update `.agents/rules/` first.
- When a change affects the overall operating guide, refresh this file and `docs/references/index.md` to keep navigation current.
- Keep top-level docs concise and move evolving detail into the appropriate `docs/` subfolder.
