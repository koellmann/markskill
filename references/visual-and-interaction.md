# Visual and Interaction Reference

Use this reference for layouts, visual audits, typography, color, data displays, and final visual QA. It skips baseline web/CSS basics modern models already know and focuses on recurring visual failures.

## Observable visual tells

No tell is automatically wrong; flag it when repeated, unearned, or harmful to hierarchy:

| Tell | Typical effect | Correction |
| --- | --- | --- |
| Card soup / nested panels | Every idea gets equal weight; border depth replaces hierarchy | Flatten wrappers; keep boxes only for functional boundaries; use spacing and rules |
| Pill inflation | Everything looks like metadata or a filter | Reserve pills for compact statuses, tags, and toggles |
| Repeated horizontal dividers | Slices page into unrelated strips | Use spacing and headings first; keep rules only at real boundaries |
| Tiny secondary text everywhere | Real content disappears into chrome | Use readable body size for primary info; shrink only genuinely secondary metadata |
| Tiny uppercase eyebrows / `01 02 03` numbers | Adds category noise and fake sequence | Keep only when orientation or order is real content |
| Gradient / glow / glassmorphism by reflex | Spends emphasis without meaning; weak contrast | Use flat solid surfaces; keep one justified focal effect |
| Centered-everything / Hero + 3 cards + CTA | Makes unrelated products look identical | Derive section rhythm and alignment from task and story |
| Oversized headline | Pushes proof and product below the fold | Scale to content and viewport; reveal substance sooner |
| Hero-metric skin | Big number, small label, stat row with no comparison | Show the comparison/decision it supports, or state it in a sentence |
| Second-order tasteful default | Every cleanup converges on the same serif + paper tone + asymmetric split | Return to the subject and pick a justified system |
| Content hidden at rest | Core label/value/action appears only on hover or tooltip | Keep core meaning visible; reveal only secondary detail |
| Ghost cards / colored halo shadows / thick left status bars | Detached hazy boxes or loud stripes | Pick clear border OR neutral offset elevation; carry status with icon, label, tint, or 1px rule |
| Gray text on tinted surface | Muddy, low-contrast text | Derive text color from the actual background and semantic role |
| Modal for a plain task / clipped dropdown | Unnecessary focus trap or broken overflow | Use inline region/sheet for plain tasks; portal/popover for menus |
| Design-system drift | Near-duplicate colors, radii, sizes accumulate | Classify (missing token, shared component, conceptual mismatch, local defect) and fix at the narrowest owner |

## Visual system and hierarchy

- **One visual system:** Reuse shared tokens and component roles across app, marketing, settings, dialogs, and exports. Choose font families, weights, and palette breadth from legibility and brand need — never arbitrary quotas.
- **Hierarchy checks:**
  - Make one element dominant per viewport; avoid two areas competing as "Next" or primary action.
  - De-emphasize supporting chrome before making the primary element louder.
  - >4 equal options at one decision point is a signal: 1 primary, 1–2 secondary, rest in a menu.
  - Watch for memory bridges (recalling an earlier step) and cross-screen context switches.
  - Run the **squint test** (blurred reading order), **skeleton test** (copy stripped, structure still explains sections), and **grayscale check** (color is not the only hierarchy cue).

## Typography

- Inspect existing fonts and tokens first; a common font is not a defect when it fits.
- Scrutinize reflex generated faces (`Fraunces`, `Playfair`, `Cormorant`, `Lora`, `Space Grotesk`, `Space Mono`, `IBM Plex`, `DM Sans/Serif`, `Outfit`, `Plus Jakarta`, `Instrument Sans`, `Inter` as display): each needs a product reason, not "tech wants mono."
- Floors: body >= 16px where appropriate, prose measure 45–75ch, letter-spacing >= -0.04em, display <= 6rem, tabular numerals for aligned numbers. On `Operate` surfaces, one family and a calm fixed rem scale (1.125–1.2) usually beat fluid clamps.
- Dark surfaces are composed, not inverted: light text often needs slightly more line height/tracking and one weight step up. Check dark gradients for banding and borders for muddy ladders.

## Color and data displays

- Name the color strategy before picking values: **restrained** (neutrals + 1 accent, default for Operate/Read), **committed** (1 saturated region), **full palette** (3–4 named roles), or **drenched** (surface is the color). Choose light or dark from the real use scene.
- **Data displays:** Start from the decision/comparison; keep honest scales and common baselines; show missingness, uncertainty, and thin samples explicitly; prefer direct labels over legend lookups; do not repeat the same number across card, chart, label, and caption; provide a text/table equivalent for essential data.

## Interaction, motion, and native platforms

- Keep loading controls stable in width/label and guard duplicate submits. Never use an unexplained disabled button as the only validation model.
- Motion: `Operate` stays crisp (150–250ms, no page-load choreography); exits faster than entrances; animate `transform`/`opacity` only; give `prefers-reduced-motion` an intentional state-change alternative (opacity/color), never global 0ms.
- Input & viewport: use `pointer: coarse` / `hover: none` for touch behavior and width only for layout; break where content fails; budget 30–40% expansion for localization; never hide core functionality on small screens.
- Native iOS/Android: use platform components, dynamic type (`Dynamic Type` / `sp`), semantic system colors, size classes on large screens, and never break system back gestures.

## Visual QA questions

Verify across representative widths, themes, and real states (empty, dense, long, error, open dialogs/menus — not just initial render) using stabilized screenshots ([evidence-and-testing.md](evidence-and-testing.md)):

1. What is seen first, and is it the right thing?
2. After one viewport, would a visitor remember a concrete product capability or only a mood?
3. Are two areas competing to announce the next step?
4. Does the layout still make sense with no gradients, shadows, or icons?
5. Could this page be reskinned into an unrelated product by swapping only nouns?
