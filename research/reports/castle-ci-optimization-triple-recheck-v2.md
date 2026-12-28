# Castle Game CI Optimization — Triple Recheck v2
**Date:** 2026-12-29  
**Status:** research and implementation handoff only; no game workflows modified.  
**Source:** GitHub Actions REST run history (163 runs), current `main` workflow tree and YAML, dashboard CI efficiency handoff v1.

## Executive result
**83 main runs** were observed: 34 successful, 10 failed, 38 cancelled, 1 active. **82 terminal runs; 46.34% cancelled**. All 38 cancellations were `Godot 4.8 validation` runs. 75 Godot validation runs were created from 75 distinct main commit SHAs. Five SHAs triggered more than one workflow, producing 8 additional runs. All 83 main runs were push-triggered and observed within ~2 hours on 2026-12-28. The sampled history is a point-in-time snapshot, not a live feed.

## Recheck 1 — numerical integrity
- Re-fetched both API pages, `per_page=100`, with total_count=163.
- Main: 83 total; 82 completed; 34 success; 10 failure; 38 cancelled; 1 in progress.
- Main by workflow: Godot validation 75 (33 success, 4 failure, 38 cancelled); historical visual-snapshot 3 failures; historical endurance 3 failures; single-frame snapshot 1 success; extended endurance 1 success.
- 75 distinct main head SHAs. Five SHA groups had multiple workflow runs; extra run count 8.
- Two main runs have `run_attempt>1`; GitHub workflow-run objects count unique run IDs, not every rerun attempt. For total attempts, collect run attempts separately. **Do not call 83 the count of all attempts.**
- Cancellation rate `38/82=46.34%` using terminal runs, vs `38/83=45.78%` using all runs. Use terminal denominator consistently.

## Recheck 2 — mechanism and actual current workflows
Current `main` tree has exactly:
1. `.github/workflows/godot-validation.yml` — push on main and nine existing branches, plus workflow_dispatch; `concurrency.group: godot-validation-${{ github.ref }}`, `cancel-in-progress: true`. Each run installs Godot 4.8 by downloading/unzipping a binary, imports the project, smokes the scene, checks warnings and uploads logs. A second job publishes sanitized validation status on main.
2. `.github/workflows/publish-agent-operations.yml` — hourly schedule plus manual dispatch; reads register issue #10 and latest 12 main Godot runs, publishes sanitized operations feed.

The historical `visual-snapshot.yml` and `endurance.yml` are **not currently separate files in the inspected main tree**. Do not recommend merging files that are already absent. The high cancellation count is consistent with rapid successive pushes and the current cancellation setting; exact causation for each cancelled run is not established from aggregate data.

## Recheck 3 — optimization and metric design
**Highest confidence interventions**
1. **Batch and queue coherent commits before main**: continue branch CI on existing branches; only integrate a verified cohesive unit; do not push every tiny change to main. Maintain main CI on the exact integrated SHA and protect master. This reduces *triggered runs*, unlike cancellation alone.
2. **Keep latest-only cancellation for intermediate feature-branch pushes** where appropriate; for protected final main integration, ensure one non-superseded, completed CI result is obtained for the final SHA. Changing `cancel-in-progress` to false globally can increase wasted work; do not do it as a blanket fix.
3. **Reuse expensive setup**: download Godot once per job or use a pinned, trusted cache/container; cache with version/checksum and safe cache keys. This primarily reduces runtime, not the number of runs.
4. **Use path filters or workflow dispatch selectively**, only for provably irrelevant changes. Do not skip required checks on code changes; required check semantics and branch protections need explicit verification.
5. **Consolidate logically related checks into jobs** only if the tests still run, failures remain attributable, and main CI gates remain mandatory. Workflow-run count reduction is not equivalent to runner-minute reduction.
6. **Avoid self-triggering publisher loops**: dashboard status commits should not cause Castle game validation; publishing is separate from game repository push CI.

