# Sources and rationale

Reviewed 2026-11-05. These are short paraphrases and our application of the guidance, not a claim that research establishes one ideal aesthetic. The user's preference is minimal, clean, concise UI across product development, with consistent design-system use and deliberate removal of AI-generated filler.

## Design Taste inspiration

The existing local `design-taste-frontend` skill, found in `~/projects/litmus/.agents/skills/design-taste-frontend/`, includes `references/app-screens.md` for working product interfaces. We adopted its emphasis on purposeful content, real product data, restrained decoration, and inspecting the rendered result.

This skill is self-contained and does not depend on that installation. We did not adopt its random style dealing, mandatory visual signatures, marketing-page image/motion quotas, or blanket colour/font bans. An established product system and the user's task take precedence. The source's study counts and aesthetic rankings were not independently verified and are not presented here as established findings.

## Minimalism and consistency

- [Nielsen Norman Group — Aesthetic and Minimalist Design](https://www.nngroup.com/articles/aesthetic-minimalist-design/): minimalism in usability means removing task-irrelevant noise while keeping necessary information. Application: remove filler without erasing labels, context, or controls.
- [Nielsen Norman Group — Consistency and Standards](https://www.nngroup.com/articles/consistency-and-standards/): both internal consistency and familiar external conventions help people understand interfaces. Application: reuse interaction patterns as well as visual styles; novelty needs a useful reason.
- [Nielsen Norman Group — Design Systems 101](https://www.nngroup.com/articles/design-systems-101/): a system combines reusable components, patterns, and standards and requires maintenance. Application: each project owns a modest, maintained system; the personal skill supplies general decision criteria.

## Managing complexity

- [Nielsen Norman Group — Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/): put frequently needed options up front and make specialised options discoverable on demand. Application: reduce initial clutter without hiding common work or creating deep menu mazes.
- [GOV.UK — Make the service simple to use](https://www.gov.uk/service-manual/service-standard/point-4-make-the-service-simple-to-use): simplicity should help users succeed and be evaluated through usability testing across relevant devices and the complete experience. Application: judge task completion as well as appearance; do not call an assistant's visual review a user test.

## Implementation and usable states

- [Atlassian Design — Design tokens explained](https://atlassian.design/foundations/tokens/design-tokens/): named design decisions encode intended usage and support consistent theming. Application: select tokens by semantic role and extend shared components before creating local variants.
- [GOV.UK Design System — Error message](https://design-system.service.gov.uk/components/error-message/): error messages explain what went wrong and how to correct it. Application: concise recovery guidance remains visible even in a minimal interface; retain field associations and user input.
- [W3C WAI — WCAG quick reference](https://www.w3.org/WAI/WCAG22/quickref/): consult the current criteria for keyboard access, labels, contrast, focus, reflow, target size, and related accessibility needs. Application: aesthetic restraint never justifies making controls unreadable or inaccessible. Meeting a few checks does not establish full conformance; native apps also need their platform's guidance.

## Limits

This is a practical synthesis, not a scientifically validated scoring system. The anti-slop examples are editorial rules of thumb derived from the user's preferences and local Design Taste inspiration. Improve them with actual product work, observed mistakes, and user feedback instead of expanding a universal blacklist.
