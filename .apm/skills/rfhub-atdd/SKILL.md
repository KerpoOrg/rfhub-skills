---
name: rfhub-atdd
description: >-
  Use ONLY for acceptance-test-first (ATDD) development on Robot Framework Hub,
  when the acceptance suite is NOT written yet and must be formulated first to
  run RED on the hub before any implementation — "atdd", "acceptance test
  first", "write the failing acceptance test first", "red then implement",
  "acceptance test driven development", "implement issue N test first",
  "implement issue N, and deliver pr", "roll it out to acceptance
  environment". Composes the outer double loop
  around TDD: acceptance cases RED first, SUT implemented with TDD as the
  inner loop, the same hub handle rerun until the acceptance cases pass with
  commit-bound evidence; the delivery wording sets the horizon and is never
  exceeded. Not for work on suites whose cases already exist and fail,
  queueing or investigation-only asks, shared-fixture lock domains, or TDD
  without an acceptance-first gate.
license: MIT
compatibility: Designed for Claude Code and Cursor
metadata:
  author: kerpo
  version: "1.3"
---
# rfhub-atdd

Double-loop, test-first development where the **outer loop is a hub acceptance suite** and the **inner loop is TDD** (compose **kerpo-tdd** for it): write the acceptance cases first, confirm they run **red for the right reason**, only then implement, iterating the same hub handle until green, and confirm with acceptance evidence. Like rfhub-fixloop this skill owns **loop control**; it composes rfhub-write-*, rfhub-queue, rfhub-investigate and kerpo-tdd for the steps.

> **Access requirement:** hub access like **rfhub-queue** (MCP OAuth), a suite worktree you may change, and the SUT repo writable. Non-functional without all three.

## Vocabulary

- **Outer loop** — acceptance tests, business view, red→green over hours; each case is an executable specification of one business outcome.
- **Inner loop** — unit TDD (red→green→refactor, minutes); happens under a confirmed-red acceptance case.
- **Wishful thinking** — the case is written as if the feature already existed. Red must be *missing feature*, never broken harness.
- **Process gate** — one failing acceptance case at a time; the next case is formulated only after the current one is green or explicitly parked.
- **Delivery horizon** — how far the user's wording takes the loop (below).
- **Acceptance test vs unit test** — an acceptance case is an executable business outcome on the hub; a unit test is an inner-loop seam test. They are different layers and one never stands in for the other.
- **Evidence classes** (do not blur):
  - **Focused run** — a leaf/`suiteIds`/`testIds` queue or rerun used while developing. Development evidence only.
  - **Run record** — one batch `runId` / handle digest. Never call it an “acceptance report.”
  - **Manual / quality writeup** — agent-authored summary of green runs. Not a project acceptance report.
  - **Acceptance report** — hub artifact from `rfhub_acceptance_report_create` or auto-created by `rfhub_acceptance_run`.
  - **Acceptance gate / full acceptance** — `rfhub_acceptance_run` for the project's required definition slug (e.g. `acceptance`, `pr`, or a wave-backed gate like `wave:ui` when that *is* the definition), polled to `merged` with `report.verdict`. This is the only proof for acceptance horizons and for claiming “acceptance green.”

## Delivery horizon — the wording decides

Read the **delivery wording** in the user's ask; it defines where the loop stops. Never go past it.

| User wording | Horizon |
|---|---|
| "implement issue #N" / "make the acceptance test pass" | Formulate → RED → inner TDD → handle green. Report and stop. |
| "…and deliver pr" | Above, then: commit(s) referencing the issue, push, open PR. Do not merge unless told. |
| "…and roll it out to acceptance environment" | Above, then: queue the project **wave/environment for accpt** with the final `gitSha` and show acceptance evidence (gate green). |

**Production is never the SUT.** Control-plane use of `https://rfhub.kerpo.org` is allowed; automated testing against production is not. Production deployment requires Jouni's explicit written permission on a posted Test Plan — a suggestion, question, or "continue" is not permission.

If the wording is ambiguous ("ship it"), stop at the last completed tier and ask. Each tier boundary is a natural checkpoint for the user to say "go on".

## The loop

