# Product judgment

Use this reference for product surfaces, layout, visual interaction, interface copy, and visual review. Load narrower references only when the task needs them.

## Operating mode

- **Create:** Ground the brief, commit to one direction, build, and verify. Ask at most one question that decides direction (success criteria, what must stay untouched, or what would feel wrong); assert the rest and invite correction. Never ask for CSS values or an aesthetic mood.
- **Critique:** Report the few highest-leverage findings without editing. Walk the primary action as an impatient expert, first-time user, keyboard/screen-reader user, stress tester, and interrupted mobile user; report specifically what broke. Name observable patterns and effects, never guess whether AI wrote it.
- **Revise:** Inspect the current surface, fix the underlying structural or copy problem, then inspect the rendered result.

Preserve established typography roles, color roles, interaction behavior, accessibility, canonical assets, and accepted user decisions while they remain fit. Reuse real components instead of building lookalikes. If the surface is already clear and distinctive, say so and stop.

## Surface mode and refinement intent

Choose the mode from the surface in front of the user, not the company:

- **Persuade** (landing, pricing, marketing): help a visitor decide and act; every promise still needs evidence.
- **Operate** (app UI, dashboards, forms, editors, settings): scanability, stable terms, honest state, and predictable interaction outrank novelty.
- **Read** (docs, articles, help, reports): sequence, measure, navigation, and comprehension.
- **Experience** (portfolios, galleries, demos): let the artifact lead; interface chrome recedes.

Match the refinement intent to the request (do not run all of them by default):

- **Clarify:** fix object, state, label, action, or recovery meaning.
- **Distill:** remove duplication, competing choices, and cosmetic wrappers around one clear job.
- **Harden:** cover real content extremes, permissions, failures, localization, and narrow viewports.
- **Polish:** fix local inconsistencies at the narrowest owner (missing token, shared component, or local defect).
- **Bolder:** raise a timid section to match the page's strongest existing moves in the same vocabulary, then quiet surroundings so one move reads.
- **Quieter:** lower saturation/weight/motion while keeping anchors intact (quiet is not grayscale).

## Pre-composition gate

Settle these in a compact internal note before building or recomposing (working reasoning, never product copy):

1. **Job and identity:** The user's task, next action, surface mode, real states (empty, loading, dense, error), and authored visual anchors. Borrowing a workflow never justifies replacing the product's character, assets, type, or color roles.
2. **Requirement ownership:** Map each requirement to the behavior, data, control, or state that satisfies it. A new requirement does not imply a new paragraph, badge, or card.
3. **Visible content (Text admission rule):** Before adding text, name what the user lacks right now and what decision or action depends on it. If none, omit it. Put meaning in the owning button, label, value, or field error first. Never pad space with decorative captions, eyebrows, repeated branding, footer mottos, or obvious tooltips. Keep actionable errors, consequential warnings, timers/counts needed to act, and explicitly requested authored copy.
4. **Composition:** Establish one dominant focal point, clear reading order, and real enclosure depth. Give every box a functional boundary (interaction, clipping, scrolling, selection, state, or distinct content context); use spacing, alignment, type, and occasional hairlines where no boundary exists. Never plan to rescue a broken hierarchy with helper text or nested cards.

For iterative revisions, keep a compact decision ledger separating durable rules (canonical asset, type roles, density, accepted decisions) from one-off tuning values so fixing one complaint never regresses an earlier accepted decision.

## Structure, words, and interaction

- **Words** ([writing-and-copy.md](writing-and-copy.md)): One canonical owner per fact/status/action in a scan region; lead with outcome or action; stable terminology; honest uncertainty; never spend a persuasive headline on a limitation when a stronger grounded capability exists.
- **Visuals** ([visual-and-interaction.md](visual-and-interaction.md)): One coherent visual system via shared tokens; flatten `panel -> card -> sub-card -> pill` border ladders; spend accent color sparingly; pass the squint test (dominant element and groups still read when blurred).
- **Interaction & a11y:** Native semantics before ARIA; full WAI-ARIA pattern contract for custom composite widgets (dialog, combobox, menu, tab, grid); visible focus and focus return; never rely on color alone; meaningful reduced-motion alternative (not global 0ms).

## Rendered design gate

Before claiming visual completion, inspect the rendered whole surface at intended display sizes (desktop and mobile, real short/long content, and changed interaction states — not only source, DOM, or cropped thumbnails):

- **Identity and hierarchy:** Name what the eye sees first and the next action. Confirm authored product character survived and groups still read when blurred.
- **Text admission:** Read every visible line in context; confirm no decorative microcopy, requirement narration, or duplicate explanation remains.
- **Readable type:** Check computed sizes, weight, contrast, and wrapping at normal scale (body >= 16px where appropriate, comfortable measure). Never shrink text to fit clutter.
- **Enclosure depth:** Verify boxes earn their boundary and pills/dividers have a structural job.

Record concrete **render-observed** notes for each check, not "browser checked" or "no overflow." Fix failures in one coherent batch and recheck. If you cannot inspect a render, mark visual verification incomplete — source review cannot pass this gate.

During active Create/Revise work, treat diagnostic complaints ("this looks wrong") as requests to diagnose and fix. If feedback shows the concept itself is wrong, stop nudging pixels and re-ground the surface first.
