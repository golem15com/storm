# FORK.md — golem15com/storm

This repository is a golem15 fork of WinterCMS Storm, tracking upstream `wip/1.3`
(the Laravel 12 work-in-progress line). It keeps the upstream composer package
name `winter/storm` so downstream consumers need no `$require` changes — the git
*source* is overridden via a vcs `repositories` entry in the superproject; deleting
that entry falls back to upstream Packagist.

- **Upstream:** wintercms/storm @ `wip/1.3`
- **Base SHA:** `179ef50d02f61540b1c6360f4be760eebd04e101`
- **Base tag:** `golem15-base-wip-1.3` (immutable re-convergence anchor at the fork point)
- **Working branch:** `laravel12` (deliberately distinct from `wip/1.3` so
  `git merge upstream/wip/1.3` stays unambiguous during re-convergence)
- **Branch alias:** `dev-laravel12` → `1.3.x-dev` (set in `composer.json`
  `extra.branch-alias`; lets the superproject pin a plain `^1.3` constraint)
- **upstream remote:** `git@github.com:wintercms/storm.git`

## Delta commits (cherry-pickable, beyond upstream `wip/1.3`)

- `chore(fork): set dev-laravel12 branch-alias + FORK.md (golem15 base wip/1.3)`
  — adds `extra.branch-alias.dev-laravel12 = 1.3.x-dev` and this FORK.md. No
  behavioral source change.

## Re-convergence

```bash
git fetch upstream
git merge upstream/wip/1.3            # branch laravel12 ≠ wip/1.3 → unambiguous
# or rebase the minimal golem15 deltas onto a finalized upstream:
git rebase --onto upstream/wip/1.3 golem15-base-wip-1.3 laravel12
```

If upstream ships `winter/storm@1.3` to Packagist, the cleanest re-converge is to
delete the fork's `repositories` line in the superproject — `^1.3` then resolves
off Packagist with zero plugin churn.
