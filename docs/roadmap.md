# Roadmap: From PR Checks to a Trust Harness for Agent PRs

Traditional PR reviews and CI pipelines were designed for human-speed authoring—a few pull requests a week where a maintainer reads every line. When AI coding agents produce diffs faster than anyone can read them, manual line-by-line review turns into rubber-stamping. Teams are already outsourcing trust to automated checks and AI reviewers; the gap is making that trust **verifiable, risk-tiered, and calibrated** instead of blind.

TrustShip's roadmap follows an **earned-autonomy ladder**: automate only after the underlying evidence is verifiable in protected CI and its miss rate is measured.

> [!NOTE]
> Everything under **v0.1.2**, **v0.2**, and **v0.3+** below is planned direction, not current behavior. For exact current guarantees and non-goals, see [security.md](security.md).

---

## Stage 1 — Verifiable Evidence & Human-Owned Merges (`v0.1.1`, shipped)

Today's release establishes the local deterministic evidence layer while keeping every merge strictly human-owned:

- **Offline container gate (`trustship gate`):** Runs checks against a filtered working-tree snapshot in a disposable `--network=none` container with no host environment or `.env` files, using image/dependencies/commands anchored to the reviewed base branch (pass `--clean` to require a clean checkout tied strictly to `HEAD`; Docker image builds still use network when fetching dependencies).
- **Fresh, independent review (`trustship review` + `review-gate`):** Runs a read-only second opinion (cross-provider by default; same-provider fallback requires a recorded reason) pinned to exact `base..head` commits, failing closed on stale SHAs, missing coverage, policy drift, or unreviewed sensitive files.
- **Advisory routing & outcome history (`trustship decision-brief`):** Produces structured `ready_for_human_merge` / `revise` / `escalate` briefs and logs human decisions and `missed_escalations` (human escalations/rejections after a `ready` or `revise` brief) to `history.jsonl`.
- **Reviewer benchmarking (`trustship eval-review`):** Scores reviewers offline against labeled diffs (`defects_missed`, precision/recall) independently of `history.jsonl`.
- **Optional delegated workers (`sandbox-worker` / `file-broker`):** Native workers (Claude, Codex, Gemini CLI) that scrub selected credential environment variables (while retaining `HOME`), freeze approved sensitive-path policy before launch, and audit changed repo paths afterward—plus opt-in file-only MCP confinement for Claude.

---

## Stage 2 — Evidence Hardening & Receipts (`v0.1.2`, planned)

Closing the remaining evidence and UX gaps tracked in GitHub issues [#13](https://github.com/diarsabri/trustship/issues/13), [#15](https://github.com/diarsabri/trustship/issues/15), and [#16](https://github.com/diarsabri/trustship/issues/16):

- **Machine-readable `gate` receipts (`gate --receipt`):** Bind container check results to `base_sha`, `head_sha`, cleanliness, image tag, and snapshot digest so `review` and `decision-brief` verify gate execution directly rather than relying on free-text summaries.
- **Stronger provider & worker evidence:** Server-observed Claude model/session metadata (`--output-format json`), Codex manifest-vs-base verification, `.git/hooks` + `.git/config` auditing in `sandbox-worker`, broader test-config & test-deletion sensitivity rules, and safe headless Antigravity (`agy`) worker support.
- **First-time CLI polish:** Grouped top-level help, accurate subcommand `prog` names, copy-pasteable `shlex.join` previews, and cleaner `human` vs cross-provider dry-run labels.

---

## Stage 3 — Deterministic Risk Assessment & Trust Policies (`v0.2`, planned)

Move from a single review workflow to **risk-tiered trust policies** anchored to the reviewed base branch (`git show <base>:`):

- **Base-anchored diff risk classifier:** Classify each `base..head` change into explicit risk tiers using auditable signals (paths touched, sensitive globs, test/config/assertion changes, dependency/lockfile changes, CI/workflow/agent-rule changes, auth/billing/migration globs). Sensitive paths and test weakening always override small diff size or split PRs:
  - **Low risk:** Narrow, explicitly allowlisted non-sensitive paths (for example, isolated docs outside agent-instruction/prompt surfaces, or additive-only tests that do not delete or skip assertions).
  - **Medium risk:** Standard application logic with passing gate receipts and no sensitive-path edits.
  - **High risk:** Security boundaries, auth, billing, schema migrations, CI/workflows, dependencies, agent instructions/prompts, test-config weakening, and workflow controls.
- **Declarative repo trust policies:** Extend `.agents/workflow.json` (loaded from `<base>`) so each risk tier maps to explicit minimum evidence—for example, `low` requires an offline gate receipt + 1 fresh review; `medium` requires an offline gate receipt + cross-provider review + zero blockers; `high` always requires human sign-off.

---

## Stage 4 — Calibrated, Policy-Gated Automated Merges (`v0.3+`, opt-in)

Automated merges should never mean "trust an LLM to click merge." They should be **earned per risk tier**, strictly opt-in, and enforced through protected CI:

1. **Statistical calibration (not raw zero counts):** A local `missed_escalations == 0` count is not sufficient on its own (it misses post-merge regressions and stops updating once humans stop reviewing). Promotion requires a minimum sample size per tier with an explicit uncertainty bound (e.g., rule of three), plus recalibration whenever the reviewer model, version, or trust policy changes.
2. **Ongoing audit & post-merge feedback:** Retain a mandatory random human-audit sample (e.g., 5–10% of auto-merged PRs) alongside post-merge outcome signals (reverts, follow-up fix PRs, incidents), backed by a per-tier kill switch, automatic demotion on miss/drift, and an append-only audit log.
3. **Protected CI & merge-queue trust boundary:** Because local receipts are operator-editable, unattended merges must not trust uploaded local evidence. Instead, TrustShip integrates as a required check in protected CI / merge queues—re-running `gate` and `review-gate` against the actual merge-group candidate (`merge(current_base, head)`) with no branch-protection bypass—so the platform's own auto-merge acts only when CI-verified receipts pass.
4. **Permanent human backstop:** High-risk tiers, sensitive-path changes, classifier/policy edits, cumulative split-PR drift, and any ambiguous or incomplete evidence always escalate to a human maintainer.
