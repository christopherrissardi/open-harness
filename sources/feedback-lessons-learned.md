---
date: 2026-08-30
description: "Lessons learned, retrospective action items, and systemic improvements"
tags:
  - sources
  - feedback
  - retrospectives
---

# 📚 Lessons Learned & Continuous Improvement

> **Purpose**: Systematic capture of retrospective insights, post-incident takeaways, and code review observations.

---

## Key Learnings
1. **Explicit Invariants Beat Verbal Agreements**: Maintain rigid architectural contracts in `brain/Patterns.md` rather than relying on session-to-session memory.
2. **Fail Closed in Automated Hooks**: All pre-commit and prompt classification hooks must fail open or fail safely without ever crashing the user's development flow.
