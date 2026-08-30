---
date: 2026-08-30
description: "Master AI Agent Operating Manual & Universal Vault Protocol"
tags:
  - agents
  - instructions
  - protocol
---

# 🧠 Master AI Agent Operating Manual & Vault Protocol

> **Purpose**: This document provides strict operational protocols for any AI Agent (Antigravity, Claude Code, Cursor, Opencode, Codex) reading, interpreting, or modifying this knowledge vault.

---

## 🧭 1. Vault Topology & Hierarchy

```
open-harness/
├── _index.md                     # Global Master Index & Network Map
├── hot.md                        # Master Operational Memory (Active work context across projects)
├── README.md                     # Human & Agent Overview
├── AGENT_INSTRUCTIONS.md         # (This file) Universal Agent Protocol
│
├── system/                       # Global Core Standards & AI Capabilities
│   ├── ai-agent-protocol.md      # Detailed parsing & synchronization rules
│   ├── cross-project-standards.md# Universal engineering, security & UX standards
│   └── templates/                # Standardized blueprints for new items
│
├── projects/                     # Multi-Project Hub
│   └── sample-project/           # [SAMPLE] Project Index, Architecture, Features & ADRs
│
├── concepts/                     # Cross-Cutting Architectural Patterns (API Envelope, Taste-Skill, etc.)
└── sources/                      # Reference Materials, Feedback & Post-Mortems
```

---

## ⚡ 2. Universal Agent Reading Protocol (Context Loading)

When starting a session or assisting with a task, follow this sequence:

```mermaid
flowchart TD
    A[Start Session] --> B[Read hot.md]
    B --> C{Identify Target Project}
    C -->|Specific Project| D[Read projects/<target>/context.md & AGENT_GUIDE.md]
    C -->|Multi-project / General| E[Read _index.md & system/cross-project-standards.md]
    D --> F[Load specific feature / architecture doc as needed]
    E --> F
    F --> G[Execute Task with Strict Project Rules]
    G --> H[Update hot.md & Project context.md before completion]
```

### Mandatory Steps:
1. **Always read [[hot.md]] first**: It contains current blockers, active sprint items, and recent handoff notes.
2. **Read the project's `AGENT_GUIDE.md` & `context.md`**: Each project has specific technical constraints, design tokens, and coding standards.
3. **Use Wikilinks**: Link related concepts using Obsidian wikilinks `[[path/to/note.md]]` or `[[note]]`.

---

## 🛡️ 3. Rules of Engagement for AI Agents

1. **Preserve Truth Over Assumption**: Trust the actual source code over stale documentation. If code and docs diverge, update the vault to reflect reality.
2. **Frontend Taste-Skill Discipline ([tasteskill.dev](https://www.tasteskill.dev/))**:
   - For UI/UX development, use `Leonxlnx/taste-skill` (`npx skills add Leonxlnx/taste-skill`, detailed in [[concepts/frontend-taste-skill.md]]).
   - **Strict Scope**: Exclusive to frontend development.
3. **Token Economy & Caveman Efficiency ([docs.caveman.so](https://docs.caveman.so/))**:
   - In long coding sessions, operate in concise token-saving mode (`/caveman`).
   - Preserve verbatim: code blocks, API names, bash commands, exact error strings.
   - **Auto-Clarity**: Drop brevity automatically for security warnings, destructive actions, or ambiguous multi-step commands.
4. **Security & Data Privacy**: Never log credentials, API keys, or personal data in cleartext.
5. **Idempotent Updates**: Keep vault documentation structured, modular, and maintainable.

---

## 🔄 4. Handoff & Memory Protocol

Before completing any major development session, the AI Agent MUST:
1. Update the project's `context.md` with:
   - What was accomplished (with file paths and tests).
   - What remains pending (broken down by priority/complexity).
   - Decisions made or gotchas discovered.
2. Synchronize `hot.md` if the active focus has shifted.
