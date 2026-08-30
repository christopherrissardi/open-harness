---
date: 2026-08-30
description: "Open Harness Dashboard — Your AI Agent's Persistent Second Brain"
tags:
  - dashboard
  - home
  - index
---

# 🏠 Open Harness Dashboard

> **Welcome to Open Harness**: A multi-agent memory vault and execution framework for AI coding assistants (**Claude Code**, **Gemini CLI / Antigravity**, **Opencode with DeepSeek**, **Codex CLI**, and **Cursor**).

---

## 🧭 Fast Navigation

```
open-harness/
├── 🎯 brain/                  # Strategic Memory & Invariants
│   ├── North Star.md          # 🌟 Goals, priorities, and active quarterly focus
│   ├── Key Decisions.md       # 🏛️ Architecture Decision Records (ADRs)
│   ├── Patterns.md            # 📐 Engineering standards & design patterns
│   ├── Gotchas.md             # ⚠️ Known technical traps & pitfalls
│   ├── Skills.md              # 🛠️ Canonical Slash Commands & Subagents Catalog
│   └── Memories.md            # 🧠 Auto-distilled persistent lessons
│
├── 💼 work/                   # Work Tracking & Delivery
│   ├── active/                # ⚡ Active sprint items (1 to 3 projects max)
│   ├── archive/               # 📦 Completed projects by year
│   ├── 1-1/                   # 🤝 1-on-1 meeting notes
│   ├── meetings/              # 📥 Meeting transcripts & raw exports
│   └── incidents/             # 🚨 Incident logs & post-mortems
│
├── 📂 projects/               # Multi-Project Hub
│   └── sample-project/        # 🚀 Project guides, context, architecture & ADRs
│
├── 📚 reference/              # Deep Technical Documentation
│
├── 🏆 perf/                   # Career Impact & Achievements
│   ├── Brag Doc.md            # 🥇 High-impact deliveries, metrics & wins
│   └── competencies/          # 📊 Skills & competency matrix
│
├── 📊 bases/                  # Obsidian Dynamic Database Views (.base)
└── 📝 thinking/               # 💭 Ephemeral scratchpad for rascunhos
```

---

## ⚡ Daily Agent Workflows

```mermaid
graph LR
    A[🌅 Morning Kickoff<br/><code>/om-standup</code>] --> B[💬 Deep Coding & Decisions<br/><code>/caveman</code>, <code>/caveman-commit</code>]
    B --> C[🗣️ Freeform Capture<br/><code>/om-dump</code>]
    C --> D[🌆 Wrap-up & Memory<br/><code>/om-wrap-up</code>]
```

1. **Morning Kickoff**: Start your day in chat with `/om-standup`.
2. **Coding with Token Economy**: Use `/caveman` to cut token waste by up to 65%.
3. **Capture Decisions & Wins**: Use `/om-dump <text>` after meetings or technical breakthroughs.
4. **Wrap-up Session**: Say `"wrap up"` or run `/om-wrap-up` to synchronize memory, update indexes, and log achievements to [[perf/Brag Doc.md]].

---

## 🔗 Core Links
- Master Index: [[_index.md]]
- Master Operational Memory: [[hot.md]]
- Universal Agent Protocol: [[AGENT_INSTRUCTIONS.md]]
- Architecture & Hooks Spec: [[ARCHITECTURE.md]]
- Commands & Subagents Catalog: [[brain/Skills.md]]
