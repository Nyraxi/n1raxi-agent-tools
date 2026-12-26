# N1raxi agent tools

MCP connection for four public N1raxi Actors on Apify. An AI client can read an Actor's input
schema and pricing, run it, and read the resulting dataset from one server. N1raxi is an
independent developer; Apify hosts the Actors and the MCP server.

## Server URL

```text
https://mcp.apify.com/?tools=fetch-actor-details,n1raxi/instagram-reels-transcript-generator,n1raxi/youtube-transcripts-pro,n1raxi/app-reviews-scraper,n1raxi/telegram-channel-scraper&telemetry-enabled=false
```

Transport: Streamable HTTP. Authenticate with Apify OAuth, or send:

```text
Authorization: Bearer <your Apify API token>
```

Keep `fetch-actor-details` in the URL. It returns an Actor's input schema and live pricing without
starting a run. With Actor tools selected, the hosted server also exposes `get-actor-run`,
`get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run`.

## Use only one Actor

The shared URL is the default for the full suite. If a client only needs one Actor, use the same
hosted server and select a shorter `tools` list instead:

```text
https://mcp.apify.com/?tools=fetch-actor-details,n1raxi/youtube-transcripts-pro&telemetry-enabled=false
```

Replace `n1raxi/youtube-transcripts-pro` with any of the four Actor slugs below. This gives that
client a smaller tool list and narrower access. You do not need to deploy a separate MCP server.

## Use fewer tokens

Many clients load every tool definition into each conversation. The full URL loads all four input
forms, about 74,000 characters. This one loads about 12,000 and still reaches all four Actors:

```text
https://mcp.apify.com/?tools=fetch-actor-details,call-actor&telemetry-enabled=false
```

The client reads one Actor's form with `fetch-actor-details` when it needs it, then starts the
Actor with `call-actor`, which can also cap the cost of the run (`callOptions.maxTotalChargeUsd`).
The trade-off is access: `call-actor` can start any Actor your Apify account can, not only these four.

## Actors

| Actor | What it returns |
|---|---|
| [Instagram Reels Transcript Generator & API](https://apify.com/n1raxi/instagram-reels-transcript-generator) | Transcripts from public Instagram Reels and video posts with timestamps, SRT/VTT, OCR and photo/carousel text, visual descriptions, speaker labels, AI analysis, and translations. |
| [YouTube Transcript Scraper & API: Whisper, Subtitles](https://apify.com/n1raxi/youtube-transcripts-pro) | Transcripts and subtitles for YouTube videos, Shorts, live replays, channels, playlists, and searches, using published captions and Whisper fallback. |
| [App Store & Google Play Reviews Scraper: Full History](https://apify.com/n1raxi/app-reviews-scraper) | Unified App Store and Google Play review history: ratings, versions, dates, developer replies, and aggregate rating statistics. |
| [Telegram Scraper: Keyword Search, Channels, Messages, Comments](https://apify.com/n1raxi/telegram-channel-scraper) | Public Telegram posts, comments, reactions, exact views, media and video downloads; keyword and in-channel word search, channels without a web preview, groups with hidden history, channel statistics, deleted and edited posts, and ad checks. |

On the Apify Free plan, extended Telegram data has a limited daily allowance per Apify user; paid plans include it in every run.

## Install

Any MCP client that supports Streamable HTTP can use the Server URL directly. The client-specific
configurations below are optional conveniences.

### Claude Code

```bash
claude plugin marketplace add Nyraxi/n1raxi-agent-tools
claude plugin install n1raxi-agent-tools@n1raxi
```

Set `APIFY_TOKEN` in the environment that launches Claude Code. See [SETUP.md](SETUP.md) for token creation and manual setups.

### Gemini CLI

```bash
gemini extensions install https://github.com/Nyraxi/n1raxi-agent-tools
```

### Codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.n1raxi-apify]
url = "https://mcp.apify.com/?tools=fetch-actor-details,n1raxi/instagram-reels-transcript-generator,n1raxi/youtube-transcripts-pro,n1raxi/app-reviews-scraper,n1raxi/telegram-channel-scraper&telemetry-enabled=false"
bearer_token_env_var = "APIFY_TOKEN"
```

Set `APIFY_TOKEN` before launching Codex. The repository includes a Codex skill at
`.agents/skills/n1raxi-actors/`; Codex discovers it when you open the repository. For global use,
copy that folder to `~/.agents/skills/`. Mention `$n1raxi-actors` or use `/skills` to select it.

For Cursor and other MCP clients, see [SETUP.md](SETUP.md). The repository is at
[github.com/Nyraxi/n1raxi-agent-tools](https://github.com/Nyraxi/n1raxi-agent-tools).

A typical request flow is: call `fetch-actor-details` for the chosen Actor, call its Actor tool with
the input described by the returned schema, then read the output with `get-dataset-items`. The
input fields differ by Actor. For example, the Instagram Actor accepts public Reel/profile URLs and
`@handles` through `urls`.

## Cost, security, and data

All four Actors use Apify's pay-per-event pricing. Running an Actor bills the Apify account behind
the credential; `fetch-actor-details` does not start a run. Apify handles payments and invoices;
N1raxi does not receive your MCP credential or card details. Check the live event prices before the
first paid run.

The MCP endpoint is operated by Apify, not N1raxi. The connection files contain no credentials
or analytics. Use OAuth when your client supports it, or a scoped API token. All four Actors
declare limited Apify permissions. Our server URLs also disable Apify's optional MCP usage
telemetry.

Each Actor's Store page documents what it extracts and its limitations. The Actors run on Apify
and use third-party AI providers for some features. [SECURITY.md](SECURITY.md) describes the data
flows, owner reporting, Apify run-sharing settings, third-party processors, and controls for
limiting access and spending.

License: [MIT](LICENSE).
