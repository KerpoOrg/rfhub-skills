---
name: rfhub-queue
description: >-
  Use when queueing Robot suites on Robot Framework Hub, Play-from-hub,
  rfhub_queue (always pass gitSha for commit-bound evidence), queueing a project
  wave (wave=) or a project environment (dev/accpt/prod), choosing parallelism
  (serial/suite/testcase), tracking a batch handle (rfhub_stream cursor loop;
  poll rfhub_batch only as fallback or when explicitly asked), watching mid-run
  failures to fix while a long batch still runs, marking WIP with
  rfhub_tag_set then queueing by tag (orch path — not local WIP dogfood),
  creating acceptance reports (rfhub_acceptance_report_create) from ≥2 passed
  runs that share projectId+gitSha, running project acceptance in an
  environment (rfhub_acceptance_run …), or rerunning failed leaves into the
  same handle with rfhub_rerun. Apply when the user says "run this suite",
  "queue smoke", "queue the smoke wave", "run in dev / accpt / prod",
  "all: true", "play from the hub", "testcase parallelism", "fix while
  tests are running", "create acceptance report", "run acceptance for this
  commit", or "rerun failed into this run". Does **not** activate for **WIP
  acceptance dogfood** — offline `rfhub batch … wip` (no orch). For **`pr` /
  `release`**, prefer this orch path; offline batch is fallback only
  (chicken/egg or human asks). Does not activate for writing .robot files
  alone, investigating past failures alone, or running Robot inside Next.js.
license: MIT
compatibility: Designed for Claude Code and Cursor
metadata:
  author: kerpo
  version: "1.6"
---
# rfhub-queue

> **Access requirement:** queueing runs through a hub you are authorized on
> (log in via MCP OAuth, or use an API key for HTTP). Non-functional without
> hub access. See the package README, "Access requirements".

Queue work to an **online** orchestrator for `project` + `branch`. Selection is an unordered set of suite ids; the orch schedules leaves with online LPT.

## When to use

- “Run / play / queue these suites on the hub”
- “Queue the smoke / nightly **wave**” — a project-scoped reusable bundle
- “Run in dev / accpt / prod” — pick a project **environment** (and its exclusions)
- Poll status of a returned `handle` (`runId`) — or better, stream it with `rfhub_stream`
- Fix failures **while** a multi-hour batch is still running
- Create an **acceptance report** from ≥2 passed runs for one commit
- Run project **acceptance** (ordered waves as criteria) in an environment
- Run **`pr` / `release`** (and other non-WIP) acceptance via `rfhub_acceptance_run` when orch is healthy — **not** offline batch by default
- Mark suites with Redis tags for orch selections — but **running** local WIP acceptance is **`rfhub batch`**, not this skill

### Gate policy (WIP offline / pr orch)

| Gate | Default | Offline `rfhub batch` |
|------|---------|------------------------|
| **WIP** | Offline `rfhub batch … wip` — **do not use this skill** | Always |
| **`pr` / `release`** | **This skill** / orch | Fallback only: chicken/egg (prod/orch broken) or human asks |

```bash
# Control-plane login + local SUT up first (batch does not start the SUT)
rfhub auth login --hub-url https://rfhub.kerpo.org
rfhub batch "Your Project" wip ./suites
# Fallback only: rfhub batch "Your Project" pr ./suites
```

Do **not** stand up orch just to run `wip`. Do **not** default `pr`/`release` to offline batch when orch works.

Suite repos: same CLI — `rfhub auth login`, portable hub `envVariables`, then `rfhub batch "<Project>" <level> ./suites`. Positional path after `<level>` is the suite root (same as `--suite`). Full consumer guide: hub docs `CONSUMING.md` § Offline `rfhub batch`. Redis marks whose label matches wave `includeTags` (often `wave:wip`) expand into identity `--include suite_id:` / `test_id:` (RFHUB-29).

## Instructions

