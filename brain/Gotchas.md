---
date: 2026-08-30
description: "Hard-won engineering lessons, edge cases, and pitfalls to avoid"
tags:
  - brain
  - gotchas
  - security
---

# ⚠️ Gotchas & Technical Traps

> **Purpose**: A living catalogue of mistakes, edge cases, and subtle bugs discovered during development. Agents check this file before proposing implementations to avoid repeating past errors.

---

## 1. Security & Secrets Hygiene
- **Trap**: Committing `.env` files or hardcoding API keys in test fixtures.
- **Rule**: All credentials must be loaded exclusively via environment variables and checked against pre-commit secret scanners.

## 2. Zero Cleartext PII in Logs
- **Trap**: Dumping raw HTTP request bodies or database query arguments into application logs.
- **Rule**: Sanitize and mask passwords, emails, document numbers, and credit card tokens before logging.

## 3. Async State & Race Conditions
- **Trap**: Assuming state updates or database transactions resolve in predictable order without locks.
- **Rule**: Use optimistic locking (`version` column) or distributed locks (Redis Redlock) for financial/quota state mutations.

## 4. Cache Invalidation Staleness
- **Trap**: Updating a database record without invalidating or updating corresponding Redis/memory cache keys.
- **Rule**: Follow Cache-Aside pattern with explicit cache deletion inside database transaction commit hooks.
