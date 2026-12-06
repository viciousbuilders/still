# Spotting unnecessary generated UI

These are common failure patterns, not banned CSS properties. Apply the product's system and task context. The useful output is a clear interface, not a count of removed elements.

## Copy without information

- “Manage your projects effortlessly” under “Projects”: remove it when it adds nothing; retain an explanation if it clarifies unfamiliar scope or consequences.
- “Unlock powerful insights” above a generic chart: name the actual measure or remove the chart if no decision needs it.
- “Click the Save button to save your changes”: let a clear Save action do the work. Keep necessary information about autosave, propagation, or irreversible effects.
- Technical implementation notes such as “Powered by React,” raw sync plumbing, or internal AI reasoning: keep them out of normal product flows unless they help this product's user make a decision. Developer products may legitimately expose technical details.

## Decoration masquerading as structure

- Every row has a colourful icon tile, badge, chevron, border, and shadow: retain only signals that convey identity, state, grouping, or an available action.
- A card inside a card inside a card: simplify to a coherent region with spacing or one useful boundary.
- A large greeting, subtitle, and stats strip push the working content down: prioritise the actual work. A meaningful personal summary can still belong.
- Every action has the same bright fill: restore the system's action hierarchy. Multiple independent task regions may each need an important action; do not enforce one primary button for an entire complex app.
- Grey-on-grey microtext passes as sophistication: restore readable type and contrast. Small and pale are not synonyms for minimal.

## A template choosing the product

- Four metrics appear because the layout has four slots: include only measures relevant to decisions. Label time ranges and units; distinguish zero, missing, loading, and error.
- Charts repeat numbers without revealing a useful relationship: use direct values or a list. Keep charts when trends or comparisons genuinely help.
- A settings page gets a marketing hero, feature cards, or testimonial: start with the settings task and existing patterns.
- Search, notifications, Export, and Share appear on every screen: include them only when they work and serve a real need. Preserve existing useful capabilities during cosmetic cleanup.
- A working table becomes giant cards to look modern: keep the comparison and scanning efficiency users need. Adapt to device constraints without dropping critical fields.

## Hidden inconsistency

- A new dialog has slightly different radii, spacing, button ordering, and dismissal behaviour: use the shared dialog and action pattern.
- A token is used only because it happens to be blue: choose the semantic role so themes and state changes remain meaningful.
- A restyle adds dozens of CSS overrides around the component library: fix or extend the appropriate shared primitive instead, within the authorized scope.
- New empty states invent mascots, motivational slogans, or irrelevant calls to action: explain the current state and the useful next step, if any.

## Things restraint must not remove

Field labels; necessary instructions; visible focus; critical warnings; error recovery; accessible names; meaningful status; units and baselines; product/workspace identity; navigation context; important actions; functionality the user asked to preserve.

A border, purple accent, familiar font, card grid, or conventional sidebar is not evidence of AI authorship. Diagnose the unnecessary or inconsistent decision, not the visual ingredient.
