# 📏 Cross-Project Engineering & Quality Standards

> **Scope**: Universal engineering conventions applicable to all projects across the workspace.

---

## 🔒 1. Security & Privacy First

### LGPD & PII Sanitization
- **Never Log PII**: Sensitive data (CPFs, RG, passwords, session tokens, full credit card numbers, phone numbers) must **never** appear in application stdout/stderr logs or audit messages in plaintext.
- **CPF Masking**: CPFs displayed in public or semi-private interfaces must follow masking: `***.456.789-**` or `123.***.***-00` depending on context.
- **Audit Trails**: All queries to person/company records must write an immutable audit log row (`control.audit_events`) capturing: `user_id`, `company_id`, `action`, `resource_type`, `resource_id`, `ip_address`, `user_agent`, and `timestamp`.

### Secrets & Environment Variables
- Never hardcode API keys, database connection strings, JWT signing keys, or Stripe secrets.
- Use `.env` files locally and `.env.example` templates committed to source control.

---

## 💻 2. Code Quality & Standards

### Go Standards
- Strictly format with `gofmt` and pass `go vet ./...`.
- Domain models in `internal/domain` must remain framework-agnostic.
- Layering: `handler` (HTTP parse/validation) → `service` (business logic) → `repository` (DB/cache access).
- Explicit error handling: return errors up the stack, wrap context with `fmt.Errorf("failed to do X: %w", err)`.

### TypeScript & React Standards
- **Mandatory Frontend Skill (`taste-skill`)**: Para qualquer desenvolvimento, criação ou refatoração de Frontend nos projetos, os agentes **DEVEM** utilizar a skill `Leonxlnx/taste-skill` (instalada via `npx skills add Leonxlnx/taste-skill`, documentada em [tasteskill.dev](https://www.tasteskill.dev/)). A skill `design-taste-frontend` deve ser usada **exclusivamente para a finalidade de desenvolvimento de frontend**, assegurando padrões anti-slop, micro-interações refinadas e alta estética visual sem violar os Design Tokens do projeto.
- **Zero `any`**: Strictly enforce typed interfaces, generics, and Zod schemas.
- **Design Tokens**: Never use hardcoded arbitrary hex colors outside the project design system.
- **Component States**: Any asynchronous UI component must handle:
  1. `Loading state` (skeletons / spinners)
  2. `Error state` (toasts / error fallback banners)
  3. `Empty state` (friendly message when list/record count is 0)
- **i18n Parity**: All customer-facing strings must have keyed translations (e.g., `pt-BR` and `en-US`).


### Shell & Bash Standards
- Always start scripts with `#!/usr/bin/env bash` and `set -euo pipefail`.
- Ensure all scripts are **idempotent** (can be executed repeatedly without failing or duplicating data).
- Ensure executable permissions (`chmod +x`).

---

## 🌐 3. API Contract Uniformity

All REST APIs must adhere to the standardized Envelope structure:

```json
{
  "meta": {
    "success": true,
    "version": "v1",
    "timestamp": "2026-08-17T22:10:00Z",
    "requestId": "req_abc123"
  },
  "data": { ... },
  "errors": null
}
```

On failure:
```json
{
  "meta": {
    "success": false,
    "version": "v1",
    "timestamp": "2026-08-17T22:10:00Z",
    "requestId": "req_abc123"
  },
  "data": null,
  "errors": [
    {
      "code": "USER_LIMIT_EXCEEDED",
      "message": "Company user seat limit reached for current plan"
    }
  ]
}
```
