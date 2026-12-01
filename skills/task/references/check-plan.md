# Check guide — a plan

You check a plan you did not write, before anyone builds on it. A wrong plan costs every later
step, so read it as the person who will have to build it tomorrow. Output and levels:
[contract](../../../docs/contract.md), "Findings".

## Read first

1. The task file: the request (the human's words), acceptance criteria, scope, **decisions**.
2. The plan (`tasks/<status>/<KEY>/plan.md` or the task file's `## Plan`); the architecture file, the
   approved mock-ups and `journeys.md` if the plan names them or the task has them.
3. The touched repos at `origin/<base>`: their `AGENTS.md` / `CLAUDE.md`, then the files the plan
   names.

Not the planner's notes or replies: judge the plan, not the reasons given for it.

## What to look for

- The manual scenarios, automated suites and CI jobs cover the important risks. Each affected app
  has a feasible review environment and a verified or verifiable startup procedure, including
  prerequisites, the entry point for the human, any shared slot and cleanup.

- **Covers the request, no wider.** Every acceptance criterion maps to a step; nothing in the plan
  that nobody asked for. A step against a recorded decision of the human is BLOCKS.
- **Builds the journeys.** Every step of `journeys.md` has a part of the plan that makes it
  happen, including the steps marked "needs change"; a step with no part is a finding.
- **True about the code.** Every claim about the code ("component X already does Y", "endpoint Z
  returns …", "no other caller") — open the file and check. A false claim the plan rests on is
  BLOCKS.
- **Contradictions and gaps.** Between parts, between the plan and the mock-ups, between the
  contract and both sides that use it: names, shapes of data, error codes and texts, order of checks.
- **What can break.** Other callers of changed code, migrations, data already stored, other
  repos or apps that read the same thing, permissions, translations, configuration.
- **Checks.** Each change has a check or test that would fail if it were wrong; what stays unchecked
  is named.
- **Parts and order.** Each part buildable and checkable on its own, the first useful alone; what
  others depend on comes first; parallel parts do not write the same files.
- **Reuse and structure.** For each helper the plan adds, search the repos by purpose for one that
  already exists. A plan that copies existing code instead of reusing or extracting it, without
  a fork for the human, is a finding (MUST). So is a module the plan would make mix unrelated
  concerns or grow well past the repo's usual file size.
- **Forks for the human** are at the top, each with a default; no hidden decision in the middle.
- **Readable.** Any plan file over 200 lines is MUST: the human cannot approve it; it must be split
  into an index and stage files (contract, "Writing"). Also flag a small plan in the task file over about 50
  lines, a part, stage or step id without a human name beside it, override layers ("X wins over Y"), and a fact
  repeated in several sections (MINOR).
- **Estimate** plausible for the steps listed.
- The repo's own rules (layers, patterns, naming) are followed by the plan, not argued with.

Do not rewrite the plan and do not propose a different approach unless the planned one cannot meet
the request — then say why, with evidence.

## Limits

About 40 tool calls. Read the files the plan names and their direct callers; search for other
callers with Grep. Do not run the app; do not read the whole repo.

## Output

Your report at the path in the brief, in the contract's findings format. Verdict line:
**build** (= satisfied) · **build after fixes** (= not satisfied: MUST only) · **don't build**
(= not satisfied: a BLOCKS). For each finding say whether you checked it in the code or by reading
the plan only.

On a re-check: per your earlier finding — closed / not closed / the fix made a new one; new
findings only where the fix caused them.
