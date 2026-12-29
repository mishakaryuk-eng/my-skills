---
name: design-consistency
description: Maintain visual consistency while creating or extending interfaces, and review design work against established visual rules across screens and contributors. Use to prevent visual drift in components, typography, spacing, geometry, color roles, states, and responsive variants. This is a consistency check, not a general redesign or usability audit.
---

# Design consistency

Preserve a coherent visual language across screens, components, iterations, and contributors. Equal roles follow equal rules; meaningful differences are allowed. Preserve intentional character and composition rather than making every screen identical.

For icon consistency, use the three placement modes in `icon-library`: standalone, inline text, and aligned list/table columns. Review a rendered example before prescribing a nudge or changing the approved icon set.

## Establish the baseline

Before introducing or judging styles, inspect the available brief, design system, tokens, reusable components, approved screens, and rendered work. Use this precedence:

1. The user's current explicit direction, including an intentional change of direction.
2. The applicable approved design system and documented project decisions.
3. Approved reference screens and components for the relevant product area.
4. Repeated patterns in existing work, treated as provisional inferences.

A newly drawn element or a repeated implementation mistake does not automatically become an approved rule. Do not invent universal radii, spacing scales, fonts, or aesthetic preferences. When references conflict, use their scope and approval status; explain material uncertainty instead of silently choosing your favorite. Ask only if an unresolved choice blocks useful work.

In a new design, establish a small coherent vocabulary in the first representative section and reuse it as work expands. Mark unapproved choices as provisional. When the user changes direction, update the applicable baseline and identify which in-scope elements need migration; do not require consistency with a superseded direction.

## Standalone use and compatibility

Run the workflow in this file independently; companion skills are optional. Do not automatically invoke an entire design audit or redesign because consistency touches several domains.

When skills are used together, separate their responsibilities:

- `icon-library` owns icon provenance: follow the user's icon choice in the current chat or documented project rules. When Misha Naer is requested, use its original SVGs without silent substitution. Otherwise preserve the approved source or choose Lucide or custom SVGs for a new design; Misha Naer is not a global requirement.
- `design-restraint` checks unnecessary separators, stacked outlines, and redundant captions; preserve purposeful simplifications instead of restoring clutter for consistency.
- `reference-style` extracts a proposed visual vocabulary; a selected style such as `neutral-design` supplies applicable visual rules. Preserve the user's selection and scope.
- `spacing-hierarchy` identifies semantic groups and the relevant internal/external spacing relationships; `better-layout` evaluates composition, alignment, reading order, and responsive layout.
- `better-ui` evaluates component craft and interaction detail; `better-typography` evaluates type quality and rendering. This skill checks whether the resulting decisions are applied consistently across equivalent roles.
- `visual-acceptance`, `better-interface`, or another explicitly selected review workflow owns the combined review process and report format. Supply consistency findings to that report rather than requiring another report or duplicating findings.

Use applicable project rules before generic aesthetic recipes. Where no rule exists, relevant specialist guidance can establish a provisional baseline. An explicitly requested style change or specialist improvement may revise that baseline; do not restore the old design merely for consistency. A documented, repeatable defect in readability, interaction, accessibility, or grouping remains a quality issue even if it is consistent. Identify its concrete effect, correct within scope, and propagate the intended rule to affected equivalents. Do not treat a different radius, font, easing, or spacing ratio as a defect solely because another skill prefers a different default.

If a selected specialist proposes a change to an otherwise working approved convention, distinguish the proposal from a confirmed defect. Resolve it from the user's task and applicable baseline instead of silently switching systems. Ask only when an unresolved material choice prevents progress. No claim of precedence here overrides explicit user instructions or required functional checks.

Reuse existing design context, including `.impeccable.md`, `design/reference-style.md`, a design system, or another established record. Keep one authoritative home per decision and link to it. Avoid duplicate token inventories and conflicting approvals. A single set of rendered evidence may support multiple checks when its state, viewport, and revision match.

In standalone reviews, use the concise verdict below. In combined reviews, follow the leading workflow's format and severity scheme; an evidence-based rubric may be reported there without inventing a separate numerical consistency score. Keep consistency findings distinct from quality findings and consolidate a shared root cause once. Passing consistency does not imply passing usability or the overall acceptance review.

## Shared visual decisions

Reuse the project's existing design documentation as the source of truth. If it has no equivalent and you are authoring the design, maintain a short `design-consistency.md` in the project's appropriate documentation location. In review-only work, report a proposed baseline without changing project files unless asked.

Record only decisions that guide subsequent work:

- Scope and baseline references: file/frame/component identifiers or links, viewport and theme where relevant, approval or provisional status.
- Geometry and sizing: radius families, border widths, control heights, icon sizes, and applicable roles.
- Typography: families and role-based styles, including weights, line heights, and tracking where material.
- Layout: spacing scale, grouping rules, alignment, grids, content widths, and density variants.
- Color and surfaces: semantic color roles, elevation, shadows, transparency, and theme mapping.
- Component variants, state conventions, responsive rules, and intentional exceptions with a reason and scope.

