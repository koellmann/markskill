# Engineering judgment

Use this reference when adding, fixing, refactoring, reviewing, or removing code; changing dependencies; or moving behavior between layers.

## Trace before choosing scope

Before editing:

- identify user-visible behavior and invariants that must hold;
- locate the owning module, callers, state boundaries, and existing tests;
- search for canonical helpers, components, types, and installed dependencies before creating another;
- separate the reported symptom from the shared cause; and
- cover plausible missing, empty, malformed, duplicate, stale, delayed, and boundary inputs without building defensive machinery for impossible cases.

## Keep the edit within the request

- Start with the current diff so you can tell your work from changes already present. For a small batch, map each request to its owner and the affected callers. Keep this in working context. A separate plan or review is unnecessary for a direct edit.
- Trace any shared code before changing it. Preserve existing defaults, stored data, caller contracts, and behavior in other modes unless the request changes them. Reuse the current path if it fits. Leave nearby cleanup, formatting, renames, and refactors alone.
- If the diff grows, identify the exact dependency that forced each additional area. Keep required companion changes, such as generated files that must match their source. If the fix needs a broader rewrite, explain the concrete blocker and get agreement before expanding the task.
- Review the diff against the requests before handoff, commit, or deployment. Remove your unexplained edits and keep pre-existing work intact. If a working path breaks, first trace and remove the unintended behavior change. Apply the testing rules in `SKILL.md` separately.

For example, if changing a stream channel leaves a stale display name, trace which state owns the name and image. Update that identity through the existing channel path. Keep unrelated menus, connection flows, and saved settings out of the diff.

## Diagnose before fixing

When the cause is not established:

1. Read the full error, stack, codes, and first project frame; reproduce or gather closest runtime evidence.
2. Check recent diffs, commits, dependencies, config, and environment since the behavior last held.
3. Trace the failing value backward across boundaries; add temporary boundary logging once if static tracing stalls.
4. Compare with a nearby working path.
5. State one evidence-supported hypothesis and run the smallest experiment that separates it from alternatives.

Do not stack speculative fixes. If repeated failures expose shared state or broken contracts, fix the boundary or owner instead of patching callers.

## Choose the warranted intervention

Combine as needed; no option wins merely by being smaller or newer:

- **Remove** dead behavior, duplicate paths, or unrequested layers when the user's goal still holds.
- **Reuse** a fit repository owner, platform/standard-library capability, or installed dependency.
- **Implement** focused code for the traced flow without speculative abstractions, factories, or flags.
- **Restructure, migrate, or replace** the owner when extending it preserves the underlying failure or unsafe coupling — including every consumer, recovery path, and removal condition.

Keep diffs coherent: optimize for clean ownership and readability, not lowest line count. Never delete guards, validation, or recovery to shrink a diff.

## Fix the owner, not the symptom

1. Find every caller and sibling path through the broken invariant.
2. Fix the invariant at its shared owner (keep a caller-only patch only when semantics genuinely differ).
3. Inspect the sibling or boundary path to confirm it uses the corrected owner. Run or add tests only under the testing rules in `SKILL.md`.

## Comment the code as it is

Delete the whole comment if the code explains itself. Keep required directives and only the shortest useful explanation of a present invariant or non-obvious constraint. Omit dates, ticket numbers, authors, requester names, and change history, including in migration comments. Keep historical records in version control or a changelog.

## Make dependencies earn their cost

Check platform/std-lib and existing repo packages first; add a dependency only when it reduces real maintenance/edge-case risk (parsing, crypto, i18n, rich UI) and fits security, licensing, bundle, and runtime constraints. Never replace a mature library with hand-written code solely to shrink `package.json`.

## Preserve the safety floor

Never simplify away:

- boundary input handling for plausible missing, empty, malformed, duplicate, stale, or delayed cases;
- validation and authorization at trust boundaries;
- error handling, transactions, idempotency, recovery, and observability;
- security, privacy, rate limits, and abuse controls; or
- accessibility semantics, keyboard/focus behavior, reduced motion, honest UI states, and layout stability.

## Verify in proportion

- Non-trivial logic needs focused evidence that fails on the broken behavior and passes on the fix.
- **Prove new tests by reversion:** run passing, revert/mutate the fix, confirm it fails for the right reason, then restore.
- Name the realistic production break a test catches; assert consumer-visible behavior and owned contracts rather than source strings, constants, or mock presence.
- Wait on explicit conditions with timeouts for async code; never bump sleeps to hide flakiness.
- Before deleting code or dependencies, check callers, imports, configs, generated outputs, and entry points.
- Re-run relied-on checks on the final merged tree; treat new warnings as findings.

## Review code for judgment

Separate correctness from complexity until synthesis. Report only concrete replacements (`Remove`, `Reuse`, `Platform`, `Collapse`, `Re-home`, `Strengthen`, `Split`, `Migrate`, `Replace`) with location, effect, evidence, exact fix, and preserved guards. If the code is already direct and well-owned, say so and stop.
