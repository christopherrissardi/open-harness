---
description: "Compress a prompt, document, or data payload to minimum token size while preserving semantic truth."
---

Take the provided text, prompt, or technical document and compress it to minimum token weight.

Guidelines:
1. Strip unnecessary filler, conversational scaffolding, and redundant descriptions.
2. Maintain all technical invariants, data schemas, constraints, and instructions.
3. If `caveman-mcp` is available, utilize `caveman_compress` or TOON encoding for JSON data.
4. Report before/after character and estimated token reduction.
