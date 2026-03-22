# Reliability Guide

Reliability expectations for the backend:

- Avoid blocking startup or request paths with heavy synchronous work.
- Use transactions for multi-step writes.
- Add health checks, logging, and graceful shutdown.
- Push long-running or retryable jobs to queues or async workflows.

Supporting details and active remediation work should live in `docs/exec-plans/` and `docs/generated/`.
