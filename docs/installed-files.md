# Installed files & CLI reference

Running `uvx trustship@0.1.0 init --target ./my-project --apply` installs **27 files** into the target repository by default. Pass `--minimal` to install only **3 paths** (`.agents/workflow.json`, `AGENTS.md`, `.gitignore`) when using per-user plugin/skill installs (`.claude-plugin/` or `.codex-plugin/`).

The `trustship` Python package stays external unless you pass `--vendor` (only the thin `.agents/workflow.py` launcher and `.agents/skills/session-recover/scripts/session_context.py` ship in full mode), and `init` **never** writes into `README.md`, `LICENSE`, `docs/`, `tests/`, `specs/`, or `scripts/`.

---

## Default file tree (27 files)

```text
my-project/
├── AGENTS.md
├── CLAUDE.md
├── .gitignore
├── .gitattributes
├── .agents/
│   ├── LICENSE
│   ├── README.md
│   ├── WORKFLOW.md
│   ├── workflow.json
│   ├── workflow.py
│   ├── docs/
│   │   ├── cross-provider.md
│   │   ├── task-permissions.md
│   │   └── roles/
│   │       └── implementer.md
│   └── skills/
│       ├── project-handoff/
│       │   └── SKILL.md
│       ├── review-pr/
│       │   ├── SKILL.md
│       │   └── references/
│       │       ├── record.example.json
│       │       └── reviewer.md
│       ├── session-recover/
│       │   ├── SKILL.md
│       │   ├── references/
│       │   │   └── recovery.md
│       │   └── scripts/
│       │       └── session_context.py
│       ├── spec-and-delegate/
│       │   ├── SKILL.md
│       │   └── references/
│       │       └── spec-template.md
│       └── start-task/
│           └── SKILL.md
└── .claude/
    └── skills/
        ├── project-handoff/SKILL.md
        ├── review-pr/SKILL.md
        ├── session-recover/SKILL.md
        ├── spec-and-delegate/SKILL.md
        └── start-task/SKILL.md
```

---

## What each file does

### Root contract & Git rules (4 files)

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Shared, provider-agnostic agent contract. Routes substantive tasks to `.agents/skills/start-task/SKILL.md` and sets repository boundaries (branches, approved specs, isolated checks, review, credentials). |
| `CLAUDE.md` | 4-line Claude Code entry point (`@AGENTS.md`) pointing Claude to the shared contract and `.agents/skills/`. |
| `.gitignore` | Appends `.tmp/` and `.agents/runtime/**/__pycache__/` so local task manifests, review evidence, merge candidates, and bytecode stay out of Git. |
| `.gitattributes` | Forces LF line endings (`text eol=lf`) on `.agents/**`, `.claude/**`, `.opencode/**`, and `.githooks/**` across macOS, Linux, and Windows. |

### Core configuration, launcher & guides under `.agents/` (5 files)

| File | Purpose |
| --- | --- |
| `.agents/workflow.json` | Single source of truth for the project: pinned `runtime` version, `project` name/repo/stack/checks/coordinator, `max_fix_rounds`, cross-provider review preference, exact `roles` profiles (`planner`, `implementer`, `reviewer`), Docker `gates` settings, and custom `sensitive_patterns`. Never overwritten if already present. |
| `.agents/workflow.py` | Executable thin launcher (`0755`). Runs the exact version pinned in `.agents/workflow.json`—using `.agents/runtime/` when vendored, or `uvx trustship@<version>` otherwise. |
| `.agents/README.md` | Contributor-facing guide inside your repo explaining how to set up dependencies on a new machine, start tasks, and use the installed workflow. Doc links to this kit are version-pinned automatically at install time. |
| `.agents/WORKFLOW.md` | Concise end-to-end execution runbook (`Planner → spec → implementer → checks → reviewer → human merge`) and adoption checklist. |
| `.agents/LICENSE` | The kit's MIT license notice, kept inside `.agents/` so your application's root `LICENSE` stays untouched. |

### Operational docs under `.agents/docs/` (3 files)

