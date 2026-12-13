# YourStoriesLive guides

The public, searchable documentation site for the application, design-system
integration, API contracts and dated AWS experiments.

Published at https://pixeltrendanalytics-devs.github.io/yourstorieslive-guides/.
This is static documentation; it does not host the member application or private packages.

## Current application reference

Reviewed against main-branch source on **13 December 2026**:

- App `4046d496`: redesigned Home, My Life, Preserve, timeline and application shell.
- UI library `b06d6fb`: **UI 2.6.0 / tokens 2.0.0**, consumed as private versioned archives.
- BFF `2140d70`: compatibility APIs plus writing prompts and Answer by voice.

Start with [current application design](content/application-design-revamp.md),
[features](content/application-features.md), [architecture](content/application-architecture.md)
and the [integration guide](content/ui-library-integration-guide.md).
[Delivery and verification](content/delivery-and-verification.md) explains CI and evidence scope.
The [Preserve FRD comparison](content/preserve-something-frd-comparison.md) records remaining product gaps.

The November visual comparison is an **archive of the first integration**, not
screenshots or test results for the December redesign. Source inspection does
not certify the deployed revision, live permissions, visual approval or performance.

## Build and read locally

Requires Node.js 22 or newer.

```sh
npm ci
npm run build
npm run preview
```

These commands generate/serve documentation without running tests. Output is
`dist/`; preview is `http://127.0.0.1:4178/yourstorieslive-guides/`.
For a normal change where checks are requested, `npm run verify` builds and
runs the repository's validation and unit tests. **No tests were run for the
13 December documentation refresh, as explicitly requested.**

## Add or refresh a guide

1. Add Markdown or HTML under `content/` and register it in `guides.json`.
2. Set title, description, category and format. `collection: "Application"`
   places current overview guides first; `featured: true` highlights a visual
   guide; `companion: true` keeps a written counterpart without a duplicate card.
3. Record the actual review date/revisions. Set `historical: true` for archived
   evidence or infrastructure records. A recent metadata edit must not turn old
   screenshots or measurements into current evidence.
4. Update both Markdown and HTML companions when they describe the same topic.
5. Build, review the generated pages and follow the requested verification scope.
   Commit source files; `dist/` is generated, not committed.

HTML layouts are retained. The build adds navigation and historical scope notes.
Markdown gets a readable layout, section navigation and source download. Local
links are rewritten for GitHub Pages project paths. CSS/JS delivery filenames
are content-hashed to avoid stale browser assets.

## Refresh API contracts

`content/api-reference.md` explains workflows; `data/api-catalogue.json` is a
source snapshot. Use a clean, committed BFF checkout with TypeScript installed:

```sh
npm run sync:api -- ../yourstorieslive-api "13 December 2026"
npm run build
```

The extractor reads controllers, DTOs and response models, including multipart
file/form bindings. It does not start NestJS, read environment files, call PHP
or execute requests. Review conditional inputs, examples and the recorded
revision; update the guide's review metadata. Route totals are derived from
the snapshot. The published build needs no BFF checkout. This is a reading
reference, not a live request console.

## Publish to GitHub Pages

Settings → Pages uses **GitHub Actions**. The active workflow is
`.github/workflows/main-pages.yml`. Only main pushes or manual main runs build
and publish; PRs, release/feature branches and tags do not run checks. Retired
workflow filenames/IDs remain disabled; do not restore them.

Normal main publication builds, validates and deploys `dist/`. For an explicitly
requested documentation-only publication without tests, include **`[skip tests]`**
in the main commit message. This skips only the guides validation step while
still building and deploying. It is not GitHub's `[skip ci]`; ordinary future
pushes and manual runs retain validation. See [.github/WORKFLOW_POLICY.md](.github/WORKFLOW_POLICY.md).

GitHub Actions and Vercel have separate execution/usage limits. A successful
Pages publication is not proof that the private application/library pipelines
or a Vercel deployment have run. See the delivery guide for their boundaries.

## Historical visual evidence

`content/ui-library-verification.html` is generated from
`data/ui-integration-verification.json` by `npm run build:ui-verification`.
The original November screenshot assets, revisions, results and dates stay
unchanged. Approved test-account screenshots are in `site/assets/ui-integration/`.
Review annotations/sign-off remain local to the reviewer's browser.

For new comparisons, capture matching content/viewports at explicitly selected
revisions. Record real dates and results; never relabel existing captures. If
validation is authorized, `npm run verify` checks generated HTML and assets.

## Public-content boundary

Only approved documentation and site-building sources belong here. Never add
credentials, environment files, private package archives, signed media URLs,
HARs, database dumps, private billing details or unapproved personal content.
The repo and Pages site are public. App/library source links may require access;
that does not grant public access to their code.

AWS POC and deployment records are retained with historical labels, not presented
as live environment status or current prices. The original guide copies came
from `back-end/guides/` and `yourstorieslive/app-info/`; this repository is the
maintained publishing copy.
