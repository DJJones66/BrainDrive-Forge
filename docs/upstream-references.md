# Upstream References

## Forge Reference
- Repo: https://github.com/DJJones66/BrainDrive-Forge.git
- Basis: PRD-driven single-story loop, file-based state, deterministic retry behavior.

## Referenced PRs
The following upstream PRs were reviewed and mirrored behaviorally where applicable:
- PR #8
- PR #9
- PR #10
- PR #11
- PR #12

## Behavioral Influence Notes
- Retained the one-story-per-iteration flow and PRD status transitions.
- Kept agent abstraction and headless loop semantics.
- Preserved deterministic iteration boundaries and retry behavior.

## Differences in Forge
- Event-driven observability via `.forge/events.jsonl`.
- State layout uses `.forge/` (project, stories, iterations, logs).
- Added pause/resume/inspect/replay commands.
- Emitted structured iteration metadata and story snapshots.
