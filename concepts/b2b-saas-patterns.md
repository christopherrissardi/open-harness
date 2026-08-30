# 🏢 Architectural Concept: B2B SaaS Patterns & Multi-Tenancy

> **Scope**: Multi-tenancy, Plan Quotas, Seat Limits, and Billing Models.

---

## 🏛️ 1. Multi-Tenant Tenancy Model

1. **Company-Centric Isolation**:
   - Every user belongs to a `Company` (`company_id`).
   - All critical resources (API keys, audit logs, credit balances, client dossiers) are scoped by `company_id`.
2. **Role-Based Access Control (RBAC)**:
   - `owner`: Full organizational control, billing management, deletion.
   - `admin`: Member invitations, API key management, organization settings.
   - `member`: Dashboard access, query execution.
   - `analyst`: Read-only queries and audit inspection.

---

## 💳 2. Seat Quotas & Credit Balance
- **Seat Quotas (`user_limit`)**: Fixed cap on active members per company determined by `plan_tier`.
- **Credit Metering**: Queries consume prepaid or monthly recurring credit units.
