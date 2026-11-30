---
description: Pre-checks for RF Hub card delivery — start-of-card, WIP gates, before-Review, role split, and OPS-11 OpenCode agent limits
applyTo: "**/*"
---

## Role split (planning vs implementation)

Agents `opencode-plan` and `opencode-impl` do not exist yet. Until they do, the current `@opencode` agent follows the plan rules when planning and the impl pre-checks when implementing.

**`opencode-plan`** (read-only by instruction):
- May read the board, git, skills, docs and code; may write or update the Plan Doc (and Test Plan / Merge & Rollout Plan drafts).
- Must not edit product or suite code, commit delivery evidence, push, open or merge PRs, start or change SUT/orchestrator stacks, run helm/kubectl write, or move board cards.
- Start-of-card checks it must still run: freshness, skills version header, "proposal is not permission" (it produces a plan, it does not start implementation).
- It does not run the WIP / PR / image pre-checks as delivery evidence.

**`opencode-impl`** (implementation only after explicit approval):
- Implementation starts only after explicit approval (`Hyväksytty` / `Toteuta`, or the Plan card Approved field) **and** the Implement card being picked.
- A suggestion, a question, or "continue after timeout" is not approval.
- Then it runs every start-of-card and before-Review check below.
- It still must not move a card to Done or treat merge as released.

## OPS-11: OpenCode agent limits (production safety and namespace protection)

### Production environment protection

Production `https://rfhub.kerpo.org` and `https://studiokanslia.fi` are never test targets (already enforced in S4). Additional OPS-11 requirements:

**Mutating MCP operations:** Create, update, or delete operations via `https://rfhub.kerpo.org/api/mcp` require explicit confirmation from Jouni before execution. Ask first; do not proceed on inference. Read operations, batch-config, and run-record upload remain allowed per S4's control-plane exception.

### rfhub-sut-main namespace protection

The `rfhub-sut-main` Kubernetes namespace and its ingress (e.g. `https://rfhub-sut-main.kerpo.org`) are off-limits without explicit permission from Jouni:

- Do not run tests, jobs, restarts, image pins, `helm` commands, `kubectl` commands, acceptance runs, or "quick checks" against that namespace or its ingress.
- Do not rerun or modify the main `release_gate` without Jouni asking for that specific change through Git/PR.
- Status/health read operations (e.g. `kubectl get pods`, checking ingress `/health`) are allowed **only** when Jouni has explicitly requested an investigation of that environment. Even then, reads are limited to diagnostics — no test runs, no gate reruns.

### GitOps enforcement

All cluster changes go through GitOps:

- No `kubectl apply`, `kubectl delete`, `kubectl patch`, `kubectl scale`, `helm install`, `helm upgrade`, `helm uninstall`, or `helm rollback`.
- Submit a PR to the KerpoOrg/k3s-multipass repository, then let Argo CD apply the change.
- Read-only Kubernetes inspection (`kubectl get`, `kubectl describe`, `kubectl logs`) and read-only Helm operations (`helm template`, `helm lint`) are allowed only against a local or explicitly named non-production context, never against `rfhub-sut-main` or production.
- `opencode-plan` and all agents operating in planning mode may use read-only git commands only: `git status`, `git diff`, `git log`, `git show`, `git rev-parse`, `git fetch`, `ls`, `rg`, `grep`.

### Secret and credential protection

Agents must not read, print, or log secrets or credential files:

- Do not read or display: `*.env` (except `*.env.example`), `*secret*`, `*credential*`, `*.key`, `*.pem`, `*token*`, `mcp.json`, `opencode.jsonc`, vault/key files, or any path under a `secrets/` directory.
- If a command would dump secret values, stop and report the conflict instead of proceeding.
- Never paste secret values into the board, a PR description, PR comments, or chat transcripts.

## Start-of-card checks

Run these before planning or implementing. On failure: stop, report evidence, add `needs-jouni` if a board label exists, do not continue.

### S1: Checkout freshness

Checkout is fresh enough to plan or implement.

