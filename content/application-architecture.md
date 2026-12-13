# Application architecture: current web, library and BFF

Reviewed: 13 December 2026 · Application `4046d4964fff4badddc3ad23c7ccd22ed30afd21`, library `b06d6fb1e76cb02ce798295e1f8d9569dfe1be17`, BFF `2140d704242686e5c208310048722792f4538b0a` · Source inspection, not runtime acceptance.

YourStoriesLive's web redesign is on application main. It uses **Next.js 16, React 19, TypeScript, UI 2.6.0 and tokens 2.0.0**. The reusable design system and the PHP-to-BFF migration are different architectural concerns: adopting the new presentation does not automatically replace legacy business services.

## Request and rendering boundaries

```text
Browser: forms, navigation, Redux, recording and feedback
  → Next.js feature screens and framework/domain adapters
  → configured browser API client
  → NestJS BFF: authenticated REST, DTO validation and orchestration
       → PHP adapters for established legacy business operations
       → configured AI providers for writing prompts and voice-form assistance

Images → Next Image/runtime optimizer → permitted media origin
```

Application API calls originate in the browser and target the configured BFF. There are no Next.js API proxies to reintroduce. Media display, maps/places and runtime translation have explicitly configured delivery paths; not every browser request passes through NestJS.

## Frontend organization

| Layer | Owns |
| --- | --- |
| `app/` | Thin App Router pages, route groups and layout composition |
| `src/features/` | Home, My Life, Preserve, timeline, family tree, contacts and other domain screens |
| `src/components/` | Application adapters and compositions; no reverse dependency on feature modules |
| `src/store/` | Redux store, slices, selectors, providers and application state |
| `src/lib/api/` | Typed browser clients, response/error handling and BFF service functions |
| Private UI/tokens packages | Reusable controls, patterns, typography, spacing, colours, themes and responsive presentation |

React Hook Form/Zod support forms. API state remains distinct from UI selection state, and loading placeholders must not masquerade as a confirmed zero or another member's identity.

The shared navigation now starts at **Home (`/home`)**. My Life links to About me at `/profile/your-life`; Preserve starts at `/preserve`. The historical Dashboard screenshots do not describe the current navigation. The [design-revamp guide](application-design-revamp.md) maps current journeys and entry points.

## Theme, images and localization

`DesignSystemProvider` is the client integration boundary. The root layout uses `getDesignSystemRootAttributes`; the server and client share the cookie-derived initial light/dark theme. Inter and Literata are host-loaded fonts, while sizes and roles come from the library.

The application uses Tailwind 4 with the library's `theme.css` and an explicit scan of the installed distribution. Next Image/Link remain application adapters. Reusable local styling is not a second design system; documented geometry such as safe areas, sticky/virtualized layouts and rich media remains product-specific.

Nine UI locales are configured: English, Hindi, Tamil, Korean, Chinese, French, Spanish, German and Japanese. UI messages, editorial content and member-authored text have separate translation paths and coverage.

## Runtime and hosting

The application still uses **`output: 'standalone'`**, not a fully static Next.js export. Request locale/theme handling, routing and optimized images retain server responsibilities. This documentation site is a separate static GitHub Pages build.

Vercel's native Git builds and GitHub Actions checks are separate execution systems. The retained private UI archives let `npm ci` install the approved library without downloading from public npm or waiting for a fresh Actions package build.

The [AWS POC record](yourstorieslive-aws-media-poc-record.html) describes a historical experiment, not evidence of today's production infrastructure. Branch-only AWS deployment workflows have been retired under the main-only CI policy; disabling a workflow does not stop resources it previously created.

## BFF and legacy compatibility

The NestJS 11 BFF groups identity, profile, contacts, ancestry, entities, contributions, media, media shares, life-story answers, reflections, notifications, access links, social import, support, writing prompts and voice forms behind REST contracts.

A typical legacy-backed operation follows controller/DTO validation → authenticated context → facade/contract → PHP adapter → explicit response mapping. The BFF normalizes legacy quirks such as business failures returned with HTTP 200, mixed identifier formats and date sentinels.

`API_MODE` and per-module configuration select implementations. Main's replacement identity and media service files still contain `NOT_IMPLEMENTED` methods; setting a new mode does not complete them. Writing prompts and voice forms have their own BFF-owned provider integration and must not be described as PHP skeletons.

Frontend validation improves usability. Server authorization, validation and the upstream business result determine whether a change is allowed and persisted. Redux and a success toast are not proof of durable storage; read-back and relationship acceptance remain separate work.

## Media and API reference

Legacy-backed uploads retain destination-specific limits and references. A unified Preserve chooser does not mean one server storage destination. The AWS-owned-media pilot and its proposed transcription pipeline must not be confused with current main's compatibility path or short Answer by voice calls.

See [upload limits](media-upload-limits.md), [transcription scope](media-transcription-current-limitation.md), and the [API reference](api-reference.md). Its catalogue is generated from the reviewed BFF source; it is not live endpoint verification.

## Review boundaries

This documentation refresh ran no tests and made no application, PHP, database, cloud-resource or provider changes. Product acceptance, cross-account/write/delete checks, deployment verification, real-device coverage and measured production performance remain separate from source inspection.