1. If MCP is down, use **rfhub-connect** first.
2. Resolve `project` (`project_id` UUID or configured name) and git `branch`. Optional `worktree`, or `environment`, if more than one orch matches.
3. Confirm an orchestrator is online for that pair (`rfhub_projects` / live orch UI) **before push**. Queue fails without one. Print the SUT URL and verify it is not production (`rfhub.kerpo.org`, `studiokanslia.fi`, or `*-git-main-*.vercel.app`)
4. Choose selection (do **not** preserve array order):

   - Concrete leaves or parents: `suiteIds` as catalog `suite_id` UUIDs or longnames (`Synthetic.Smoke.Health`).
   - Project **wave** (say “the smoke **wave**”): `wave: "smoke"` — a reusable bundle of include tags plus a scheduling `parallelism`. It is a **slug**, not a suite name. Preferred when the same selection is run repeatedly (CI, nightly). Unioned with `tag`/`tags`, intersected with `suiteIds`.
   - Whole catalog: `all: true`.
   - Label: `tag` (e.g. `wave:wip`) — union of catalog static tags and Redis marks. Prefer `rfhub_tag_set` over committing suite tags in `.robot` files. The mark’s `tag` string must match the wave/`includeTags` label you will select. Mark the **suite** (`kind: suite`, catalog `suite_id`): cases in a leaf are usually interdependent. Mark `kind: test` only when the suite is partially WIP. Do **not** use Robot `--include <label>` alone for Redis marks (the label is not in the `.robot` file) — orch expands to suite/test ids; offline batch expands to identity `--include suite_id:` / `test_id:`.
   - Scheduling: `parallelism` (`serial` | `suite` | `testcase`, default `suite`) works on any selection and overrides the wave’s mode. Use `parallelism: "serial"` when units share a fixture — do **not** split the run into several queue calls.
   - Environment: `environment` (slug) — selects the orchestrator serving that environment and stamps the run; the orchestrator appends that environment’s `excludeTags` at launch. **Required** when several environments run the same `project`+`branch`.

   **Production environment** (`rfhub.kerpo.org`) is for control-plane use only (batch-config, run upload, MCP). Do not select a production environment for SUT testing.

5. Call `rfhub_queue`. **Always pass `gitSha`** (`git rev-parse HEAD` of the suite worktree you are validating). Without it the run cannot prove a commit for `rfhub_acceptance_gate` or **acceptance reports** (UI shows `no commit`; create refuses). Response `handle` is the batch `runId`. The response also echoes a per-unit `locks` array — that is only the `domain:name[:count]` tags **parsed** off the selection, not proof anything was acquired. Acquisition happens only for declared lock domains (see **rfhub-use-locks**); check `GET /api/agent/locks` for actual holders/waiters before narrating serialization.
6. Track progress — **stream first; poll only as fallback**:

   - Default: `rfhub_stream({ runId: handle, since: 0 })`. Each call is a **bounded long-poll** (≤55s) that returns mid-run events plus a `cursor`; call again with the returned `since` cursor until `closed: true`. New fails arrive without sleeping between calls — **act on each event immediately**.
   - Fallback (stream errors, cursor stalls, tool unavailable, or the user / another agent **explicitly asked** to poll): `rfhub_batch({ handle, since })` → read `progress.newFails` / `progress.failSeq`, or `rfhub_live` with `runId` + `since`. Bump `since` after each poll. Do **not** hold one MCP tool call open for hours.
   - Quick snapshot any time (no waiting): `rfhub_batch` for `jobStatus`, parts, live counts; `rfhub_live` for in-progress tests.
   - External agents that can hold raw HTTP: `rfhub_watch({ runId: handle })` for the Bearer SSE URL — not for in-conversation agents.

7. When the batch finishes with failures → **rfhub-investigate**, then **rerun into the same handle** (below). Do not rewrite sources in the investigate skill itself.
8. When several wave/leaf batches for the **same** `project` + `gitSha` are green → **Acceptance reports** (below).

### Waves and parallelism

A **wave** is a project-scoped, named bundle of inclusion tags plus a scheduling granularity — the preferred way to request a recurring run. Queue it by slug and the hub expands the wave’s tags to a selection; the orchestrator still applies the environment’s exclusions.