| File | Purpose |
| --- | --- |
| `.agents/docs/task-permissions.md` | Coordinator command runbook for `sandbox-worker`, `plan`, `scope`, `resume-dispatch`, `review`, `codex-review`, `gemini-review`, and `gate`. |
| `.agents/docs/cross-provider.md` | Light vs. full tier rules, cross-provider reviewer selection and disclosed fallback reasons, and base-pinned `review-gate` usage. |
| `.agents/docs/roles/implementer.md` | Role instructions for delegated implementation workers (`sandbox-worker` default with local tests, plus opt-in `file-broker` rules). |

### Canonical workflow skills under `.agents/skills/` (10 files)

| File | Purpose |
| --- | --- |
| `.agents/skills/start-task/SKILL.md` | Default coordinator intake skill. |
| `.agents/skills/spec-and-delegate/SKILL.md` | Optional delegation: spec drafting, approval, `sandbox-worker` or opt-in `file-broker`. |
| `.agents/skills/spec-and-delegate/references/spec-template.md` | Approved Intent & Invariant spec template (with optional `agent-task` JSON block for `file-broker`). |
| `.agents/skills/review-pr/SKILL.md` | Fresh independent review and evidence-gate procedure. |
| `.agents/skills/review-pr/references/reviewer.md` | Read-only reviewer contract injected into reviewer sessions. |
| `.agents/skills/review-pr/references/record.example.json` | Example schema for normalized local `review.json` evidence. |
| `.agents/skills/project-handoff/SKILL.md` | Curated checkpoint and planned client-handoff procedure. |
| `.agents/skills/session-recover/SKILL.md` | Receiving-side recovery procedure for stalled or rate-limited sessions. |
| `.agents/skills/session-recover/references/recovery.md` | 6-step receiving-side recovery protocol. |
| `.agents/skills/session-recover/scripts/session_context.py` | Standalone, model-free Claude/Codex JSONL transcript inspector (`list` / `read`). |

See the [skills guide](skills.md) for how each skill works in detail.

### Claude discovery adapters under `.claude/skills/` (5 files)

Five 12-line wrappers (`start-task`, `spec-and-delegate`, `review-pr`, `project-handoff`, `session-recover`), each importing `@../../../.agents/skills/<name>/SKILL.md` so Claude Code auto-discovers the canonical skills without duplicating instructions.

---

## Optional install flags

| Flag | Added files | What it installs |
| --- | --- | --- |
| `--minimal` | **3 paths total** | Installs only `.agents/workflow.json` (`runtime.install_mode: "minimal"`), compact `AGENTS.md` (merge candidate if existing), and `.gitignore` `.tmp/` rule. Mutually exclusive with `--vendor`, `--opencode`, and `--pre-push-hook`. Run `check`, `gate`, `review`, `status`, and `start` (with Orca prerequisites) via pinned `uvx trustship@0.1.0 ...` (`.agents/workflow.py` and `plan` require full adoption; `start`/`status` minimal support ships after `0.1.0`). To switch an existing full checkout to minimal mode, use `migrate --minimal` (updates pin and reports `requires_merge`, `removable`, and `review_before_removing` without deleting files). |
| `--opencode` | **+5 files** (32 total) | Thin command adapters in `.opencode/commands/{start-task,spec-and-delegate,review-pr,project-handoff,session-recover}.md` routing OpenCode to `AGENTS.md` and `.agents/skills/`. |
| `--pre-push-hook` | **+1 file** (28 total) | Executable `.githooks/pre-push` script blocking direct pushes to `main` and `master`. Not enabled automatically; activate with `git config core.hooksPath .githooks`. |
| `--vendor` | **+62 files** (89 total) | Copies the entire `trustship` package into `.agents/runtime/trustship/` (25 Python modules, 3 gate Dockerfiles, `sensitive.json`, and 33 packaged template files) so `.agents/workflow.py` runs completely offline without `uvx` or PyPI. |

### Vendored runtime modules (`--vendor`)

When `--vendor` is used, `.agents/runtime/trustship/` contains:

