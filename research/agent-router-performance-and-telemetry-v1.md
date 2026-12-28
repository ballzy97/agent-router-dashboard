# Agent Router — Performance Impact & Git-versus-Codex Telemetry Research

**Version:** 1.0  
**Prepared:** 2026-12-29  
**Repository:** `ballzy97/agent-router-dashboard`  
**Branch:** `research`  
**Status:** Research and design recommendations; instrumentation not yet deployed.

## Executive summary

The current Agent Router dashboard is a passive read-only viewer backed by sanitized JSON files. Its direct **Codex token overhead is zero** when no agent is asked to prepare reports. GitHub-side collectors and Actions jobs incur their own API, runner, and publishing costs, and their effect on end-to-end delivery latency is not yet statistically measured.

**Recommendation:** Keep GitHub and Codex telemetry separate, collect Git activity server-side, collect Codex session metrics using low-volume batched local instrumentation where supported, correlate only by explicit non-sensitive session/work-item identifiers, and publish aggregates to the public dashboard. Do not ask an AI agent to continuously narrate its own progress.

## Scope and evidence

Inspected in the private `ballzy97/castle-game` repository:

- `.github/workflows/godot-validation.yml` on `main`: Godot import, smoke test, integration assertions, log checks and a separate `publish-router-status` job after validation.
- `.github/workflows/publish-agent-operations.yml` on `main`: hourly and manually triggered workflow; reads master issue #10 and validation run metadata; writes `data/operations.json` to the public repository.
- [Master Workflow Register #10](https://github.com/ballzy97/castle-game/issues/10): authoritative development task register.
- Public `data/operations.json`: sanitized task states; initially did not include Codex telemetry or historical runs.

**Single-run observed log timestamps** from successful rerun of [Godot validation #52307779671](https://github.com/ballzy97/castle-game/actions/runs/52307779671):

| Job | First timestamp | Last timestamp | Log window |
| --- | --- | --- | ---: |
| Godot validation | 2026-12-28 13:58:40.537 UTC | 13:58:54.872 UTC | ~14.3 s |
| Sanitized status publisher | 2026-12-28 13:59:04.647 UTC | 13:59:06.667 UTC | ~2.0 s |

The publisher log window was ~14% of the validation log window. **This is not an observed 14% agent slowdown.** The jobs are sequential and there was also a ~9.8-second gap between these two log windows; runner scheduling and queue time cannot be inferred reliably from log windows alone. These measurements do not establish mean, p95, billed runner duration, or causal performance impact.

## Cost categories

| Component | Direct agent-token cost | Other overhead | Confidence |
| --- | --- | --- | --- |
| Static dashboard fetching JSON every 60 s | None | Browser and CDN traffic | Architectural |
| Hourly operations publisher | None | Scheduled runner, GitHub API requests, public commit and Pages publication | Workflow inspected |
| Post-validation publisher | None | Separate runner/job, network requests and publication latency | Workflow and one run inspected |
| Reading issue #10 | Existing agent context/tool consumption | Retrieval/context tokens if Codex reads it | Architectural |
| Native Codex event/session telemetry | No extra narrative prompt required | Instrumentation, serialization, export and storage | To benchmark |
| Repeated AI-authored progress summaries | Nonzero, potentially material | Model reasoning/tool calls | Architectural |

The operations publisher currently rewrites the public JSON even if task states and validation history are unchanged because its payload contains a fresh `generated_at`. That creates unnecessary public commits and may cause unnecessary Pages rebuilds.

## Separating Git work from Codex work

### Git/GitHub-side observations (no Codex intervention)

- Commit counts, changed-file counts, diff sizes, PR open/merge timestamps.
- Workflow runs: queue, start, finish, result, reruns and failures.
- Master register milestone state transitions.
- Time from first relevant commit to validated merge.
- Branch divergence and rework after failed validation.

**Caution:** Commit counts and lines changed are activity proxies, not productivity or quality measures. Git timestamps do not expose local reasoning, uncommitted experiments, or true human/agent active time.

### Codex-side observations (opt-in, local)

- Session start/end and elapsed time.
- Model API calls and aggregate input/output/cache token counts when exposed by the active Codex interface.
- Tool call counts and elapsed times; broad categories (shell, edit, test, git).
- Retry and failure counts.
- Optional work-item identifier and a random session ID.
- Buffered summary exported at session end, or batched events every 30–60 seconds.

**Do not collect:** prompt bodies, assistant reasoning text, source code, file contents, tool output bodies, secrets, personal identifiers, or absolute private paths. Codex-specific field availability and export configuration must be checked against the installed Codex version before rollout; do not assume every client exposes the same telemetry.

### Work attribution

Use a privacy-preserving, explicitly supplied work-item key such as `LL-012` and a random per-session ID. Aggregate into time buckets:

1. **Codex session/tool activity:** instrumented local events, not inferred from Git.
2. **Git activity:** commits, PRs and branch events, not interpreted as active coding time.
3. **CI:** queued and running intervals, including retries.
4. **Unobserved/idle:** unknown unless instrumented; do not silently assign to Codex.

These categories can overlap in wall-clock time. Avoid summing them as mutually exclusive time without interval deduplication.

## Recommended minimal telemetry schema

Private collector event (not public):

```json
{
  "schema_version": 1,
  "session_id": "random-ephemeral-id",
  "work_item": "LL-012",
  "event_type": "session_summary",
  "start_time": "ISO-8601",
  "end_time": "ISO-8601",
  "api_calls": 0,
  "input_tokens": null,
  "output_tokens": null,
  "tool_calls": 0,
  "tool_duration_ms": null,
  "telemetry_dropped_events": 0
}
```

Public aggregation (example shape; not real data):

```json
{
  "schema_version": 1,
  "period": "24h",
  "codex_sessions": null,
  "codex_active_minutes": null,
  "github_commits": null,
  "ci_completed": null,
  "tokens_per_verified_milestone": null,
  "collection_coverage": "not_connected",
  "published_at": null
}
```

Use `null` for unavailable values, never invented zeros. Aggregate or suppress small buckets where public release might expose sensitive work patterns.

## Performance benchmark design

**Baseline:** 10–20 comparable development sessions with no exporter. Record total elapsed time, token usage where natively exposed, CI success, tool duration and outcome quality.

**Instrumented:** 10–20 comparable sessions with batched export enabled. Control for task type, model, hardware, repo size, network and CI variance. Alternate baseline and instrumented sessions where practical to reduce time drift.

**Analysis:** Compare median and p95 session duration, token use per verified milestone, CPU utilization, peak RSS, telemetry bytes, dropped events, and CI queue/run latency. Use confidence intervals and note the limitations of small samples.

Proposed **acceptance thresholds**, not measured outcomes:

| Metric | Initial target |
| --- | --- |
| Extra AI narration prompts | 0 |
| Median Codex task slowdown | < 2% |
| Telemetry CPU overhead | < 1% average |
| Telemetry memory overhead | < 50 MB |
| Export failure impact | No interruption to coding |
| Export cadence | Batched; no per-event Git commit |
| Public dashboard polling | 60 s |

If a collector fails, discard or locally buffer a bounded amount of telemetry; never block code edits, tests, commits, or merges.

## Implementation roadmap

### Phase 1 — Git-only, low risk

1. Add workflow run timing and Git activity aggregation in the private scheduled collector.
2. Avoid new commits when sanitized data is unchanged (compare canonical payload without publication timestamp).
3. Publish an explicit `source_updated_at` and `published_at`; distinguish unchanged data from failed reporting.
4. Retain bounded validation history (e.g. last 10–30 completed runs).
5. Measure GitHub Actions queue time, job time and publication lag over 30+ runs.

### Phase 2 — Local Codex summaries

1. Inspect installed Codex version and supported telemetry/export configuration.
2. Start with privacy-safe local session summaries and bounded buffers.
3. Export to a **private** authenticated endpoint or local file collector, never the public dashboard repository.
4. Benchmark on comparable sessions before broad rollout.
5. Join summaries with Git milestones only through explicit work-item keys.

### Phase 3 — Dashboard and efficiency metrics

1. Publish daily/hourly aggregates and coverage indicators.
2. Display Codex versus Git/CI activity timelines, with overlapping intervals clearly marked.
3. Display tokens per verified milestone only where attribution is sufficiently reliable.
4. Add exporter health and measured overhead indicators.
5. Review public-data sensitivity before enabling each new field.

## Security and operational constraints

- `castle-game` remains private; `master` untouched.
- Public dashboard remains observation-only; no reverse commands or agent dispatch.
- The public repository receives only approved aggregates and sanitized task IDs/statuses.
- Credentials are held in private GitHub Actions secrets or a private collector, never in public JSON.
- Telemetry collection must not become a required gate for successful Godot validation.
- The master workflow register remains the source of truth for task completion.
- Do not confuse agent *availability* with observed session activity; availability requires separate authenticated heartbeat data.

## Conclusion

**Current direct Codex-token impact:** zero for passive GitHub collection and browser refresh, assuming agents are not separately prompted to report.

**Measured evidence:** one successful validation/publisher log-window comparison (~14.3 s vs ~2.0 s); insufficient to quantify end-to-end slowdown.

**Best next action:** optimize Git-only reporting first, gather 30+ run timings, and pilot opt-in Codex session summaries under a controlled benchmark. Preserve privacy and fail-open behavior throughout.
