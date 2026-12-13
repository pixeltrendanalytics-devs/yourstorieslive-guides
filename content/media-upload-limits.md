# Media upload and recording limits

Reviewed: 13 December 2026 · App `4046d4964fff4badddc3ad23c7ccd22ed30afd21`; BFF `2140d704242686e5c208310048722792f4538b0a` · Source inspection, no uploads or tests performed.

The redesign centralizes entry points in Preserve and My Life, but keeps destination-specific server contracts. The UI often labels binary byte limits as MB; the table uses MiB (`1024 × 1024` bytes).

| Area | Destination / route | Frontend limit | BFF limit | Scope |
| --- | --- | ---: | ---: | --- |
| Photos library / Preserve photos | `photo_gallery` | 200 MiB | 200 MiB | Media-gallery upload |
| Story audio/video | `story` | 300 MiB | 300 MiB | Story media, including recordings |
| Advice / About me / life-answer media | `user_liking` | 300 MiB | 300 MiB | Life/profile-answer media |
| Reflections | `network_data` | 300 MiB | 300 MiB | Reflection recording |
| Story contributions | `entity_contribution` | 300 MiB | 300 MiB | Contribution media |
| Member profile photo | `user_profile` | 20 MiB | 200 MiB | UI is deliberately stricter |
| Contact profile photo | `contact_photo` | 20 MiB | 200 MiB | Separate from contact gallery photos |
| Answer by voice | `/api/v1/voice-forms/transcriptions` | Field-specific recording UI | 10 MiB audio | Temporary form assistance, not a normal library upload |

## Counts and transport

A contact's photo collection permits **10 photos**, counting existing photos plus pending additions. This is a count limit, not a 10 MiB size limit. Contact avatar upload is a separate destination from adding photos to a contact.

Normal media uploads use transport chunks with a default ceiling of 20 MiB. `NEXT_PUBLIC_MEDIA_UPLOAD_CHUNK_MB` can lower that ceiling for the target host; a chunk size is not the maximum total file size. Match hosting request-body limits and BFF configuration when deploying rather than assuming a particular environment's value.

## Live recording

The shared recorder accumulates byte size and, when a byte limit is supplied, stops at approximately **95%** to leave room for the final chunk/container metadata. For a 300 MiB destination that is approximately 285 MiB. The completed recording remains available for preview and upload.

The current Preserve recorder additionally enforces **10 minutes**. Do not reuse the old claim that there is no time cap. This differs from the proposed FRD guidance of roughly five minutes for stories and three for reflections; see the [Preserve comparison](preserve-something-frd-comparison.md).

Answer by voice has a distinct small-audio contract. The BFF accepts WebM, Ogg, MP4, MPEG/MP3, WAV and x-WAV audio up to 10 MiB for one spoken answer. It returns text/field assistance and does not save a media-library asset or submit the completed form.

## Source locations

- App: `src/lib/api/services/media-upload/media-upload.ts`.
- Shared recorder: `src/components/ui/use-media-recorder.ts`.
- Preserve duration: `src/features/preserve/tell-it/use-preserve-recorder.ts`.
- BFF legacy destinations: `src/modules/media/legacy/media-upload-legacy.model.ts`.
- Voice assistance: `src/modules/voice-forms/voice-forms.constant.ts` and its controller.

These are application/transport contracts, not a claim that all subscription-plan quotas or every advertised file format are implemented. Backend validation and the selected environment still apply.
