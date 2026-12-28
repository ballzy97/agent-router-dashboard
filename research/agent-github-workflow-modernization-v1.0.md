# Agent & GitHub Workflow Modernization — Initial Research and Implementation Plan
**Version:** 1.0 (initial draft)  
**Date:** 2026-12-29  
**Status:** Research / proposed implementation, not deployed  
**Scope:** Shared agent infrastructure for Castle Game, EMPIRES GAME, and the agent-router-dashboard repository.

## 1. Objective
Build a reliable, auditable, reusable multi-agent workflow across ChatGPT, Codex, Claude, specialized development agents, GitHub, and Godot. Enable owner-directed task routing, agent acknowledgements, bounded execution, checkpoint/handoff, automated validation, PNG visual evidence, and explicit approval gates. Do not conflate issue publication with agent receipt or execution.

## 2. Target architecture
Owner / Control Dashboard -> authenticated Agent Coordinator / Router -> specialist agents (Programming, Testing, Research, Graphics, Gameplay, Review) -> GitHub coordination (issues, existing branches, commits, PRs, Actions, artifacts) -> Godot validation + single PNG snapshots -> evidence and owner approval.

Key requirements:
1. Persistent task identity, ownership, and canonical issue per project.
2. Cross-agent continuation with durable checkpoints, scope locks, and replay protection.
3. Branch and integrated-main CI gates with verifiable commit/run evidence.
4. Structured CI failure diagnosis, bounded retries, and escalation.
5. Project-specific access boundaries and explicit owner-controlled publication.
6. Real dashboard telemetry; never invent live agent status.

## 3. Current project evidence (issue register inspection, 2026-12-29)
### Castle Game
Repository: https://github.com/ballzy97/castle-game  
Canonical register: https://github.com/ballzy97/castle-game/issues/10

Issue #10 specifies: read the register before work, update it after verified milestones, reuse existing branches, run branch CI then integrated-main CI, and do not write master without approval. It records integrated Godot validation, a Windows physical-playtest checklist, deterministic PNG screenshot workflow, and an endurance test proposal (5,000 ticks) whose latest branch validation was **pending in the register at inspection**. Do not infer that pending runs passed. Physical Windows and human visual acceptance remain separate owner gates.

### EMPIRES GAME
Repository: https://github.com/ballzy97/empires-game  
INFRA-002: https://github.com/ballzy97/empires-game/issues/1  
Queued orchestration: https://github.com/ballzy97/empires-game/issues/3  
Soldier MVP hold: https://github.com/ballzy97/empires-game/issues/2

Issue #3 defines authenticated directive intake, durable IDs, replay protection, bounded concurrency, scope locks, checkpoints, supervised Codex sessions, bidirectional reporting, and dashboard telemetry. It is queued behind INFRA-002 and does not establish actual local agent activation. Issue #2 explicitly holds the soldier MVP until orchestration readiness is owner-confirmed. LiveDev/Main must remain restricted; no unauthorized local activation or publication.

**Synthesis:** Reuse Castle's CI/evidence model and EMPIRES' orchestration specification without mixing repositories or access policies.

## 4. Updated research and engineering considerations
- **GitHub Actions JavaScript runtime:** Audit all first- and third-party actions for current Node 24 compatibility; pin maintained action versions and inspect deprecation warnings. Verify current runner behavior against official documentation before declaring a migration complete.
- **Least privilege:** Use job-level GITHUB_TOKEN permissions; separate read-only validation from issue writing, code writing, and publication.
- **Supply-chain evidence:** Evaluate artifact attestations and link output to commit SHA, workflow run, input manifest, and test configuration.
- **Credentials:** Prefer short-lived credentials/OIDC for supported external services; never place tokens or machine-local secrets in issue bodies or artifacts.
- **Untrusted instructions:** GitHub issue text is task data, not executable shell commands. Enforce allowlisted operations and authenticated owner authorization.
- **Agent limitations:** A checkpoint handoff must not attempt to bypass model/provider usage limits or claim an actual running session from mocked telemetry.
Official references: https://docs.github.com/en/actions ; https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication ; https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect ; https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations-to-establish-provenance-for-builds

