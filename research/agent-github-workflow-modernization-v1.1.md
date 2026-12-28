# Agent & GitHub Workflow Modernization — Hill-Climb Research v1.1
**Date:** 2026-12-29  
**Parent:** [v1.0](agent-github-workflow-modernization-v1.0.md)  
**Status:** Research revision; no deployment or game code changes.

## Executive change log
This revision incorporates three critique-and-research passes:
1. **Reality check:** inspect existing dashboard implementation rather than assume no dashboard exists.
2. **Failure-mode review:** distinguish CI concurrency, task leases, publication, freshness, and recovery.
3. **Implementation-readiness review:** convert architectural aspirations into precise interfaces, test cases, evidence and rollback gates.

## Pass 1 — Existing implementation audit (verified from GitHub)
Repository `ballzy97/agent-router-dashboard`, **main**:
- `index.html` exists: responsive, read-only Castle Game Control Centre. Displays validation status, report freshness, task counts, register IDs, publication health, and placeholders for agent roster, routing, handoff and history.
- `data/status.json` exists with schema_version 1, Castle Game PASS, reported workflow Godot 4.8 validation, published_at `2026-12-28T14:36:05.795401+00:00`. **PASS is a publisher assertion, not a fresh independent CI verification.** Its status becomes stale in UI after one hour.
- `data/operations.json` exists with schema_version 1, snapshot timestamp `2026-12-28T14:02:14.295Z`, 12 done / 1 partial / 4 pending, empty validation_history, `agents.connected=false`, `checkpoints.connected=false`.
- The dashboard UI expressly says **no live agent heartbeat, task routing, usage telemetry or checkpoint feed**, and **no commands can be dispatched from the public dashboard**.
- Default-branch code search found these files; it is **not a complete recursive tree inventory**, nor evidence that `research` matches `main`.

**Correction to v1.0:** Do not implement a new dashboard from scratch. Extend the existing public sanitized reporting surface; keep actual agent control in a separately authenticated backend or owner-only interface. Do not expose private terminal details, credentials, worktree paths or internal task payloads in public JSON.

## Pass 2 — Failure modes and official documentation
### 2.1 Concurrency is not a durable task queue
GitHub Actions supports concurrency groups and optional `queue: max` (up to 100 pending). Default `queue: single` can cancel a prior pending run; `cancel-in-progress: true` cancels active runs. This is dangerous for agent work and approval-dependent deployments. Use distinct group keys per workflow/project/ref and avoid cancellation for durable tasks. Implement persistent task ownership/leases outside GitHub Actions concurrency. Docs:
- https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency
- https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency

### 2.2 CI evidence is time-bound
A reported PASS with no run URL, SHA, branch, job-level test summary, or verified publisher signature is insufficient to establish current HEAD health. Add `head_sha`, `workflow_run_id`, `workflow_url`, `branch`, `conclusion`, `verified_at`, `publisher`, `evidence_manifest` and `schema_version`. Render `STALE` independently of PASS/FAIL and `UNVERIFIED` if commit/run evidence is missing. Never equate absence of fresh data with test failure.

### 2.3 Node runtime nuance
Official GitHub action metadata currently documents `runs.using: node20` and `node24`, while its JavaScript action tutorial recommends Node 24. Therefore **do not claim all Node 20 actions are categorically unsupported based only on tutorial guidance**. Audit actual third-party action versions, runner compatibility, and deprecation warnings; migrate maintained dependencies to Node 24-ready versions. Docs:
- https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax
- https://docs.github.com/en/actions/tutorials/create-actions/create-a-javascript-action

### 2.4 Retention and observability
GitHub documentation says check/run/status retention settings apply from October 2026; public repo retention range is 1–90 days and settings apply prospectively. Store compact durable manifests and evidence links, and detect expired artifacts instead of claiming old snapshots remain available.
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository

