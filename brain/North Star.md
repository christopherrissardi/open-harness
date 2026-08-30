---
date: 2026-08-30
description: "Quarterly priorities, active focus, engineering principles, and anti-goals"
tags:
  - brain
  - strategy
  - goals
---

# 🌟 North Star

> **Purpose**: This note defines your overarching mission, quarterly goals, technical standards, and non-negotiables. AI agents read this file on session startup to align every proposal with your true priorities.

---

## 🎯 Current Focus

_What am I working toward right now?_

- **Primary Objective**: Building and shipping high-leverage software with autonomous AI agent support.
- **Active Initiatives**:
  - **Initiative 1**: Standardize project scaffolding and continuous delivery pipelines.
  - **Initiative 2**: Enforce high test coverage, robust typing, and zero-trust security.
  - **Initiative 3**: Maintain token-efficient agent interactions via Caveman mode.

---

## 📅 Goals

### Short-term (This Quarter)
- [ ] Deliver MVP milestone for primary active project.
- [ ] Establish automated end-to-end test suites and CI quality gates.
- [ ] Maintain zero documentation drift between codebases and knowledge vault.

### Medium-term (This Half)
- [ ] Scale production architecture to support concurrent traffic with <100ms P95 latency.
- [ ] Automate operational runbooks and disaster recovery drills.

### Long-term (This Year+)
- [ ] Build resilient, highly maintainable systems with clean boundaries and compounding institutional memory.

---

## 📐 Core Engineering Principles
1. **Clean Architecture & Explicit Boundaries**: Isolate business logic from framework drivers; maintain strict unidirectional dependencies.
2. **Type Safety & Strict Contracts**: Prefer compile-time safety over runtime surprises; use schema-validated API contracts.
3. **Privacy & Security by Design**: Never log sensitive data or PII in cleartext; enforce least-privilege permissions.
4. **Token Economy Discipline**: Avoid prolixity in AI interactions; rely on Caveman mode and targeted context loading.

---

## 🚫 Anti-goals
- ❌ NOT writing code without accompanying automated tests and typed contracts.
- ❌ NOT hardcoding secrets, credentials, or environment-specific URLs.
- ❌ NOT accumulating undocumented tech debt or stale architectural decisions.
