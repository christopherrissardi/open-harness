---
description: "Perform a terse, surgical code review: one line per finding (L<line>: <problem>. <fix>.)."
---

Perform a terse, actionable code review of the current diff or specified files.

Format:
- `L<line>: <problem>. <fix>.` or `<file>:L<line>: <problem>. <fix>.`
- Severity prefixes: `🔴 bug:`, `🟡 risk:`, `🔵 nit:`, `❓ q:`
- Drop pleasantries ("Great work", "I noticed that", "Consider").
- Keep exact line numbers, symbol names in backticks, and concrete fixes.
