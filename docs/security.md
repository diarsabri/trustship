# Scope and security model

This kit is built for a **trusted local coordinator** operating a reviewed repository. Its controls prevent accidental overreach, branch self-tampering, stale reviews, and host-environment contamination—and it states its limits explicitly.

---

## 1. Approved spec, workers & fixed backstop

Direct coordinator work does not require a committed spec. Every **delegated** change starts from a user-approved, committed spec under `specs/`:
- **Sandboxed native worker (`sandbox-worker`, default):** Uses an Intent & Invariant spec (objective, acceptance criteria, invariants, and verification commands). In default `worktree-sandbox` mode, `sandbox-worker` launches Claude (`acceptEdits`), Codex (`workspace-write`), Gemini CLI (`auto_edit`), or Antigravity (`--mode accept-edits --sandbox --settings ...`) in a prepared clean checkout, strips selected credential environment variables (while **retaining `HOME`**; `--keep-env` can re-expose variables), lets the worker run local tests, and **audits changed paths after execution**. It does **not** create an isolated worktree or enforce hard kernel denial of credential files, network access, or out-of-scope reads. In `docker-sandbox` mode, it expects an operator-built provider image (default `orca-sandbox-worker:latest`), bind-mounts the checkout read/write, and forces `--network=none` (ordinary hosted CLIs cannot reach remote model APIs under `--network=none`).
- **File-only scope (`plan --confinement file-broker`, opt-in):** Reserve this mode when hard path-access enforcement is required—the spec declares explicit `read`/`write` paths and the Claude MCP broker serves only those paths with no shell, network, or commits.
- **Broker-prohibited paths vs. review-sensitive globs (separate sets):** The file broker always blocks writes to credentials (`.env*`, `.aws/`, `.ssh/`, `*.pem`, `*.key`), workflow controls (`.agents/`, `.claude/`, `.opencode/`, `AGENTS.md`, `CLAUDE.md`), ignored paths, and root-level Python modules. Separately, review-sensitive flagging uses POSIX glob matching from `sensitive.json` plus project `sensitive_patterns` in `.agents/workflow.json`. The default `sensitive.json` now includes `.github/workflows/*` and common workflow controls (`.agents/*`, `.claude/*`, `.opencode/*`, `agents.md`, `claude.md`), though it still does not cover every broker-prohibited path (and a base-pinned validator uses the defaults from its own pinned runtime)—add project-specific globs to `sensitive_patterns` whenever explicit reviewer coverage is required.

---

## 2. Claude file-only broker & OS confinement

The Claude worker adapter strips normal tools and exposes only the frozen MCP file broker (`task_scope.py`). It is an **experimental capability arrangement**, not a universal OS sandbox:
- Recheck CLI flags and effective client behavior on each supported Claude Code version.
- Never fall back to an unrestricted session when preparation, probing, model selection, or lifecycle checks fail.

### POSIX enforcement
- Opens approved paths step-by-step using directory file descriptors (`dir_fd`) with `O_DIRECTORY | O_NOFOLLOW`, `O_NONBLOCK`, and `fstat` checks (`S_ISREG`, single hardlink) to block symlink, hardlink, and FIFO escapes.

### Windows enforcement
- Because Windows lacks POSIX `dir_fd` openat semantics, the broker rejects reparse points (symlinks, junctions, mount points) at every path component, rejects Windows-reinterpreted names (alternate data streams, drive-relative paths, device names, trailing dots/spaces), and verifies `GetFinalPathNameByHandleW` on the opened handle against the exact approved path.
- **Known Windows residual:** If another local process swaps a junction during the tiny window of a *new-file* open, an empty file may be created at the swapped target before refusal; no content is written and no existing file is read or modified. Workers cannot create reparse points.
- **Process & executable hygiene:** The supervisor assigns the client to a kill-on-close Job Object so revocation ends spawned broker processes (a child spawned in the instant before assignment only affects cleanup—every broker call fails once revoked). The broker calls only a native `orca.exe` (never `.cmd`/`.bat`, because `cmd.exe` re-parses arguments containing worker text), resolves Git/Docker/Claude strictly from absolute `PATH` entries outside the checkout, and hashes the prepared `claude` executable while explicitly rejecting `.cmd`/`.bat` shims (`claude.cmd`).

---

## 3. Codex & Gemini CLI review isolation

Independent non-Claude reviewers copy permitted inputs into a separate frozen review folder and run under isolated read-only settings:
- **Codex (`codex-review`, macOS/Linux):** Checks its saved local qualification receipt against the installed binary, profile, and adapter before launching. Qualification probes sample key denials and do **not** prove complete native-client isolation. Keep Codex file-broker implementation disabled until separately qualified.
- **Gemini CLI (`gemini-review`, macOS/Linux/Windows):** Launches Gemini CLI with isolated read-only tool settings (`tools.core: []`) and records client-reported `gemini-session-metadata`. `gemini-review qualify` verifies `--version`/`--help`, required flags, and unchanged fixture/settings digests—it does **not** perform behavioral tool-denial probes. Separate cross-platform adapter support from a live qualification on a specific machine.
- **Review evaluation (`eval-review`):** Strips ground-truth labels and expected-finding metadata before invoking a reviewer on synthetic benchmark diffs, verifying label isolation before scoring.
- Copied reviewer inputs remain untrusted text.

