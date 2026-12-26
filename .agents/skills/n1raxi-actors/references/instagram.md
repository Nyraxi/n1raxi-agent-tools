# Instagram: focused notes

Use for Reel/post URLs, profiles, photo/carousel text, and direct Instagram CDN media. The live
tool schema stays authoritative; this note covers choices, cost controls, and common mistakes.

## Pick the source

- `urls`: a Reel/post URL, a profile URL, or an `@handle`. A profile reads its newest posts.
- `datasetRows`: an array of row objects with `url`, `postUrl`, `link`, or `shortcode`; use for
  links copied from another dataset. `datasetId` reads links from an existing dataset.
- `mediaUrls`: direct Instagram CDN media URLs only; there is no post metadata or caption.
- Prefer one source list to avoid duplicate work.

## Scope and cost

- `maxVideos` defaults to 10 (maximum 500) and caps the whole run, including photo posts.
  `maxReelsPerProfile` defaults to 6; `postedWithinDays` limits profile age. `minViews` skips
  are returned as `filtered_out` and are not charged.
- `maxMinutesPerVideo` defaults to 20; longer videos are `too_long` and are not downloaded.
  `skipPinned` and `skipMusicOnly` avoid unwanted rows.
- `visualDescription` uses one `analysis` event. `analyzeVideo` and `visualDescription` together
  can mean two analysis events. `includeOnScreenText` charges only when text is found;
  `ocrFrames` defaults to 3.
- `includePhotoText` is the switch for photo posts and carousel stills. It uses the
  `on-screen-text` event only when text is found. Profile runs include photo posts only when
  this option is on. `includeOnScreenText` is for video, not photos.
- `speakerLabels` is separately charged. Extra formats, many translations, larger limits, and
  proxy use can add charges. Check live pricing before a paid run.
- `useBrowser` defaults to true: a profile whose posts do not show right away is opened in a
  browser, and `profile-run` is charged only then. `useProxy` defaults to false; turn it on when
  rows come back as `blocked`. Neither is used on the Apify Free plan. `forceRefresh` defaults to
  false, so cached results can be reused.

## Monitoring

`onlyNew` with a stable `monitorGroup` and a scheduled profile run keeps this creator set's
memory separate. Rows report `seenBefore` and `firstSeenUtc`; skipped posts are not charged.
Reuse the same group name in later scheduled runs.

## Output and failures

Ask for the fields needed for the task, then read `get-dataset-items` in pages when full coverage
is required. Check row-level fields such as `error`, `visualDescriptionError`, and
`photoTextError`. Report real gaps; do not treat a successful run status as proof every post
was transcribed.

- `qualityWarning` marks a transcript that may be wrong; the row is free, so say so when you quote it.
  `possible_gap`: the text covers little of a long video. `unclear_speech`: a bad recording, or two
  languages in turn.
- `music_only` and `no_speech` mean that no speech was recognised, not that there is none.
- When `statusMessage` says Instagram showed fewer posts than asked for (`@natgeo 2 of 10`), tell the
  user the profile was not read in full.
