# Delivery, CI and verification boundaries

Reviewed: 13 December 2026 · Documentation/operations policy, not a new application test report.

## GitHub Actions runs on main only

Across the reviewed YSL repositories, active automatic workflows use push-to-main triggers and explicit main-branch job gates. PRs, feature/release branches and tags do not run checks. Manual workflows allocate runners only for main. The app's duplicate production-build workflow was retired; library verification and private package creation share a pipeline.

Legacy workflow paths remain as disabled, notice-only placeholders so older branches cannot keep running their old definitions. Do not re-enable those paths, including the old AWS POC deployment controls. Disabling a workflow does not stop AWS resources that were deployed previously.

See the maintained `.github/WORKFLOW_POLICY.md` in each repository. The active guides publisher is `main-pages.yml`; it builds the static site and deploys `dist/` to GitHub Pages. Its normal validation remains enabled unless an explicitly authorized documentation-only commit includes `[skip tests]`.

## This documentation delivery runs no tests

The product owner explicitly requested a no-tests refresh. The update uses source inspection, documentation generation and a static build. It does not run unit tests, Playwright, test/verification scripts or live product/API acceptance. The publishing workflow recognizes `[skip tests]` for this delivery and skips its test-bearing validation step while still building and publishing the documentation.

Do not turn historical test totals into current pass counts. The November comparison's tests, screenshot dimensions and bundle measurements belong to its recorded source/date, not the latest design revamp.

## GitHub quota and Vercel are separate

GitHub Actions compute is shared at the owning account level for private repositories. A main-only policy reduces future branch/PR consumption; it does not replenish an exhausted current-period allowance. A failed job with zero started steps and a billing annotation is not a failed unit test.

Vercel's native Git integration has its own builds and limits. A GitHub Actions quota block does not by itself establish that Vercel is blocked, or that a particular Vercel deployment succeeded. Check the specific deployment's commit and logs. GitHub Pages publishing uses Actions and needs a successful publishing run.

## Private library availability

UI packages are not on public npm. The application retains matching private package archives and checksums before dependency installation. New private Actions artifacts may be unavailable while account usage is blocked; retained approved archives are still installable locally. Never add private package archives or billing-account details to this public repository.

## Review before a release

A release decision should distinguish:

- source implementation and the exact app/library/BFF revisions;
- checks actually executed and their limits;
- designer/product acceptance and unresolved design decisions;
- authenticated write/delete and cross-account permission outcomes;
- current deployment health, configuration and rollback target;
- representative real-device and production performance measurements.

The manual application release packager now runs from main and requires an explicit version, rather than deriving one from a release-branch name. Historical ECS/AWS commands in older guides are not instructions to redeploy current production.
