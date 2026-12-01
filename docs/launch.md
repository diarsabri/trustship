# Optional launch copy

Draft for the maintainer to edit and post on LinkedIn. Nothing in the tooling publishes it.

---

After 10 months of building real projects with coding agents (Claude Code, Codex, Gemini CLI, and Antigravity), I stopped worrying about prompt tricks and started engineering around the actual ways agent loops silently fail.

Four failure modes bit me repeatedly:

1. **A branch can quietly weaken its own rules.** If your workflow reads its config or test Dockerfile from the working tree, an agent branch can relax checks or policy before running them. Fix: read `.agents/workflow.json` and gate build inputs strictly from the reviewed base commit (`git show <base>:`), never the working tree.
2. **"Passing" AI reviews that didn't actually review the PR.** I kept seeing reviews pass on truncated diffs, stale commits after a late fix, or recorded model/session mismatches. Fix: a fresh read-only `review` CLI (with in-process evidence checks, explicit structured coverage, and optional cross-provider adapter selection across Claude, Codex, and Gemini CLI) plus base-pinned `review-gate` on adopted repos, failing closed on stale SHAs or unreviewed sensitive files, and `eval-review` to benchmark reviewer recall on labeled synthetic diffs.
3. **"Works on my host" passes hiding broken commits.** Host tests silently pick up `.env` files, untracked fixtures, and ambient dependencies. Fix: build the gate image (using network only when uncached) and commands from the trusted base commit, then stream the repo (with pattern-based secret exclusions) into a disposable `--network=none`, read-only Docker container (`gate`) with built-in `stdlib`, `python-deps`, and `node` presets and zero host bind mounts or forwarded env—warning on dirty trees and offering `--clean` to verify a specific commit.
4. **Uncertain dispatch retries spawning duplicate writers.** Retrying a timed-out launch or switching clients mid-task without verifying the first writer exited corrupts worktrees fast. Fix: non-retrying launch receipts, env-scrubbed `sandbox-worker` runs with post-run path audits, and a model-free JSONL transcript reader (`session-recover`) to inspect and safely hand off exact Claude/Codex sessions.

I've open-sourced the harness as **TrustShip** — pure Python 3.11+ standard library, tested across macOS, Linux, and Windows, with 6 shared skills, a 3-path `--minimal` install mode, and an explicit threat model (including what it does *not* guarantee).

No ceremonial specs, no Orca, and no committed config files required to start: work normally in whatever coding agent you already use, then run `uvx trustship gate`, `review`, `eval-review`, and `decision-brief` standalone on any plain Git repo. Full repo adoption and Orca multi-worktree orchestration are completely optional.

Repo & offline demo (no API keys needed): https://github.com/diarsabri/trustship

MIT licensed. Curious what silent failure modes others have hit running multi-agent loops in practice.
