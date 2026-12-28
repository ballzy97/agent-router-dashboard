# HANDOFF — Castle Game CI Efficiency Metrics for Agent Dashboard
**Date:** 2026-12-29  
**Target:** `ballzy97/agent-router-dashboard`  
**Delivery branch:** `research` (handoff only; no dashboard code or Castle workflow changes)  
**Source repo:** `ballzy97/castle-game`  
**Priority:** P1 — after existing milestone and actual-run displays  
**Status:** Proposed, not implemented

## Goal
Add three *observed* efficiency measurements to the dashboard, without confusing them with the existing milestone percentage or minimum validation gates:
1. **Workflow runs per integrated commit**
2. **Cancelled-run percentage**
3. **Runner minutes per successful integration**

Display metrics for a selected time window and branch (default `main`) and optionally a repository-wide comparison. Show numerator, denominator, time window, last refreshed timestamp, and data completeness.

## Baseline evidence (2026-12-29 read)
GitHub Actions `GET /repos/ballzy97/castle-game/actions/runs?per_page=100&page=1,2` returned **163 total runs** across branches. For `main`: **83 total**, **82 completed**, **34 successful**, **10 failed**, **38 cancelled**, **1 in progress**. The `main` cancellation rate by all observed runs is `38/83 = 45.78%`; by terminal runs it is `38/82 = 46.34%`. Use **terminal-run denominator** in the dashboard; explicitly label it. Existing `main` Godot workflow uses `concurrency.group: godot-validation-${{ github.ref }}` and `cancel-in-progress: true`. This explains likely cancellation behavior but does not prove each individual cancellation cause. These are historical snapshots, not live data.

Main runs grouped by workflow:
- Godot 4.8 validation: 75 runs (33 success, 4 failure, 38 cancelled)
- visual-snapshot.yml: 3 failures
- endurance.yml: 3 failures
- Godot single-frame visual snapshot: 1 success
- Castle extended gameplay endurance: 1 success

The 83 runs represent 75 unique main `head_sha` values; five SHAs have multiple workflow runs. **Do not interpret unique SHA count as integrated-commit count without merge provenance and a defined cohort.**

## Definitions and algorithms
### M1 — Runs per integrated commit
**Purpose:** detect excessive CI triggers for each meaningful integration into `main`.
- Numerator: count of GitHub Actions workflow runs on `main` whose `head_sha` belongs to a commit in the selected integrated cohort. Include cancelled and failed runs, and distinguish rerun attempts.
- Denominator: number of distinct commits that entered `main` during the window **and meet the explicit integration definition** (prefer merged PR merge/squash commits, with a separate category for authorized direct pushes). Do not use every commit or every unique run SHA as a proxy for a merged PR.
- Recommended complementary metric: `workflow_runs_per_main_commit` when merge provenance is incomplete; label as such, not “per integration.”
- Use PR merge metadata plus commit/compare APIs to derive the cohort. Deduplicate run IDs; optionally count `run_attempt` separately to show reruns.
- Formula: `count(qualifying workflow_run_ids) / count(integrated commits)`.
- Zero denominator => N/A, never 0. Link supporting runs and integration PRs.
- For runs triggered on an intermediate main SHA that later gets superseded, define whether it belongs to the current integration window; use event timestamp and exact SHA.

### M2 — Cancelled-run percentage
- Denominator: terminal runs with `status=completed` in selected scope/window.
- Numerator: terminal runs with `conclusion=cancelled`.
- Formula: `100 * cancelled / completed`.
- Exclude queued/in-progress from denominator; show them separately.
- Baseline main: **46.3%** (38/82 terminal runs). Entire repo cancellation rate requires aggregating all branch terminal runs and should not be inferred from main.
- Distinguish `cancelled` from `skipped`, `timed_out`, `action_required`, and `neutral`; do not treat cancellations as validation passes.
- A lower cancellation rate is not always better: deliberate supersession can save runner minutes; compare alongside throughput and verified CI.

### M3 — Runner minutes per successful integration
- Numerator: sum billed or measured execution minutes across **all qualifying workflow jobs** attributable to the selected integration cohort, including failed/cancelled/retried work. Prefer GitHub billing data if accessible and supported; otherwise compute **job wall-clock minutes** from `started_at` and `completed_at`, with an explicit label `measured job-minutes (not billed minutes)`.
- Denominator: count of **verified successful integrations** into `main` in the window: matching integrated SHA, required CI green, and register/owner gate satisfied. Do not use number of successful workflow runs as proxy.
- Formula: `sum(job execution minutes) / count(verified successful integrations)`.
- Handle jobs running in parallel by summing each job duration; workflow elapsed time is a different measure. Exclude queued wait. Treat missing job times as incomplete, not zero.
- Include `run_attempt` and all jobs from all attempts when APIs support it. Avoid double counting the same job ID.
- Zero denominator => N/A.
- **No reliable numerical baseline available yet**: requires paginated jobs, run attempts, and integrated-commit provenance.

