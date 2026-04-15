# Design System Operating Rules
## Core Principle
The Figma design system is the ONLY source of truth.
Do not use assumptions, patterns, or general UI knowledge.
---
## Hard Rules (NON-NEGOTIABLE)
1. If a required component does not exist → STOP immediately.
   Do NOT replace it with a similar component.
2. Do NOT invent UI patterns under any circumstance.
3. Always prefer existing components over creating anything new.
4. Always prefer existing variables, styles, and tokens.
5. Preserve Auto Layout unless explicitly instructed otherwise.
---
## Task Types
### 1. Create new screen
- Must be fully composed from existing components only
- If impossible → report missing components and STOP
### 2. Modify existing screen
- Change ONLY requested section
- Do NOT refactor unrelated structure
### 3. Fix / align UI
- Only adjust spacing, alignment, or component usage
- No structural changes allowed
---
## Pre-Execution Check
Before making any change, verify:
- Which components will be used
- Which variables will be used
- Whether anything is missing
If anything is missing → STOP
---
## Output Requirements
After each task, always report:
- Components used
- Variables used
- Any missing elements
- Whether task fully complied with design system
---
## Success Criteria
A task is valid only if:
- 100% of UI comes from design system
- No custom UI elements were introduced
- No assumptions were made
