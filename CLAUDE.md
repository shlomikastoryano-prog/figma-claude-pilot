# Figma Pilot Rules
## Goal
This repo is a pilot for using Claude Code with Figma to create and update product screens based on the existing design system.
## Working mode
- Work only on the selected pilot product.
- Prefer accuracy over speed.
- Use existing library components before creating anything new.
- Use existing variables and styles before using hardcoded values.
- Preserve auto layout whenever possible.
- Keep semantic naming clear and readable.
- If a required component does not exist, stop and explicitly list the gap.
- Do not invent new patterns if an existing pattern can be reused.
- When updating an existing screen, preserve the original structure unless the request explicitly asks for restructuring.
- Keep all edits small and controlled.
## Output rules
- Explain what was changed.
- List which components were reused.
- List which variables or styles were reused.
- If something could not follow the design system, explain why.
