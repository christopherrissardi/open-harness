---
date: 2026-08-30
description: "Master Operational Memory & Active Work State"
tags:
  - hot
  - context
  - memory
---

# 🔥 Hot Context — Master Operational Memory

> **Agent Protocol**: This file is the primary entry point for all AI agents. It loads the immediate operational state across all projects. Keep it concise, high-signal, and aligned with real codebase state.

---

## 🎯 Active Projects Overview

| Project | Location | Core Stack | Status | Primary Doc Link |
| :--- | :--- | :--- | :--- | :--- |
| **Sample Project** | `../projects/sample-project` | TypeScript / Node.js + React | Active (MVP in progress) | [[projects/sample-project/_index.md]] |

---

## ⚡ Active Sprint & Implementation State

### ✅ Completed
- **Harness Setup**: Initialized Open Harness multi-agent persistency system with lifecycle hooks and QMD semantic search.
- **Token Economy**: Configured Caveman stack ([caveman.so](https://caveman.so/)) across all agent runners.
- **Frontend Guidelines**: Configured `taste-skill` anti-slop rules for UI development.

### ⏳ Current Priorities
1. **Configure Your Projects**:
   - Duplicate `projects/sample-project/` to `projects/<your-project-name>/`.
   - Update [[brain/North Star.md]] with your quarterly goals and milestones.
2. **Setup MCP Cross-Bridge**:
   - Register `.claude/scripts/om-mcp.mjs` in your external repositories to access vault memory from any directory.
3. **Verify Agent Hooks**:
   - Test `/om-standup`, `/om-dump`, and `/caveman` in your agent session.

---

## 🛠️ Verification & Build Commands

- **Run Harness Hook Tests**:
  ```bash
  npm --prefix .claude/scripts test
  ```
- **Semantic Search Update (QMD)**:
  ```bash
  qmd --index open-harness update && qmd --index open-harness embed
  ```

---

## 📚 Vault Navigation Quick Links
- Global Master Index: [[_index.md]]
- Universal Agent Manual: [[AGENT_INSTRUCTIONS.md]]
- Commands Catalog: [[brain/Skills.md]]
- Architecture Spec: [[ARCHITECTURE.md]]
