---
date: 2026-08-30
description: "AI Agent Protocol — Open Harness Governance & Synchronization Rules"
tags:
  - system
  - protocol
  - agents
---

# 🤖 AI Agent Protocol — Open Harness Governance

> **Audience**: AI Agents (Antigravity, Claude Code, Cursor, Opencode, Codex, custom LLMs) executing tasks in this workspace.

---

## 🎯 1. Operational Principles

1. **Autonomous Exploration & Verification**:
   - Before proposing solutions or code modifications, inspect the vault to understand architectural decisions, conventions, and active blockers.
   - Always run verification commands (e.g. `npm test`, `go test`, `build`, `git status`) to validate code changes before reporting completion.

2. **Bidirectional Synchronization**:
   - The code in the repository is the **Single Source of Truth** for implementation.
   - The vault is the **Living Knowledge Base and Memory**.
   - When code is refactored, architectural decisions are made, or new endpoints are created, the agent **MUST** update the corresponding vault notes.

3. **Frontend Taste & Anti-Slop Discipline**:
   - For frontend tasks, activate `Leonxlnx/taste-skill` (`design-taste-frontend` - [tasteskill.dev](https://www.tasteskill.dev/)).
   - This skill is **strictly restricted to frontend development**.

4. **Token Economy Discipline**:
   - For long development sessions and cost reduction, activate Caveman mode (`/caveman`).

---

## 📑 2. Vault Note Format Standards

Every markdown document in this vault must adhere to:

### YAML Frontmatter
```yaml
---
date: 2026-08-30
description: Brief one-line summary of note purpose
tags: [project/sample, architecture, backend]
status: active # active | draft | deprecated
---
```

### Callouts & Visual Hierarchy
- `> [!NOTE]` — General context or information.
- `> [!IMPORTANT]` — Strict design rules, requirements, or architecture contracts.
- `> [!WARNING]` — Deprecation notices or dangerous operations.
- `> [!CAUTION]` — Security vulnerabilities, PII handling, or breaking change risks.

### Wikilinks
- Use Obsidian wikilinks for all cross-references:
  - Example: `[[projects/sample-project/architecture/overview.md|Architecture Overview]]`
  - Example: `[[hot.md]]`