**How:** `git fetch origin` and `git rev-parse HEAD origin/main`. If this worktree is more than a clearly stale window behind `origin/main` (or the card required branching from main and the branch point is wrong), stop and report the lag. Prevents starting work on a stale checkout.

### S2: Skills version match

Installed `rfhub-skills` pin matches the MCP header, and the hub is not warning about drift.

**How:** Read the pin from `apm.yml` / `X-Rfhub-Skills-Version`. On MCP `initialize` / `tools/list`, `_meta.rfhub/skillsVersionWarning` must be absent. If it is present, bump is a separate, approved change — do not ignore the warning and do not start the card on a stale pin.

### S3: Authority to start implementation

Plan work may begin; implementation may not.

**How:** Implementation proceeds only with an explicit approval phrase or an Approved Plan field, and an Implement pick. Jouni suggesting a direction, asking a question, or saying "continue after timeout" is not approval. A proposal is not permission.

### S4: Production is not the SUT

Control-plane use of `https://rfhub.kerpo.org` (batch-config, run upload, MCP) is allowed. Testing against production is not.

**How:** Before any acceptance run, print `HUB_BASE` (and the orchestrator's registered environment, branch, and SUT URL). Fail if `HUB_BASE` is `https://rfhub.kerpo.org`, `https://studiokanslia.fi`, or a production-like `*-git-main-*.vercel.app` alias. Fail if `ENVIRONMENT`/`branch` is a main/preview pair pointing at production.

## Before each WIP gate (development loop)

### W1: Commit first, then run WIP batch

The report is worthless if it is not bound to a clean HEAD.

**Steps:**
1. Relevant tests marked with the WIP Redis tag.
2. `git add` + commit of the change under test.
3. `git status --porcelain` is empty.
4. `rfhub batch "<Project>" wip ./suites` (after `sut up`).
5. Report `gitSha` equals `git rev-parse HEAD`.

If 3 or 5 fails, the run does not count; do not proceed as if the gate were green.

## Before Review (hand-off to Jouni)

Do these in order. Do not ask Jouni to review until they all pass.

### R1: Orchestrator is up for this branch

Orchestrator is up and serving **this** branch + environment, and the SUT URL is still not production (S4).

**How:** A command that can fail: orchestrator heartbeat / `rfhub_projects` (or the live orch UI) shows online for `project` + this branch + the intended environment (usually `dev`). SUT URL printed and checked against the S4 deny list. If orch is down or the identity is wrong: no push, `needs-jouni`, stop.

### R2: Push and open PR only after R1 passes

**How:** Push happens after R1 passes. PR title carries the board key.

### R3: PR gate is green; skipped/soft-skipped = failed

PR gate is green, and a skipped or soft-skipped run is a failure. Soft-skip is an emergency-release mechanism only, and needs a separate, explicit Jouni permission on that card.

**How:** Read the PR acceptance report / check run. Fail if status is skipped, soft-skipped, or red. Fail if `verdict` is missing and the check was skipped because orch was offline. Do not start the image build. Stop + `needs-jouni`.

### R4: Images finished successfully

Images for this PR SHA have finished successfully. Waiting 30–60 min is part of the card (or a follow-up run if the runner times out). A failed build is a fix in this card or `needs-jouni`.

**How:** CI image workflow on the same SHA is success (not pending, not failed, not skipped). Quote the tag/digest.

### R5: Merge/retag is not Done or released

Do not claim the work is Done or released. Merge, a green PR gate, or a retag is not production.

**How:** Hand-off comment lists: WIP report SHA, orch check, PR URL, PR-gate report (not skipped), image tag. It does not move the card and does not say "released" or "Done."

**Rule:** Only Jouni moves the board card to Done, and only after the rf-hub path: release gate green + `vX.Y.Z` retag landed (then Argo Healthy). This is already specified in kerpo-skills `kerpo-board-done-and-cleanup`; keep it there as the source of truth.

## Cleanup (settle or merge closeout)

Already specified in kerpo-skills v1.11.0 `kerpo-board-done-and-cleanup`: compose down with volumes, prove containers/volumes/networks gone, `git worktree remove` + prune, prove the path is gone. That instruction is the source of truth for cleanup order and proofs.