### Phase 0 — Preflight (environment must be runnable before any edit)

**Checkout freshness first:** Verify this worktree is not stale relative to `origin/main` (see start-of-card check S1 in `rfhub-delivery-prechecks`).

1. Confirm hub access (**rfhub-connect** first if MCP is down).
2. Confirm control-plane login (`rfhub auth login` / MCP) and that the **product SUT** for this checkout is up — Phase 3 WIP RED uses offline `rfhub batch`, which does not start a SUT or require orch. **Production is not the SUT** — verify `HUB_BASE` is not `https://rfhub.kerpo.org`, `https://studiokanslia.fi`, or a production-like `*-git-main-*.vercel.app` alias before any acceptance run.
3. If the SUT needs a local stack or other dev services to execute, start and verify them now.
4. If any of the above cannot be satisfied, **stop before touching repository files**: report what's missing (no hub access, no credentials, SUT down) and ask the user, or fix the environment first. Formulating specs or editing sources against an environment that cannot run them only defers the failure to Phase 3.

**Phase 0 sets the environment up — it does not stop for it.** An ATDD agent runs the environment bring-up itself from this checkout; asking the human is only for true blockers (no hub access, no credentials, Docker unavailable).

- **WIP RED does not need an orchestrator.** Prefer offline `rfhub batch … wip` after SUT up. Bring orch online only when the horizon needs `pr`/`release` (`rfhub_acceptance_run`) or Play-from-hub.
- **When orch is required later** and missing/wrong-branch: discover the project's documented orch/SUT bring-up, run it from **this** checkout, and verify queue for `project`+`branch`+`environment` before Phase 5 orch gates.
- **Greenfield suite repos need bootstrap before formulate.** Create/register **project** → **environment** → **waves** / acceptance (incl. a WIP wave whose `includeTags` match Redis marks, e.g. `wave:wip`) → ensure CLI can `rfhub batch` against the SUT. Orch/catalog come later for `pr`/`release`. Follow **rfhub-write-acceptance** REST paths for settings CRUD.

  > If settings CRUD genuinely cannot be performed (no REST key, no docs), *that* is a true blocker: stop and ask the user.
- After setup, assert the environment identity matches this checkout (orch registered for `project`+`branch` of *this* worktree) before formulating — a "red" confirmed against a mismatched environment is a broken harness, not RED (Phase 3).

### Phase 1 — Distill (three amigos)

1. With the user, capture acceptance criteria as **concrete examples**, one business outcome per case. Follow repo AGENTS.md Gherkin rules (human-readable, no branching in the case body).
2. Decide the **leaf layout** up front: leaves must be independent (suite variables do not cross leaves), dry-run safe, with stable `project_id` / `suite_id` / `test_id`.
3. **The issue's test strategy does not override the outer loop.** If the issue (or a linked plan) defers hub coverage to a child issue, or prescribes unit tests as "the test strategy" for this work, that is a scoping decision only the user can make. Formulate the hub acceptance cases anyway and confirm red first; if hub coverage is genuinely impossible for this work (no hub access, feature not exercisable on the hub), stop and ask the user or park explicitly with a one-line report before any SUT code. Never substitute unit tests for the outer loop.

### Phase 2 — Formulate (write the spec, expect red)

1. Write the leaf with **rfhub-write-suite** + **rfhub-write-testcase** (wishful thinking). FAIL messages carry OUT_DIR-relative attachment paths from the start.
2. Do **not** implement any SUT code yet.

### Phase 3 — RED on the hub

1. Mark the formulated leaf with Redis (`rfhub_tag_set`, `kind: suite`, tag matching the WIP wave include label — often `wave:wip`). **Commit first** (`git add` + commit, `git status --porcelain` empty), then run **only that WIP scope** offline against the local SUT: `rfhub batch "<Project>" wip ./suites` after SUT up. Bare `wip` ≡ `acceptance:wip`. Record `gitSha` equals `git rev-parse HEAD`. **Do not** stand up orch / `rfhub_queue` just for WIP RED.
2. Verify red **for the right reason** with **rfhub-investigate** (`rfhub_run_log`, excerpts first). Catalog/harness errors are not red — fix the harness first; still no SUT code.
3. This gate is mandatory: **no implementation before red is confirmed.** An implementation before a failing acceptance test is not ATDD.

