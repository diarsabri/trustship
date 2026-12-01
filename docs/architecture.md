# Architecture

```mermaid
flowchart LR
    U[User] --> B[Direct work<br/>any coding agent or editor]
    B --> G[Offline container checks<br/>trustship gate]
    G --> R[Fresh independent reviewer<br/>trustship review]
    R --> E[Revision-bound evidence gate<br/>review-gate]
    E --> H[Human PR merge]
    S[Optional delegation:<br/>Approved spec → sandbox-worker<br/>or opt-in file-broker] -.-> G
    O[Optional Orca<br/>workspaces & tasks] -.- B
    O -.- S
```

## Core design principles

1. **Role separation.** Direct work needs no spec ceremony; when delegating, planning needs full codebase context (Claude, Codex, Gemini CLI, or opt-in planner-only Antigravity), implementation runs in an env-scrubbed `sandbox-worker` (Claude, Codex, or Gemini CLI) or opt-in `file-broker` (Claude), and review needs a fresh context and the complete diff across Claude, Codex, or Gemini CLI.
2. **Optional spec as delegation contract.** For delegated work, an approved, committed spec under `specs/` defines intent, acceptance criteria, invariants, and verification commands (plus exact `read`/`write`/`sensitive` paths for opt-in `plan --confinement file-broker`).
3. **Policy anchored to reviewed commits.** On adopted repos, `scope prepare` loads `.agents/workflow.json` via `git show <policy_base>:.agents/workflow.json` and the `review-gate` CLI validates against `--base` (never the unreviewed working tree). Standalone `review` runs in-process `review_gate` checks (synthesizing policy on plain repos), and `sandbox-worker` freezes approved sensitive paths and `--base` (or starting `HEAD`) sensitive patterns before launch.
4. **Thin repository footprint.** Adopting projects receive **27 files** by default—or just **3 paths** with `init --minimal` (`.agents/workflow.json`, `AGENTS.md`, `.gitignore`)—keeping the `trustship` Python package external unless `--vendor` is requested (only the thin `.agents/workflow.py` launcher and `session_context.py` ship in full mode). Standalone `gate`, `review`, `eval-review`, and `decision-brief` require zero committed TrustShip scaffold files (`gate` and `review` still operate on committed Git revisions). See [installed-files.md](installed-files.md).

---

## Optional: multi-worktree orchestration with Orca

