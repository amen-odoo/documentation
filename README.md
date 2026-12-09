# fork-sync

This branch only holds the scheduled workflow that keeps this fork's branches
in sync with upstream (`.github/workflows/sync-fork.yml`). It is the repo's
default branch so the schedule runs; the version branches (20.0, 19.0, …)
stay identical to upstream.

- Runs daily at 09:17 UTC; can also be run by hand from the Actions tab
  (optionally with a list of branches).
- Skips `staging.*` and `tmp.*` (Odoo CI scratch branches).
- If a branch has diverged and conflicts, that branch fails and the run is
  marked failed; the rest still sync.
