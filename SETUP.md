# Connect an MCP client

This guide is for a user or developer adding the N1raxi Actors to an MCP client. You do not run a
local server: Apify hosts the MCP endpoint at `mcp.apify.com`. Read [SECURITY.md](SECURITY.md) for
the data, access, and billing model before using the Actors with sensitive material.

## 1. Apify account and credentials

Use an Apify account. The MCP endpoint supports OAuth sign-in and a bearer API token. OAuth avoids
storing a long-lived API token in the client configuration and is the recommended option.

For a token, open **Apify Console**, go to **Settings > API & Integrations**, create a scoped token
with only the permissions the client needs, and export it in the shell that starts your client:

```powershell
$env:APIFY_TOKEN = "apify_api_..."
```

```bash
export APIFY_TOKEN="apify_api_..."
```

Keep the token out of source control, prompts, and shared files. Rotate it if it is exposed.

## 2. Add the server

The server URL is in [README.md](README.md). It is a Streamable HTTP server. The only required
configuration besides the URL is authentication: either OAuth, or the header
`Authorization: Bearer <your Apify API token>`. The URL includes `telemetry-enabled=false`, which
turns off Apify's optional MCP usage telemetry.

### Claude Code

Install as a plugin (the repository includes the MCP server and the skill):

```bash
claude plugin marketplace add Nyraxi/n1raxi-agent-tools
claude plugin install n1raxi-agent-tools@n1raxi
```

For a manual setup, the repository includes a project-scoped `.mcp.json`. Open Claude Code in this folder with
`APIFY_TOKEN` set, then check the connection:

```bash
claude mcp list
```

The `n1raxi-apify` entry should report `Connected`. To use OAuth instead, add the same URL without
the `--header` option and approve the Apify sign-in when the client asks. To add the token-based
server without using the included file:

```bash
claude mcp add --transport http n1raxi-apify \
  "https://mcp.apify.com/?tools=fetch-actor-details,n1raxi/instagram-reels-transcript-generator,n1raxi/youtube-transcripts-pro,n1raxi/app-reviews-scraper,n1raxi/telegram-channel-scraper&telemetry-enabled=false" \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Codex

Add this server to `~/.codex/config.toml`:

```toml
[mcp_servers.n1raxi-apify]
url = "https://mcp.apify.com/?tools=fetch-actor-details,n1raxi/instagram-reels-transcript-generator,n1raxi/youtube-transcripts-pro,n1raxi/app-reviews-scraper,n1raxi/telegram-channel-scraper&telemetry-enabled=false"
bearer_token_env_var = "APIFY_TOKEN"
```

Set `APIFY_TOKEN` before launching Codex. Codex reads the bundled skill from
`.agents/skills/n1raxi-actors/SKILL.md` when the repository is the working directory. For global
use, copy that folder to `~/.agents/skills/`. Mention `$n1raxi-actors` or use `/skills` to select
it.

### Cursor

For a project-level manual setup, add this server to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "n1raxi-apify": {
      "url": "https://mcp.apify.com/?tools=fetch-actor-details,n1raxi/instagram-reels-transcript-generator,n1raxi/youtube-transcripts-pro,n1raxi/app-reviews-scraper,n1raxi/telegram-channel-scraper&telemetry-enabled=false",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

The repository also includes a Cursor plugin manifest at `.cursor-plugin/plugin.json`; that path
declares `APIFY_TOKEN` as a plugin variable, so the value is entered in Cursor rather than written
into the file.

### Other MCP clients

Add a Streamable HTTP server with the server URL and `Authorization: Bearer <token>` as a request
header. Configuration key names differ by client; use its HTTP MCP or remote-server section and
its own secret or environment-variable support.

## 3. Check the connection

Ask the client to call `fetch-actor-details` with:

```json
{"actor": "n1raxi/instagram-reels-transcript-generator"}
```

This does not start an Actor run. It returns the current input schema, description, and pricing.
The tools list should contain `fetch-actor-details`, the four `n1raxi--...` Actor tools, and the
storage/run helpers.

After that, run an Actor tool with input from its schema. For a small Instagram test:

```json
{
  "urls": ["https://www.instagram.com/reel/DgzlpLQgxMG/"],
  "includeSrt": true
}
```

This starts a normal paid run. Use `get-actor-run` to check its status and `get-dataset-items` to
read the rows from its dataset.

## Cost, limits, and data

All four Actors use pay-per-event pricing. The MCP connection itself has no separate charge.
Running an Actor bills the Apify account behind the credential. Reading details and schemas does
not start a run.

Before the first paid run:

- Read the live pricing and input schema returned by `fetch-actor-details`.
- Set an Apify usage limit in **Billing > Limits**.
- For a per-run cap, use `maxTotalChargeUsd` through the Apify API or Console, or through Apify's
  generic `call-actor` MCP tool (`callOptions.maxTotalChargeUsd`). The direct per-Actor tools in
  this package do not expose `callOptions`.

Apify also offers experimental prepaid agentic payments: a spend-capped token with a fixed cap,
currently valid for 14 days and available only to limited-permission Actors. These four Actors
qualify. See [Agentic payments](https://docs.apify.com/agents/payments) for terms and limits.

The Actors process content through Apify and, for some features, third-party AI providers. N1raxi
also keeps limited operational records. [SECURITY.md](SECURITY.md) describes these flows and the
Apify settings that control run sharing and access.
