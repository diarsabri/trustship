# Skills guide

TrustShip is built around **6 skills**:

- **1 standalone setup skill** (`setup-trustship`) used once to adopt the workflow into a repository. It is **not** copied by `init`.
- **5 project workflow skills** installed into `.agents/skills/` by full `init --apply` (or installed per user via plugin/Skills CLI when using `init --minimal`) to handle day-to-day planning, optional delegation, review, handoffs, and crash/quota recovery.

## How skills work across clients

The canonical instructions live once in `.agents/skills/<name>/SKILL.md`. Client-specific folders hold tiny discovery wrappers so policies never drift across tools:

- **Codex** reads `AGENTS.md` and `.agents/skills/` directly.
- **Claude Code** reads `CLAUDE.md` (`@AGENTS.md`) and discovers skills via thin wrappers in `.claude/skills/<name>/SKILL.md` (which import `@../../../.agents/skills/<name>/SKILL.md`).
- **OpenCode** (optional, installed with `--opencode`) discovers commands via `.opencode/commands/<name>.md` pointing to the same canonical files.

`python3 .agents/workflow.py check` verifies that every installed adapter still points back to its canonical skill file.

## Lifecycle at a glance

```mermaid
flowchart TD
    Setup["setup-trustship<br/>(one-time repo adoption)"] --> Start["start-task<br/>(coordinator intake)"]
    Start -->|Bounded delegation| Spec["spec-and-delegate<br/>(approved spec + scoped worker)"]
    Start -->|Direct small/medium edit| Review["review-pr<br/>(fresh review + review-gate)"]
    Spec --> Review
    Start -.->|Planned client switch| Handoff["project-handoff<br/>(curated checkpoint)"]
    Start -.->|Rate limit / stalled session| Recover["session-recover<br/>(model-free transcript read)"]
```

---

## Standalone adoption skill

### `setup-trustship`

- **Source:** [skills/setup-trustship/SKILL.md](../skills/setup-trustship/SKILL.md)
- **Purpose:** Install and adopt TrustShip into an existing or new repository from inside Claude Code, Codex, or OpenCode—optionally bootstrapping Orca when multi-worktree orchestration is requested.
- **When it runs:** Initial repository adoption or deliberate upgrade, triggered via [INSTALL.md](../INSTALL.md) or `npx skills add diarsabri/trustship --skill setup-trustship --copy`.
- **What it does:**
  1. Inspects Git status, existing instructions (`AGENTS.md`, `CLAUDE.md`), stack, and checks without disturbing unrelated work.
  2. When Orca multi-worktree orchestration is requested, runs `adopt.py prerequisites` / `adopt.py bootstrap --apply` to detect or install Orca (automated via Homebrew on macOS; guided on Linux/Windows).
  3. Previews and applies `uvx trustship@0.1.1 init`, then merges any differing files staged under `.tmp/trustship/merge/`.
  4. Configures real check commands, exact model IDs, and Docker gate settings in `.agents/workflow.json`.
  5. Verifies the result (`workflow.py check`, `doctor`, `status`, and reviewed `gate`) and, when Orca is used, optionally hands off into a fresh Orca coordinator session (`workflow.py start --wait-for-task`).
- **Bundled assets:**
  - `scripts/adopt.py` — Standalone Python 3.11+ CLI (`prerequisites [--check-runtime]`, `bootstrap [--apply]`) for read-only Orca detection and macOS Homebrew bootstrap.
  - `references/adoption.md` — Detailed guidance for platform installers, instruction merging, v1 migration, and custom Docker gate images (e.g., Node, Lua).
  - `LICENSE` — Standalone MIT notice for Skills CLI distribution.

---

## Installed project workflow skills

All five skills below are installed into `.agents/skills/` by full `init --apply`. In `--minimal` repos (3 paths), install them per user via plugin or `npx skills add diarsabri/trustship -g --copy` and use pinned `uvx trustship@<version>` for `check`, `gate`, `review`, `status`, and `start` (`.agents/workflow.py` and `plan`/`file-broker` require full adoption).

### 1. `start-task`

- **Source:** [.agents/skills/start-task/SKILL.md](../.agents/skills/start-task/SKILL.md)
- **Purpose:** Default coordinator intake for substantive implementation requests (new features, substantial fixes, refactors).
- **When it runs:** Selected automatically through `AGENTS.md` when you describe a substantive task in a coordinator session.
- **When it explicitly skips:**
  - Sessions that already have an explicit worker/reviewer role or Task/Dispatch IDs (never starts nested orchestration).
  - Follow-up messages on an ongoing task (continues in place instead of creating a new worktree).
  - Pure questions, read-only investigations, and small low-risk edits.
- **What it does:**
  - Checks Git status, project rules, checks, and enabled profiles.
  - Clarifies observable acceptance criteria and asks only for missing product decisions.
  - Hands bounded multi-file work off to `spec-and-delegate` (or executes directly when delegation adds no value), then carries the task through diff inspection, isolated checks, documentation updates, `review-pr`, and PR creation.
- **Key note:** Routing via `AGENTS.md` is instruction-based, not an execution hook. Enforcement happens in the scoped tools (`scope`, `gate`, `review-gate`).

### 2. `spec-and-delegate`

