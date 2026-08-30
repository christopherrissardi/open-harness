---
date: 2026-08-30
description: "Validated architectural patterns, coding idioms, and engineering standards"
tags:
  - brain
  - patterns
  - architecture
---

# 📐 Engineering Patterns

> **Purpose**: Reusable architectural blueprints, coding idioms, and conventions that agents must follow across all projects.

---

## 1. Clean Architecture & Layering
- **Entities / Domain**: Pure business models with zero third-party dependencies.
- **Use Cases / Services**: Application business rules orchestrating data flow.
- **Adapters / Repositories**: Interfaces implemented for databases, external APIs, and file systems.
- **Entrypoints / Handlers**: HTTP routes, CLI commands, and event subscribers.

---

## 2. API Envelope Standard
All JSON API responses must follow the standard envelope format:
```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "meta": {
    "page": 1,
    "total": 42
  }
}
```
*See [[concepts/envelope-api-design.md]] for full specification.*

---

## 3. Idempotent Writes & Migrations
- Database migrations must be forward-compatible and idempotent (`IF NOT EXISTS`, safe column additions).
- Background jobs and webhooks must handle duplicate events safely using deduplication keys or unique constraints.

---

## 4. Frontend Anti-Slop Discipline
- Use the **`Leonxlnx/taste-skill`** (`design-taste-frontend`) ecosystem for UI/UX.
- Eliminate generic AI templates (purple glows, repetitive 3-column cards, centered boring heroes).
- *See [[concepts/frontend-taste-skill.md]] for complete visual design rules.*
