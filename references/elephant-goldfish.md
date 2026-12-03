# Elephant and goldfish

Adapted from Google's [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) (Apache 2.0) and Dave Rensin's essay [Elephants, Goldfish, and the New Golden Age of Software Engineering](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874).

AI writes code faster than humans can audit line-by-line, and a single long session that brainstorms, designs, codes, and reviews validates its own blind spots. The fix is strict separation between **design** and **implementation**, and between **context-rich authoring** and **zero-context review**:

- **Elephant (design only, no code):** the long-horizon session holding the user's goal, project record, conversation, and codebase map. It explores, debates trade-offs, and writes a standalone design specification. It does not write implementation code.
- **Goldfish (zero-context reviewers):** stateless sub-agents with zero conversation history. Each receives only the written specification, referenced repository files, and one lens. Because a goldfish shares none of the brainstorming context, every unstated assumption, missing definition, or hand-wave surfaces as a finding.
- **Implementer (fresh execution):** once the spec passes review and user trade-offs are settled, implementation runs strictly against the approved spec — ideally in a fresh session/context so the spec is proved standalone.
- **User:** owns product trade-offs and final approval of the spec before implementation. Routine technical choices stay with the elephant (`SKILL.md` "Own the outcome").

## When to use it

Use it for multi-file features and refactors, migrations, schema or contract changes, ambiguous designs, multi-file bugs whose cause is not yet proven, and any spec another session or agent will execute.

Skip it when review costs more than the mistake it could catch:

- an obvious single-file fix with an existing check;
- a copy, style, or config tweak;
- fast iteration (`SKILL.md` "Fast iteration");
- a question, lookup, or read-only explanation;
- work the user explicitly asked to keep quick.

## The workflow

1. **Brainstorm (optional, for open-ended ideas).** Explore options with the elephant and write a short concept brief. Run a quick multi-lens goldfish pass on the brief to kill weak premises before investing in a full spec.
2. **Draft the spec (Elephant — no code).** Write the design document to a file, not chat. Cover: problem and non-goals, chosen approach and rejected alternatives, interfaces and data flow, failure modes and recovery, exact files to create/edit/delete, ordered phases that each leave working software, and the concrete check that proves each phase. For large or uncertain specs, draft section-by-section so the user can course-correct before the whole document hardens. Keep implementation code out of the spec.
3. **Review (Goldfish — zero context).** Spawn fresh read-only goldfish reviewers against the spec file and repository using the lenses below. Prompt them to lead with risks, missing logic, and unstated assumptions — never flattery.
4. **Resolve (Elephant).** Verify every finding against the repository. Fix valid gaps directly in the spec, disprove wrong claims with file:line evidence, and bring only genuine product trade-offs to the user as one concise question. Run one targeted re-check on changed sections when blockers were fixed; do not loop until silence.
5. **Implement (from the approved spec).** Hand the approved spec to implementation — in a fresh context/session when the host supports it — applying the repository's coding and test rules. The spec's file list is the write boundary; changes outside it are either spec updates (record why) or scope creep (drop).
6. **Drift check (Goldfish).** After implementation, compare the shipped code and touched docs against the approved spec and fix any divergence before closing.

## Lenses

Give each goldfish its lens text verbatim, not a persona label:

- **Zoom out:** Does this solve the root problem rather than a symptom? Is anything built for a speculative future need? Does existing code or a maintained library already cover it? Search before answering. Is logic in the right layer? Does the spec leak implementation code where it should define interfaces and contracts?
- **Comprehension:** Paraphrase in 2–5 sentences what the spec proposes and how the existing system works according to the spec alone. Any section that cannot be paraphrased cleanly is a blocker. Flag undefined terms, hidden prerequisites, and "the system handles this" hand-waves. The elephant compares the paraphrase against intent; a wrong paraphrase is a spec defect.
- **Critic:** Were real alternatives rejected for concrete reasons? What breaks on retry, duplicate, partial failure, concurrency, auth/security boundary, scale limit, or rollback? Lead with the highest-impact failure modes and unstated assumptions.
- **Readiness:** Could an engineer with zero prior chat history implement this on the first attempt with no open design decisions? Are exact file paths, contracts, buildable phases, and verification commands specified?
- **Drift (post-implementation):** Compare the approved spec and touched docs with the final diff and list every divergence with both locations.

## Sizing

- **Light (default for routine multi-file work):** one goldfish running Zoom out + Readiness together.
- **Standard (contracts, migrations, security, or data risk):** all four design lenses (`Zoom out`, `Comprehension`, `Critic`, `Readiness`) in parallel.
- **Heavy (high-blast-radius changes):** Standard, plus a second Zoom out pass after absorbing Critic additions (fixes tend to add complexity).

Respect [share the machine](execution-and-review.md#share-the-machine) when running parallel reviewers.

## Goldfish brief (strict isolation)

Never pass conversation history, design rationale not written in the spec, "the user already decided", or a desired verdict. If a decision matters, it belongs in the spec; a goldfish flagging its absence found a real gap.

```markdown
## Goldfish: <lens>
Spec: <path> (base <revision>, for post-implementation drift)
Read first: <project record files>
Lens: <verbatim lens text>
You have no other context. Do not edit files. Lead with risks, unstated assumptions, and gaps—no praise. Rank findings Blocker, Major, Nit with section/lines, concrete impact, and file:line evidence. List what you could not verify.
```

## Handling returns and host limits

- A timed-out or empty goldfish did not review. Retry once, then mark `not run` — never count it as clean.
- Merge multi-lens returns into one deduplicated findings file ranked by severity. Keep long reports out of chat; link the file.
- Findings are evidence to verify, not commands. Fix blockers, fix or disprove majors with evidence, take cheap nits and drop the rest.
- When the host cannot spawn a fresh context, use another agent/vendor per [across agents and vendors](execution-and-review.md#across-agents-and-vendors), or run the lenses as a self-check and label the result **self-reviewed** (never independent).