## Suggested public schema
```json
{
  "schema_version": 1,
  "project": "Castle Game",
  "generated_at": "ISO-8601",
  "source": "GitHub Actions + merged PRs + workflow register",
  "scope": {"branch": "main", "window_start": "ISO-8601", "window_end": "ISO-8601"},
  "completeness": {"runs_paginated": true, "jobs_paginated": false, "merge_provenance_verified": false},
  "metrics": {
    "runs_per_integrated_commit": {"value": null, "runs": null, "integrations": null, "state": "unavailable"},
    "cancelled_run_pct": {"value": 46.34, "cancelled": 38, "completed": 82, "state": "historical"},
    "job_minutes_per_successful_integration": {"value": null, "job_minutes": null, "successful_integrations": null, "state": "unavailable", "measurement": "job-wall-clock"}
  }
}
```
Publish to a **new** `data/ci-efficiency.json` feed; do not overwrite `operations.json` or `status.json` without coordinated migration. Public projection must not leak private repo issue content, credentials, agent instructions, or raw logs.

## Dashboard UI acceptance
- Add “CI efficiency” after actual runs-by-branch and before agent operations.
- Show three compact metrics with denominators, window, data freshness, and hover/expand definitions.
- Branch selector must affect **all** three metrics consistently; if integration metrics are meaningful only for `main`, disable/label them as N/A on feature branches.
- Allow 7-day, 30-day and all-available-history windows; require pagination and state retention limits.
- Show “N/A — insufficient verified data” instead of fabricated numbers.
- Historical baseline example: `main` cancellation rate `46.3% (38 of 82 completed runs)`; other two metrics initially N/A.
- Link to authoritative Actions history, never imply the dashboard itself performed CI.
- Mobile layout must remain readable; public page stays read-only.

## Collection pipeline
1. Read the current canonical Castle Game issue #10 and actual branch policies before computing milestone associations.
2. Fetch all workflow runs with GitHub API pagination; record run ID, attempt, workflow ID, head SHA, head branch, event, status, conclusion, created/updated timestamps.
3. Fetch merged PR metadata and compare commits for integration cohort; classify direct pushes separately.
4. Fetch jobs for each run/attempt with pagination, record job ID and execution timestamps; derive measured minutes only where complete.
5. Reconcile SHA-to-integration associations, verify main CI and register gate; flag unknown attribution.
6. Compute aggregate metrics deterministically, publish sanitized JSON with generation timestamp and source SHA/window.
7. Show stale/partial data explicitly. Keep previous verified report if a refresh fails, but mark stale; do not silently replace missing fields with zero.
8. Refresh after completed main CI or on a bounded schedule; avoid self-trigger loops caused by dashboard status commits.

## Tests / release gates
- T1 83 main runs / 82 completed / 38 cancelled => 46.34%.
- T2 Active runs excluded from cancellation denominator.
- T3 Same SHA with three distinct workflows counts as three runs, one SHA; not automatically one integration.
- T4 Rerun attempt counted only according to declared attempt policy; no duplicate job IDs.
- T5 Merge/squash/rebase/direct-push cases classified correctly.
- T6 No verified integration => M1/M3 N/A.
- T7 Parallel job minutes sum correctly, never mislabelled as billed minutes.
- T8 Partial pagination or missing job timestamps => partial/unavailable state.
- T9 Public JSON does not contain private paths, tokens, issue bodies or raw logs.
- T10 No change to existing milestone progress, branch history or Castle CI execution.
- T11 Stale feed clearly marked and retained safely.
- T12 Small-screen dashboard remains legible.

## Handoff boundaries
**Implementer:** dashboard / infrastructure agent; reuse existing publisher where possible.  
**Permitted initial work:** read-only API inventory, prototype collector, test fixtures, isolated dashboard changes after review.  
**Do not:** modify Castle Game `master`, change Castle workflow concurrency, start agents, alter EMPIRES LiveDev/Main, or publish unverified efficiency numbers.  
**Completion evidence:** source code, fixture test results, rendered dashboard screenshot, feed validation, exact commit SHA, and reviewer acknowledgement.

## Decision needed before implementation
Confirm whether “integrated commit” should mean only **merged PR integrations** or **all authorized main commits**. Default proposed: merged PRs as primary, direct pushes reported separately. This choice changes M1/M3 denominators substantially.
