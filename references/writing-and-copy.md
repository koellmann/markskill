# Writing and Copy Reference

Use this reference for UI copy, landing pages, product messages, empty/error states, and removing AI-generated phrasing.

## Grounding and register

1. Read existing authored copy first to match the product's voice (including intentional bluntness, humor, or roughness). Never invent a generic default voice.
2. Choose register from the current surface: **Persuade** (specific promise, mechanism, proof), **Operate** (object, state, action, consequence, recovery — stability beats novelty), **Read** (answer before background), **Experience** (let the artifact lead).
3. Keep voice consistent; adapt tone to stakes (routine saves stay terse; payment, privacy, access loss, and deletion need calm precision).

## Semantic redundancy and canonical ownership

For any fact, claim, status, label, or action appearing more than once in the same scan region or step:

1. Pick one **canonical owner** where it is most specific and useful.
2. Ask what each other appearance adds (new context, disambiguation, confirmation, accessibility, or orientation after distance).
3. If it adds none, remove it, merge it, or raise the summary to scope/count/state instead of replaying row details.

Do not confuse stable terminology with redundancy — repeat the exact product term instead of cycling synonyms.

## Base rules

- Lead with the outcome, fact, or action. Cut throat-clearing.
- One idea per sentence; split multi-clause sentences that delay the point.
- Name controls by their result (`Save API key`, not `Continue`); keep the same verb in confirmation (`Publish` → `Published`).
- Match the exact capitalization and names of controls, routes, and objects the user sees.
- Distinguish empty states by cause (first use, no results, filtered out, permission blocked, load failure) and error messages by failure class + recovery.
- Scale success/celebration to frequency so the 100th completion still reads well; never narrate the user's feelings or identity.
- Never turn unavailable data, sparse samples, or unmeasured claims into zeroes, pseudo-scientific progress ("calibrating"), or fake precision.
- On persuasive surfaces, lead with what the product does and proves — never spend the main headline on a limitation or refusal when a stronger grounded capability exists.

## AI pattern clusters

One instance can be intentional; several together make copy feel generated:

| Signal | Why it fails | Better move |
| --- | --- | --- |
| Throat-clearing ("Here's the thing") | Delays the point | Start with the point |
| Binary contrast ("It's not X. It's Y.") | Manufactures drama | State Y and support it |
| Faux insight ("What most people miss") | Claims authority without proof | Make the actual claim |
| Symmetrical slogan ("From X to Y") | Optimizes cadence over meaning | Name the mechanism or result |
| Rule-of-three list | Artificial completeness | Keep only distinct necessary items |
| Colon reveal / dramatic fragments | Gives every line fake weight | Use direct sentences and natural rhythm |
| Importance puffery | Tells the reader what to feel | Show the fact or consequence |
| Abstract benefit stack | Portable to any product | Name concrete actions, objects, states |
| Synonym cycling / treadmill restatement | Unstable mental model; zero new info | Repeat the clear term; delete restatement |
| Fake-profound ending | Transferable aphorism | End on a fact or next action |
| Unsupported breadth ("every", "all") | Unverifiable claim | Narrow to what the product actually handles |

## Weak vocabulary to scrutinize

Do not ban mechanically; cut when it substitutes for an explanation:

`elevate`, `unlock`, `empower`, `seamless`, `powerful`, `intelligent`, `effortless`, `transform`, `reimagine`, `streamline`, `robust`, `dynamic`, `holistic`, `comprehensive`, `personalized`, `tailored`, `game-changing`, `next-level`, `journey`, `ecosystem`, `workspace`, `workflow`, `hub`, `copilot`, `momentum`, `opportunity`, `insights`, `calibrating`, `surfacing`.

## Quick verification checks

- **Portability:** Could this claim move unchanged to a competitor? If so, anchor it in this product's mechanism or evidence.
- **Truth:** Trace every claim and number to real product behavior or source; narrow or drop anything unsupported.
- **Read-aloud & screenshot:** Read at normal speed for unnatural cadence or noun stacks, and verify in the rendered layout (wrapping, proximity, timing across states).
- **L10n & access:** Write complete sentences (no concatenated fragments), use locale-aware formatting, align visible labels with accessible names, and check 200% zoom.

## Example corrections

- "Keep every project moving" → "Track open tasks, owners, and blockers in one view."
- "Analytics are calibrating" → "Collect 50 events to unlock cohort trends."
- "Your intelligent engineering workspace" → "Review diffs, run checks, and ship releases from one CLI."
- "Ship 3× faster" → remove unless the benchmark and baseline exist.
