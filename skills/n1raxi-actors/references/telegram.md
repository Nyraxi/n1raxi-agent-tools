# Telegram: focused notes

The live tool schema and README stay authoritative. Use this note for scope, cost controls, and common
mistakes.

## Where posts come from

- `channels`: public channels or groups in forms such as `durov`, `@durov`, `t.me/durov`, or a full
  link. A link to one post returns that post. Public channels without a web preview and public groups
  whose history is hidden from non-members can still be read when available.
- `searchChannels` finds up to 20 matching public channels per entry; `searchMinSubscribers` filters
  them. `hashtags` searches all public Telegram channels for posts with the tag.
- `searchWords` searches for words or phrases inside the channels and groups listed in `channels`; it needs at
  least one channel there. It can find older posts beyond the newest batch and returns them in addition
  to the channel feed, with exact views and forwards and `foundBy`. `maxPostsPerChannel` also caps the
  posts per search. Do not confuse `searchWords` with `keywords`: `keywords` filters the posts read
  from the channels, while `searchWords` uses Telegram's in-channel search and can reach older posts.
- For words in a busy group prefer `searchWords`: `keywords` checks the messages of the depth or
  period asked, mostly one by one, which can take minutes, while `searchWords` asks Telegram for the
  matches. Search a hashtag as its own entry.
- `keywords`/`excludeKeywords`, `from`/`to`, `languages`, and `content` filter posts. `searchDepth`
  defaults to 1000 when filters are set without `from`; with `from`, the entire date range is searched.
- `output` defaults to `full`; `compact` has about 15 columns per post for lower token use. Request
  `formattedText` only when Markdown or HTML is needed; plain text is always returned.

## Fidelity and statuses

- Posts can carry exact views and forwards, reactions (including custom and paid), media types and
  durations, polls, link previews, replies, buttons, comments, and ad detection. Channels
  whose public web preview is off and posts the web shows only as a placeholder are completed when
  possible. Related channels without a public web preview can be profiled and read too.
- Check the `status` rows. `preview_disabled` means the input could not be read this run and can be
  temporary; retry later instead of treating it as an invalid input. `partial`, `limit_reached`,
  `depth_reached`, `timed_out`, `restricted`, `left_out`, and `duplicate` qualify what was returned.
  Report them rather than treating a successful run as complete coverage.
- `foundBy` is set on posts newly found by `searchWords`/`hashtags`; a post already returned by its
  channel feed is not repeated.

## Cost and useful controls

- `maxPostsPerChannel` caps posts; with filters, only matching posts count. Set it for first runs.
  `searchDepth` also limits how many posts are checked.
- `ads` defaults to `include`; narrow it if ads are not wanted. `forwards` defaults to include.
- `exactCounts` defaults to false; exact views and forwards cost more. Posts found by `searchWords` and
  hashtags, and posts completed from a placeholder, already carry exact numbers.
- `comments: count` adds the count to each post; `comments: all` adds one row per comment (cap it with
  `maxCommentsPerPost`).
- `downloadMedia` saves photos, videos, voice messages and stickers, including large/app-only videos
  the web page cannot play. It is charged per started 50 MB (50,000,000 bytes) for each saved file;
  use it only when the user wants the files. A failed download is not charged.
- `profiles` defaults to false and adds profile rows; `profilePosts` defaults to 50. Related channels
  and posts expand coverage. `relatedPosts` also reaches channels whose public web preview is off.
- On the Apify Free plan, extended Telegram data has a limited daily allowance per Apify user and
  resets at 00:00 UTC. It covers exact views and forwards, comments, channels without a public web
  preview, groups with hidden history, `searchWords`, hashtags, similar channels, media downloads
  and related channels. The allowance is separate per kind of request: using exact views does not
  use up the comments or search allowance. Public web data remains available in every run. If the
  allowance is used, the run returns public web data and a `partial` status row explains it; do
  not retry expecting that extended feature to work again that UTC day. Paid plans include extended
  data in every run, within the normal run and daily limits.
- `automaticProxy` defaults to true and is recommended. It applies only to public web pages; posts and
  media read when a page is hidden or shows only a placeholder are not disabled by turning it off.
  Notification fields (`telegramBotToken`, `telegramChat`) and connectors are unrelated to extraction
  unless asked.

## Monitoring

`onlyNew` is for scheduled runs. The first run returns the latest posts; later runs return only new
posts, oldest first. `stateName` only shares memory between tasks; leave it empty normally.
`watchChanges` checks recent posts for deletions and edits and returns `change` rows; `watchHours`
defaults to 24. It also works for channels whose public web preview is off. It reports text, link and
media-list edits; replacing a file with the same kind, duration and title is not distinguishable.
`trackPosts` and the ad-tracking options add rows and cost.

## Verification

Read with `get-dataset-items` and paginate for full coverage. Report missing channels, partial results,
and row-level statuses instead of treating a successful run as complete coverage. If `searchWords` is
given without any channel in `channels`, the Actor returns an input error naming both fields.
