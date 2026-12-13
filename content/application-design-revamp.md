# Application design revamp: current experience

Reviewed: 13 December 2026 · Current main-branch source review · No tests or new screenshot captures were run for this documentation update.

The application has moved beyond the first UI-library integration. Main now uses **UI 2.6.0 and tokens 2.0.0** and the redesigned Creator Flow. The November comparison is an archive of that earlier migration, not an illustration of today's application.

## What members see now

| Area | Current experience | Main entry point |
| --- | --- | --- |
| Home | Personalized hero, memory carousel, My Life tiles, Start here or Pick up, Recent activity and Shared with me; a Concierge launcher | `/home` |
| Main navigation | Home, My Life, Timeline, Family tree, Contacts and Gifts & Messages, with Preserve something as the primary creation action | Shared application shell |
| Phone navigation | Home, Timeline, central Preserve action, People and More | Shared bottom bar |
| My Life | Profile header, In my own words and five linked sections; About me is first. Section tabs scroll horizontally on phones | `/profile/your-life` |
| Preserve something | Five content tiles—Story, Advice, Reflection, Photos and About me—plus Add an important date | `/preserve` |
| Timeline | Opening-book artwork, stage navigation, library content cards and detail panels, type-specific tinted markers with matching dots and line icons. Full-width view is the default; the layout toggle is hidden | `/yourtimeline` |
| Photos | Media library, selection and bulk actions, social import, contact assignment and incoming-share approvals; desktop gallery navigation and compact mobile details | `/photos` |
| Family tree | Responsive family visualization, including the phone circle/legend and numbered partner/child presentation | `/ancestry` |
| Alerts | The bell opens the library Alerts panel; the full notifications page remains available | `/notifications` |
| Authentication | Library shell, fields and states, current success wording and a compact sign-in footer | `/sign-in`, `/sign-up` |

The redesign preserves the BFF/PHP operation boundary. A new screen or component is not evidence that a backend feature, subscription capability or future-delivery service is complete.

## My Life sections

About me, Advice, Reflections, Photos and My stories are parts of one profile frame. The member's profile data supplies the header and personal description. Library `ProfileHeaderCard`, `OwnWordsCard` and `SegmentedNav` provide presentation. UI 2.6.0 adds the stage colours used by About me. Do not replace the current phone tabs with the older section-dropdown design described in earlier commits.

## Preserve journeys

- Story, Advice and About me have their own forms and existing save contracts.
- A reflection requires a person and offers Add someone new. Its save flow follows existing sharing settings rather than adding an extra audience screen.
- Photos reuse the media library, upload and social-import capabilities.
- Important dates use the dedicated title/date form.
- Home can link directly to a form with `?from=home`; Close returns to Home instead of sending the member through a chooser they did not open.
- Answer by voice transcribes and interprets an individual field through authenticated BFF routes. The member still reviews and submits the form to save it.

The current Preserve recorder has a **10-minute cap**, alongside the file-size stop. This is an implementation detail, not an assertion that every FRD recording-duration requirement is met. See the [Preserve FRD comparison](preserve-something-frd-comparison.md).

## Design-system ownership

The private library owns reusable presentation, tokens, responsive component behaviour and interaction primitives. It follows shadcn conventions, Radix primitives and Tailwind CSS. The application owns routing, translations, form/state orchestration, permissions and Next Image/Link integration. The old application kitchen sink remains removed; Storybook is the shared catalogue.

The December 2.0 token reconciliation supersedes the old blanket statement that every Figma read is quota-blocked. Specific unanswered choices remain tracked in the library's designer questions, including timeline marker variants/colours and the exact Life stage line icon. Do not claim complete designer acceptance from a merged commit.

## Evidence and deployment status

| Source | Reviewed revision |
| --- | --- |
| Application | [4046d4964fff4badddc3ad23c7ccd22ed30afd21](https://github.com/pixeltrendanalytics-devs/yourstorieslive/commit/4046d4964fff4badddc3ad23c7ccd22ed30afd21) |
| UI library | [b06d6fb1e76cb02ce798295e1f8d9569dfe1be17](https://github.com/pixeltrendanalytics-devs/yourstorieslive-ui/commit/b06d6fb1e76cb02ce798295e1f8d9569dfe1be17) |
| BFF | [2140d704242686e5c208310048722792f4538b0a](https://github.com/pixeltrendanalytics-devs/yourstorieslive-api/commit/2140d704242686e5c208310048722792f4538b0a) |

Source inspection establishes what is implemented in these revisions. This refresh does not certify the deployed Vercel revision, live PHP/AI provider outcomes, end-to-end permissions, production performance or every Figma state. The [November visual archive](ui-library-verification.html) retains its original dates and measurements.

## Related reading

- [Application architecture](application-architecture.md)
- [UI-library integration](ui-library-integration-guide.md)
- [Features and member workflows](application-features.md)
- [Delivery and CI policy](delivery-and-verification.md)
