# Castle Game — Git Workflow & Screenshot Snapshot Research

**Version:** 1.0 · **Date:** 2026-12-29  
**Target:** `ballzy97/castle-game` development; reporting via `ballzy97/agent-router-dashboard`  
**Status:** Consolidated recommendations, **not implemented**.

## Objective

Shorten agent-to-validated-build feedback while adding reproducible **single PNG screenshot snapshots** for playtests and the migration from code-rendered graphics to real sprite assets. **No video capture or streaming.** Keep normal coding and CI fast; protect `master` until explicit owner authorization; use existing development branches; retain [master workflow register #10](https://github.com/ballzy97/castle-game/issues/10) as task authority.

## Current evidence and limitations

- `main` Godot 4.8 CI runs import, 120-frame headless smoke, integration assertions (60-second timeout), warning/error scanning, and uploads text logs.
- A separate post-validation job publishes sanitized PASS/FAIL to the public dashboard. An hourly operations workflow reads issue #10 and recent CI history.
- The register records successful main CI at `852fbd37` (run `52312281801`), while extended combat testing remains incomplete after a 60-second timeout attributed to unit crowding. A spatial-bucket optimization on existing `movement` branch has initial green CI, but final prolonged-combat verification was not established at inspection.
- `WINDOWS_PLAYTEST.md` defines an owner-run visual acceptance checklist; automated screenshot capture and dashboard snapshot presentation are **not yet verified**.
- Prior single-run publisher log window was approximately 2.0 seconds versus 14.3 seconds for validation; these are **not** measured end-to-end slowdown or representative averages.

## Recommended workflow

```text
Existing development branch → fast Godot CI → validated integration on main
                                 │
                                 ├─ separate on-demand/milestone visual snapshot job
                                 │    → deterministic scene/seed/tick → single PNG
                                 │    → private Actions artifact + manifest
                                 │
                                 └─ extended combat stress and profiling (separate QA)
                                      ↓
                           Master issue #10 evidence
                                      ↓
                       Sanitized public dashboard metadata
```

Do not make visual capture a prerequisite for every code commit. Only require it for designated graphics/UI milestones and playtest acceptance. No new Git branches are necessary.

## Snapshot plan

| Checkpoint | Single-frame evidence |
| --- | --- |
| Match start | Factions, four commanders, buildings and layout |
| Mid-battle | Unit movement, collision, combat effects and layering |
| High-unit-count state | Crowd separation, occlusion and visual performance |
| Round conclusion | Winner display and best-of-three scoreboard |
| Interface state | Statistics, faction bonus panel, readable controls |

Each capture must be reproducible: record **commit SHA, Godot version, scenario ID, random seed, simulation tick, resolution, graphics mode, timestamp, and CI run ID** in a machine-readable manifest. Use fixed viewport/resolution and disable nondeterministic visual effects where possible.

Capture via visible Godot rendering on an appropriate runner (e.g. virtual display on Linux), save a **single PNG per scenario**, and upload privately with `actions/upload-artifact`. A headless logic test alone does not prove the renderer produces the expected image. Test that screenshot files are nonempty, decodable, and correctly sized. Keep artifact retention bounded.

The public dashboard should show **availability, scenario, result, time, and commit**, but **must not expose private game screenshots** unless the owner explicitly approves public publication. Authenticated private artifact access can be added separately.

## Graphics migration: two baselines

1. **Gameplay/geometry baseline:** entity centers, footprints, collision positions, lane occupancy, ownership, UI anchors and hero scaling; assert these structurally or with overlay markers, independent of artwork.
2. **Visual baseline:** real sprites, texture dimensions, alpha edges, animation-frame state, draw order, alignment, consistent eight-faction style, and UI legibility.

Intentional art changes update the **visual** baseline after review, not the geometry baseline. Compare fixed-state PNGs with configurable thresholds and masked dynamic regions; do not use strict whole-frame pixel equality for antialiasing or platform-dependent differences. Keep approved baseline changes traceable to a Git commit and reviewer.

## Workflow efficiency improvements

1. **Finish performance QA first:** verify spatial-bucket/cross-cell behavior and prolonged combat; record unit count, tick/frame time, memory and CI timeout evidence. Snapshot jobs should not conceal simulation regressions.
2. **Fast vs extended CI:** retain fast parser/smoke/integration gate; move stress tests and screenshots to manual or milestone-triggered jobs with distinct timeouts.
3. **Cache carefully:** pin and cache the Godot binary by exact version and platform; evaluate imported-asset cache only with a robust cache key and clean-build checks. Measure before claiming savings.
4. **Passive evidence:** collect Git commits, PR/CI timing, issue status and snapshot manifests server-side. Avoid prompting Codex for routine status reports.
5. **Change-only dashboard publishing:** compare canonical sanitized payload excluding publication timestamp; skip unchanged commits to reduce Pages churn.
6. **Agent handoff checkpoint:** use a short structured milestone record: work item, branch, commit, CI run, next action, blocker. Update issue #10 at milestones, not every tool call.
7. **Security/failure isolation:** collector or screenshot failures must not block unrelated coding. Never publish private source, secrets, session transcripts, or screenshot content to the public repository by default.

## Suggested acceptance criteria

- A designated snapshot job produces five **single-frame PNGs** and manifests at reproducible test states.
- Each screenshot links to the exact validated Git commit and private CI run.
- Geometry and visual baseline failures are reported separately.
- Owner can inspect approved snapshots without accessing raw agent sessions.
- Fast CI median and p95 do not materially regress; establish a 30-run baseline before setting hard performance budgets.
- Extended combat test is independently green, or explicitly marked blocked with performance evidence.
- `master` remains unchanged; no new branches; dashboard is read-only.

## Rollout order

**P0:** Resolve/verify extended combat crowding performance and CI evidence.  
**P1:** Optimize fast CI setup and no-change dashboard publication.  
**P2:** Add on-demand Godot PNG snapshot capture + private artifact manifests.  
**P3:** Introduce gameplay-geometry and visual-art baselines before sprite migration.  
**P4:** Add sanitized snapshot status and measured CI/agent telemetry to the dashboard.

**Bottom line:** Single-frame evidence gives strong visual regression coverage for the procedural-to-sprite transition at a fraction of continuous-capture complexity. Keep screenshot QA independent of routine fast CI, with reproducible scenarios and explicit privacy controls.
