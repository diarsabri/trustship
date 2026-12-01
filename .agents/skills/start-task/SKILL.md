---
name: start-task
description: Coordinate a substantive implementation task in this TrustShip project, from discovery through implementation, isolated checks, and fresh review. Use for new features, substantial fixes and refactors; continue existing tasks in place. Skip questions, read-only work, tiny edits and explicitly assigned worker/reviewer jobs.
---

# Start a task

Turn the user's ordinary task request into a coordinated change. The current
session is the coordinator; the request supplies the goal. Do not ask the user to
initialize an orchestrator or repeat a kickoff prompt.

## Establish ownership and scope

Read the project's `AGENTS.md`, `.agents/workflow.json`
and (in full-layout repos) [workflow](../../WORKFLOW.md), plus relevant application guidance.
In `--minimal` repositories (`runtime.install_mode: "minimal"`), run workflow commands via
pinned `uvx trustship@<version>` instead of `python3 .agents/workflow.py`.

- Honor an explicit worker/reviewer assignment or Task/Dispatch IDs first. Follow
  that role and its scope; do not promote yourself to coordinator or dispatch
  nested workers. A request to arrange a branch/PR review uses `review-pr`;
  a dispatched reviewer follows its injected review contract, not the arranging
  steps of that skill.
- For a follow-up, resume the current task, approved scope and pending checks.
  Recover the exact session when necessary; do not create another task/worktree
  merely because a new message arrived.
- Answer questions and perform read-only investigation directly. Handle small,
  understood, low-risk edits directly under project rules. Classify by behavior,
  uncertainty and risk, not file or line count. If an investigation leads to a
  substantive change, use this intake before implementing it.

Inspect Git status and the relevant code before editing. Reuse a workspace already
owned by this task. Preserve unrelated work; if isolation is needed, use Orca's
installed workspace guidance to prepare a task checkout from committed files.
Never move, stash or commit unrelated changes to make a checkout clean. Do not
launch a second writer in an occupied checkout.

`python3 .agents/workflow.py start` (or `uvx trustship@<version> start` in `--minimal` repos)
is an optional Orca launcher for a **new** coordinator session; do
not call it as initialization from an existing coordinator. If a separate client
is actually needed, make one explicit handoff with the objective, workspace,
branch/HEAD, current scope, evidence and next action; verify the original writer
has stopped before takeover.

## Make the work concrete

Investigate enough to state the intended behavior and observable acceptance
criteria. Explain the approach briefly. Ask only for missing product decisions or
constraints that affect the result; continue independent discovery meanwhile.
Do not ask for approval to read code or perform already authorized routine work.

Check the project's actual verification commands, trusted gate dependencies and
enabled role/model profiles. Use the current session for discovery. Prerequisites
depend on the execution path:
- **Direct coordinator work (default):** No committed spec, Orca, or broker probe is
  needed; implement on a feature branch, run `gate` (use `--clean` for commit-specific
  verification), and arrange a fresh review (`review-pr`).
- **Delegated `sandbox-worker`:** Requires an explicitly approved, committed spec under
  `specs/` (pass `--base` to anchor sensitive-pattern policy); Orca is optional.
- **Opt-in `file-broker` dispatch (full layout):** Before dispatch, resolve coordinator
  eligibility, account/model availability, Orca readiness, and scoped adapter probes.
Missing readiness blocks the affected dispatch, not independent planning. Never silently
enable a disabled provider/profile or fall back to an unconstrained worker.

When delegating a bounded task to a cold worker, follow
[spec-and-delegate](../spec-and-delegate/SKILL.md): draft the spec, obtain explicit
approval of that spec and commit it before launching the implementer. A task
request alone is not approval of a spec that has not yet been written. Reuse an
existing approved spec when the task remains inside its scope. Direct coordinator
changes remain the lightweight default when delegation adds no value.

## Carry the task through

Keep the same coordinator responsible for dispatch, questions, complete-diff
inspection, meaningful checks, documentation and fresh independent review under
the project contract. Use the existing authorization for commits/publication;
leave PR merge to the human. Report actual results and anything still blocked.
Instruction-based routing helps the agent select this workflow; the scoped tools
and review gates enforce their own boundaries. Do not claim the skill itself is
an execution hook or proof that worker/model access is qualified.