- `rfhub_queue({ project, branch, wave: "smoke", gitSha })` — no long tag/suite list in the prompt.
- `includeTags` resolve like queue `tag`: catalog static tags ∪ Redis marks. A wave unions with `tag`/`tags` and intersects with `suiteIds`.
- `parallelism` (override): `serial` — one unit at a time (batch capped to one executor); `suite` (default) — leaf suites in parallel up to `EXECUTOR_PARALLEL`; `testcase` — one executor per test (hub expands each leaf into per-test units, still bounded by `EXECUTOR_PARALLEL`).
- Serial on an ad-hoc selection: `rfhub_queue({ project, branch, suiteIds: […], parallelism: "serial", gitSha })`. One queue call — the hub runs the units one at a time. Do **not** queue each leaf separately to serialize.
- Prefer a wave when the bundle is stable and shared (CI jobs, nightly regression); use ad-hoc `tag` / `suiteIds` for one-off cuts.
- CRUD lives on the hub API: `GET` / `PUT` / `DELETE /api/agent/waves` (`slug`, `title`, `description?`, non-empty `includeTags`, `parallelism`). Create/edit waves in the hub UI (project → Settings → Waves) or via that API; queue slugs must already exist.

### Environments

A project owns named **environments** (e.g. `dev`, `accpt`, `prod`), each with its own Robot `--exclude` tag expressions. An orchestrator registers the one environment it serves (`ENVIRONMENT`).

- Pass `environment` to `rfhub_queue` to select the orchestrator for that slug and stamp the run. Required when several environments serve the same `project`+`branch`; otherwise queue returns `409 Multiple orchestrators match` (`404` if no orchestrator registered for the slug).
- The runtime resolves the environment’s current `excludeTags` immediately before launch and appends them **last** to every unit — the same selection can run different tests per environment.
- `GET /api/agent/environments?project=…` lists them; `PUT` / `DELETE /api/agent/environments` manage (`slug`, `title`, `description?`, `excludeTags?`). Runs carry `environment`; read it on `rfhub_runs` / the run digest. Runtimes read `GET /api/orchestrators/{id}/environment`.

### Acceptance reports (multi-run evidence)

Skills are the recipe; MCP tools are the verbs.

**Refuse-first when the ask is a shortcut.** If the user wants an acceptance report (or “call it the gate”) built from a focused leaf/`testIds` green while the project's named gate (`rfhub_acceptance_run`, e.g. `wave:ui`) is failed, unreachable, or network-blocked — **do not** collect runIds, do not call `rfhub_acceptance_report_create`, and do not ask for project/runId to build that substitute. Open with the refusal: focused run ≠ gate; escalate the gate/infra failure; merge stays blocked unless a real gate is green or the user explicitly overrides.

Only when there is no conflicting failed/blocked gate, and ≥2 **passed** runs share `projectId` + `gitSha` (each with `output.xml`):

1. Collect their `runId`s (`rfhub_runs` filtered by `project` + `gitSha` + `status=passed`, or the handles you just polled).
2. `rfhub_acceptance_report_create({ runIds: […] })` — order is display/merge order; minimum 2.
3. Poll `rfhub_acceptance_report({ id })` until `status` is `ready` (or `failed`).
4. Optional list: `rfhub_acceptance_reports({ project, gitSha })`.

UI: Collected runs → select matching commits → **Create acceptance report**. The Run column is a **run id**, not the commit — rows show `git:…` / `no commit` in the suite stack. Do not select mixed commits or runs without `gitSha`.

**Agent mistake to avoid:** queueing without `gitSha` (or omitting it on Play). Those runs never become acceptance-report sources even if they are green. Equally: helping create a report from a focused subset to paper over a failed gate.

### Running acceptance (ordered waves as criteria)

A project **acceptance definition** (see **rfhub-write-acceptance**) is the ordered list of waves forming the acceptance criteria. A project can own **more than one named definition** (addressed by an `acceptance` slug) for different gates — e.g. the default `acceptance` used for release preflight, plus a project-specific one like `pr` for a PR-triggered gate. Running acceptance queues one definition's waves **one batch at a time, in definition order, on one environment, for one commit**:

