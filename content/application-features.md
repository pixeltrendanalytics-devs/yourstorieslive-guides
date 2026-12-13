# Features and member workflows

Reviewed: 13 December 2026 against application main `4046d4964fff4badddc3ad23c7ccd22ed30afd21` and UI 2.6.0. Status means source implementation, not a fresh end-to-end or deployment certification. No tests were run for this refresh.

## Current navigation

Desktop navigation contains Home, My Life, Timeline, Family tree, Contacts and Gifts & Messages. **Preserve something** is the primary creation action. Phone navigation contains Home, Timeline, Preserve, People and More; other destinations sit under More or within their related screens. Photos and Concierge remain accessible even though they are not separate primary desktop menu items.

## Home

Home (`/home`) replaces the old Dashboard presentation. It combines a personalized hero and memory carousel with My Life tiles, Start here for a new account or Pick up for an existing one, Recent activity, Shared with me and the Concierge launcher. Counts and content depend on actual member/API state; a loading state is not a confirmed zero.

## My Life and profile

My Life combines the member's profile header, In my own words and five linked sections: About me, Advice, Reflections, Photos and My stories. About me opens first. Tabs remain available and scroll sideways on phones, superseding the earlier phone section dropdown. About me uses the latest stage colours and its existing guided-answer/filter behaviour.

Editing profile details, social links and visibility still follows supported backend fields and permissions. A visually complete profile frame does not establish that every proposed social platform has a save contract.

## Preserve something

The chooser offers Story, Advice, Reflection, Photos, About me and an important-date route. Each route reuses its supported domain save contract rather than pretending every item is the same kind of story.

Story, Advice and About me forms preserve their media, validation and audience behaviour. A reflection requires a person, offers Add someone new and follows the existing sharing settings. Important dates use title/date fields. Home links can open a selected form directly with `?from=home` and return Close to Home.

**Answer by voice** is field-level assistance: the browser records a short answer; the BFF transcribes it and interprets a value for review. It does not itself save the completed form. Provider configuration, rate limits and form/field contracts still apply.

See the [Preserve FRD comparison](preserve-something-frd-comparison.md) for explicit gaps, including recorder-duration wording, formats and capabilities that need backend or design decisions. The current 10-minute Preserve recording cap must not be advertised as a completed FRD change.

## Timeline and story viewing

The timeline uses the library's content patterns, opening-book header, life-stage navigation, content cards and detail panels. Full-width presentation is the default; the layout toggle is hidden. Media strips open the selected photo, video or recording, rather than always opening the first photo.

Birth, marriage, death, education, important events, historical events and life stages have differentiated tinted markers, matching dots and line icons. Network events also include divorce, end of marriage and burial with documented fallback mappings. The exact final Figma variants/colours remain a design follow-up.

Contribution actions depend on the viewer's contribution and copy-permission state. The flow can offer Comment now, revision, a request to add a story to the viewer's timeline, or no action as appropriate. A request, owner approval and an actual copied story are different stages.

## Photos and social imports

The library supports media selection, a floating bulk-action bar, month selection, clear selection, filters/sorting, upload and social import. Desktop previews include thumbnail navigation; mobile previews expose compact details rather than permanently occupying the screen with all fields.

Bulk actions distinguish attaching photos to a contact from sharing them with another account. Received shares belong in the receiver's inbox and support approval/denial. Backend-provided sender names are display data; IDs should not be guessed into names.

Deletion can affect linked stories or contacts, so impact confirmation must precede removal. Successful feedback alone is not persistence evidence. Original-media availability can depend on configured origins and signed/temporary delivery, independently of card layout.

## Contacts and member pages

Contacts provide search, sorting/filtering, detail views, editing and photo association/import. The contact-photo limit remains **10**, including existing photos plus pending additions. Member pages expose allowed stories, chapters, photos and reflections; deletion/moderation actions depend on authorship and permissions.

Responsive contact and photo viewers keep domain behaviour in application adapters. A reusable library component does not fetch the member's data or decide visibility.

## Family tree

The family-tree page is `/ancestry`. Responsive views include a mobile circle/legend presentation and numbered partners and children. The application owns family relationships, data access and visualization geometry; library components/tokens own reusable presentation. Invitation/sharing acceptance is a separate backend workflow.

## Alerts, Gifts & Messages and Concierge

The header bell opens the library Alerts panel introduced in UI 2.5.0; `/notifications` remains a full page. Navigation targets and mark-read behaviour are application-owned.

Gifts & Messages and Concierge have visible entry points and some implemented UI/flows. This guide does not certify scheduled delivery, executor decisions, appointment fulfilment or subscription entitlements simply because their screens or launcher exist.

## Accounts, themes and language

Sign-in, sign-up, password recovery and configured social login continue through the BFF. Account/profile completion can gate access to member features. The redesigned authentication frame includes a compact footer and current success wording. Light/dark selection uses the shared theme provider; nine UI locales remain configured.

## A source-based demonstration sequence

1. Open Home and explain real counts versus loading placeholders.
2. Open About me in My Life, then change a section and compare phone navigation.
3. Enter Preserve and show a representative form and Answer by voice entry point.
4. Open the timeline and distinguish a content card, an event marker and its detail panel.
5. Open Photos/Contacts and explain association versus receiver approval.
6. Open Family tree and Alerts, then describe remaining backend/design acceptance boundaries.

This is a demonstration outline, not a claim that those steps were executed during this documentation update. See [architecture](application-architecture.md), [design revamp](application-design-revamp.md) and [delivery policy](delivery-and-verification.md).