### 2.5 Security boundaries
GitHub issues, PR bodies, commit messages and action outputs are untrusted inputs. Use GitHub App/webhook signature verification where appropriate; narrow repository installation permissions; replay-resistant delivery IDs; command allowlists; explicit project policy evaluation; and audit logs. GitHub Actions validation should normally use `contents: read`; publication and dispatch must be separate privileged operations. Use OIDC for compatible cloud integrations; do not infer OIDC solves local Codex authorization.

## Pass 3 — Concrete implementation design

### 3.1 Separate planes
- **Control plane (private):** authenticated owner directives, policy engine, task ledger, lease manager, agent dispatcher, cancellation and approval.
- **Execution plane (local):** supported Codex/Claude sessions, isolated worktrees, local checkpoints, scoped filesystem and process control.
- **Evidence plane (GitHub):** canonical issue, commits, CI runs, manifests, PNG snapshots, bounded error reports.
- **Presentation plane (public sanitized dashboard):** status projections only, read-only, no secrets or executable directives.

### 3.2 Durable task model
Fields: `task_id`, `project`, `issue_url`, `owner_identity`, `directive_revision`, `idempotency_key`, `role`, `dependencies[]`, `branch`, `base_sha`, `allowed_paths[]`, `acceptance_tests[]`, `lease_owner`, `lease_expiry`, `attempt`, `max_attempts`, `approval_state`, `state`, `checkpoint_ref`, `evidence_refs[]`, `updated_at`. Explicit task state transitions are audited; terminal states require evidence.

Suggested task states: `received`, `validated`, `queued`, `leased`, `running`, `awaiting_ci`, `awaiting_owner`, `blocked`, `paused`, `completed`, `failed`, `cancelled`. Acknowledged receipt != started execution != verified completion.

### 3.3 Lease and recovery algorithm
1. Verify signed/authenticated intake and project authorization.
2. Deduplicate on `(project, directive_revision, idempotency_key)`.
3. Acquire atomic lease and scope locks; verify branch and base SHA.
4. Launch only a supported, authorized local agent session in an isolated worktree.
5. Emit heartbeat and checkpoint with last known commit, dirty-file inventory, tests, blocker and next action.
6. On heartbeat expiry, first verify process/session is genuinely stopped; fence old lease generation before reassignment. Never permit two agents to write same scope concurrently.
7. Reconcile worktree state, reject unknown dirty files, resume with bounded attempts and human escalation.
8. Gate completion on matching commit/CI evidence and any required owner approval.

### 3.4 Publication schemas
`data/status.v2.json` (proposed): report identity, project, commit SHA, workflow run ID/URL, conclusion, published_at, verified_at, stale_after_seconds, per-test summary, provenance, manifest link.
`data/operations.v2.json` (proposed): task aggregates, register revision, generated_at, agent counts by *verified* state, explicit data freshness, sanitized blockers, no private messages.
`data/history.v1.json` (proposed): bounded rolling history of verified CI runs, snapshot IDs and conclusions. Never leak private repository details via the public projection without owner review.

### 3.5 Screenshot manifest
`capture_id`, `project`, `commit_sha`, `godot_version`, `scene`, `seed`, `tick`, `viewport`, `image_sha256`, `png_artifact_id`, `run_id`, `capture_method`, `baseline_id`, `comparison_result`, `human_review_state`.
Automated comparison should distinguish pixel noise from geometry regression and maintain approved baselines. Snapshot exists != visually accepted.

### 3.6 Policy matrix
| Operation | Castle Game | EMPIRES GAME | Dashboard |
|---|---|---|---|
| Read research/issues | Yes | Yes | Yes |
| Branch development | Existing authorized branches only | Authorized isolated worktrees only | research branch for reports |
| Main integration | Per Castle register and verified CI | Restricted | Separate explicit change |
| Master / release | Owner approval | Restricted | N/A |
| Local agent launch | Only after authorized dispatcher validation | INFRA-002 prerequisite, owner approval | No launch from public page |
| Visual evidence | Single PNG snapshots | Single PNG snapshots when authorized | Sanitized metadata only |

