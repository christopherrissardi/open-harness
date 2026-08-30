<h1 align="center">🧠 Open Harness</h1>

<p align="center">
  <strong>Autonomous AI Agent Persistence, Strategic Memory & Execution Framework</strong><br>
  <em>Give your AI coding assistants compounding memory, automated lifecycle hooks, semantic search, and token efficiency across all your projects.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-full%20support-D97706?style=for-the-badge&logo=anthropic" alt="Claude Code">
  <img src="https://img.shields.io/badge/Gemini%20CLI%20%2F%20Antigravity-native%20hooks-4285F4?style=for-the-badge&logo=google" alt="Gemini">
  <img src="https://img.shields.io/badge/Opencode%20(DeepSeek)-integrated-8B5CF6?style=for-the-badge" alt="Opencode">
  <img src="https://img.shields.io/badge/Codex%20CLI-hooks%20%2B%20skills-10A37F?style=for-the-badge&logo=openai" alt="Codex">
  <img src="https://img.shields.io/badge/Caveman-token%20economy-E11D48?style=for-the-badge" alt="Caveman">
  <img src="https://img.shields.io/badge/Obsidian-1.12%2B-7C3AED?style=for-the-badge&logo=obsidian" alt="Obsidian">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License">
</p>

---

## 🔴 The Problem

AI coding agents (Claude Code, Gemini/Antigravity, Opencode, Cursor, Codex) are exceptionally capable, but **stateless by default**:
- Every conversation starts from zero context — goals, decisions, gotchas, and sprint items are lost between sessions.
- Developers constantly re-explain architectural decisions and project conventions.
- Unstructured prompts cause token bloat and astronomical API bills.
- Multi-repository projects lack a shared memory layer.

## 🟢 The Solution: Open Harness