---

## 4. Isolated Docker gates

The `gate` runner executes project checks inside a disposable local container:
- Runs with `--network=none`, `--read-only` rootfs, `--cap-drop=ALL`, `no-new-privileges`, no host bind mounts, and no forwarded host environment.
- **Two distinct inputs:** The container image, custom Dockerfile/inputs (built-in preset Dockerfiles ship with the `trustship` runtime package), and configured commands come from the trusted `--ref`/`--base` commit (CLI `--cmd` / positional commands override configured commands); the test payload streams a filtered snapshot of **current working-tree bytes** (tracked files plus ordinary non-ignored untracked files; ignored files and untracked name/suffix-matched secret paths are omitted—not general content-based secret detection, and tracked files matching untracked-only secret suffixes such as `.pem`/`.key` still enter the snapshot while tracked `.env`-style paths are omitted with a warning; tracked `data/` and safe intra-repo relative symlinks are preserved, and escaping symlinks are refused). By default `gate` emits a stderr warning on a dirty working tree; pass `--clean` (which captures the snapshot before Docker build) and verify `HEAD` matches the intended commit when attributing a pass to a specific revision.
- **Built-in presets:** `python-deps` installs from `requirements.txt` first, else `pyproject.toml` `project.dependencies` at `--base` (omitting dev groups/extras and lockfiles). `node` runs `npm` with install scripts disabled on a mutable `node:22-bookworm-slim` base image. The trusted image **build** may access the network—always review `gates.dockerfile` and `gates.inputs` before building, and never trust an unreviewed worker-edited build definition.

---

## 5. Policy trust anchors per command

Trust inputs vary by command and mode:
- **Scoped broker planning (`plan` / `scope prepare`):** Defaults `policy_base` to `merge-base` for implementer planning (an explicit `--base` is supported for implementer planning and required for reviewer planning), and `scope prepare` reads `.agents/workflow.json` via `git show <policy_base>:.agents/workflow.json` before freezing policy into the bundle.
- **Adopted review validation (`review-gate` CLI):** Invoke the trusted base-pinned validator directly (via `uvx trustship@<base-pin> review-gate` or an extracted base runtime, never via an unreviewed candidate branch's `.agents/workflow.py`). In normal adopted mode, `review-gate` reads policy at `--base` and refuses unless its own runtime version matches that base commit's pin (explicit saved/offline policy flags exist for operator-managed runs). A feature branch editing `.agents/workflow.json` or `.agents/workflow.py` gains no authority until reviewed and merged.
- **Standalone `review` CLI:** Runs in-process `review_gate` checks (synthesizing a default policy on plain repos without `.agents/workflow.json`) rather than the separate base-pinned `review-gate` CLI check. Omitted `coverage` blocks and bare prose `**Verdict: pass**` headers fail closed (`False` coverage). On adopted repos, also run the separate base-pinned `review-gate` command before a trusted merge decision.
- **Native `sandbox-worker`:** Freezes approved sensitive declarations from the spec and sensitive-pattern policy *before* launching the worker (anchoring to `--base` when passed—failing closed if that base lacks a readable `.agents/workflow.json`—or defaulting to starting `HEAD`), and records `policy_base_sha` in the receipt. Always run separate base-trusted `gate` and fresh review before crediting sandbox results.
- The `trustship` package stays outside the checkout (or inside `.agents/runtime/`, which file-broker workers cannot write). `uvx` pins immutable PyPI versions (though not artifact hashes); teams requiring full line-by-line review should use `init --vendor`.

---

## 6. Dependency bootstrap boundaries

Orca bootstrap runs in the user's setup agent before any confined worker dispatch:
- Only explicit `adopt.py bootstrap --apply` installs or starts Orca (using the official Homebrew cask on macOS); preview and file adoption stay separate.
- Existing installations and running runtimes are preserved; uncertain outcomes are reported rather than retried. OS permissions, first-launch choices, and sign-in are never bypassed.

---

## 7. Explicit non-goals & reporting

This kit is **not** a multi-tenant service or a defense against hostile native clients, malicious local users, compromised host tools, or a dishonest coordinator:
- Local receipts and hashes are operator-controlled evidence, not cryptographic attestation.
- `review-gate` checks consistency, provenance, and successful completion; it cannot authenticate model authorship, prove a model read every line, or enforce GitHub branch protection.
- Keep `.tmp/`, provider histories, credentials, and qualification receipts local and uncommitted. On plain repos where `.tmp/` is not in `.gitignore`, live `review` defaults to a private external temp directory (`0700`) outside the repository (and refuses symlinked `--out` targets/ancestors or `TMPDIR` inside the checkout).
- Passing tests or reviews never grant deployment, data migration, provider activation, or scope expansion.

To report a security issue, avoid attaching transcripts or credentials to public issues; use the repository's private vulnerability reporting channel when available (see [SECURITY.md](../SECURITY.md)).