TrustShip works standalone without Orca. When you want to run multiple tasks or reviewers side-by-side in isolated Git worktrees and managed terminals, [Orca](https://github.com/stablyai/orca) sits alongside TrustShip as an optional orchestration layer:

```mermaid
flowchart TD
    U["You"] --> O["Orca Desktop / CLI<br/>(optional workspace manager)"]
    O --> C["Coordinator worktree<br/>Claude Code / Codex"]
    C -->|"Approved spec"| W1["Worker worktree A<br/>sandbox-worker / file-broker"]
    C -->|"Fresh read-only review"| R1["Reviewer terminal<br/>Codex / Claude / Gemini CLI"]
    W1 --> G["Offline Docker gate<br/>trustship gate"]
    G --> R1
    R1 --> H["Human merge decision"]
```

---

## Runtime pinning & trust anchor

The runtime lives in the zero-dependency Python 3.11+ package `trustship` (`src/trustship/`).

- Each adopting project pins one version in `.agents/workflow.json` (`runtime.version`).
- `.agents/workflow.py` dispatches to `.agents/runtime/` when vendored, or runs `uvx trustship@<version>` otherwise.
- Every command except `init`, `migrate`, and `review-gate` refuses to run if its runtime version differs from the project pin.
- `review-gate` (when invoked directly via the base-pinned `uvx trustship@<base-pin>` or an extracted base runtime—never a candidate branch's `.agents/workflow.py`) checks itself against the runtime pin at the reviewed `--base` commit, so a branch editing `.agents/workflow.json` or `.agents/workflow.py` gains no authority until reviewed and merged. Standalone `review` runs in-process `review_gate` evidence checks (synthesizing policy on plain repos) rather than the full base-pinned CLI check.

### The three Git revisions

During adoption and task execution, `adoption.py` tracks three distinct Git references:

| Revision | What it represents | Why it matters |
| --- | --- | --- |
| **Workspace `HEAD`** | Current checkout commit | What `start` branches from and what `plan` records as the task baseline. |
| **Gate base (`origin/HEAD`)** | Trusted remote default branch | Recommended ref for building the trusted Docker gate image. |
| **Worker policy base (`merge-base`)** | Common ancestor of the task branch and base | Commit from which `scope prepare` reads trusted `.agents/workflow.json` policy. |

---

## Component & module map

| Component | Module(s) | Responsibility |
| --- | --- | --- |
| **CLI, policy & providers** | `cli.py`, `__main__.py`, `executables.py`, `policy.py`, `providers.py`, `orca_client.py`, `.agents/workflow.py` | Routes the 18 subcommands, enforces version pinning, loads base-commit policy, manages the `ProviderAdapter` registry, and resolves host/Orca executables safely across POSIX and Windows. |
| **Adoption & migration** | `install.py`, `migrate.py`, `adoption.py`, `skills/setup-trustship/scripts/adopt.py` | Safe non-overwriting scaffold (`init`, full & `--minimal`), `.tmp/trustship/merge/` staging, `migrate` (v1 & `--minimal`), revision discovery, and Orca bootstrap. |
| **Task intake & contract checks** | `start.py`, `check_sync.py`, `doctor.py` | Launches fresh Orca worktrees with non-retrying launch receipts (`start`/`status`, supporting both full and `--minimal` layouts), validates skill/adapter parity (`check`), and checks local prerequisites (`doctor`). |
| **Task planning & workers** | `task_plan.py`, `sandbox_worker.py`, `task_scope.py`, `resume_dispatch.py`, `sensitive.json` | Extracts Intent & Invariant specs (`plan`), runs credential-scrubbed native workers with pre-launch spec/policy freezing (`sandbox-worker`), manages opt-in file-only MCP broker bundles (`scope`), and handles macOS Claude folder-trust handoffs (`resume-dispatch`). |
| **Isolated & native checks** | `run_gates.py`, `gate*.Dockerfile`, `native.py` | Builds trusted Docker images from committed refs (or runtime-shipped `stdlib`/`python-deps`/`node` presets) and runs configured or CLI-override commands against filtered working-tree snapshots with `--network=none` (`gate`, with dirty-tree warning and `--clean`), plus reviewed macOS/Xcode simulator/host tests (`native-check`). |
| **Independent review, evals & routing** | `review.py`, `codex_review.py`, `gemini_review.py`, `review_gate.py`, `eval_review.py`, `decision_brief.py` | Orchestrates standalone Orca-free fresh read-only reviews across Claude/Codex/Gemini (`review`, failing closed on missing coverage), validates revision-bound evidence (`review-gate`), scores reviewers on labeled synthetic diffs (`eval-review`), and emits fail-closed advisory decision briefs (`decision-brief`, defaulting omitted gate status to `not_run`). |
| **Skills & recovery** | `.agents/skills/*`, `session_context.py` | Canonical markdown procedures (5 project skills + 1 standalone setup skill) and model-free Claude/Codex JSONL transcript recovery. |

---

## Packaging & portability

- **Template storage:** Scaffold files live under `src/trustship/template/` without leading dots (`agents/`, `claude/`, `opencode/`, `githooks/`, `gitignore`, `gitattributes`) so wheel builds preserve every file; `install.py` restores leading dots and version-pins documentation URLs (`/blob/main/` → `/blob/v<version>/`) on install.
- **Standalone setup skill:** `skills/setup-trustship/` is self-contained (its own `SKILL.md`, `scripts/adopt.py`, `references/adoption.md`, and `LICENSE`) so it installs cleanly via Skills CLI (`npx skills add ... --copy`) with no dependency on a local clone of this repository.

---

## Related docs

- [Skills guide](skills.md) — What each of the 6 skills does and when it runs.
- [Installed files & CLI reference](installed-files.md) — Exact file inventory (full & `--minimal`) and all 18 `workflow.py` commands.
- [Security model](security.md) — Detailed confinement mechanics and threat-model boundaries.
- [Compatibility](compatibility.md) — Supported clients, OS caveats, and qualification requirements.
