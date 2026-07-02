# Changelog

## Unreleased (fork: task-runtime hardening)

Reliability — eliminate hangs, stale jobs, and blind spots observed while
orchestrating multi-hour document builds through the companion runtime:

- `task` runs a verified-auth pre-flight and fails fast with `codex login`
  guidance instead of launching a worker that dies after reporting "started".
- app-server `initialize` times out (60s default, `CODEX_COMPANION_INIT_TIMEOUT_MS`,
  0 disables) instead of blocking forever on a stuck server.
- Turns have an inactivity watchdog (15m default,
  `CODEX_COMPANION_TURN_INACTIVITY_TIMEOUT_MS`, 0 disables): total event
  silence fails the turn loudly instead of hanging the job.
- `/codex:status` self-heals stale jobs: a running/queued record whose worker
  pid is dead is marked failed at read time (15s grace).
- `/codex:status --all` bypasses session scoping; the scoped view reports how
  many jobs from other sessions are hidden instead of "No jobs recorded yet".
- Background launch output includes the progress log path plus follow/cancel
  commands.
- Task results append "Files changed (verified on disk)" with per-file line
  counts measured from the filesystem — models routinely over-report their own
  edits, so callers get harness-measured ground truth (also in `--json` as
  `fileFacts`).
- `codex-rescue` agent defaults to foreground (background only on explicit
  request, and must surface job id + log + follow-up command).
- `broker-endpoint` builds unix socket endpoints with POSIX separators
  regardless of host platform (fixes cross-platform endpoint bug).
- `tests/runtime.test.mjs` skips on win32 by default (known fixture hang;
  `CODEX_PLUGIN_RUNTIME_TESTS=1` forces).

## 1.0.0

- Initial version of the Codex plugin for Claude Code