| Module / Asset | Role |
| --- | --- |
| `cli.py`, `__init__.py`, `__main__.py`, `executables.py`, `policy.py`, `providers.py`, `orca_client.py` | Command router, version pin enforcement, safe executable resolution, base-commit policy loading, extensible `ProviderAdapter` registry, and Orca CLI RPC client. |
| `install.py`, `migrate.py`, `adoption.py` | `init` scaffolder (full & `--minimal`), `migrate` helper (v1 & `--minimal`), and 3-revision (`workspace`/`gate`/`worker`) discovery. |
| `start.py`, `check_sync.py`, `doctor.py` | Orca workspace launcher (`start`/`status`), contract validator (`check`, full & minimal modes), and prerequisite probe (`doctor`). |
| `task_plan.py`, `sandbox_worker.py`, `task_scope.py`, `resume_dispatch.py` | Intent & file-scope planner (`plan`), credential-scrubbed sandboxed worker runner (`sandbox-worker`), opt-in file-only MCP broker (`scope`), and macOS Claude folder-trust waiter (`resume-dispatch`). |
| `run_gates.py`, `gate*.Dockerfile`, `native.py` | Offline Docker check runner (`gate`, including standalone zero-config `--base`/`--cmd`/`--preset`), starter images (`stdlib`, `python-deps`, `node`), and macOS/Xcode host test runner (`native-check`). |
| `review.py`, `review_gate.py`, `codex_review.py`, `gemini_review.py`, `eval_review.py`, `decision_brief.py`, `sensitive.json` | Unified standalone read-only review runner (`review`), revision-bound validator (`review-gate`), Codex & Gemini CLI adapters (`codex-review`, `gemini-review`), labeled-diff reviewer eval harness (`eval-review`), fail-closed advisory router (`decision-brief`), and built-in sensitive path rules. |
| `template/` | Packaged scaffold assets (kept so a vendored copy remains self-contained). |

### Installing workflow skills per user (for `--minimal` repos)

Because `--minimal` omits `.agents/skills/` from the repository, install the 5 workflow skills per user once and verify your client discovers them before treating setup as complete (in a 3-path checkout, use pinned `uvx trustship@<version>` for `check`, `gate`, `review`, `status`, and `start`, and direct coordination—full adoption is required for `.agents/workflow.py` and `plan`):
- **Claude Code:** Add the self-hosted marketplace (`.claude-plugin/marketplace.json`) and install the `trustship` plugin (`/plugin marketplace add diarsabri/trustship`, then `/plugin install trustship@trustship`).
- **Codex:** Register a local marketplace entry pointing to this repository's `.codex-plugin/plugin.json` plugin manifest and install/enable `trustship` (see [Codex local marketplaces](https://developers.openai.com/plugins/build/plugins#how-local-marketplaces-work)), or use the Skills CLI fallback below.
- **Skills CLI (global):** `npx skills add diarsabri/trustship -g --copy` (selecting the workflow skills).

---

## Safe installation & merge behavior

`init` is designed for existing repositories with custom rules:

1. **Preview by default:** Running `init` without `--apply` prints a JSON plan showing the action for every path (`create`, `unchanged`, `keep`, `append-rules`, or `merge`) without modifying disk.
2. **Never overwrites existing target files:**
   - Missing files are created exclusively (`O_CREAT | O_EXCL`, refusing symlinks).
   - Existing `.gitignore` and `.gitattributes` only receive missing workflow rule lines appended under `# TrustShip`.
   - Existing `.agents/workflow.json` is kept untouched.
   - Any other differing target file (such as your existing `AGENTS.md` or `CLAUDE.md`) is left untouched; the kit's proposed version is staged at `.tmp/trustship/merge/<path>` and listed in `requires_merge`. Merge into the target before reapplying, as repeated `--apply` runs refresh the staged candidates under `.tmp/trustship/merge/`.
3. **Executable bits on Windows:** Because Windows file modes do not track POSIX executable bits, `init --apply` outputs an `executable` JSON array and a generic `git add --chmod=+x -- <paths>` template—substitute the listed paths (such as `.agents/workflow.py`, and `.githooks/pre-push` when enabled).

---

## CLI reference (`trustship` / `.agents/workflow.py`)

In full adoption, run commands through `python3 .agents/workflow.py <command>` (or `python` / `py -3` on Windows). In `--minimal` mode or standalone plain repos, invoke `uvx trustship@0.1.0 <command>` directly (full adoption is required for `.agents/workflow.py` and `plan`; newer flags such as `gate --clean`, `sandbox-worker --base`, and minimal `start`/`status` ship in the next release after `0.1.0`):