## 4. File-by-file backlog (proposals, not existing files)
**Preserve** `index.html`, `data/status.json`, `data/operations.json` and current publication workflow behavior.
- `research/agent-github-workflow-modernization-v1.1.md`: this audit and updated plan.
- `schemas/task-envelope.schema.json`: validated task contract, forbidden unknown fields, bounded sizes.
- `schemas/status-v2.schema.json` and `schemas/operations-v2.schema.json`: validated public projections.
- `docs/POLICY_MATRIX.md`: project-specific scope, branch and approval rules.
- `docs/THREAT_MODEL.md`: spoofing, injection, replay, race conditions, stale data, privilege escalation, secrets.
- `tests/fixtures/`: duplicate deliveries, stale lease, unauthorized role, malformed issue, missing CI, expired PNG, paused task.
- `tests/contract/`: state-machine and schema tests; dry-run only until approved.
- `docs/ADAPTERS.md`: exact supported GitHub and local execution interfaces after inventory.
- `docs/ROLLBACK.md`: restore old public feeds/UI, stop dispatch, preserve audit and checkpoints.
**Do not create implementation files before full tree and local source inventory.**

## 5. Acceptance tests
T01 Duplicate delivery produces one task and no duplicate launch.  
T02 Unauthorized directive is rejected without side effects.  
T03 Held/cancelled EMPIRES soldier task cannot start.  
T04 Lease timeout cannot cause two simultaneous writers; fencing token enforced.  
T05 Stale branch SHA blocks execution until reconciled.  
T06 Agent interruption checkpoints and safe resumption with same task ID.  
T07 Failed CI yields bounded repair, exact logs and escalation; never claims DONE.  
T08 CI PASS for old SHA cannot validate new HEAD.  
T09 Missing/expired PNG reports missing evidence, not successful visual QA.  
T10 Public dashboard contains no secrets/private paths/raw terminal logs.  
T11 Node 24 action compatibility verified on actual active workflows.  
T12 Owner approval required for protected publication; no policy bypass.  
T13 Dashboard reports STALE when status feed is old even if prior PASS.  
T14 No access to EMPIRES LiveDev/Main during disposable orchestration pilot.  
T15 Mock agent acknowledgements cannot be reported as real provider sessions.

## 6. Hill-climb evaluation
### Cycle 1
**Defect found:** v1.0 assumed dashboard work was largely greenfield.  
**Correction:** main branch contains actual public monitoring UI and sanitized feeds. Reuse them.

### Cycle 2
**Defect found:** v1.0 treated GitHub concurrency as sufficient for coordination and Node migration too categorically.  
**Correction:** independent durable task leases and nuanced runtime compatibility audit.

### Cycle 3
**Defect found:** v1.0 lacked precise verification contracts, freshness model and failure tests.  
**Correction:** schema proposals, policy matrix, lease fencing, CI provenance, screenshot manifest, and 15 acceptance tests.

### Residual gaps / stopping condition
A further high-confidence revision requires evidence not yet collected: full recursive repository tree and all branches; actual Actions YAML and active runs; existing skills and local Windows scripts; authenticated local execution capabilities; permission settings; dashboard publishing mechanism; and owner-approved public telemetry scope. Do not invent these. Additional speculative prose without this evidence would not improve implementation reliability.

## 7. Next evidence collection
1. Inspect complete `agent-router-dashboard` research and main branch trees, all Actions workflows and publication pipeline.
2. Inspect Castle register #10 plus active workflows and run outcomes, and EMPIRES #1/#3 hold dependencies.
3. Audit existing agent skills and Windows local coordinator with authorization; identify actual reuse candidates.
4. Produce per-file diff plan, threat model and test fixture skeleton in research branch.
5. Run disposable dry-run tests before proposing any live agent activation.

**This is a research deliverable, not evidence of a working dispatcher.**
