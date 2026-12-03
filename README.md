<div align="center">

# TrustShip

**A lightweight trust and safety harness for AI coding agents — offline container checks, fresh second-opinion reviews, and optional delegated workers. Works standalone on any Git repo via `uvx`.**

[![PyPI](https://img.shields.io/pypi/v/trustship?color=34d399&label=pypi)](https://pypi.org/project/trustship/)
[![Python](https://img.shields.io/badge/python-3.11%2B-38bdf8)](https://www.python.org/)
[![Dependencies](https://img.shields.io/badge/dependencies-zero-a78bfa)](https://github.com/diarsabri/trustship/blob/v0.1.1/pyproject.toml)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-fbbf24)](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/compatibility.md)
[![License](https://img.shields.io/badge/license-MIT-94a3b8)](https://github.com/diarsabri/trustship/blob/v0.1.1/LICENSE)

<br/>

![TrustShip workflow: Build normally, Offline Docker gate, Fresh review, Human merge](https://raw.githubusercontent.com/diarsabri/trustship/v0.1.1/docs/assets/workflow.svg)

</div>

TrustShip is a zero-dependency Python 3.11+ CLI (`trustship`) plus **6 reusable skills**. Keep coding with Claude Code, Codex, Gemini CLI, or Antigravity as usual—TrustShip puts an independent check-and-review loop between "the AI wrote code" and "I'm merging this."

---

## Why TrustShip

AI coding loops rarely fail loudly—they fail quietly in five repeatable ways:

- **Branches weakening their own rules:** TrustShip reads policy and test environments from your reviewed base branch (`git show <base>:`), never from the branch under test.
- **"Works on my laptop" test passes:** `trustship gate` runs checks inside a disposable offline Docker container (`--network=none`, no host env or bind mounts), warning on dirty checkouts and supporting `--clean` for commit-specific checks.
- **Rubber-stamp AI reviews:** `trustship review` opens a fresh read-only session (ideally from a different provider) and checks for complete coverage, matching commits, and explicit review of sensitive files like `.github/workflows/*` and agent configs.
- **Unchecked worker edits:** Optional delegated workers (`sandbox-worker`) run with selected host secrets stripped and audit changed paths afterward—or use opt-in `file-broker` mode to restrict Claude to exact approved files with no shell.
- **Overlapping writers after crashes or handoffs:** Non-retrying launch receipts and model-free transcript inspection (`session-recover`) help you verify the old session stopped before taking over.

For exact confinement boundaries and what TrustShip does *not* guarantee, see the [security model](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/security.md).

---

## How it works

1. **Build normally.** Work on a feature branch in whatever AI tool or editor you already use. No spec ceremony required for direct work.
2. **Run offline checks.** `trustship gate` builds a container from your base branch (`stdlib`, `python-deps`, `node`, or a custom Dockerfile) and runs your checks with no network or host secrets.
3. **Get a fresh review.** `trustship review` inspects the complete `base..head` diff in a clean read-only session and validates the evidence (adopted repos can also run the separate base-pinned `review-gate`).
4. **You decide whether to merge.** Review the diff, check results, findings, and an optional `decision-brief`. TrustShip never merges or deploys on its own.

**Optional extras:** For larger tasks, commit a short spec under `specs/` and delegate to `sandbox-worker` (or opt-in `file-broker`). If you use [Orca](https://github.com/stablyai/orca) for multi-worktree workspaces, TrustShip integrates with it—otherwise Orca is completely optional.

---

## Quick start

### 1. Try standalone on any Git repo (zero setup)

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/) (plus Docker for `gate`, and a signed-in provider CLI for live `review`):

```sh
BASE=HEAD~1                 # or main on a feature branch
MODEL=claude-opus-5-5       # replace with an exact model ID for your account

# Offline container checks
uvx trustship@0.1.1 gate --base "$BASE" --preset stdlib --cmd "python3 -V"

# Preview a fresh read-only review (0 model calls; drop --dry-run for a live review)
uvx trustship@0.1.1 review --base "$BASE" --reviewer "claude:$MODEL" --dry-run

# Benchmark a reviewer on labeled synthetic diffs
uvx trustship@0.1.1 eval-review --dry-run
```

See [docs/getting-started.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/getting-started.md) for live review flags, `decision-brief`, and `python-deps`/`node` presets.

### 2. Try the safety checks offline (no API keys, Docker, or Orca)

```sh
git clone https://github.com/diarsabri/trustship
cd trustship
python3 examples/offline_demo.py
python3 -m unittest discover -s tests -q
```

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

### 3. Adopt TrustShip in a repository

Preview first, then apply (add `--minimal` for just **3 files** instead of the full 27-file layout):

```sh
uvx trustship@0.1.1 init --target ./my-project
uvx trustship@0.1.1 init --target ./my-project --apply
```

Or let your coding agent (Claude Code, Codex, or OpenCode) set it up:

```text
Set up https://github.com/diarsabri/trustship in this project.
Follow INSTALL.md, preserve my existing work, and show me what you verified.
Skip Orca installation unless I ask for multi-worktree orchestration.
```

---

## What gets added to your repo

`init --apply` never overwrites existing files (it appends missing `.gitignore`/`.gitattributes` rules and stages any conflicts under `.tmp/trustship/merge/`). The `trustship` package stays external unless you pass `--vendor`.

```text
your-repo/
├── AGENTS.md              # Shared agent rules + routing to start-task
├── CLAUDE.md              # Thin Claude entry point (@AGENTS.md)
├── .gitignore             # Ignores .tmp/ evidence and local caches
├── .gitattributes         # LF line endings on workflow files
├── .agents/
│   ├── workflow.json      # Checks, models, gate image, and version pin
│   ├── workflow.py        # Thin version-pinned launcher
│   ├── README.md          # Contributor guide
│   ├── WORKFLOW.md        # Step-by-step runbook
│   ├── docs/              # Role and permission guides
│   └── skills/            # 5 workflow skills + templates + recovery script
└── .claude/skills/        # Thin Claude discovery wrappers
```

**Optional flags:** `--minimal` (3 files total, pair with per-user plugin/skill installs), `--opencode` (+5 OpenCode commands), `--pre-push-hook` (opt-in branch guard), `--vendor` (bundle the Python package offline in `.agents/runtime/`). See [docs/installed-files.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/installed-files.md) for the full file inventory and all 18 CLI commands.

---

## The 6 skills

| Skill | Purpose |
| --- | --- |
| **`setup-trustship`** | One-time repo adoption, check configuration, and optional Orca setup (standalone; not copied by `init`). |
| **`start-task`** | Default coordinator intake for substantive work, keeping questions and small edits lightweight. |
| **`spec-and-delegate`** | Optional delegation: draft/approve a spec under `specs/` and run `sandbox-worker` or opt-in `file-broker`. |
| **`review-pr`** | Arrange a fresh read-only diff review and validate revision-bound evidence before merge. |
| **`project-handoff`** | Save a clean checkpoint under `docs/handovers/` when switching tools or sessions. |
| **`session-recover`** | Inspect stalled Claude/Codex transcripts locally (0 model calls) and verify exit before takeover. |

See [docs/skills.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/skills.md) for triggers, scripts, and references.

---

## Supported tools & platforms

| Surface | Support |
| --- | --- |
| **Coordinators / Planners** | Claude Code, Codex (coordinators); Gemini CLI, Antigravity (planners — Antigravity is opt-in experimental, planner-only) |
| **Delegated workers (optional)** | `sandbox-worker` (Claude, Codex, or Gemini CLI, default); `file-broker` (Claude MCP file-only broker, opt-in) |
| **Independent reviewers** | Claude Code, Codex (opt-in, macOS/Linux), Gemini CLI (opt-in, macOS/Linux/Windows) |
| **OpenCode** | Setup and shared instructions (confined workers not qualified) |
| **Platforms & checks** | macOS, Linux, Windows (native); Docker offline gates + macOS/Xcode `native-check` |

See [docs/compatibility.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/compatibility.md) for exact limits and local qualification steps.

---

## Documentation

Browse [docs/README.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/README.md) or jump directly to:

- [docs/getting-started.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/getting-started.md) — First standalone check/review or adopted task
- [docs/setup-reference.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/setup-reference.md) — Detailed setup, Orca bootstrap, Antigravity, `native-check`, `migrate`
- [docs/skills.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/skills.md) — All 6 skills in detail
- [docs/installed-files.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/installed-files.md) — File inventory, `--minimal` mode, and all 18 CLI commands
- [docs/architecture.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/architecture.md) — Design principles, version pinning, and module map
- [docs/security.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/security.md) — Threat model, confinement mechanics, and explicit non-goals
- [docs/compatibility.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/compatibility.md) — Provider matrix, OS caveats, and qualification
- [docs/validation.md](https://github.com/diarsabri/trustship/blob/v0.1.1/docs/validation.md) — Automated tests, Docker self-tests, and CI coverage
- [docs/roadmap.md](https://github.com/diarsabri/trustship/blob/main/docs/roadmap.md) — Roadmap: risk tiers, trust policies, and earned auto-merge
- [INSTALL.md](https://github.com/diarsabri/trustship/blob/v0.1.1/INSTALL.md) — Agent-facing installation instructions

---

See [CONTRIBUTING.md](https://github.com/diarsabri/trustship/blob/v0.1.1/CONTRIBUTING.md). [MIT licensed](https://github.com/diarsabri/trustship/blob/v0.1.1/LICENSE). Independent project by Diar Sabri; built for use with separately installed coding-agent CLIs and optional [Orca](https://github.com/stablyai/orca). No affiliation or endorsement is implied.
