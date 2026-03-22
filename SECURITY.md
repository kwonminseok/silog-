# Security Guide

Security basics in this codebase:

- Validate all request input with DTOs and pipes.
- Enforce authentication and authorization with guards.
- Use secure JWT handling and avoid sensitive payload leakage.
- Rate-limit sensitive endpoints and sanitize user-controlled output.

Detailed implementation rules live in `.agents/rules/security-*.md`.