### Phase 4 — Inner loop to green

1. Pick the first red acceptance case. Implement test-first with **kerpo-tdd**: unit red→green→refactor inside the SUT, minutes-level cadence.
2. After each inner-loop increment, **commit first** (`git add` + commit, `git status --porcelain` empty), then **re-run offline batch** for the WIP acceptance (`rfhub batch … wip`) or, if already on an orch handle, `rfhub_rerun` into that handle — never invent a new orch queue per iteration for WIP dogfood. Record that `gitSha` equals `git rev-parse HEAD`.
3. If red persists, use the **rfhub-fixloop** discipline: one fix class per iteration, budget per `test_id`, honest park rather than rerun-to-see-if-it-goes-away.
4. Green case → next red case (process gate). Park with Redis WIP mark + a one-line report rather than drifting the spec.

### Phase 5 — Confirm and hand-off

1. All formulated cases green on the same `gitSha`; `rfhub_batch` `pending` empty. Record that **exact final `gitSha`** (`git rev-parse HEAD`) and keep it in every later claim.
2. Remove the `wip` mark. Pass `gitSha` on everything — evidence is commit-bound.
3. **Track the required gate scope** for this horizon (definition slug and environment from AGENTS.md / project docs / user wording — e.g. `pr` vs default `acceptance`, or the wave the project names as the gate). Quote slug + environment + `gitSha` whenever you claim the gate.
4. **If the horizon is acceptance** (or the user asked for an “acceptance-tested” delivery past formulated-case green): run **rfhub-queue**'s “Running acceptance” flow for that **required definition** on the final `gitSha`. Require `report.verdict: passed` from that gate. Do **not** treat focused leaf/case greens, a single run record, a hand-picked wave/`suiteIds` batch, or a manually written quality summary as the gate. A multi-run `rfhub_acceptance_report_create` from focused development runs is also not a substitute when the project has a named acceptance definition — use `rfhub_acceptance_run`.
5. **If the gate is red, unreachable, or blocked** (failed verdict, missing orchestrator, `URLError` / network unreachable, empty WIP scope, no definition, **skipped/soft-skipped run**): **stop and escalate**. Classify per **rfhub-investigate**. Do not invent alternate evidence, do not reopen focused runs as "close enough," and do not proceed to merge. **A skipped or soft-skipped PR gate = failed.** Soft-skip is an emergency-release mechanism only and needs Jouni's separate, explicit permission on that card.
6. **Before push:** confirm orchestrator is online for `project` + this branch + environment (orchestrator heartbeat / `rfhub_projects` / live orch UI). SUT URL printed and checked — production is not the SUT. If orch is down or identity is wrong: no push, `needs-jouni`, stop.
7. **Merge is blocked** unless the final `gitSha` has green evidence for the required gate (not skipped, not soft-skipped), **or** Jouni explicitly approves a gate override with a specific approval phrase on a posted Test Plan. "Continue," a suggestion, or a question is not approval. Do not merge or roll out on focused-run confidence alone.
8. **If the horizon is PR** (without acceptance wording): after formulated-case green confirmation and orch check (step 6), deliver the PR (issue-linked, checklist/implementation-notes conventions apply). Do not merge unless told. If the user asked for an "acceptance-tested PR," treat the project's PR acceptance definition as the required gate (step 4) before claiming the PR is acceptance-tested.
9. End in an explicit state: green (gate or formulated-case evidence named correctly), PR opened, environment rolled out, `wip`-marked, or escalated. Never silent. **Never claim Done or released** — only Jouni moves cards to Done after release gate green + `vX.Y.Z` retag.

## Running fast — only the code path

The hub makes a slow ATDD loop fast; keep the executed set minimal:

