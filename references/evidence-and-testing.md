# Evidence and Testing Reference

Use this reference when claims cross from source into rendered, runtime, database, or production behavior.

## Fast iteration and full launch

- Before starting a command, ask what it does. Compiling, packaging, publishing, and reading the published revision are release operations. An additional unit suite, smoke script, browser interaction, screenshot comparison, or device matrix is optional verification unless an enforced gate requires it.
- Default to source inspection and the shortest authorized delivery path. If the build or deploy fails, diagnose the actual failure and retry the failed step. Do not turn a failure into permission to run a broader suite.
- Require explicit confirmation of both a feature freeze and full launch before adding tests or running the full-release deployment tests. A date, branch name, commit, production URL, or request to deploy supplies neither confirmation by itself.
- Preserve test files and existing safeguards. Inspect wrappers before calling them and use an authorized build or deploy entry point that does not run optional checks. Do not disable a mandatory gate to save time.
- Report only the evidence you obtained. Build success and a live revision establish delivery. Keyboard, device, and gameplay behavior remain unverified until someone exercises them.

## Evidence lanes and labels

Keep human judgment, source inspection, and runtime/rendered evidence separate until synthesis, and label material findings:

- **source-confirmed** — directly established by code or content;
- **render-observed** — visible in the inspected rendered artifact;
- **test-confirmed** — reproduced by an executed check or user path;
- **inferred** — plausible, not yet verified;
- **reported** — taken from another party's summary and not re-checked.

## Runtime, database, and production claims

Record:
- the exact query, log line, metric, or command output (not a paraphrase);
- the environment and revision checked;
- whether it ran after the final relevant change; and
- for migrations, invariants checked before/after and rollback status.

A migration passing on a fixture is not production proof.

## Respect project authority

Read the repo's `DESIGN.md`, tokens, shared components, tests, and configured tools first. Treat tokens and documented component contracts as normative unless evidence shows drift. Do not install new linters or visual tools as a side effect of an edit.

## Representative state matrix and visual stabilization

Cover states that threaten the design's assumptions rather than every Cartesian combination:
- **Content:** empty, typical, long, dense, missing/unavailable
- **State:** default, hover, focus, active, loading, error, success, disabled (including menus, dialogs, toasts)
- **Width / Input / Prefs:** narrow mobile + laptop, keyboard + pointer (+ touch if distinct), reduced motion, themes, 200% zoom, l10n expansion

Before relying on screenshots: fix viewport/theme/locale, wait for fonts/images/hydration/network ready states (not arbitrary sleeps), freeze nondeterministic regions only where irrelevant, and label fixture data. Never mask a defect or loosen thresholds to force a pass.

Test full behavioral flows (arrival → action → loading → success/error → recovery/retry/cancel/undo), not just that a click fired.

## Keep the suite proportionate and intact

Tests carry standing maintenance cost: add tests where silent breakage harms users (security, money, data loss, fairness, shared contracts), not by reflex for trivial visual/copy tweaks or settled implementation details.

When maintaining a suite:
- Consolidate duplicate coverage only after confirming every distinct invariant and failure case survives.
- Retire tests only for intentionally removed behavior — never weaken an assertion to pass, and **never bundle bulk test deletions into unrelated feature/UI commits**.
- Report preserved coverage and any intentional removals explicitly.

## Report verification precisely

Name the proving check, run it on the final change, read the full output, and attach evidence:

| Claim | Insufficient | Sufficient |
| --- | --- | --- |
| It builds | Lint or typecheck passed | Build command ran and exited clean |
| Tests pass | Passed earlier or on another tree | Ran on this tree after the last edit |
| Requirements met | Tests pass | Each requirement mapped to a check or observation |
| Delegate finished | Delegate says done | Diff and checks inspected directly |
| Layout fits | Source looks right | Rendered state checked for wrapping/overflow at target widths |
| Visual design ready | Screenshot exists; bounds pass | Passed [rendered design gate](design-restraint.md#rendered-design-gate) with concrete observations |

Hedge words (`should`, `probably`, `seems`) mean the claim outran the evidence. Report commands, viewports/environments, whether screenshots were visually inspected, and remaining untested risks honestly.
