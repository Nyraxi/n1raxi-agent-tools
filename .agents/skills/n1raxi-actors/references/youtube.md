# YouTube: focused notes

The live tool schema stays authoritative. Use this note for source choice, cost controls, and
common failure modes.

## Sources

- `videoUrls`: one video URL or ID per row; does not expand channels or playlists.
- `channelUrls`, `playlistUrls`, and `searchQueries` expand to one row per video up to the
  per-source cap. `searchQueries` takes plain search text, not URLs.
- For a cheap inventory first, use `listOnly: true` (no transcript text); set
  `listOnlyTracks: false` for listing metadata only. Then transcribe only chosen videos.

## Scope and cost

- `maxVideosPerSource` defaults to 25 per channel, playlist, or query; `maxTotalVideos` defaults
  to 1000. Raise them deliberately.
- `outputMode` is `flat` by default, `nested` for grouped objects, or `compact` for text and key
  metadata. Also trim optional metadata flags and `includeWords` when they are not needed.
- `audioFallback` defaults to false. Whisper is used for videos with no usable caption track and
  is charged per started audio minute. `asrMaxSeconds` defaults to 10800; `maxDurationSecs` can
  cap cost. Use `transcriptType` and `captionFallback` when caption policy matters.
- `allLanguages` is false by default. Turning it on emits one row per language in `languages`
  and multiplies rows and charges; it needs at least one language. Use `translateTo` for one
  target language.
- `includeWords` defaults to false and adds processing and proxy traffic. `outputFormats`
  defaults to `text`, `srt`, `vtt`; request only the formats needed.
- `cacheTtlDays` defaults to 90; 0 disables the transcript cache and can raise repeat cost.
  `onlyNew` has its own persistent delivery memory independent of cache TTL; the first run
  processes all. `stateName` optionally names that memory for ad-hoc runs; saved tasks are
  isolated automatically. `negativeCacheDays` defaults to 7. `maxRunSeconds` defaults to 3300.

## Output and verification

The transcript is `text` in `flat` rows and `transcript.text` in `nested` and `compact` ones (the
title: `title` or `video.title`). `get-dataset-items` skips a name in `fields` that the rows do not
have, without an error.

Check rows for no-caption or error status instead of assuming a transcript exists, and report
partial coverage. `no_speech` means that Whisper recognised no speech, not that there is none.
`caption_warning` marks text that may be wrong and says why; `unclear_minutes` counts the minutes
whose words could not be confirmed, and their transcription is free.

A filter that excludes every video still ends `SUCCEEDED` with one diagnostic
row (`status: error`, `error.type: no_videos`, no transcript and no video row). The excluded-video
counter is not on that row: read `filtered` from the `SUMMARY` key-value record (it can be greater
than 1 when several videos were excluded); do not present that diagnostic as a transcript.
`includeChannelSummary` adds one summary row per channel
without another transcript charge. Read datasets with `get-dataset-items` and paginate for full
coverage.