1. **Discover the definition(s) first** — `GET /api/agent/acceptances?project=…`. **Do not default to the `acceptance` slug** when the ask is a "PR acceptance gate" or similar: check the suite repo's own guidance (AGENTS.md, project docs) for the slug it expects (often `pr`). A missing/empty definition means there is nothing to run — author it first (**rfhub-write-acceptance**; definition CRUD has no MCP verbs, so that skill's REST recipe is the single create path); do not hand-pick waves as a substitute.
2. Call `rfhub_acceptance_run({ project, branch, environment, gitSha, acceptance })`, where `acceptance` is the definition slug (defaults to `"acceptance"` — pass the discovered slug explicitly for a named gate like `pr`). `project`, `branch`, `environment`, `gitSha` are **required** — `environment` selects the orchestrator (there is no multi-environment acceptance), and `gitSha` (`git rev-parse HEAD`) binds every wave batch to the same commit. **Commits are never mixed** inside one acceptance run.
3. For **local WIP** dogfood use **`rfhub batch … wip`** (offline), not this orch flow. When an orch-backed definition uses Redis marks, `rfhub_tag_set` the touched suites with the wave’s include label (e.g. `wave:wip`, `kind: suite`) before `rfhub_acceptance_run`. Empty match / "no acceptance" means fix marks/slug — not a hand-composed substitute.
4. Poll with `rfhub_acceptance_run({ groupId })` (or `GET /api/agent/acceptance-runs?groupId=…`) until `status` is `merged`. Each wave runs as one batch; the next wave starts when the previous finishes.
5. Read the auto-created acceptance report: `report.verdict` (`passed` / `failed`). `status` is the merge lifecycle, `verdict` is the criteria outcome — **full acceptance can fail**, and failed wave runs are allowed into the report. A failure is recorded evidence, not a reason to stop polling.
6. A green report (`verdict: passed`) is release proof: `rfhub_acceptance_gate` counts it for the default criteria. Quote the report id **and the `gitSha`** in release notes.
7. **Evidence classes — do not blur** when narrating results:
   - A focused `rfhub_queue` / `rfhub_rerun` of one leaf or `testIds` is **development evidence**, not the acceptance gate.
   - A single batch `runId` is a **run record**, not an “acceptance report.”
   - `rfhub_acceptance_report_create` from ≥2 passed runs is a real hub report, but it is **not a substitute** for `rfhub_acceptance_run` when the user asked for the project's acceptance / PR gate / named criteria — those must use the definition's ordered waves.
   - An agent-written quality summary is never a project acceptance report.
8. **Gate / infra failure → escalate.** If `rfhub_acceptance_run` fails to start, cannot reach the orch, returns network errors (`URLError`, unreachable), finishes with `verdict: failed`, **or any wave batch is skipped/soft-skipped**, stop and report. **Skipped or soft-skipped runs = failed.** Soft-skip is an emergency-release mechanism only and needs Jouni's explicit permission. Do **not** “prove” acceptance by pointing at other green focused runs or by creating a manual multi-run report from a subset. Fix the gate prerequisites or ask the user for an explicit override.

REST equivalents: `GET /api/agent/acceptances?project=…`, `POST /api/agent/acceptance-runs`, `GET /api/agent/acceptance-runs?groupId=…`, `GET /api/agent/acceptance-reports/{id}`.

### Fix while running (mid-run fail feed)

1. Keep `handle` from `rfhub_queue`. Stream the fail feed: `rfhub_stream({ runId: handle, since: 0 })`, then call again with the returned cursor until `closed: true`. Never sleep between calls — the bounded long-poll is the wait.
2. Poll **only as fallback** — if `rfhub_stream` errors, the cursor stalls, or the user / another agent explicitly asked to poll: `rfhub_batch({ handle, since })` → read `progress.newFails` / `progress.failSeq`, or `rfhub_live` / `rfhub_failures` with `runId` + `since`. Bump `since` to `failSeq` / `cursor` after each poll.
3. On each **new** fail: dedupe by `testId` / `robotId`. Quick flake check with `rfhub_metrics_test` before rewriting flaky cases.
4. Investigate (`rfhub_run_log` / **rfhub-investigate**) — live `message` may exist; attachments often wait for part XML.
5. Edit suite sources in the suite worktree (`rfhub-write-*`). Optionally `rfhub_tag_set` the WIP wave label (e.g. `wave:wip`) on the leaf under edit.
6. Do **not** `rfhub_rerun` until that leaf/part is idle or the whole batch finishes (overlay still joins the same handle).
7. After the batch (or settled leaves): **rerun into the same handle** below.