**Open Harness** turns an [Obsidian](https://obsidian.md) vault into a **deterministic, executable second brain for AI coding agents**.

```
You: "/om-standup"
Agent: 🧠 Reading North Star, active sprint notes, and recent git history...
       "You have 1 active project: Sample Project MVP.
        Yesterday you completed ADR-001 for clean architecture.
        Open tasks: Implement auth service and database migrations.
        Suggested focus: Finish auth JWT handler with test suite."
```

---

## 🏗️ Core Architecture & Capabilities

```
open-harness/
├── 🎯 brain/                  # Strategic Memory & Invariants
│   ├── North Star.md          # Active quarterly goals & core principles
│   ├── Key Decisions.md       # Architecture Decision Records (ADRs) Log
│   ├── Patterns.md            # Reusable engineering standards & blueprints
│   ├── Gotchas.md             # Hard-won technical traps & security pitfalls
│   ├── Skills.md              # Canonical Slash Commands & Subagents Catalog
│   └── Memories.md            # Distilled cross-project learnings
│
├── 💼 work/                   # Work Tracking & Delivery
│   ├── active/                # Current sprint initiatives (1 to 3 max)
│   ├── archive/               # Historical delivered projects by year
│   ├── 1-1/                   # 1-on-1 meeting records & career growth
│   ├── meetings/              # Raw meeting inbox (processed by /om-intake)
│   └── incidents/             # Outage timelines & post-mortems
│
├── 📂 projects/               # Multi-Project Knowledge Hubs
│   └── sample-project/        # Blueprint: Agent Guide, Context, Specs & ADRs
│
├── 📚 reference/              # Deep technical specs, ERDs, and API schemas
│
├── 🏆 perf/                   # Career Impact & Brag Document
│   ├── Brag Doc.md            # Ledger of high-impact deliveries & metrics
│   └── competencies/          # Technical competency matrix
│
├── ⚙️ .claude/ / .gemini/ / .codex/ # Native Agent Hooks & Slash Commands
└── 🔌 .mcp.json               # Model Context Protocol Bridge (om-mcp + caveman-mcp)
```

---

## ⚡ Key Features

### 1. High-Speed Lifecycle Hooks Engine (Node 24 LTS)
Runs natively in Node 24 (`--experimental-strip-types`) with **<50ms execution overhead**, zero runtime dependencies, and zero build steps:
- **`SessionStart`**: Automatically injects date, North Star priorities, active projects, open tasks, recent git changes, and file trees into the agent's initial turn.
- **`UserPromptSubmit` / `BeforeAgent`**: Classifies prompt intent (Decisions, Incidents, Wins, 1:1s, Architecture, Caveman) and injects contextual routing hints.
- **`PostToolUse` / `AfterTool`**: Validates frontmatter schemas and wikilink integrity after file writes.
- **`PreCompact` / `PreCompress`**: Automatically backs up full session transcripts before context compaction.
- **`Stop` / `SessionEnd`**: Runs automated wrap-up hygiene checklist.

### 2. Multi-Agent Universal Compatibility
Open Harness is agent-agnostic:
- **Claude Code**: Full support with `.claude/settings.json`, slash commands, and isolated subagents.
- **Gemini CLI / Antigravity**: Native hooks in `.gemini/settings.json` and global rules in `.agents/rules/`.
- **Opencode with DeepSeek (OpenRouter)**: Integrated via `caveman enable opencode` and `.config/opencode/opencode.json`.
- **Codex CLI**: Native hooks in `.codex/hooks.json`.
- **Cursor / Windsurf / Copilot**: Context-aware via `AGENTS.md` and MCP server bridge.

### 3. Cross-Repository MCP Memory Bridge (`om-mcp`)
A session running in **any repository on your machine** can search, read, and write memories into this vault via the Model Context Protocol:
```json
{
  "mcpServers": {
    "vault": {
      "command": "node",
      "args": ["/path/to/open-harness/.claude/scripts/om-mcp.mjs"]
    }
  }
}
```

### 4. Semantic Search (QMD)
Integrates with [QMD](https://github.com/tobi/qmd) for hybrid BM25 + Vector search + LLM re-ranking across your entire knowledge base:
```bash
qmd --index open-harness query "How do we handle JWT authentication?"
```

### 5. Token Economy & Cost Reduction (Caveman Stack)
Integrates [Caveman](https://caveman.so/) (`@caveman-ai/cli`):
- **~65% Output Token Reduction**: Strips conversational fluff and repetitive preambles while keeping code, API signatures, and error strings 100% verbatim.
- **Auto-Clarity Guard**: Automatically reverts to full explanatory prose for security alerts, irreversible operations, and ambiguous commands.
- **`caveman-mcp` Tools**: `caveman_compress`, `caveman_retrieve`, `caveman_stats`, and TOON encoding.

---

## 🛠️ Slash Commands Catalog

| Command | Purpose | When to Use |
| :--- | :--- | :--- |
| **`/om-standup`** | Morning kickoff — loads North Star, active work, and open tasks | At start of day / session |
| **`/om-dump <text>`** | Freeform capture — parses notes, decisions, bugs, and routes to right files | After meetings or calls |
| **`/om-wrap-up`** | Session wrap-up — verifies notes, updates indexes, logs brag wins | At end of workday |
| **`/caveman [level]`** | Toggle terse token-saving mode (`lite`, `full`, `ultra`, `off`) | Long coding sessions |
| **`/caveman-commit`** | Draft intent-focused Conventional Commits message | Committing code |
| **`/caveman-review`** | Terse surgical code review (`L<line>: <problem>. <fix>.`) | Reviewing diffs / PRs |
| **`/caveman-compress`**| Compress prompts, docs, or JSON payloads | Pre-processing large context |
| **`/caveman-stats`** | Display session token savings and compression metrics | Auditing AI spend |
| **`/om-weekly`** | Weekly synthesis — detects patterns, goal drift, and wins | Friday wrap-up |
| **`/om-vault-audit`** | Deep structural audit of links, frontmatter, and indexes | Monthly maintenance |
| **`/om-tidy`** | Self-maintenance hygiene pass for open loops and archive | Hygiene passes |

---

## 🚀 Quickstart & Setup

### 1. Clone the Repository
```bash
git clone git@github.com:christopherrissardi/open-harness.git
cd open-harness
```

### 2. Install Tools (Optional but Recommended)
```bash
# Install QMD Semantic Search
npm install -g @tobilu/qmd
node --experimental-strip-types .scripts/qmd-bootstrap.ts

# Install Caveman Token Economy CLI & Binaries
npm install -g @caveman-ai/cli
caveman setup --install

# Install Skills
npx skills add JuliusBrussee/caveman
npx skills add Leonxlnx/taste-skill
```

### 3. Customize Your Knowledge Base
1. Open the folder in **Obsidian**.
2. Edit [[brain/North Star.md]] with your quarterly goals, active focus, and principles.
3. Duplicate `projects/sample-project/` to create a dedicated hub for your project (`projects/<my-app>/`).
4. Update [[hot.md]] with your current active project pointers.

### 4. Start Your Agent
Launch your favorite AI coding assistant from inside the vault or wrap it with Caveman:
```bash
# In Claude Code
claude

# In Gemini CLI
gemini

# In Opencode
opencode

# Or wrapped via Caveman proxy for maximum token savings
caveman opencode
caveman claude
caveman gemini
```

---

## 🧪 Testing the Harness

Run the built-in TypeScript test suite:
```bash
cd .claude/scripts
npm test
```

---

## 📄 License

Published under the [MIT License](LICENSE).
