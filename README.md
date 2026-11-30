# TrustShip

**Base-anchored offline gates, independent cross-provider review, and optional sandboxed delegation for AI coding agents (Claude Code, Codex, Gemini CLI, and Antigravity)—works standalone via `uvx` on any Git repo, with [Orca](https://github.com/stablyai/orca) optional for multi-worktree orchestration.**

```mermaid
flowchart LR
    B[Build normally<br/>any coding agent or editor] --> G[Offline Docker checks<br/>trustship gate]
    G --> R[Fresh cross-provider review<br/>trustship review + review-gate]
    R --> H[Human merge]
    D[Optional delegation:<br/>Approved spec → sandbox-worker<br/>or opt-in file-broker] -.-> G
```

TrustShip is a zero-dependency Python 3.11+ CLI (`trustship`) plus **6 reusable skills**. Use it **standalone** on any plain Git repo with zero committed files (`gate`, `review`, `eval-review`, `decision-brief`), or **adopt** it into a repository for base-anchored policy, optional delegated workers, and crash-safe session recovery.

---

## How it works

### Default workflow (no committed specs or Orca required)

1. **Build normally.** Work in Claude Code, Codex, Antigravity, or your editor on a feature branch. No ceremonial spec file is required for direct work.
2. **Verify in an offline container.** Run `trustship gate` to execute checks inside a disposable `--network=none` Docker container built from the trusted `--base` commit (`stdlib`, `python-deps`, `node` presets, or your own reviewed Dockerfile).
3. **Get a fresh cross-provider review.** Run `trustship review` (Claude, Codex, or Gemini CLI) to inspect the complete `base..head` diff in a clean session with automatic in-process evidence checks (or run the separate base-pinned `review-gate` CLI on adopted repos).
4. **Decide whether to merge.** Review the diff, check results, findings, and an optional `decision-brief`—you make the merge decision.

### Optional: delegated workers & multi-worktree orchestration

For larger or riskier changes you want to hand off to a separate agent, commit a short **Intent & Invariant spec** under `specs/` and run either:
- **`sandbox-worker`** (default): launches Claude or Codex in a prepared checkout with selected host credentials stripped from the environment, letting it iterate against local tests before auditing changed paths afterward.
- **`plan --confinement file-broker`** (opt-in): uses the Claude MCP file-only broker to enforce exact approved read/write paths with no shell, network, or commits.
- **[Orca](https://github.com/stablyai/orca)** (optional): manages isolated Git worktrees, terminals, and coordinator/worker sessions across clients.

### Five failure modes it prevents

- **Branches weakening their own rules** — On adopted repos, policy and gate Dockerfiles are read from the reviewed base commit (`git show <base>:.agents/workflow.json`), never the working tree.
- **Unchecked worker side effects** — `sandbox-worker` strips selected host env secrets before running local tests in a prepared checkout (retaining `HOME`) and audits changed paths afterward; opt-in `plan --confinement file-broker` enforces exact read/write paths through the Claude MCP broker (no shell, network, or commits).
- **Host-only test passes** — `gate` builds the image and reads configured commands from the trusted `--base`/`--ref`, then streams working-tree files (omitting ignored files and untracked secrets) into a disposable `--network=none` container. Run from a clean checkout to attribute a pass to a specific commit.
- **Stale or incomplete AI reviews** — `review-gate` rejects stale commit SHAs, recorded model/session mismatches, self-review, or unreviewed sensitive files (configure custom globs such as `.github/workflows/*` in `sensitive_patterns` when required).
- **Duplicate writers on retry or handoff** — Non-retrying launch receipts and model-free transcript inspection (`session-recover`) help prevent overlapping writers.

---

## The 6 skills at a glance

One standalone skill handles adoption; **5 workflow skills** live inside adopted repositories under `.agents/skills/` with thin discovery wrappers for Claude Code (`.claude/skills/`) and optionally OpenCode (`.opencode/commands/`).

| Skill | Where it lives | What it does |
| --- | --- | --- |
| **`setup-trustship`** | Kit repo / Skills CLI (not copied by `init`) | Previews/applies `init`, merges existing instructions, configures checks, verifies adoption, and optionally bootstraps Orca. |
| **`start-task`** | `.agents/skills/start-task/` | Default coordinator intake. Routes substantive work from discovery through checks and review while keeping questions and tiny edits lightweight. |
| **`spec-and-delegate`** | `.agents/skills/spec-and-delegate/` | Optional delegation flow: turns a settled design into a user-approved, committed spec under `specs/` for `sandbox-worker` or opt-in `file-broker`. |
| **`review-pr`** | `.agents/skills/review-pr/` | Arranges a fresh, read-only review of the complete `base..head` diff and validates evidence via `review-gate`. |
| **`project-handoff`** | `.agents/skills/project-handoff/` | Saves a curated checkpoint under `docs/handovers/` and transfers an active task cleanly between clients. |
| **`session-recover`** | `.agents/skills/session-recover/` | Reads local Claude/Codex JSONL transcripts without model calls and verifies writer exit before taking over a stalled session. |

Read the [complete skills guide](docs/skills.md) for triggers, inputs/outputs, bundled scripts, and lifecycle flow.

---

## What gets added to your repository

Running `init --apply` installs **27 files** by default—the `trustship` package itself stays external unless you pass `--vendor` (only the thin `.agents/workflow.py` launcher and `.agents/skills/session-recover/scripts/session_context.py` ship by default), and `init` never touches `README.md`, `LICENSE`, `docs/`, `tests/`, or `specs/`. Existing target files are not overwritten (`.gitignore` and `.gitattributes` append missing rules, and conflicts are staged under `.tmp/trustship/merge/`, which repeated `--apply` runs refresh).

```text
your-repo/
├── AGENTS.md                        # Shared contract + default routing to start-task
├── CLAUDE.md                        # Thin Claude entry point (@AGENTS.md)
├── .gitignore                       # Appends .tmp/ and runtime __pycache__/ rules
├── .gitattributes                   # Enforces LF line endings on workflow files
├── .agents/
│   ├── workflow.json                # Single config: checks, roles/models, gates, runtime pin
│   ├── workflow.py                  # Pinned launcher (runs via uvx or vendored runtime)
│   ├── README.md                    # Day-to-day workflow guide for your contributors
│   ├── WORKFLOW.md                  # End-to-end execution runbook
│   ├── LICENSE                      # Kit MIT notice (keeps your repo LICENSE untouched)
│   ├── docs/                        # Permission runbook, cross-provider rules, implementer prompt
│   └── skills/                      # 5 canonical workflow skills + templates + recovery script
└── .claude/
    └── skills/                      # 5 thin Claude discovery wrappers pointing to .agents/skills/
```

**Optional flags:**
- `--minimal` installs only **3 paths** (`.agents/workflow.json`, `AGENTS.md`, `.gitignore`) for per-user plugin/skill installs (`.claude-plugin/` and `.codex-plugin/`). Minimal mode uses pinned `uvx` for `check`, `gate`, and `review` (full adoption is required for `.agents/workflow.py`, `start`, `status`, and `plan`). See [docs/installed-files.md](docs/installed-files.md) for per-user plugin/skill installation steps.
- `--opencode` adds 5 OpenCode command adapters (`.opencode/commands/`).
- `--pre-push-hook` adds `.githooks/pre-push` (opt-in protected-branch guard).
- `--vendor` copies the `trustship` Python package into `.agents/runtime/` (+62 files) so you don't need `uvx` or PyPI at run time.

See [installed files & CLI reference](docs/installed-files.md) for a file-by-file breakdown and all 18 `trustship` commands.

---

## Quick start

### Option 1: Try standalone checks & review with zero committed files (no Orca required)

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/) (plus local Docker for `gate`). Run on **any plain Git repository** with a clean tracked tree and at least two commits:

```sh
# 1. Offline Docker checks (stdlib works anywhere; python-deps uses requirements.txt or pyproject.toml project.dependencies at --base)
uvx trustship@0.1.0 gate --base HEAD~1 --preset stdlib --cmd "python3 -V"
uvx trustship@0.1.0 gate --base main --preset python-deps --cmd "pytest"

# 2. Preview a fresh read-only diff review (0 model calls; replace claude-opus-5-5 with an exact model ID for your account when dropping --dry-run)
uvx trustship@0.1.0 review --base HEAD~1 --reviewer claude:claude-opus-5-5 --dry-run

# 3. For a LIVE review on a plain repo, pass --out outside the repo (or ensure .tmp/ is gitignored) so evidence is not left untracked.
#    For agent-authored diffs, also pass --planner <provider:model> and --implementer-session <id>.
uvx trustship@0.1.0 review --base main --reviewer claude:<your-model-id> --out /tmp/trustship-review

# 4. Benchmark a reviewer against labeled synthetic diffs, or emit an advisory decision brief from a real review.json
uvx trustship@0.1.0 eval-review --dry-run
uvx trustship@0.1.0 decision-brief --review /tmp/trustship-review/review.json --gate-status not_run
```

*(Note: `--dry-run` writes no `review.json`. In automation, pass the verified `--gate-status passed|failed` and `--fail-unless-ready` to `decision-brief`. For adopted repos, run the separate base-pinned `review-gate` command before a trusted merge decision.)*

### Option 2: Adopt the workflow in a repository (CLI preview/apply)

`init` previews by default and only writes with `--apply` (pass `--minimal` for the 3-path layout):

```sh
uvx trustship@0.1.0 init --target ./my-project
uvx trustship@0.1.0 init --target ./my-project --apply
```

### Option 3: Let your coding agent set it up

Open your project in **Claude Code, Codex, or OpenCode** and paste:

```text
Set up https://github.com/diarsabri/trustship in this project.
Follow INSTALL.md, preserve my existing work, and show me what you verified.
(Install Orca only if I need multi-worktree orchestration.)
```

Prefer installing the setup skill explicitly? Run `npx skills add diarsabri/trustship --skill setup-trustship --copy`.

### Option 4: Try the mechanics offline (no model account, Docker, or Orca needed)

```sh
git clone https://github.com/diarsabri/trustship
cd trustship
python3 examples/offline_demo.py
python3 -m unittest discover -s tests -q
```

The offline demo creates a disposable repo, enforces allowed vs. denied file reads/writes, and exercises `review-gate` against policy tampering, stale commits, recorded model mismatch, and self-review — with zero model calls:

```text
[scope]       Unlisted read (private.txt): DENIED
[scope]       Protected control write (.agents/workflow.json): DENIED
[scope]       Approved edit (docs/guide.md) -> frozen review manifest: PASS
[review-gate] Branch-tampered policy digest (vs git show <base>:): REJECTED
[review-gate] Stale review after new commit: REJECTED
[review-gate] Silent model fallback (requested != effective): REJECTED
[review-gate] Self-review by implementer session: REJECTED
[review-gate] Fresh revision-bound review record: PASS
Model calls: 0. Independent model review: not run.
```

---

## Provider & platform support

| Surface | Status | Notes |
| --- | --- | --- |
| **Planner / Coordinator** | Claude Code or Codex (coordinators); Gemini CLI or Antigravity (planners) | Configured in `.agents/workflow.json` with exact model IDs. Antigravity (`agy`, Gemini 4 Neon) is opt-in experimental, planner-only. |
| **Implementer (optional delegation)** | Native `sandbox-worker` (default) or Claude `file-broker` (opt-in) | `sandbox-worker --confinement worktree-sandbox` (default) runs Claude or Codex in a prepared checkout with env scrubbing + post-run path audit (`docker-sandbox` expects an operator-built image with `--network=none`). `plan --confinement file-broker` uses the Claude MCP file-only broker. |
| **Independent Reviewer** | Claude Code, Codex (opt-in), or Gemini CLI (opt-in) | Codex (`codex-review qualify`, macOS/Linux) and Gemini CLI (`gemini-review qualify`, macOS/Linux/Windows) unlock cross-adapter review. |
| **OpenCode** | Setup & shared instructions | Confined worker dispatch is not qualified. |
| **Checks & OS** | macOS, Linux, Windows (native) | Docker runs offline gates (`stdlib`, `python-deps` via `requirements.txt`/`project.dependencies`, `node` via `npm` on `node:22-bookworm-slim`, or custom Dockerfiles); `native-check` supports Apple/Xcode host tests on macOS. |

---

## Documentation

Browse the [documentation index](docs/README.md) or jump directly to:

| Document | What it covers |
| --- | --- |
| [docs/getting-started.md](docs/getting-started.md) | Try standalone `gate`/`review` or walk through your first adopted task to human merge. |
| [docs/setup-reference.md](docs/setup-reference.md) | Detailed setup, optional Orca bootstrap, manual CLI flags, Antigravity planner handoff, `native-check`, and `migrate`. |
| [docs/skills.md](docs/skills.md) | Detailed breakdown of all 6 skills: triggers, inputs, outputs, references, and bundled scripts. |
| [docs/installed-files.md](docs/installed-files.md) | Exact 27-file layout (and 3-path `--minimal` mode), per-user plugin/skill installs, optional flags, merge rules, and all 18 CLI commands. |
| [docs/architecture.md](docs/architecture.md) | System design, base-commit policy trust anchor, 3-revision model, runtime pinning, and package module map. |
| [docs/security.md](docs/security.md) | Confinement boundaries, POSIX/Windows broker mechanics, Docker gate isolation, and explicit threat-model non-goals. |
| [docs/compatibility.md](docs/compatibility.md) | Supported clients, Antigravity planner limits, OS/Windows caveats, and qualification requirements. |
| [docs/validation.md](docs/validation.md) | Automated checks, Docker self-tests, CI matrix, and historical validation log. |
| [INSTALL.md](INSTALL.md) | Machine-readable entry point followed by coding agents during automated setup. |

---

See [CONTRIBUTING.md](CONTRIBUTING.md). [MIT licensed](LICENSE). Independent project by Diar Sabri, built for use with separately installed coding-agent CLIs and optional [Orca](https://github.com/stablyai/orca). No affiliation or endorsement is implied.
