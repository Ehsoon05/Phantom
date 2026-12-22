# PhantomHubs — shared project state

This is the mutable coordination file. Update it after each task. Unknown is not success. Dates are optional; use current UTC when available. Never put secrets, private subscription links or customer data here.

## Snapshot baseline

- Main `WIP`: `224dced` (Hyper username normalization), previous `cb1f792` (Hyper adapter).
- Seller `main`: `d038ca2`; previous `fc9b07c`.
- Creator `main`: `7f8c37c`; previous `43151d1`.
- Gateway `main`: `960daa0` (local checkout, not independently reverified live for this export).
- Last reported production Hyper test: account `phantomhypertest1` created, 100 MiB, API success, enabled/activated true, expiry timestamp 0, hold timeout 1 day. No Hyper assignments at prior verification. Main/API/creator active; Seller container healthy at prior check. Production may since have changed.
- Last production deploy used cherry-picks, so server commit hashes differed from GitHub. Main live working tree previously had user_handlers.py and purchase_service.py changes. Do not discard them.
- Express latest requested target SVN. Verify current actual DB rather than trusting old migrations. Historic provider and DNS changes are documented in the handoff and repository log.
- Open: verify Hyper date/on-hold semantics and real lifecycle before assigning plans; bridge compatibility not established. Recheck service reachability and actual production config when relevant. Full current production verification not performed for export.

## Coordination protocol

1. Before work, `git fetch origin codex/project-handoff` in Phantom and read latest `docs/PROJECT_STATE.md` from `origin/codex/project-handoff`. This separate documentation branch avoids triggering the production WIP updater. Announce task, repository, branch, owner, impacted modules and whether production mutation is planned. For parallel models, use separate branches/worktrees, and coordinate overlapping files.
2. Every completed/blocked task appends a short entry below and pushes it to `codex/project-handoff`. Integrate code normally in the relevant repository, merge state edits without losing others' entries; prefer add-only log entries. Never use force push to resolve concurrent work. Only one operator deploys or runs migrations at a time.
3. At next session, check latest branch/source and live state as necessary. The archive is a snapshot, not a live synchronization mechanism. For external AI tools without Git access, provide the newest two docs and relevant code diff manually.

## Task log

### Export baseline
- Owner: Codex; scope: handoff documentation and local source export only.
- Status: source inventory captured, no production changes requested by export.
- Known tests and deployment evidence: see baseline and PROJECT_HANDOFF.

### Template for future agents
- UTC / owner / task:
- Status: planned | working | blocked | implemented | deployed | verified
- Repositories, branches, commit SHAs:
- Changes and compatibility impact:
- Tests and actual results:
- Production action, backup location, rollback steps (or none):
- Remaining issues / next owner:
