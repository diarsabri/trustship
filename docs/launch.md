# Optional launch copy

Draft for the maintainer to edit and post on LinkedIn. Nothing in the tooling publishes it.

---

The scariest bug in AI coding loops isn't a syntax error—it's a "passing" review that never actually checked your PR.

Over the last 10 months of building real projects with Claude Code, Codex, and Gemini, the same silent failure modes kept biting me:
- A branch relaxing its own test rules or Dockerfile before running checks.
- Host tests passing only because of local `.env` files or ambient dependencies.
- An AI reviewer signing off on a stale commit, a truncated diff, or unreviewed CI/workflow files.

So I extracted my own safety harness and open-sourced it as **TrustShip** — a zero-dependency Python 3.11+ CLI (macOS, Linux, Windows) that sits around whatever coding agent you already use:

1. **Offline container gate (`trustship gate`):** Builds from your reviewed base branch (`git show <base>:`) and runs checks inside a disposable `--network=none` container with zero host env or bind mounts.
2. **Fresh read-only review (`trustship review`):** Opens a clean second-opinion session (ideally from a different provider) and fails closed on stale SHAs, missing coverage, or unreviewed sensitive files.
3. **Optional delegated workers (`sandbox-worker` / `file-broker`):** Env-scrubbed workers with pre-launch rule freezing and post-run path audits—plus `session-recover` to inspect stalled sessions locally without spending tokens.

You don't need any config files or extra apps to try it on any Git repo:

```sh
uvx trustship@0.1.1 review --base HEAD~1 --dry-run
```

Repo + zero-key offline demo (shows tampered policy, stale commit, and self-review rejection in 2 seconds): https://github.com/diarsabri/trustship

MIT licensed. Curious what silent failure modes others have hit shipping with coding agents.
