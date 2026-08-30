---
title: "Taste-Skill: Anti-Slop Design Framework for Frontend"
tags: [frontend, design-system, skills, anti-slop, ui-ux, taste-skill]
status: active
updated_at: 2026-08-30
source: "https://www.tasteskill.dev/"
repository: "https://github.com/Leonxlnx/taste-skill"
install_command: "npx skills add Leonxlnx/taste-skill"
---

# 🎨 Taste-Skill: Anti-Slop Guidelines & Frontend Excellence

> **Source**: [tasteskill.dev](https://www.tasteskill.dev/) | **Install**: `npx skills add Leonxlnx/taste-skill`  
> **Strict Scope**: This skill and its variants must be activated **EXCLUSIVELY** for **Frontend development and UI refactoring** tasks (UI/UX, React/Next.js/Vite components, layouts, typography, micro-interactions, and animations).

---

## 🎯 1. Objective & Philosophy

**Taste-Skill** (by Leon Lin) is an engineering design framework crafted to eliminate "AI slop" (common visual tells from LLMs like generic purple glows, identical 3-column cards, unformatted hero sections, and purposeless motion).

### 🚫 Prohibited Patterns (Anti-Default AI Tells):
- **Generic Purple/Blue Glows**: Never use default purple glows without brand justification.
- **Generic Centered Hero**: Avoid centered hero headers without asymmetry when `DESIGN_VARIANCE > 4`.
- **Repetitive Bento/Zig-Zag Grids**: Maximum 2 consecutive sections of alternating image+text. Bento grids must have distinct rhythmic cell spans reflecting real content weight.
- **Fake Screenshot Divs**: Do not draw mockups using bare nested `<div>`s. Use real component code, live previews, or editorial assets.
- **Eyebrow Overload**: Maximum 1 uppercase eyebrow label per 3 sections.

---

## 🎛️ 2. The Three Dials (Core Parameters)

Before generating any frontend code, calibrate three parameters:

| Parameter | Range | Description |
| :--- | :--- | :--- |
| `DESIGN_VARIANCE` | 1 (Total Symmetry) to 10 (Artistic Asymmetry) | Controls grid layout, section variance, and visual rhythm (Default: 7-8). |
| `MOTION_INTENSITY` | 1 (Static) to 10 (Kinetic Physics) | Controls micro-interactions, hover springs, and transitions (Default: 5-6). |
| `VISUAL_DENSITY` | 1 (Spacious Gallery) to 10 (Cockpit Data-Dense) | Controls padding, whitespace, and compact hierarchy (Default: 3-4 landing, 6-7 dashboard). |

---

## 📐 3. Design Engineering Rules

### 🔤 Typography:
- Prefer modern, distinctive typefaces: `Geist`, `Satoshi`, `Cabinet Grotesk`, `JetBrains Mono`. Avoid blind defaults.
- Any italicized text with descenders (`y`, `g`, `j`, `p`, `q`) must maintain `leading-[1.1]` minimum and bottom padding to avoid clipping.

### 🎨 Color Discipline:
- Maximum 1 primary accent color, maintaining strict fidelity to **Project Design Tokens**.
- Enforce **Color Consistency Lock**: keep brand colors uniform across all views and micro-states.

### ✨ Animation & Performance:
- Animate **only** `transform` and `opacity` for 60fps GPU acceleration.
- Strictly honor `prefers-reduced-motion` settings.
- Never attach raw scroll listeners in component state; use `useScroll` or `ScrollTrigger`.
