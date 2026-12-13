# Preserve something: FRD compared with the app

Reviewed 13 December 2026 against `yourstorieslive` main (`6a1a0db8`).

There is no single FRD page for Preserve something. Its requirements are spread across several FRD modules, and the analyst's gap analysis maps them in section B (rows P-01 to P-16) together with the product lead's decisions.

- Gap analysis, Home and Preserve something (desktop): Confluence `YSLFRD` page `42729481`
- 4.2 Capture Engine (CAP): page `18350091`, which covers recording, uploads, formats and plan limits
- Related modules: 4.3 YourTimeline `18153474`, 4.4 YourProfile `18153482`, 4.5 Reflections `18513923`, 4.6 Advice `18284580`, 4.7 YourPhotos `18317337`, 4.9 Collaboration and Sharing `18415629`

The comparison reads the app's code and English strings. It was not a click-through on a running app.

## Matches the FRD

| Row | Requirement | In the app |
| --- | --- | --- |
| P-01 | Add a story, advice, a reflection, photos, an important date and About me | The chooser offers all six |
| P-09 | Import from Facebook, Instagram and Pinterest; only chosen items are imported | The photo drawer lists Upload new, YourPhotos, Facebook, Instagram and Pinterest |
| P-11 | Advice helper text "Keep it brief, about 1 to 2 sentences" | Shown as written |
| P-12 | A reflection is about one required person, with "Add someone new" | Person is required; Add someone new is offered |
| P-14 | Per-person "allow copy" when asking contacts | "Let them add a copy to their own timeline" per person |
| P-15 | An important date is a date and a title (people removed, per the product lead) | Title and date only |

## Differs, and can be fixed in the app alone

| Row | FRD or decision | In the app |
| --- | --- | --- |
| P-03 (FR-CAP-C2) | Recorder hint: stories "about 5 minutes", reflections "about 3 minutes", with no hard stop | Before recording, every type says "Recordings can be up to 10 minutes" (a 10-minute cap). "About 5 minutes" appears only after a recording is saved, and reflections never show 3 minutes |
| P-05 (FR-CAP-C4) | Show accepted formats before choosing: JPG, PNG, HEIC; MP4, MOV, AVI, WMV; PDF | "JPG, PNG, WebP, HEIC, MP4, or MOV". AVI, WMV and PDF are missing, and WebP is extra |
| P-16 (FR-TL-C5) | Edit a story and add a part 2 | Edit story exists. The code states that "Add a part 2" and "Who can see this" are not offered yet |
| M-06 (FR-PR-C1) | About me: no 50-word limit, show a hint such as "A few sentences is plenty." | No such hint |

## Differs, but needs plans in the API first

Plans are not set up yet, so every member is on the free limits in the UI library's `docs/timeline-media-rules.md` (3 photos and 1 video or audio per entry).

| Row | FRD | In the app |
| --- | --- | --- |
| P-04 (FR-CAP-C3) | Main video size by plan: Starter 300 MB, Premium 500 MB | Not shown or enforced per plan |
| P-06 (FR-CAP-C5, C6) | Media per story by plan: Starter 3 photos and no video; Premium 20 photos and 2 videos; family and Concierge variants. The limit message names the limit and offers an upgrade | 3 photos and 1 video or audio for everyone ("Max 1 video/audio per story"). This conflicts with Starter's "no video". No upgrade path |
| P-08 (FR-TL-C4) | The 11th Starter story is blocked with a limit message | Not built |
| P-10 (FR-PH-C6) | Starter holds 25 photos in total | Not built |

## Not checked yet

| Row | Why |
| --- | --- |
| P-07 (FR-CAP-C7, C9) | Upload progress exists ("Uploading your recording…"). Failure and retry wording, and the Uploading, Processing, Transcribing steps, were not checked. The design is still pending with the designer |
| P-13 (FR-COL-C3) | "Only show it to some people" was not traced through the audience step |

## Open items in the gap analysis

P-03 and P-04 have no status yet (the prototype is to be updated by the designer). P-07 is waiting on design.
