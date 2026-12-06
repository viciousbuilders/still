---
name: product-design-taste
description: Design, build, refine, or review clean product UI/UX with minimal unnecessary detail and consistent use of the project's design system. Use for app screens, dashboards, editors, settings, forms, navigation, components, and websites, especially requests to remove AI slop, clutter, generic styling, or visual inconsistency. Applies across stacks; not for backend-only work or standalone illustrations.
---

# Product Design Taste

Make the interface feel deliberately designed for its product. Every visible element should help someone understand, decide, act, or recognise meaningful product identity. Prefer minimal, clean, concise presentation while retaining the information and controls needed for real work.

The focus is preventing AI-generated filler and arbitrary design decisions. This skill carries reusable principles; each product owns its design system. Do not make every product look identical.

## Respect the task

- Discussion stays discussion; review produces findings; implementation changes only the requested scope. A request to tidy one component does not authorize an app redesign.
- Read the project instructions, design documentation, shared components, theme/tokens, and a nearby representative screen before choosing styles. Inspect relevant rendered UI when available through permitted tools.
- Preserve working flows, content, routes, stack, and brand decisions. Ask only for a missing fact that materially changes the design; otherwise state a reasonable assumption and proceed.
- Treat user preferences as preferences, usability principles as guidance, and measured defects as evidence. Do not call a colour, font, or conventional component inherently “AI slop.”

## Make the design specific

Name the user, their main task, the information needed for it, and the next action. For a small edit, infer this from the surrounding UI; do not manufacture a discovery workshop.

Let the product's actual objects and vocabulary determine the screen. An editor may need a large canvas; an operations tool may need dense rows; settings may need straightforward labelled fields. Do not automatically add a dashboard, hero, KPI strip, sidebar, search box, notifications, or AI assistant.

Use real content and realistic lengths to judge the layout. For prototypes, clearly identify invented examples as sample data; never invent customer proof, live activity, growth, or operational status. Keep demos out of production data paths.

## Follow one product design system

**Existing system:** reuse its tokens, component APIs, and patterns. Inspect usages before creating another button, panel, input, or modal. Matching appearance includes matching behaviour, terminology, states, and responsive conventions.

**No system:** establish only the foundation the current work needs: semantic colours, type hierarchy, spacing, layout/density, borders/radii, component states, and interaction conventions. Put values in the project's normal theme mechanism. In its existing design notes—or one concise `docs/design-system.md` if none exist—record the canonical file locations and usage decisions, rather than duplicating all token values in prose.

**Partial or conflicting system:** follow the closest maintained pattern. Resolve a relevant gap locally; explain a necessary exception. Do not silently introduce a competing style library or migrate unrelated screens. If an existing pattern prevents access or task completion, fix the shared cause within scope or flag it rather than copying the defect.

Use tokens according to meaning, not because their current colour happens to match. Add a component variant only for a distinct reusable need. Custom visualization geometry need not become hundreds of design tokens. Before finishing, check touched screens for new one-off style values, duplicate components, and inconsistent naming or interactions.

Do not randomly draw a new style for every screen. Once a direction is established, new screens inherit it. A design-system change should be intentional, documented where the system lives, and checked against affected usages.

## Remove the filler

Read [anti-slop.md](references/anti-slop.md) when creating a new screen, removing clutter, or reviewing a generated interface. Use its examples as prompts for judgment, not a blind deletion list.

For each questionable element, ask: **What becomes harder to understand or do if this disappears?** If there is no useful answer, remove it. If the answer identifies necessary context, affordance, feedback, or brand identity, retain it in the simplest suitable form.

- Prefer direct task labels over promotional copy. Do not add a subtitle that merely restates its heading, boilerplate reassurance, implementation commentary, or an explanation for an obvious control.
- Avoid decorative badges, tinted icon boxes, stacked card wrappers, gradients, glows, glass panels, oversized hero headings, and motion added solely to look polished. Preserve intentional, useful treatments already established by the product.
- Use space, alignment, typography, and restrained surfaces to establish hierarchy. Quiet borders, cards, status colours, and icons are valid when they explain grouping, interaction, or meaning.
- Keep important actions visible and recognisable. Place genuinely secondary options behind clearly named disclosure; do not hide frequent tasks just to empty the screen.
- Avoid both clutter and emptiness. Density should suit repeated work and the device. Do not invent more content to fill a layout or shrink text to force everything above the fold.
- Keep product character in its content, proportions, typography, and deliberate brand choices. Do not require a decorative “signature element” to prove originality.

## Preserve usable detail

Clean styling must survive real interaction and imperfect data:

- Keep labels, units, necessary instructions, and consequences visible where needed. Use concise action names; icon-only controls need accessible names and a recognisable meaning. Tooltips do not replace essential instructions.
- Give actions appropriate feedback. Account for applicable loading, empty, no-results, error, success, disabled, and permission states. Preserve input on failure and provide a recovery action. Do not fabricate states irrelevant to the feature.
- Prevent consequential mistakes; use confirmation or undo according to the action's risk and reversibility, without interrupting routine work unnecessarily.
- Retain keyboard access, visible focus, logical reading order, accessible names, readable contrast, adequate hit areas, zoom/reflow, and reduced-motion support. Use semantic/native controls and the project's accessible primitives first. Check current platform guidance or WCAG for specific acceptance criteria; a short checklist is not proof of conformance.
- Adapt to supported screen sizes and input methods without hiding essential work. Dense tables may scroll within their region; menus, editors, and forms need deliberate small-screen behaviour. Do not reduce a functional mobile app to a read-only mockup without an explicit requirement.

## Review the result, not just the code

Scale verification to the change. For implementation, use available, permitted rendering and interaction tools; do not mandate one browser, inspector script, or dependency.

Inspect the changed interface with representative content, relevant states, and supported widths. Check the real task from entry to result, keyboard operation, long labels/data, and recovery where relevant. For a visual restyle, confirm the underlying actions still work. Inspect existing themes when touched.

Review in this order of importance: blocked tasks and accessibility defects; missing or misleading information; inconsistent components and patterns; clutter and visual polish. Treat this as prioritization, not a required multi-stage ceremony.

Use the removal question again on the finished screen. Prefer specific findings (“a redundant subtitle pushes the first row below the viewport”) over aesthetic scores or unsupported claims that something looks premium. Fix material issues within scope and recheck affected behaviour. If rendering or interaction could not be checked, report that limitation plainly; never claim a screenshot proves usability.

Report briefly: what changed, which shared patterns were reused or extended, what was checked, and any remaining limitation. Do not append an essay about design to the product UI itself.

## Learn from use

The first version is a working baseline, not a guarantee of excellent UX. Improve it from observed user difficulties and recurring generated-design mistakes. Evaluate completion, hesitation, errors, and recovery on actual tasks when users are available; assistant review is not user research. Add a new rule only when it improves decisions beyond one isolated example.

[Sources and rationale](references/sources.md) explain the inspiration and research behind these choices. Read when refining the skill or discussing why a rule exists; routine use does not require opening every source.