**Savings: distinguish measurable from hypothetical**
- 38 cancelled Godot runs = **maximum addressable observed cancellation cohort**, not 38 guaranteed avoidable runs. Without actual push scheduling and task grouping, no defensible exact savings number.
- 8 extra workflow runs on already-seen main SHAs = **historical consolidation opportunity ceiling**, not a prediction; current main already lacks the separate historical workflows.
- Previous `35–50 main runs` forecast and `40–58%` reduction are **illustrative only**, not supported by a counterfactual experiment. Do not use as project commitment.
- Recommended measured target: compare **runs per verified integration**, **terminal cancellation rate**, and **job-minutes per verified integration** across equal work cohorts. Also track **time to green main** and **verified SHA coverage** as guardrails.

## Corrected dashboard handoff specification
- Actual historical runs and CI efficiency metrics are distinct from pre-physical-playtest readiness percentage.
- **M1** `workflow runs per verified integrated commit`: link run IDs to merged PR/squash commits or authorized direct main commits; exclude ambiguous integrations or mark N/A. Include run attempts as a separate field.
- **M2** `cancelled / terminal runs`: 46.34% for main at baseline; show numerator, denominator and snapshot time.
- **M3** `job-minutes / successful integration`: fetch all jobs and attempts; sum each job's started/completed elapsed time, including failures and cancellations; explicitly label **measured job-minutes**, not billed GitHub minutes. Missing job records => incomplete, not zero.
- **M4 guardrail** `verified integrated HEAD coverage`: percent of integrated main SHAs with required CI green. Prevent run-count reduction from masquerading as quality improvement.
- **M5 guardrail** `time to green main`: from integration event to matching SHA required-check success, reported as median and p90 when sample size supports it.
- Scope: `main`, 7/30 days/all history, plus feature-branch run history; integration denominators are main-only unless explicitly defined for branch cohorts.
- Show source, generated_at, window, freshness, completeness, links to CI runs, unknown/partial state. Preserve private data redaction.
- Current operations publisher only fetches 12 main Godot runs; it is insufficient to compute full-history cross-workflow metrics. Create a separate paginated collector/feed, or expand it with bounded pagination and a versioned schema.

## Implementation sequence (no automatic rollout)
1. Build paginated read-only collector for runs, attempts, jobs, merged PRs and main commit cohort.
2. Add fixtures for cancellations, multiple workflows per SHA, reruns, squash merges, direct pushes, missing job timestamps and incomplete pages.
3. Verify baseline totals above; independently reconcile job-minutes and integration denominator.
4. Publish sanitized `data/ci-efficiency.json` with provenance and stale state.
5. Add dashboard metrics with mobile layout and source links; screenshot-review UI.
6. Run a controlled before/after comparison over comparable work, retaining branch/main green validation and owner playtest gate.

## Acceptance criteria
- A1: 163 total repository run objects and 83 main run objects from inspected snapshot.
- A2: main 82 terminal, 38 cancelled, 46.34% cancellation.
- A3: 75 main SHAs, five multi-workflow SHAs, eight extra workflow runs.
- A4: Rerun attempts are separately counted; 83 is not mislabeled as attempts.
- A5: No workflow counted as currently installed solely because it appears in history.
- A6: No fabricated integrated-commit count or runner-minute baseline.
- A7: All metrics carry exact denominator, scope, freshness and completeness.
- A8: Required final SHA validation and master publication restriction preserved.
- A9: Tests verify no public leak of private source, issue body or credentials.
- A10: No automatic Castle workflow changes without separately approved rollout.

## Recommendation
Prioritize **reducing unnecessary main pushes** and measuring whether it improves verified integrations per runner-minute. Keep full validation for the final integrated SHA. The three requested dashboard metrics remain appropriate, but their data collector must distinguish unique workflow run IDs, rerun attempts, actual integrations and job-minutes. Implement M4/M5 as safety guardrails.
