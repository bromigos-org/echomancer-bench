## Dependency review for PR #7

Reviewed on 2026-12-28 at head `904d9922f579`. The lockfile updates HTTPX
from 0.28.1 to 0.29.0 and Ruff from 0.17.6 to 0.17.7.
[PR diff](https://github.com/bromigos-org/echomancer-bench/pull/7/files)

**Python compatibility.** HTTPX 0.29.0 requires Python `>=3.10`, which
includes every version in the bench's declared `>=3.12` range. Ruff
0.17.7 requires Python `>=3.7`, which also fits the bench's range. The
bench still requires Python 3.12 or newer.
[HTTPX release metadata](https://pypi.org/pypi/httpx/0.29.0/json) |
[Ruff release metadata](https://pypi.org/pypi/ruff/0.17.7/json) |
[Bench Python requirement](https://github.com/bromigos-org/echomancer-bench/blob/904d9922f5790b24ff977a4d6af7c62d260c8390/echomancer_bench/pyproject.toml#L6)

**PR checks.** Both GitHub Actions runs are successful `pull_request`
runs for PR #7 head `904d9922f579` with `main` at `becc77c40eee`.

- The test job passed locked dependency sync, Ruff lint, Ruff format and
  pytest. The workflow sets up Python 3.13.
  [Test run](https://github.com/bromigos-org/echomancer-bench/actions/runs/49306888833)
- Gitleaks passed the PR commit-range scan and the working-tree scan.
  [Secret Scan run](https://github.com/bromigos-org/echomancer-bench/actions/runs/49306888762)

**Current candidate.** GitHub's merge candidate `65ebc46da2aa` joins
current `main` (`626ada2bf8f6`) with the reviewed PR head. On that
candidate, local locked sync, Ruff lint and format checks, and pytest
passed under CPython 3.12.3 and 3.13.18. Pytest reported 68 passes and one
AnyIO deprecation warning on each interpreter.
[Merge candidate](https://github.com/bromigos-org/echomancer-bench/commit/65ebc46da2aa9a23cef34e20ceeffd27d18cfdcc)

**Merge recommendation.** Both package minimums fit, and the current
candidate passed local checks at the bench's Python floor. GitHub lists
zero check runs for that candidate, and its Forgejo results are
unverified. Confirm the required checks on the candidate that would
land, including Secret Scan, before merging (CR-24).
[Candidate check records](https://api.github.com/repos/bromigos-org/echomancer-bench/commits/65ebc46da2aa9a23cef34e20ceeffd27d18cfdcc/check-runs) |
[Forgejo candidate checks](https://github.com/bromigos-org/echomancer-bench/blob/626ada2bf8f6953441c2e93e955b098286e6d4c4/.forgejo/workflows/lab-checks.yml#L7)
