# GitHub Actions policy

Automated checks and builds run on pushes to `main` only. Pull requests,
feature/release branch pushes and tags do not run checks. Manual workflows,
where available, allocate runners only for `refs/heads/main`. Tests, coverage
thresholds and production validation normally remain enabled on main and available locally.

For an explicitly requested documentation-only publication without tests, a main
commit containing `[skip tests]` skips the guides validation step while still
building and publishing GitHub Pages. This is not `[skip ci]`. Ordinary pushes
and manual main runs retain validation; this exception applies only to this
repository, not to application or library release checks.

The `main-*.yml` files contain the active workflows. Legacy filenames remain
as notice-only placeholders with no automatic triggers and main-only manual
job gates. Their GitHub
workflow IDs are disabled, including branch-only AWS POC workflows, so existing
branches cannot keep executing their old definitions. Keep these placeholders;
GitHub cannot explicitly disable a deleted workflow. Do not re-enable legacy
workflows or restore their previous contents. This does not
stop or destroy infrastructure that those workflows previously deployed.

| Event                                      | Result                                  |
| ------------------------------------------ | --------------------------------------- |
| Push to main                               | Run matching automated workflows        |
| Push to feature/release branch             | No checks                               |
| Pull request, including one targeting main | No checks                               |
| Tag push                                   | No checks                               |
| Manual run on main                         | Run, when supported by that workflow    |
| Manual run on another branch               | Jobs skipped before allocating a runner |

CI concurrency cancels superseded runs where safe. Publishing workflows keep
their existing serialization to avoid interrupting a deployment. CI-only
changes can be checked with `actionlint .github/workflows/*.yml` and an event/
branch policy check; application runtime behavior is unchanged.
