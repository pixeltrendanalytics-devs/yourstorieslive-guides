# Media transcription: current paths and limitations

Reviewed: 13 December 2026 · App `4046d4964fff4badddc3ad23c7ccd22ed30afd21`; BFF `2140d704242686e5c208310048722792f4538b0a` · Source inspection only.

The old October note described a separate AWS-owned-media POC. It must not be read as a blanket statement that all new media on current main is stored in S3/RDS or that all transcription is unavailable.

## Main's compatibility media path

Current main retains the legacy-backed media upload/transcription contracts through the BFF. Supported outcomes depend on the selected API implementation, configured media paths, provider availability and the actual upload response. The replacement `MediaNewService` still contains `NOT_IMPLEMENTED` methods; switching media mode is not a complete migration.

Normal story/contribution/media transcription and field-level voice assistance are different operations. A unified Preserve screen does not erase their different destinations and limits. See [media limits](media-upload-limits.md).

## Answer by voice

The current BFF implements authenticated `/api/v1/voice-forms/transcriptions` and `/api/v1/voice-forms/answers` for Preserve form assistance. One route transcribes an audio part of at most 10 MiB; the other interprets one answer for one field. These operations do **not** save the completed form or persist that audio as a gallery asset.

The implementation uses configured AI provider credentials and per-member rate limits. Invalid audio can return 422, unavailable configuration/provider processing can return 503, and rate limiting can return 429. The member reviews the returned value and uses the normal form submission to save it. About me has its own runtime-field request rules.

This is implemented code, not confirmation that an AI key is present in a particular deployment or that a live transcription was performed during this review.

## The historical AWS-owned-media follow-up

The POC stored selected media in private S3 with owned metadata. Its separate proposed asynchronous transcription pipeline requires durable job/status tracking, authorized object reads, retries and protection for member-edited transcript text. That proposal is not evidence that every step is implemented on main.

Keep the [AWS POC record](yourstorieslive-aws-media-poc-record.html) and [legacy media migration guide](legacy-media-pilot-migration-guide.html) as historical design/operation references. Do not send arbitrary S3 UUIDs to a PHP path-based transcriber or duplicate media between storage systems without an explicit migration contract.