- **Source:** [.agents/skills/spec-and-delegate/SKILL.md](../.agents/skills/spec-and-delegate/SKILL.md)
- **Purpose:** Optional delegation flow: turn a settled design into a user-approved, committed spec under `specs/` and run a native `sandbox-worker` (default) or opt-in file-only Claude broker.
- **When it runs:** After discovery is complete and the coordinator decides to delegate implementation to a separate worker (not needed for direct coordinator work).
- **What it does:**
  1. Drafts `specs/<task>.md` from the spec template with **Goal**, **Invariants**, **Acceptance criteria**, sensitive-file reasons, and verification commands (plus an optional `agent-task` JSON file list when opting into `plan --confinement file-broker`).
  2. Obtains explicit user approval and commits the spec before any worker launches.
  3. Runs `sandbox-worker` directly from the spec in a prepared clean checkout (env-scrubbed Claude, Codex, or Gemini CLI with local test loops + post-run path audit), OR for opt-in `file-broker`, runs `workflow.py plan --spec specs/<task>.md --role implementer --confinement file-broker` and prepares, probes, and launches the scoped Claude bundle in an Orca terminal (using `resume-dispatch` on macOS if Claude pauses on a folder-trust dialog).
  4. Inspects the complete diff, runs checks in the isolated Docker `gate`, reconciles docs, commits scoped changes, and proceeds to `review-pr`.
- **Bundled reference:**
  - `references/spec-template.md` — Markdown template with `status: draft` frontmatter for Intent & Invariant specs (and an optional `agent-task` JSON block for `file-broker`).

### 3. `review-pr`

- **Source:** [.agents/skills/review-pr/SKILL.md](../.agents/skills/review-pr/SKILL.md)
- **Purpose:** Run a fresh, independent, read-only review of the complete `base..head` diff and validate revision-bound evidence before human merge.
- **When it runs:** Before opening or merging a PR with meaningful or delegated changes, and again whenever new commits or a changed base invalidate an earlier review.
- **What it does:**
  1. Generates the reviewer manifest and frozen inputs (`full.diff`, `changed-paths.txt`, `sensitive-paths.txt`, `base-AGENTS.md`, and `coordinator-checks.md` when `--coordinator-checks` is passed) via `workflow.py plan --spec specs/<task>.md --role reviewer --base <base>`, or runs standalone `review` directly (with optional `--spec`).
  2. Prefers an enabled reviewer from an adapter different from the planner's (disclosing any fallback in `review.json`).
  3. Runs the reviewer in a fresh session via the unified `review` CLI (in-process evidence checks), scoped Claude adapter, locally qualified `codex-review run` (macOS/Linux), or cross-platform `gemini-review run`.
  4. Validates `report.md`, `launch.json`, `review.json`, `sensitive-paths.txt`, and base policy using the separate base-pinned `review-gate` CLI on adopted repos.
  5. Allows up to `max_fix_rounds` (default `2`) to resolve blockers, then stops for human direction.
- **Bundled references:**
  - `references/reviewer.md` — Read-only reviewer contract injected into reviewer sessions (evidence requirements, paged reading, verdict schema).
  - `references/record.example.json` — Normalized `review.json` schema showing exact provenance fields (`head_sha`, `base_sha`, `policy_sha256`, `planner`, `reviewer`, `coverage`, `verdict`, `findings`, `sensitive_files_reviewed`, hashes).

### 4. `project-handoff`

- **Source:** [.agents/skills/project-handoff/SKILL.md](../.agents/skills/project-handoff/SKILL.md)
- **Purpose:** Save a durable, human-readable checkpoint and cleanly transfer an active task between coding clients when the source session can still respond.
- **When it runs:** When you ask to checkpoint progress or switch clients/models mid-task.
- **What it does:**
  - Writes a curated summary under `docs/handovers/` covering objective, acceptance criteria, worktree/branch/HEAD, changed vs. unrelated files, verification receipts with commit provenance, decisions, and next action.
  - Excludes raw transcripts, secrets, and provider state.
  - Requires verifying the original writer has exited before a receiving client starts editing the checkout.

### 5. `session-recover`

- **Source:** [.agents/skills/session-recover/SKILL.md](../.agents/skills/session-recover/SKILL.md)
- **Purpose:** Take over an exact Claude Code or Codex session from a receiving client when the original session hit a usage limit, hung, or cannot produce its own handoff.
- **When it runs:** Invoked in the receiving client when taking over another session's work.
- **What it does:**
  - Identifies the exact source checkout (`--cwd`) and transcript file (`--file`) via Orca metadata and `session_context.py list`.
  - Extracts a bounded, untrusted history slice without making model calls.
  - Inspects live Git state, verifies the source session has actually stopped before editing, writes a finalized handover checkpoint, and resumes in the existing checkout.
- **Bundled assets:**
  - `scripts/session_context.py` — Standalone, model-free Python 3.10+ JSONL reader (`list` and `read`) supporting both Claude Code (`~/.claude/projects/`) and Codex (`~/.codex/sessions/`). Reads fixed byte prefixes safely against active writers and flags mid-read mutations.
  - `references/recovery.md` — Step-by-step 6-stage receiving-side recovery protocol.

---

## Related docs

- [Installed files & CLI reference](installed-files.md) — Exact file tree added to your repo (and `--minimal` mode) plus all 18 `workflow.py` commands.
- [Getting started](getting-started.md) — Adoption walkthrough and running your first task.
- [Architecture](architecture.md) — How skills, policies, bundles, and gates fit together.
