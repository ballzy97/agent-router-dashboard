# Tool Registry — agent workflow inventory (pilot)

**Location:** this repository's existing `research` branch. Do not publish to `main` until owner approval. Source of truth for Castle Game tasks remains [issue #10](https://github.com/ballzy97/castle-game/issues/10).

- `tools/registry.json` lists known tools, ownership/category, lifecycle, comparison candidates and evidence. Public-safe metadata only: no private code, internal logs, tokens or private repository contents.
- **Lifecycle**: operational = implemented/known to exist; staged = built but not rolled out; planned_or_in_development = not verified finished; planned = future; retired = not used.
- **Usage** is separate: `in_use_now` requires a recent timestamped activity event, within the defined 60-minute window; `not_active` means intentionally held; `unverified` means no reliable telemetry. Never infer live usage from a schedule, deployment or a green CI result.
- **Counts**: inventory = unique IDs; operational = lifecycle operational; staged/developing/planned by lifecycle; **currently using = distinct IDs with verified recent activity events**. If the activity feed is absent, display **unknown**, not zero. Show last verified timestamp and source for each event. Count tools, not runs; also show runs separately when available.
- **Comparison**: `overlaps_with` is a candidate for review, not proof of duplicate work. Compare purpose, triggers, inputs, outputs, owner and run costs before consolidation.
- **Update discipline**: edit registry only on material lifecycle changes or verified new evidence; do not add scheduled polling, GitHub Actions runs or automatic recursive checks. Review at the next playtest/tooling milestone; never mark a tool actively running without evidence.
- **Next stage**: attach an existing trusted event feed and display totals in dashboard, after approval. No public real-time usage claims until telemetry exists.
