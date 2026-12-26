---
name: n1raxi-actors
description: Use N1raxi Actors through Apify's hosted MCP server for Instagram Reels, YouTube transcripts, app-store reviews, and public Telegram data. Read the live schema and pricing, run the right Actor, and return verified results.
---

# N1raxi Actors

Help the user get the result they asked for, accurately and efficiently.

## Choose the Actor

- Instagram Reels, profiles, photo/carousel text, visual descriptions:
  `n1raxi--instagram-reels-transcript-generator`
- YouTube videos, Shorts, channels, playlists, search: `n1raxi--youtube-transcripts-pro`
- App Store and Google Play reviews: `n1raxi--app-reviews-scraper`
- Telegram channels, groups, posts, comments, word search, media, channel stats and ads:
  `n1raxi--telegram-channel-scraper`

## Workflow

1. Start with the Actor tool's `inputSchema` in the MCP tool list. If the Actor has no tool of its
   own there, read its form with `fetch-actor-details` (`output: {inputSchema: true}`) and start it
   with `call-actor`, by its full name with a slash: `n1raxi/telegram-channel-scraper`.
2. Use `fetch-actor-details` when you need live pricing or details not covered by the tool schema.
   Request only what you need, for example `output: {pricing: true}`. Ask for `description`,
   `inputSchema`, `outputSchema`, or `readme` when they matter for correctness. Reuse the details
   within the task.
3. Check live pricing before the first paid run. If the user has not already approved the spend,
   give a short cost estimate and ask. If they have, proceed.
4. Call the Actor with the fields required for the user's task. Do not reduce the requested scope
   or quality just to lower cost. For a pending run, use `get-actor-run` with `waitSecs`; do not
   start a duplicate run.
5. Read results with `get-dataset-items`. Request the fields and number of rows needed for the
   task, and fetch further pages when complete coverage is required. Keep unused data out of the
   conversation.
6. Read `statusMessage` even when the run `SUCCEEDED`: a run whose input could not be used ends that
   way too, with `Input error:` and what to fix, and usually no rows. Correct the input and run again.
   `Ignored:` names input fields the Actor does not have, so the run did not do what they asked for.
   Take the right names from `inputSchema`, and run again only if the result needs them.
7. Report the real status and result. Explain errors or missing data. Never invent a transcript,
   field, price, or access.

## Rules

- Never ask for or expose API tokens, passwords, cookies, or private URLs in chat, prompts, or
  files. Use the client's configured authentication.
- The Authorization header carries credentials; never put a token in a URL.
- If cost is a concern, explain the tradeoff; do not silently narrow the user's request.

Actor notes (read only the relevant one when needed):
`references/instagram.md`, `references/youtube.md`, `references/app-reviews.md`, `references/telegram.md`.