| Command | Purpose |
| --- | --- |
| `status` | Show project name, pinned `Runtime: trustship <version>` (with `(minimal)` when applicable), coordinator, prerequisite problems, revision/policy presence, and configured checks (exits 1 if launch prerequisites are missing). |
| `doctor` | Inspect the running Python interpreter (`python_supported`), host binaries (`git`, `orca`, `claude`, `codex`, `docker`), and contract health (exits 0 when Python, Git, and contract are valid, even if Docker/Orca/provider CLIs are absent). |
| `check` | Verify `.agents/workflow.json`, exact model IDs, role rules, and thin skill/adapter parity (supports full and `--minimal` modes). |
| `start [TASK]` | Open a fresh Orca worktree from the current committed checkout and hand off a new coordinator (`--dry-run`, `--wait-for-task`; supports full and `--minimal` layouts). |
| `plan` | Build a task manifest and brief from an approved spec (`--role implementer` with `--confinement sandbox\|file-broker`, or `--role reviewer --base <sha>` with optional `--coordinator-checks`; requires full adoption). |
| `scope` | Manage opt-in file-only scoped Claude bundles (`prepare`, `probe`, `launch`, `serve`, `validate`, `status`, `revoke`). |
| `sandbox-worker` | Run a native Claude or Codex worker directly from an approved spec (`--confinement worktree-sandbox` default: prepared checkout + env scrubbing + pre-launch spec/policy freezing via optional `--base` + post-run path audit; `docker-sandbox`: operator-built image with `--network=none`). |
| `resume-dispatch` | Wait for local macOS Claude folder-trust acceptance in an Orca terminal and dispatch the prepared brief once. |
| `gate` | Build a trusted Docker image from a reviewed ref (or `--preset stdlib\|python-deps\|node`) and run checks (`--cmd` or configured checks) against filtered working-tree files in an offline container (warns on dirty trees; pass `--clean` to refuse uncommitted/untracked changes before Docker build); works standalone without `.agents/`. |
| `native-check` | Run reviewed Apple/Xcode simulator or macOS host tests (`xcodebuild test`) on a macOS coordinator host and emit structured evidence JSON. |
| `review` | Run a fresh standalone read-only diff review (Claude, Codex, or Gemini CLI; no Orca or `.agents/` required) and run in-process `review_gate` checks (requires explicit structured coverage on `pass`, defaults to `.tmp/agent-reviews/<head>` when Git-ignored or a private external temp dir on plain repos; run base-pinned `review-gate` on adopted repos). |
| `codex-review` | Qualify a local Codex binary/profile (`qualify`, macOS/Linux) and run a frozen-input read-only Codex review (`run`). |
| `gemini-review` | Qualify a local Gemini CLI binary (`qualify`, macOS/Linux/Windows) and run a frozen-input read-only Gemini review (`run`). |
| `review-gate` | Validate revision-bound review evidence (`report.md`, `launch.json`, `review.json`, `sensitive-paths.txt`, and base policy; built-in sensitive globs include `.github/workflows/*` and common workflow controls) at the base commit's pinned version. |
| `eval-review` | Score one of the three built-in reviewer runners (default Claude, or locally qualified Codex/Gemini) against the built-in 6-case synthetic corpus or local `--cases` with strict label isolation (`--dry-run` verifies isolation with 0 model calls). |
| `decision-brief` | Deterministically route `--review <review.json>` + `--gate-json`/`--gate-status` (defaults to `not_run` if omitted so unverified runs fail closed; pass `--gate-error` for any review-validation failures) into `revise`, `escalate`, or `ready_for_human_merge` (exits 0 by default; add `--fail-unless-ready` for automation) and emit Markdown/JSON briefs or `--summarize-history`. |
| `init` | Preview or apply workflow adoption into a target repository (`--target`, `--apply`, `--minimal`, `--vendor`, `--opencode`, `--pre-push-hook`). |
| `migrate` | Preview or apply migration from legacy v1 layouts or shrink a full TrustShip checkout to minimal mode (`--minimal`) without deleting files. |

---

## Related docs

- [Skills guide](skills.md) — Detailed reference for all 6 skills.
- [Getting started](getting-started.md) — End-to-end adoption and first-task walkthrough.
- [Architecture](architecture.md) — How the launcher, policy trust anchor, broker, and gates interact.
- [Security model](security.md) — Confinement boundaries and threat-model limits.
