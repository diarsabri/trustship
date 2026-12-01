---
name: spec-and-delegate
description: Turn a settled change into an approved committed spec and delegate bounded implementation through the project's TrustShip workflow.
---

# Specify and delegate

Read `AGENTS.md`, `.agents/workflow.json` and
[the workflow](../../WORKFLOW.md). Use this for a concrete planned change;
finish discovery with the coordinator before treating it as bounded implementation.

1. Draft `specs/<task>.md` from [the spec template](references/spec-template.md) with
   **Goal**, **Invariants**, **Acceptance criteria**, **Out of scope**, any
   sensitive-file reasons, and actual coordinator checks. Record the planner and select
   an enabled exact reviewer profile (preferring a different provider than the planner's).
   For opt-in `file-broker` dispatch, select an enabled `roles.implementer` profile
   (Claude only; never silently substitute a disabled broker profile) and include the
   optional `agent-task` file-list block. For native `sandbox-worker`, pass `--agent`
   (`claude`, `codex`, or `gemini`) and an exact `--model` directly—`sandbox-worker` does not
   consult `roles.implementer` enablement (which governs broker confinement).
2. Ask the user to approve the draft. Existing authorization governs routine work
   inside scope; a cold implementation dispatch still requires the spec itself to
   be explicitly approved. Mark `status: approved` and commit only the spec before launch.
3. Execute the worker:
   - **Sandboxed native worker (default for Intent & Invariant specs):** runs directly
     from the spec (no `plan` manifest or Orca attachment required) in a prepared clean
     checkout, strips selected credential environment variables (retaining `HOME`),
     freezes approved sensitive paths and `--base` sensitive-pattern policy before launch,
     lets Claude, Codex, or Gemini CLI iterate with local tests/linters under the native client
     permission boundary, audits changed paths after execution, and writes a receipt
     under `.tmp/sandbox-workers/<starting-sha>-<agent>/`:
     `uvx trustship@0.1.1 sandbox-worker --spec specs/TASK.md --base main --agent codex --model gpt-6.2-sol --dry-run`
   - **File-only MCP broker (opt-in `plan --confinement file-broker`, full layout):**
     generate the manifest and brief with
     `python3 .agents/workflow.py plan --spec specs/TASK.md --role implementer --confinement file-broker`,
     prepare, probe and launch the scoped Claude client using
     [task permissions](../../docs/task-permissions.md), attach the exact Orca terminal,
     and end your turn after independent Orca dispatch.
4. Inspect the complete diff (and `worker-receipt.json` for sandboxed runs), run the
   base-trusted `gate` runner with approved project checks, reconcile docs and commit
   scoped work. Never execute worker-written code with inherited credentials or an
   unreviewed build/gate definition.
5. Use `review-pr` for a fresh cross-provider review of final base/head against the
   spec's invariants and acceptance criteria. Fix blockers within the configured
   automatic-round limit; new commits require fresh evidence. Report remaining blockers
   to the user when that limit is exhausted.
6. Open a PR only within authorization. CI and current review remain required;
   a human merges. Record actual outcomes and verification limits.

Direct coordinator changes remain subject to project scope and review policy and
do not require an artificial implementation worker when it would add no value.
