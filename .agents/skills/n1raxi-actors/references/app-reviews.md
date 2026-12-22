# App reviews: focused notes

The live tool schema stays authoritative. This note covers scope, cost controls, and common
mistakes.

## Scope

- `apps`: an App Store URL or ID, a Google Play URL or package name, or an app name.
  `searchTerms` finds apps by what they do.
- `stores` defaults to both. `countries` matter for App Store reviews because each country has
  its own reviews and ratings. `languages` filters reviews; on Google Play it also selects the
  review language files.
- `appsPerSearch` defaults to 10 (up to 200 on the App Store and 30 on Google Play).

## Limits and cost

- `maxReviews` is per App Store country and per Google Play language, not a total. Only reviews
  that pass the filters count. `0` means the entire history; an empty value defaults to 100.
  Start with a small number.
- `sort` defaults to `newest`. With `from`, newest-first reading stops at that date and is
  fastest. Prefer `stars`, `keywords`/`excludeKeywords`, dates, and `versions` to pulling all
  history.
- `appDetails` defaults to true and adds an app-detail row per app per country; turn it off
  when only review rows are needed.
- Other filters include `developerReply`, `minHelpfulVotes`, `minLength`, and `device` (Google
  Play only).
- Leave notification and connector fields (`telegramBotToken`, `slackWebhookUrl`, `connector`)
  alone unless the user asks for them; they need separate external setup.

## Monitoring

`onlyNew` is for a saved task with a schedule; the first run returns matching reviews for the
scope. `stateName` is only for sharing task memory between tasks; leave it empty normally.
`maxReviews` still applies per run, so choose a window suited to the schedule.

## Output and verification

The run's default dataset contains review rows: `get-dataset-items` with `runId` returns reviews,
and their star value is the `rating` field (not `stars`). App details and per-country statuses are
a separate Apps table: take the `apps` dataset ID from `get-actor-run` and call
`get-dataset-items` with that `datasetId`. Do not judge app details or ratings from the default
review dataset alone. Check per-app errors. A search that matches no app is not the same as an
app with zero reviews.
