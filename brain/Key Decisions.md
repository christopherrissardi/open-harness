---
date: 2026-08-30
description: "Architectural Decision Records (ADRs) and technical choices log across projects"
tags:
  - brain
  - decisions
  - adr
---

# 🏛️ Key Decisions (ADRs)

> **Purpose**: A centralized, searchable record of all major architectural, technological, and design choices. When you make an important technical decision in chat, the agent records it here.

---

## Decision Log

| Date | Project | Decision (ADR) | Status | Rationale & Reference |
| :--- | :--- | :--- | :--- | :--- |
| `2026-08-30` | **System** | **ADR-001: Adoption of Open Harness Architecture** | Active | Adopted automated lifecycle hooks, QMD semantic search, and MCP cross-repo memory bridge to give AI coding agents persistent context. |
| `2026-08-30` | **System** | **ADR-002: Universal Caveman Token Economy** | Active | Configured Caveman stack (`@caveman-ai/cli` + `caveman-mcp`) across all agents to reduce output token waste by ~65% while keeping code verbatim. |

---

## How to Record a New Decision

When you make a significant technical call, state it in chat or use `/om-dump`:
```text
Decision: We chose PostgreSQL with pgx connection pool over MySQL for our core billing service because of native JSONB indexing and concurrency performance.
```
*The agent will automatically update this table and create a detailed record under the corresponding project directory.*
