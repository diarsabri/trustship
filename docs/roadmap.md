# Roadmap: From PR Checks to a Trust & Safety Harness

Traditional PR reviews and CI pipelines were designed for human-speed authoring—a few pull requests a week where a maintainer reads every line. When AI coding agents generate an order of magnitude more diffs, manual line-by-line review turns into rubber-stamping. Teams are already outsourcing trust to automated checks and AI reviewers; the gap is making that trust **verifiable, risk-tiered, and calibrated** instead of blind.

TrustShip's roadmap follows an **earned-autonomy ladder**: automate only after the underlying evidence is verifiable and its false-pass rate is measured.

> [!NOTE]
> Everything under **v0.1.2**, **v0.2**, and **v0.3+** below is planned direction, not current behavior. For exact current guarantees and non-goals, see [security.md](security.md).

---

## Stage 1 — Verifiable Evidence & Human-Owned Merges (`v0.1.1`, shipped)

Today's release establishes the deterministic evidence layer while keeping every merge strictly human-owned:

- **Offline container gate (`trustship gate`):** Runs checks in a disposable `--network=none` container with no host environment or `.env` files, using image/dependencies/commands anchored to the reviewed base branch.
- **Fresh cross-provider review (`trustship review` + `review-gate`):** Runs a read-only second opinion pinned to exact `base..head` commits, failing closed on stale SHAs, missing coverage, policy drift, or unreviewed sensitive files.
- **Advisory routing & outcome logging (`trustship decision-brief` + `eval-review`):** Produces structured `ready_for_human_merge` / `revise` / `escalate` briefs and logs human agreement and `missed_escalations` to `history.jsonl` so harness accuracy can be measured over time.
- **Optional delegated workers (`sandbox-worker` / `file-broker`):** Env-scrubbed native workers (Claude, Codex, Gemini CLI) with pre-launch rule freezing and post-run path audits, plus opt-in file-only MCP confinement for Claude.

---

## Stage 2 — Evidence Hardening & Receipts (`v0.1.2`, planned)

Closing the remaining evidence and UX gaps tracked in GitHub issues [#13](https://github.com/diarsabri/trustship/issues/13), [#15](https://github.com/diarsabri/trustship/issues/15), and [#16](https://github.com/diarsabri/trustship/issues/16):

- **Machine-readable `gate` receipts (`gate --receipt`):** Bind container check results to `base_sha`, `head_sha`, cleanliness, image tag, and snapshot digest so `review` and `decision-brief` verify gate execution directly rather than relying on free-text summaries.
- **Stronger provider & worker evidence:** Server-observed Claude model/session metadata (`--output-format json`), Codex manifest-vs-base verification, `.git/hooks` + `.git/config` auditing in `sandbox-worker`, broader test-config & test-deletion sensitivity rules, and safe headless Antigravity (`agy`) worker support.
- **First-time CLI polish:** Grouped top-level help, accurate subcommand `prog` names, copy-pasteable `shlex.join` previews, and cleaner `human` vs cross-provider dry-run labels.

---

## Stage 3 — Deterministic Risk Assessment & Trust Policies (`v0.2`, planned)

Move from a single review workflow to **risk-tiered trust policies** anchored to the reviewed base branch:

- **Deterministic diff risk classifier:** Score each `base..head` change into explicit risk tiers using auditable signals (paths touched, diff size, test/config edits, dependency/lockfile changes, CI/workflow/agent-rule changes, auth/billing/migration globs):
  - **Low risk:** Docs, comments, isolated tests, leaf refactors.
  - **Medium risk:** Standard application logic with passing gate receipts.
  - **High risk:** Security boundaries, auth, billing, schema migrations, CI/workflows, dependencies, and workflow controls.
- **Declarative repo trust policies:** Extend `.agents/workflow.json` (still loaded from `<base>`) so each risk tier maps to explicit minimum evidence—for example, `low` requires an offline gate receipt + 1 fresh review; `medium` requires an offline gate receipt + cross-provider review + zero blockers; `high` always requires human sign-off.

---

## Stage 4 — Calibrated, Policy-Gated Automated Merges (`v0.3+`, opt-in)

Automated merges should never mean "trust an LLM to click merge." They should be **earned per risk tier** and strictly opt-in:

1. **Shadow / advisory calibration:** Run `decision-brief` in human-merge mode while recording outcomes in `history.jsonl` and benchmarking reviewers with `eval-review`. Measure real false-pass rates (`missed_escalations`) per risk tier.
2. **Tier-scoped opt-in auto-merge:** Once a maintainer sees sustained zero missed escalations on a tier (starting with Low-risk changes), they can explicitly opt that tier into policy-gated merging—only when every required deterministic receipt (base-anchored `gate` receipt, fresh `review-gate` pass, and risk-tier check) verifies against the exact `HEAD` commit.
3. **Permanent human backstop:** High-risk tiers, sensitive-path changes, policy edits, and any ambiguous or incomplete evidence always escalate to a human maintainer.