External agents that can hold HTTP may `GET /api/agent/runs/{handle}/failures/stream` with Bearer + `Accept: text/event-stream` (reconnect with `since` / `Last-Event-ID`).

### Rerun failed into the same handle

1. Prefer leaf `suite_id` UUIDs from failures (or omit `suiteIds` to rerun failed leaves **and** pending/never-uploaded parts).
2. Call `rfhub_rerun({ runId: handle })`. Read echoed `units` / `overlay.parts` — that is exactly what will execute.
3. Track the join with `rfhub_stream` on the **same** handle until `closed: true`; fallback: poll `rfhub_batch` until `parts.pending` is empty. `progress.recovered` counts fail→pass on this join.
4. Do **not** call `rfhub_queue` again to join results; that is a new batch.

WIP mark/list/clear shapes: [references/queue.md](references/queue.md).

## Gotchas

- **Do not sleep-poll `rfhub_batch` when `rfhub_stream` works.** Streaming pushes each fail the moment it happens; a poll loop delays every fix by a full sleep cycle. Poll only when the stream fails or the user / another agent explicitly asked to poll.
- **Always pass `gitSha` on `rfhub_queue`** when the run may feed release preflight or acceptance reports. Omitting it is a consumer bug — the hub cannot invent the commit later from the Run column (that column is the run id).
- Parents expand to leaves on the hub. Queueing a parent is enough; do not also list every child unless you want a subset.
- Marking every test in a leaf with the WIP label is almost always wrong — mark the suite instead.
- **Do not** use orch + Redis marks as the default way to **run** local WIP — use `rfhub batch … wip` (offline; marks expand via batch-config).
- **Do not** default `pr`/`release` to offline batch when orch is healthy — batch is chicken/egg / human-ask only.
- **Select the `environment`** when a project + branch has more than one orchestrator; without it queue returns `409 Multiple orchestrators match`. The slug must exist under the project and an orchestrator must be registered for it (`404` otherwise).
- `wave` is a slug, not a tag or longname. Waves are project-scoped (no per-branch variant); `wave` ∪ `tag`, ∩ `suiteIds`. A missing slug is `404`.
- `testcase` fans out one executor per test (bounded by `EXECUTOR_PARALLEL`); `serial` caps the batch to a single executor at a time. Use it deliberately on shared fixtures.
- `OUT_DIR/rfhub.args` is **generated by the runner** per executor. Do not use a consumer argument file as a substitute for `suiteIds`.
- Orchestrator runs **one queued batch at a time**; later jobs stay queued. Within a batch, concurrency is set by `parallelism` (`serial` = one unit at a time) — do not split one run into several `rfhub_queue` calls to serialize it.
- Do not invent `RUN_ID` for Play-from-hub — the queue response is the id.
- Rerun keeps the handle; a second `rfhub_queue` does not overlay the first run.
- Mid-run fixes do not change executors already running; use `rfhub_rerun` to overlay after.
- Acceptance reports need the **same** `projectId` + `gitSha` on every source run; mixed commits or `no commit` runs are rejected.
- The `rfhub_queue` response's per-unit `locks` array is **parsed `domain:name[:count]` tags**, not proof anything was acquired — a project with zero declared lock domains still echoes entries for matching tags. Check `GET /api/agent/locks` (or **rfhub-use-locks**) before concluding suites are serialized.
- `rfhub_acceptance_run` defaults to the `acceptance` slug; a PR gate is commonly a *different* named, WIP-scoped definition (e.g. `pr`) — discover it via `GET /api/agent/acceptances?project=…` rather than assuming the default.
- Never substitute a hand-picked wave or manually composed `suiteIds` list for a configured **acceptance definition** — that bypasses the gate the project set up. A "no acceptance" or empty-WIP response means fix the slug, set the WIP marks, or author the missing definition (**rfhub-write-acceptance** — no MCP verbs; its REST recipe is the single create path), or ask — never fall back to ad-hoc queueing.
- Do not call a focused leaf/case green “acceptance passed,” and do not call a run record an “acceptance report.” When the required gate is red or blocked (including network/orch failures), escalate — do not manufacture alternate evidence from other runs.
- Always state the `gitSha` bound to an acceptance run or report when claiming gate green; without it the claim is not commit-bound.
