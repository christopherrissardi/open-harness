# 🧩 Feature Specification: [Feature Name]

> **Project**: [Project Name](projects/sample-project/_index.md)  
> **Status**: [Draft / In Progress / Completed]  
> **Priority**: [Low / Medium / High / Critical]  

---

## 🎯 1. Objective & User Story
*As a [Role], I want [Feature Capability] so that [Business Value / UX Benefit].*

---

## 📐 2. Technical Architecture & Data Flow

```mermaid
sequenceDiagram
    participant UI as Frontend (React)
    participant API as Backend API (Go/Node)
    participant DB as PostgreSQL / Redis
    
    UI->>API: POST /endpoint (payload)
    API->>API: Validate & Authenticate
    API->>DB: Query / Mutation
    DB-->>API: Result
    API-->>UI: Response Envelope { meta, data, errors }
```

---

## 🔌 3. API Contract & Database Changes

### Endpoints
- `GET /api/v1/...` → Describe input & response
- `POST /api/v1/...` → Describe payload validation & response

### Database Migrations / Schema
```sql
-- Migration SQL preview
```

---

## 🧪 4. Testing & Verification Plan
- [ ] Unit tests for handler/service
- [ ] Integration tests
- [ ] Frontend UI states (loading, empty, error, success)
