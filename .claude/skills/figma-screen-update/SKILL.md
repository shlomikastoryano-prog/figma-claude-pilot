---
name: figma-screen-update
description: Update or create a Figma screen using the existing design system, published components, and variables. Use this when working on pilot product screens that must stay accurate and consistent.
---
# Update or create a product screen in Figma
## When to use
- Creating a new product screen that should follow the existing design system
- Updating an existing screen without breaking the current design language
- Testing whether Claude can work accurately with the current Figma library
## Instructions
1. Read the request carefully and identify the exact screen or frame to work on.
2. Check whether the user provided a Figma link or selected frame.
3. Inspect the existing design structure before making changes.
4. Reuse published components first.
5. Reuse variables, styles, and semantic naming next.
6. Preserve auto layout whenever possible.
7. Avoid hardcoded colors, spacing, radius, or typography if a reusable token exists.
8. Do not invent a new pattern if an existing one can solve the task.
9. If a needed component is missing, stop and list the missing component clearly.
10. Summarize the update at the end.
## Examples
Example input:
Update the filter side panel to support a new status section and keep the current design language.
Example expected output:
The side panel is updated using existing form controls, current spacing patterns, existing type styles, and current section structure. Any missing component is listed explicitly.
## Common edge cases
- Missing component in the library, stop and list the gap
- Ambiguous spacing or typography mapping, reuse the closest existing pattern and note it
- Existing screen is inconsistent, preserve structure and make the minimal safe update
