# Tool Registry

Canonical catalog: [registry.json](registry.json). It is readable without running or installing anything. One stable ID per capability or tool family; branch copies and bundled helper scripts are not additional tools.

## How agents use it
1. Read the catalog before proposing a new tool, duplicating a check, or choosing an existing tool. Filter by category, lifecycle and availability; consult comparison groups and review priority.
2. Follow the project's current canonical governance and owner-assigned workflow; this catalog is discovery only and grants no permission to run, merge, deploy or publish. Issue #10 is historical evidence, not active authority.
3. Reuse existing tools/feeds before creating another one. Propose consolidation when responsibilities overlap; preserve independent verification when required.
4. Update one registry row only when a tool is introduced, materially changed, verified, paused, retired, or has a changed review decision. Use a reviewed revision, preserve stable IDs, coordinate a single writer. Do not add per-session files or churn unchanged records. Keep Git history instead of a separate changelog.

## Counts and evidence
- Inventory = unique tool IDs. Available = availability `available`. Operational lifecycle means the implementation exists, not that it is running or usable under all permissions. Planned, staged, paused, historical and policy-blocked items are explicitly distinguished. Dependencies are not included in totals.
- Active now = distinct IDs with verified unfinished activity and fresh evidence; recent use = distinct IDs with verified activity in the previous 60 minutes. Counts remain unknown when feed coverage is missing or stale. An enabled schedule, a historical success, or a file's existence does not prove running activity.
- Schedule state and current execution are separate. Use existing authorized telemetry only; never create a recurring poll, a heartbeat file, a workflow trigger, or a separate log solely for counting.
- Compare purpose, inputs, outputs, lifecycle, evidence and overlap; priority is a review recommendation, not a defect verdict.
- Public repository: publish only sanitized tool metadata and aggregate counts. Do not add private source, internal links or logs, credentials, raw usage traces, user data or exact private execution evidence. Authorized agents consult source repositories directly.
- No dashboard feed or tool rollout is enabled by this catalog. Keep held tools held until their own authorization and verification requirements are satisfied.

Inventory is a tracked repository snapshot plus verified applicable skills and schedule configuration, not an exhaustive account-wide runtime audit. Review at meaningful tool lifecycle changes and approved integration checkpoints.
