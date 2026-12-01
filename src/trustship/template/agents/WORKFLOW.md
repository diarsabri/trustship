# A project workflow with clear ownership

**Build normally (or optional approved spec → worker) → isolated checks (`gate`) → fresh cross-provider review (`review` / `review-gate`) → human merge.**

The coordinator may be Claude or Codex (with Gemini CLI and opt-in Antigravity
available as planners). Standalone `gate`, `review`, `sandbox-worker`, `eval-review`,
and `decision-brief` work without Orca; Orca is optional for multi-worktree workspace
and session orchestration. Model choices live in `.agents/workflow.json`; choose IDs
available to your account before dispatch.

1. Read the project's existing instructions and `.agents/workflow.json`. Configure
   actual verification commands. Use an isolated feature branch/checkout for the task.
2. **Direct coordinator work (default):** Clarify acceptance criteria, implement on
   the feature branch, inspect the complete diff, run approved checks in the trusted
   `gate` container (`stdlib`, `python-deps`, `node`, or a reviewed project
   Dockerfile), reconcile docs, and commit scoped changes. No committed `specs/` file
   is required for direct work.
3. **Optional delegated worker:** For larger or riskier tasks, use `spec-and-delegate`
   to write an approved, committed spec under `specs/` with invariants, acceptance
   criteria, sensitive-file reasons, and coordinator checks (plus exact `read`/`write`
   paths for opt-in `file-broker` mode):
   - **Native `sandbox-worker` (default):** Runs directly from the spec in a prepared
     clean checkout (no `plan` manifest required; strips selected env secrets while
     retaining `HOME` and writes a receipt under `.tmp/sandbox-workers/<starting-sha>-<agent>/`):
     `uvx trustship@0.1.1 sandbox-worker --spec specs/TASK.md --base main --agent codex --model gpt-6.2-sol --dry-run`
   - **Opt-in Claude `file-broker`:** Run
     `python3 .agents/workflow.py plan --spec specs/TASK.md --role implementer --confinement file-broker`,
     prepare and probe the scoped Claude bundle using the
     [permission guide](docs/task-permissions.md), and attach the terminal through Orca.
   After the worker finishes, inspect the complete diff, run base-trusted `gate`,
   reconcile docs, and commit scoped changes.
4. Use `review-pr` (or standalone `review`) for a fresh review of the complete final
   base/head across Claude, Codex (`codex-review`, macOS/Linux), or cross-platform
   Gemini CLI (`gemini-review`). Freeze inputs, corroborate the effective recorded
   model and completion, and validate the report, receipt, policy, and sensitive list
   with the separate base-pinned `review-gate` CLI on adopted repos. New commits
   invalidate the review.
5. Open a PR when authorized, wait for applicable checks, and leave merge to the user.

Workers cannot approve their own extra access. Follow the configured two automatic
fix rounds, then report unresolved blockers for user direction. Existing explicit
user authorization remains authoritative; do not introduce repeat approvals for
routine actions already inside the approved task.

## Starting a task

After adoption, open Claude Code or Codex in the application and describe your
task normally. The shared `AGENTS.md` routes substantive implementation through
[the start-task skill](skills/start-task/SKILL.md). That session becomes
the coordinator, investigates the goal, implements directly on a feature branch (or uses
`spec-and-delegate` when delegating to a separate worker), runs isolated checks, and
arranges a fresh review. Questions, read-only work and small edits stay lightweight;
assigned workers/reviewers keep their own role, and follow-ups reuse the current task.

For an explicit new Orca workspace, use
`python3 .agents/workflow.py start "Describe your task"` in a clean, committed application
checkout. This opens a fresh worktree and supplies the same `start-task` entry
instructions. Do not run it to initialize an already active coordinator. Use
`python3 .agents/workflow.py status` for the next step or read the
[project guide](README.md). The coordinator must establish
missing checks, reviewed runtime dependencies and scoped adapter qualification
before workers run; setup does not certify these.

## Adoption checklist

- Preserve existing `AGENTS.md`, hooks, instructions and project policies. `init`
  never replaces a file; it writes a candidate for each differing one under
  `.tmp/trustship/merge/`. Merge custom contracts by hand.
- Fill `.agents/workflow.json` with real checks, then adapt the trusted gate image
  and explicit build inputs under its `gates` to your dependencies/runtime.
- Review exact model IDs and client versions. Run `python3 .agents/workflow.py doctor` for
  prerequisite discovery; it is not a capability or model qualification.
- Probe every prepared Claude file-broker bundle before launch. Codex review
  (`codex-review`, macOS/Linux) and Gemini CLI review (`gemini-review`, cross-platform)
  require local qualification before enabling in policy.
- Optional: install `.githooks/pre-push` (setup's `--pre-push-hook`), then run
  `git config core.hooksPath .githooks`. It blocks protected-branch pushes for all
  clients, including a human using Git. It does not implement merge protection.

See the kit's [architecture](https://github.com/diarsabri/trustship/blob/main/docs/architecture.md),
[supported configurations](https://github.com/diarsabri/trustship/blob/main/docs/compatibility.md) and
[scope/security model](https://github.com/diarsabri/trustship/blob/main/docs/security.md) before treating a new host as qualified.