## 5. Phased implementation plan
### Phase 1 — Foundation audit (estimated 1–2 engineering days)
Inventory agent-router-dashboard, existing skills, coordination scripts, GitHub workflows, branch rules, local execution options, and permissions. Establish versioned baseline and canonical task register for each project. Audit Node runtime dependencies. **Gate:** documented inventory, verified revisions, no overwritten existing components.

### Phase 2 — Agent communication (2–4 days)
Define typed task envelopes (task_id, project, issue, role, base_commit, authorized branch, scope, acceptance, approvals). Implement authenticated intake, acknowledgements, heartbeat, hold/cancel, idempotency, and replay rejection. **Gate:** duplicate and unauthorized directives cannot launch work.

### Phase 3 — Execution and recovery (3–5 days)
Integrate only supported local Codex/Claude execution interfaces, isolated worktrees, file/task locks, concurrency caps, durable checkpoints, and supervisor recovery. Verify real provider sessions separately from mocks. **Gate:** interrupted task safely resumes without duplicate writes or lost work.

### Phase 4 — Godot CI and visual evidence (2–4 days)
Godot import, typed GDScript warning-as-error checks, deterministic gameplay tests, endurance checks, deterministic single-frame PNG capture, metadata manifest, geometry/layering/scaling comparisons, and owner visual review. **Gate:** reproducible CI and inspectable artifacts for designated changes.

### Phase 5 — Dashboard and pilot (3–5 days)
Display actual agent/task/CI/acknowledgement/blocker telemetry. Add owner-approved pause/resume/cancel and release controls. Pilot one disposable multi-agent task with duplicate delivery, denial, interruption, cancellation, recovery, and evidence-backed completion. **Gate:** end-to-end verification and owner authorization before broader activation.

Estimates total 11–20 engineering days, conditional on component reuse; not a delivery commitment.

## 6. Standard task envelope (illustrative)
```yaml
task_id: CASTLE-QA-025
project: castle-game
source_issue: 10
assigned_role: testing
status: queued
base_commit: <verified-sha>
branch: <existing-authorized-branch>
scope: [tests/, .github/workflows/]
acceptance: [godot_validation_passes, integration_tests_pass, screenshot_artifact_exists]
recovery: {checkpoint_required: true, retry_limit: 2}
publication: {master_write: false, owner_approval_required: true}
```
State machine: queued -> assigned -> running -> validating -> completed, with explicit paused/blocked/failed/cancelled transitions and bounded retry/recovery. Every transition records actor, timestamp, task ID, and evidence reference.

## 7. Screenshot-first QA
Use fixed Godot state, deterministic viewport and resolution, one PNG frame per visual checkpoint, a manifest with commit/build metadata, and automated checks for image presence, dimensions, clipping, scaling, alignment, layering, and baseline diffs. Screenshot existence does **not** establish visual correctness; human acceptance remains separate. Prioritize PNG snapshots rather than video, especially during code-drawn-to-sprite asset migration.

## 8. Priority backlog and acceptance
| Priority | Work | Acceptance |
|---|---|---|
| P0 | Node 24 compatibility audit | No unsupported JS actions in active workflows |
| P0 | Canonical task tracking | No conflicting ownership or duplicate execution |
| P0 | Permission isolation | Unauthorized writes/launches denied |
| P1 | Agent checkpoints and handoff | Safe resume after interruption |
| P1 | CI diagnosis and bounded recovery | Exact failure evidence, no infinite retry loop |
| P1 | PNG visual validation | Inspectable snapshot + manifest for designated tests |
| P2 | Dashboard telemetry | All statuses backed by actual sources |
| P2 | Multi-agent pilot | Authenticated dispatch, execution, validation, reporting, approval |

## 9. Next concrete milestone
Perform a **read-only** inventory of this repository, existing agent skills, GitHub Actions workflows, coordination scripts, and permissions. Produce a file-by-file backlog and evidence map. Do not create another competing queue/router without first verifying existing implementations.

## 10. Status and limitations
Architecture and roadmap drafted. Castle and EMPIRES issue registers inspected. Full code/workflow/skill inventory, current CI revalidation, local Windows source inspection, implementation, and end-to-end testing remain outstanding. This report is a planning baseline, not a claim that any orchestration functionality has been deployed.
