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

- `fix(21-03): remove no-op curl_close() PHP-8.5 deprecation in Http.php`
  — deletes the single `curl_close($curl);` call in `src/Network/Http.php` (under
  the `/* Close resources */` comment). `curl_close()` is a no-op since PHP 8.0 and
  deprecated since PHP 8.5; removing it drops the only code-level PHP-8.5 deprecation
  in the fork test suite. No behavioral change (curl handle is freed automatically).

- `test(21-03): vendor ArraySubset trait (FORK-05); drop pieterocp branch + dms dep`
  — vendors the `ArraySubsetAsserts` trait + its `ArraySubset` constraint (MIT,
  Copyright 2019 Rafael Dohms) into `tests/concerns/arraysubset/` under the
  **original** `DMS\PHPUnitExtensions\ArraySubset\` namespace, mapped via
  `composer.json` `autoload-dev` PSR-4 (`DMS\PHPUnitExtensions\ArraySubset\` →
  `tests/concerns/arraysubset/`) — so the sole consumer `tests/Network/HttpTest.php`
  needs **no edit** (its `use` line at line 8 is unchanged). The constraint is
  adapted to PHPUnit 11 `Constraint` signatures (`evaluate(mixed …): ?bool`,
  `toString(bool $exportObjects = false): string` using the static
  `PHPUnit\Util\Exporter::export()`, `fail(mixed, string, ?ComparisonFailure …): never`,
  `failureDescription(mixed …): string`); all other logic matches upstream v0.5.0.
  Copied byte-for-byte from the already-code-reviewed Phase-19
  `modules/system/tests/concerns/arraysubset/**` analog (NOT re-derived from upstream).
  **Key difference vs the wn-system-module fork:** here the
  `dms/phpunit-arraysubset-asserts` require-dev entry AND the `pieterocp`
  `repositories` VCS block were **present-and-removed** (not already-absent) — both
  excised so the build carries no personal/transient VCS branch (FORK-05). The
  pre-existing `Winter\Storm\Tests\` autoload-dev entry was preserved (merge, not
  replace). MIT LICENSE retained at `tests/concerns/arraysubset/LICENSE`.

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