- **Iteration reruns** — `rfhub_rerun` with just the touched leaves' `suiteIds`, or `testIds` for a single case. Do not rerun the whole wave while developing.
- **Single case** — `testIds` include of only the case in the code path; this is exactly what `parallelism: testcase` is for.
- **Parallel suites** — independent leaves can run as `parallelism: suite`; concurrent cases inside one leaf share the executor, so keep leaves small.
- **Full catalog only at tier boundaries** — the acceptance confirmation (or an `all: true` / wave queue for the gate) runs the wide selection once, at the final `gitSha`, not per iteration.
- Fast inner loop first: cheap unit TDD locally, then a hub rerun only when an increment could change acceptance behavior.

## Invariants

- **One handle per acceptance case.** Reruns overlay; new queues are new evidence. Pass `gitSha` on any new queue.
- **Spec before code.** Red confirmation gates all implementation.
- **Unit tests are never the outer loop.** An issue's test strategy that defers or prescribes a different test layer does not change the gate: acceptance cases are always formulated and confirmed red on the hub first. If hub coverage is deferred or impossible, ask the user or park explicitly — never swap unit TDD in as the outer loop.
- **Focused runs are never full acceptance.** A green leaf/`testIds` regression does not satisfy an acceptance horizon or an “acceptance-tested” claim. Only the required `rfhub_acceptance_run` (or an explicit user override) does.
- **Name evidence correctly.** A run record is not an acceptance report. A manual/quality writeup is not a project acceptance report. Do not narrate either as gate green.
- **Infra and gate failures block delivery.** Orchestrator / network / harness / missing-definition failures stay blockers — escalate; never switch to an alternate evidence strategy.
- **Final `gitSha` + gate scope are mandatory** on every acceptance/merge/production claim. If either is missing, you do not have proof.
- **One failing acceptance case at a time** — formulate the next only after green or an explicit park.
- **Spec changes are decisions, not drift absorption.** Green must come from implementation. If reality contradicts the case, flag the drift to the user and update the case as an explicit step (keep `test_id` stable).
- Every iteration gets a one-line report: case → what changed (file + why) → rerun outcome.

## Gotchas

- "Rollout" tiers depend on project environments (`dev` / `accpt` / `prod` slugs differ); confirm the environment slug before queueing, and confirm the *acceptance* wave is what accpt actually runs.
- A green on rerun can be a flake, not a fix — check `rfhub_metrics_test` before celebrating.
- Suite variables do not cross hub leaves (separate Robot processes). Value hand-off steps must live in the same leaf as their readers.
- Robot resolves `%{…}` as an **environment variable**, so a raw HTTP-status probe like `curl -w %{http_code}` fails with `Environment variable '%{http_code}' not found` — that looks like a missing feature but is a broken harness. In acceptance cases escape or avoid it: percent-escape (`%%{http_code}` in shell-processed strings), build the flag with `Catenate`, or prefer RequestsLibrary keywords (see **rfhub-write-suite**). Confirm the failure is a real missing-feature 404/missing-element, not this clash, before counting red.
- Never edit `OUT_DIR/rfhub.args` (runner-generated) to make red go away.
- Do not `rfhub_rerun` while that part is still executing; mid-run edits never reach running executors.
- **WIP dogfood is offline batch** (`rfhub batch … wip`). Redis `rfhub_tag_set` marks (label = wave includeTags, often `wave:wip`) select which leaves batch-config expands — do not commit suite tags for WIP.
- The acceptance suite is also the deliverable: keep Gherkin case steps performable manually, keywords technical.
- A deferral note in the issue body ("hub TXN coverage added to suite X in child issue") is not permission to skip the hub — follow the Phase 1 rule and surface the conflict to the user instead of silently swapping the test layer.
- Confirming the **SUT** (and control-plane login) before Phase 3 is not optional — a "red" against a down SUT is a broken harness, not RED. Orch is **not** required for WIP.
- When rolling out to **`pr` / `release`**, use orch (`rfhub_acceptance_run`) by default — discover the right definition per **rfhub-queue**. Offline batch for those gates only if chicken/egg or the human asks. Local WIP remains offline batch.
- A focused passed run plus a failed full gate (e.g. `wave:ui` / named definition with `URLError: Network is unreachable`) means the gate failed — stop. Do not rebrand the focused run or a handmade report as acceptance evidence and continue toward merge/production.
- Saying “acceptance report” for a single `runId` or an agent-written summary is a false claim; only hub acceptance-report / gate artifacts count.