Prefer references to existing tokens and components over duplicating their values. Keep this record short and current. Distinguish measured values from estimates inferred from screenshots; never present an estimate as an exact token.

For handoffs, provide the baseline location, relevant references, decisions, exceptions, and unresolved questions. Do not assume another chat has access to this conversation or has read the record. The skill does not itself authorize contacting other chats or delegating work.

## What to compare

Compare elements with equivalent roles, states, themes, density, and viewport conditions. Inspect the following dimensions when present:

| Dimension | Consistency criteria |
| --- | --- |
| Geometry | Radius families fit component size and nesting; borders and shapes use the established vocabulary. One radius for everything is not required. |
| Typography | Equivalent headings, labels, values, and helper text share role-based styles and hierarchy. Check font loading and fallback effects in rendered work. |
| Spacing and layout | Padding, gaps, alignment, grouping, grids, and density follow established relationships. Preserve tighter spacing within groups than between unrelated groups where that is the chosen pattern. |
| Color | Text, surfaces, accents, borders, and feedback retain semantic roles. Allow documented theme-specific values. |
| Actions and components | Primary, secondary, and destructive actions retain their hierarchy. Repeated controls reuse components and justified variants rather than acquiring incidental styles. |
| Icons and imagery | Stroke, fill, optical weight, sizing, alignment, cropping, and illustration or image treatment remain compatible. |
| Surfaces and depth | Shadows, elevation, blur, transparency, and overlay treatment follow a common logic. |
| States and interaction | Hover, focus, selected, disabled, loading, empty, error, and success states follow comparable conventions. Similar controls behave consistently. Include motion timing and easing if motion exists. |
| Responsive variants | Hierarchy and identity survive changes of viewport, content length, localization, and density. Adaptation need not preserve identical dimensions or composition. |
| Visual character | Describe observable traits such as density, contrast, softness, ornament, or typographic expression. Tie any claimed mismatch to those traits rather than personal taste. |

Do not flatten intentional differences between product areas, marketing sections, data-heavy views, or component variants. Optical corrections and accessibility-motivated differences can be valid exceptions. Never preserve a known usability or accessibility defect merely for consistency; flag the conflict and use a coherent corrective pattern within the task's scope.

## Executor mode

Use when creating, extending, or fixing designs:

1. Read the baseline and inspect nearby comparable work before adding a visual choice.
2. Reuse existing styles, tokens, and components. Add a variant only when its role warrants it, and document its scope.
3. Check after the first representative section, when a new component family is introduced, and before delivery. Match checking effort to the change; do not interrupt every small edit.
4. Correct accidental divergence at the shared component or token when that is the cause, after checking the impact on existing uses. Avoid local overrides that hide a systemic mismatch.
5. Reinspect affected instances and representative neighboring screens after corrections. Update shared decisions only for intentional changes.

Make scoped corrections authorized by the task. Do not turn a local consistency fix into an unrequested product-wide redesign.

## Reviewer mode

Use when checking or accepting another contributor's work:

- Establish the same baseline used by the executor. Review the actual artifact, not just the contributor's summary.
- Compare representative repeated components across screens and inspect distinctive new components, relevant states, themes, and viewport variants. State the coverage; do not imply exhaustive review from a small sample.
- Separate confirmed deviations, justified exceptions, and uncertainties. Personal preferences are not defects.
- For each actionable deviation, give the location, comparable reference or governing rule, observed difference, practical effect, and smallest coherent correction. Prefer a screenshot, frame/node reference, component, or file location when available.
- Prioritize broken meaning or action hierarchy, then repeated systemic drift, then isolated visual details. Avoid arbitrary numeric scores and fake precision.
- Group instances with the same root cause into one finding with examples. Do not flood the report with duplicated symptoms.
- End with a scoped verdict: consistent within inspected coverage; needs corrections; or cannot verify specified aspects. An unresolved material gap prevents claiming complete acceptance.

Example: “The fourth field uses a different height from three fields with the same role in this form. No separate variant is defined. Reuse the existing field variant.” Use exact measurements only when verified.

## Visual verification and delivery

Inspect rendered screens, design canvas previews, or actual screenshots using the tools available for the artifact. Shared parameters alone do not prove visual consistency: fonts, wrapping, inherited styles, nested shapes, and optical alignment can change the result.

If rendered evidence is unavailable, perform the useful structural checks and explicitly state that visual verification remains incomplete. Do not fabricate screenshots, claim to have opened inaccessible work, or fail all findings merely because one aspect is unverified.

Keep the final report concise: baseline used, coverage, material findings or fixes, intentional exceptions, and remaining verification limits. Show only information that helps the user assess the result. No findings means no invented recommendations.
