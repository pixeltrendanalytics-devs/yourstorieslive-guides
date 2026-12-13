# Integrating the current YourStoriesLive design system

Reviewed: 13 December 2026 · Application `4046d4964fff4badddc3ad23c7ccd22ed30afd21` · Library `b06d6fb1e76cb02ce798295e1f8d9569dfe1be17` · Source review; no tests run for this update.

The application is already integrated and redesigned on main, using **UI 2.6.0 / tokens 2.0.0**. It is no longer the November feature-branch candidate described in older guides. Read the [current design-revamp guide](application-design-revamp.md) for the Home, My Life, Preserve and timeline experience. The [November visual archive](ui-library-verification.html) retains its original capture dates and historical versions.

## Version and ownership contract

| Item | Current reviewed source |
| --- | --- |
| React package | `@yourstorieslive/ui` 2.6.0 |
| Tokens | `@yourstorieslive/tokens` 2.0.0 |
| Library revision | `b06d6fb1e76cb02ce798295e1f8d9569dfe1be17` |
| Application revision | `4046d4964fff4badddc3ad23c7ccd22ed30afd21` |
| Approved distribution in the app | `vendor/yourstorieslive-ui/`, its manifest/checksums, archives and lockfile |
| Component catalogue | [Storybook](https://yourstorieslive-ui.vercel.app); inspect the deployed revision separately |

The source repositories and packages remain proprietary. Do not publish to public npm, copy private archives into this public guides repository, or treat a public Storybook URL as package access.

## Obtain and install a matching private build

Use retained approved archives from the private application checkout or a **successful, matching** `main-ci.yml` Actions run in the private UI repository. The workflow is named **CI and downloadable packages**. Do not use the retired `build-packages.yml` workflow for new releases.

```sh
# Find a successful main build, then inspect its exact source revision.
gh run list --repo pixeltrendanalytics-devs/yourstorieslive-ui   --workflow main-ci.yml --branch main --status success

# Replace RUN_ID with the reviewed build, not simply any latest run.
gh run download RUN_ID --repo pixeltrendanalytics-devs/yourstorieslive-ui   --name yourstorieslive-design-system --dir vendor/yourstorieslive-ui

cd vendor/yourstorieslive-ui
shasum -a 256 -c SHA256SUMS
cd ../..
npm install ./vendor/yourstorieslive-ui/yourstorieslive-ui-2.6.0.tgz   ./vendor/yourstorieslive-ui/yourstorieslive-tokens-2.0.0.tgz
npm run verify:ui-artifacts
```

Use `sha256sum` on Linux. Compare the manifest's source commit and versions before installation. A successful older run may not contain 2.6.0. If GitHub's allowance prevents a new build, preserve the approved private archives already retained with the app, or follow the library's documented local private packaging procedure; do not fetch an unpublished package from public npm.

Actions archives expire after their retention period. Keep the selected archives, manifest, checksums and lockfile in an approved private repository/store so `npm ci` remains reproducible independently of future Actions availability.

## Provider, theme and fonts

The library combines shadcn conventions, Radix primitives and Tailwind CSS. The host loads Inter and Literata; shared font roles, colours, spacing, radii, shadows and sizing come from the library.

The Tailwind 4 host imports the token/theme entry and scans only its intended sources:

```css
@import 'tailwindcss' source(none);
@source '../src';
@source './';
@import '@yourstorieslive/ui/theme.css';
@source '../node_modules/@yourstorieslive/ui/dist';
```

These paths match `app/globals.css`. Non-Tailwind hosts instead load the compiled `@yourstorieslive/ui/styles.css`. Do not load both CSS delivery modes.

The server uses `getDesignSystemRootAttributes` from the public `design-system-root` entry. The client imports `DesignSystemProvider` from `@yourstorieslive/ui/design-system-provider`. In YSL, its adapter passes:

```tsx
<DesignSystemProvider
  brand="ysl"
  locale={locale}
  direction={siteConfig.direction}
  defaultTheme={initialTheme}
  onThemeChange={saveThemePreference}
  enableSystem={false}
  storageKey={false}
  notifications={false}
>
  {children}
</DesignSystemProvider>
```

Locale, theme cookie, preference persistence and translated notifications remain application concerns. The server/client initial theme must agree. This setup does not turn the application into a static Next.js export.

## Compose from public component entries

Use modular imports such as `@yourstorieslive/ui/button`, `profile-header-card`, `segmented-nav`, `timeline-marker`, `story-media`, and the documented component-specific entrypoints. Consult the package's current exports rather than guessing an internal path. The application retains Next Image/Link in slots or render callbacks and uses `asChild` where supported.

Do not import library source, `dist` runtime internals or Storybook stories. The CSS scan of the installed distribution is build configuration, not permission to import internal JavaScript. Storybook is the shared catalogue; the removed application kitchen sink should not return.

| Library owns | Host/application owns |
| --- | --- |
| Tokens, typography, spacing, colours, themes and responsive presentation | Routing, SEO, locale messages and analytics |
| Cards, fields, dialogs, navigation, alerts, timeline and photo patterns | API calls, forms, validation, permissions and Redux |
| Accessible reusable interactions and framework-neutral slots | Next Image/Link, optimized asset delivery and domain dates |
| Component states and documented variants | Upload destinations, recording, transcription and request ordering |

Documented rich-content, sticky/safe-area, visualization and virtualized geometry can remain application-specific. Reusable presentation should be added to the library rather than duplicated as local custom styles.

## December design changes

Tokens 2.0.0 reconcile the December design-system review, including paragraph-large/monospace roles, letter spacing and removal/mapping of code-only colour roles. The recorded theme uses light primary `#50308F`, dark primary `#DCD4FF`, 44px default controls, 12px control radius and 16px cards.

Later UI releases supply the redesigned shell, Home/My Life/Preserve patterns, media strips and coloured timeline markers. UI 2.5.0 updates Alerts; 2.6.0 supplies the About me stage colours and phone My Life tabs. Some specific choices remain tracked in the library's designer questions. Do not repeat the old blanket claim that fresh Figma access is unavailable, or infer universal Figma approval from code coverage.

## Upgrade and review procedure

1. Read the library's current component contract and source revision.
2. Implement reusable visual changes in the library first and produce a versioned private build.
3. Verify the archive/manifest and update app archives, dependencies and lockfile together.
4. Preserve domain handlers, request counts, validation, permissions and media optimization.
5. Remove replaced local presentation in the same change and document genuine engine exceptions.
6. Follow the requested verification scope and record what actually ran. Normal acceptance includes types, lint, unit/browser checks and frozen route/CSS budgets; none were run for this documentation refresh.
7. Treat visual approval, functional permissions, deployed version and production performance as separate evidence.

GitHub Actions now runs automatic checks on main only. PRs and feature/release branches are not pre-merge validation gates. The baseline branch is historical: use an explicitly selected rollback revision and its matching private archives, not an assumption that a live Vercel URL still serves November's design.

See [delivery and verification](delivery-and-verification.md), [architecture](application-architecture.md), [current features](application-features.md), and [the historical visual archive](ui-library-verification.html).
