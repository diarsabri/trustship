# Your first task

Start with a small change in a project you already know—something you can recognize when it works, such as adding a weekly total to a habit tracker.

For a catalog of all 6 skills, see [skills.md](skills.md). For the exact 27-file layout (or 3-path `--minimal` mode) and all 18 CLI commands, see [installed-files.md](installed-files.md).

## Option A: Try standalone checks & review first (no setup required)

You do **not** need to install Orca, commit config files, or write a spec file to try TrustShip. Work normally on a feature branch in any coding agent or editor, commit your change on a clean checkout, and set `BASE` to your base branch (e.g. `main` or `HEAD~1`):

```sh
BASE=main                   # must be distinct from HEAD
MODEL=claude-opus-5-5       # replace with an exact model ID available to your account

# 1. Run checks inside a disposable offline Docker container built from $BASE (requires local Docker)
uvx trustship@0.1.1 gate --base "$BASE" --preset stdlib --cmd "python3 -V"
# Optional Python project with pytest in base dependencies:
# uvx trustship@0.1.1 gate --base "$BASE" --preset python-deps --cmd "pytest"

# 2. Preview a fresh read-only review (0 model calls; writes no review.json).
#    Drop --dry-run (requires signed-in provider CLI) for a live review; standalone writes to a private external temp dir when .tmp/ is not gitignored.
uvx trustship@0.1.1 review --base "$BASE" --reviewer "claude:$MODEL" --dry-run
```

If you like the verification loop and want base-pinned policy, reusable skills, or optional delegated workers, continue to Option B below.

---

## Option B: Adopt TrustShip into a repository

### 1. Set up once

To adopt **without Orca**, run `uvx trustship@0.1.1 init --target . --apply` (add `--minimal` for the 3-path layout) and configure `project.checks` in `.agents/workflow.json` (see [manual setup steps](setup-reference.md#manual-setup-or-automation)). Or open your project in Claude Code, Codex, or OpenCode and paste:

```text
Set up https://github.com/diarsabri/trustship in this project.
Follow INSTALL.md, preserve my existing work, and show me what you verified.
Skip Orca installation unless I ask for multi-worktree orchestration.
```

Your assistant checks what is installed, prepares the project instructions, and helps configure the checks your project needs. Ask it to show you the proposed files, the checks it actually ran, and anything still missing. Review the setup changes and commit them before starting a task.

For an adopted repo, Claude Code or Codex can coordinate (with Gemini CLI and opt-in Antigravity available as planners). Independent review supports Claude Code, Codex (opt-in, macOS/Linux), or Gemini CLI (opt-in, cross-platform), and isolated project checks run in Docker (`stdlib`, `python-deps`, `node` presets, or a custom Dockerfile). Optional delegated implementation supports Claude, Codex, Gemini CLI, or Antigravity via `sandbox-worker`, or Claude Code via the opt-in `file-broker`. If setup stops, use the [setup reference](setup-reference.md) or check [which tools are supported](compatibility.md).

If you prefer a terminal, `uvx trustship@0.1.1 init` previews the setup files (add `--minimal` for the 3-path layout). Follow the [manual setup steps](setup-reference.md#manual-setup-or-automation) to finish.

### 2. Describe the change

Open Claude Code or Codex in your project (or continue in an Orca coordinator session if you use Orca) and describe your task normally:

> Show a weekly total on the habit tracker’s home screen. Count completed habits from Monday through Sunday and show zero if I haven’t completed any.

For direct coordinator work, no ceremonial committed spec is needed—the assistant clarifies edge cases, implements the change on a feature branch, runs isolated checks, and arranges a fresh review. If you decide to delegate a larger task to a separate worker (`sandbox-worker` or opt-in `file-broker`), the coordinator first writes a short spec under `specs/`, gets your explicit approval, marks it approved, and commits it before launching the worker. [Opening or finding a session](setup-reference.md#start-a-task)

### 3. Decide whether the work is ready

Ask your assistant to show how the change behaves, which checks ran, and what the independent reviewer found. If a check failed or the review was incomplete, ask what still needs attention.

When you’re satisfied, you decide whether to **merge** the change into your main branch.

[Documentation index](README.md) · [Skills guide](skills.md) · [Installed files & CLI](installed-files.md)
