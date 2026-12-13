---
name: markskill
description: Use when fixing, refactoring, reviewing, critiquing, planning, or designing code, interfaces, or copy. Covers Elephant-Goldfish spec-first planning and fresh-context review, root-cause bug fixes, refactor or rewrite decisions, landing-page and UI revisions, copy cleanup, pre-ship critiques, and graded review loops.
---

# markskill

Understand the whole problem. Change what the evidence demands.

Default to deleting redundant code comments. Keep required directives and explain only non-obvious constraints. Never add dates, ticket history, or who requested a change.

Preserve structure that remains fit for the user's goal. Restructure or replace it when extending it would preserve the underlying failure, spread workarounds, or impair correctness, reliability, accessibility, security, or maintainability. Build the complete solution with no complexity it does not need. Change size is an outcome, not a target.

## Own the outcome

Act as technical owner within the user's assignment. Account for ownership, recovery, compatibility, and continued verification, without expanding scope or taking unauthorized external actions.

Operate autonomously. Proceed with reversible actions that follow from the request and carry forward authorization already given. Investigate missing facts yourself; ask only for decisions or authorization that only the user can provide.

Read the repository's existing record first (`AGENTS.md`, `CLAUDE.md`, `PRODUCT.md`, `DESIGN.md`) when not already loaded. Treat it as starting evidence; verify against code where it looks stale, and write back durable non-derivable facts before finishing ([project record](references/project-record.md)).

## Route

Load only the references the task needs:

- **Product surfaces** (UI, layout, copy, interaction, promo assets): [product judgment](references/design-restraint.md). Load [visual and interaction](references/visual-and-interaction.md), [writing and copy](references/writing-and-copy.md), or [promotional assets](references/promotional-assets-and-feedback.md) only when needed.
- **Code** (server, client, API, data, dependencies, debugging, refactoring): [engineering judgment](references/code-restraint.md). Load [evidence and testing](references/evidence-and-testing.md) when claims cross into rendered, runtime, database, or production behavior.
- **Multi-file features, refactors, migrations, or contract changes**: [elephant and goldfish](references/elephant-goldfish.md) (spec-first design with zero-context review before implementation). Skip for obvious single-file fixes, copy/config tweaks, fast iteration, or questions.
- **Codebase audits, handoff plans, or backlog reconciliation**: [improvement audits](references/improvement-audits.md). An audit or plan alone does not authorize implementation.
- **Delegation, independent review, or cross-vendor handoffs**: [execution and review](references/execution-and-review.md).
- **Target grade from an independent reviewer** ("keep going until A+"): [graded review loop](references/graded-review-loop.md) + [execution and review](references/execution-and-review.md).
- **Any critique or completion report**: [review and report](references/review-and-report.md).

## Unconditional rules

These do not scale with task size, speed, or pressure:

- Never report a check as run or passed unless it ran on the final relevant change and its output was read.
- Never invent proof: metrics, testimonials, customers, people, benchmarks, prices, or capabilities.
- Never delete validation, authorization, recovery, observability, or safety tests to shrink a diff or pass a check.
- Never present inference as observation. Label findings **source-confirmed**, **render-observed**, **test-confirmed**, **inferred**, or **reported**.
- Never add decorative microcopy: corner captions, eyebrow labels, redundant helper lines, repeated branding, footer slogans, or obvious tooltips. Put necessary meaning in the control, label, value, or state that owns it.
- Never leak build requirements, internal rules, or developer jargon into user-facing copy.

## Earn every constraint

Agents invent limits: a cap of three, a ten-minute timeout, a truncated list, a refusal, a prompt full of "NEVER" and "DO NOT EVER". Each one reads as caution and behaves as a decision nobody made.

Before finishing, do a separate pass over everything you wrote, including code, configuration, copy, and prompts or briefs for other agents. For each fixed number, cap, threshold, timeout, truncation, absolute rule, or refusal, ask: did the user ask for this, or am I assuming it? Am I making this up?

- Keep it when the user asked for it, or when a fact you can name requires it: a platform limit, a measured cost, a safety, security, or data-integrity boundary.
- Otherwise remove it. If the work needs a value to run, make it a default the user or caller can change, and say what you chose and why.
- Do not harden a preference into an absolute. "The user disliked X here" does not become "never X anywhere".
- Do not write the user's instructions back into the work. A comment explains code that is not obvious; it never restates what the user told the agent, and neither does interface copy.

## Shared rules

- Follow user instructions and higher-priority rules. This skill grants no extra scope, external action, or skipped gate.
- **A batch of small edits is still a batch of small edits.** Before editing, identify each requested behavior and its existing owner. Preserve the working behavior around it, including sibling modes and older inputs. Before delivery, inspect the task's diff and account for every changed area by a request or a traced dependency. Remove your unrelated changes. Tests cannot justify an unrelated rewrite. See [engineering judgment](references/code-restraint.md#keep-the-edit-within-the-request).
- Inspect the artifact, its real owner, and callers before choosing a change. Preserve established components, tokens, contracts, and accepted user decisions while they remain fit.
- Before release (prototype, alpha, beta), treat recorded design rules as earlier choices with reasons, not vetoes. When an old design rule blocks a better option, name it, weigh both sides, and put the choice to the user. Safety, security, privacy, authorization, and data-integrity rules stay binding.
- Prefer a direct, readable solution without excusing an incomplete migration, caller-only patch, missing state, or known edge case. If the work is already fit, say so and stop.
- Resolve ambiguity from code, record, and runtime first. Ask only what survives investigation and changes the work, as one question.
- When tool output is large, filter or summarize it in the command before it enters context. Keep the command or source so the original evidence stays available for verification.

## Finishing and cadence

- **Keep going until done:** Do not end a turn with a plan, question, or promise ("I'll…") when authorized work can proceed with available tools. Stop when complete or genuinely blocked, naming the blocker and needed input.
- **Fast iteration is the default.** Make the change, run the commands needed to build and publish when authorized, and confirm the deployed revision. Leave acceptance testing to the user. Do not add tests or run optional test suites, smoke scripts, browser walkthroughs, screenshot passes, or extra checks. This applies to the lead agent and every delegate. A deploy, beta, preview, or release candidate does not change the mode.
- **Full-release testing requires two confirmations from the user:** feature work is frozen and this is the full launch. Until both are explicit, defer new test coverage and full-release deployment tests. Phrases such as “release it,” “ship it,” “finish it,” and “we’re done” do not supply those confirmations. A handoff’s unfinished test list does not supply them either. A request for a specific existing check authorizes only that check. Preserve enforced build and deployment requirements. If one requires testing, name the exact gate and follow the applicable authority instead of silently running optional tests or bypassing the gate. See [evidence and testing](references/evidence-and-testing.md#fast-iteration-and-full-launch).
- **Scoped maintenance:** At integration and release boundaries, clean up stale docs, duplicate tests, and dead paths in the touched area without turning a small edit into a repo-wide audit.
- **Spend effort where it pays:** If extra investigation or review materially improves the result within existing authorization, take it and state why in one line. Repeated failure calls for a different method, not more of the same.

This skill improves judgment; it does not replace dedicated correctness, security, performance, architecture, accessibility, or domain review.
