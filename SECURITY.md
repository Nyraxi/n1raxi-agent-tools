# Security, data, and billing

This page explains how the N1raxi MCP package handles access, data, and payments. It is an
operational explanation, not a legal contract. Apify's terms and policies apply to the hosted
service, and the terms of the AI providers named below apply to their processing.

This is not a zero-data service. As with any community Actor, N1raxi's Actor code processes the
inputs needed to produce the requested output, and N1raxi keeps limited operational records.
N1raxi does not receive your MCP credential or card details. The sections below describe the
exact boundaries and the settings that limit sharing.

## Who handles what

- Apify operates the hosted MCP endpoint at `mcp.apify.com`, authenticates the request, runs
  Actors, stores run data, and handles billing.
- N1raxi publishes the four Actors. Each run executes on Apify under the user's Apify account.
- This repository contains client configuration, manifests, documentation, and an agent skill.
  It contains no server code, analytics, or credentials.

## Tokens and access

The MCP configuration sends its `Authorization` header only to `mcp.apify.com`. The files use the
`${APIFY_TOKEN}` placeholder and never contain a real token.

N1raxi does not operate that endpoint and does not receive the credential stored in your MCP
client. When a run starts, Apify gives the Actor a separate, short-lived token scoped to that run.

Prefer OAuth: the client signs in to Apify without storing a long-lived API token in its
configuration. If you use a token instead, create a scoped token with only the permissions the
client needs. Rotate it if it is exposed. Apify's
[restricted-access guide](https://docs.apify.com/actors/running/restricted-access) explains
scoped tokens and restricted run access.

Apify gives each Actor a short-lived, run-scoped token. The four Actors currently declare **limited
permissions**: they can use their own run storages and resources explicitly provided to them, not
the rest of your Apify account. See [Actor permissions](https://docs.apify.com/actors/development/permissions).
The Store permission badge is the current source of truth.

The pinned URL also loads Apify's helper tools (`get-actor-run`, `get-dataset-items`,
`get-key-value-store-record`, and `abort-actor-run`). They are added by Apify's MCP server and use
the access granted to the MCP client. They can read the Apify storages that the client is
authorized to read, or abort a run. If the client does not need broad account access, use a
scoped token and Apify's restricted-access settings.

## Telemetry

This package contains no analytics or tracking code. Apify's hosted MCP server has optional usage
telemetry, enabled by default. According to Apify it collects tool-call metadata and MCP client
attributes, not tool arguments, API tokens, or conversations. The server URLs in this package set
`telemetry-enabled=false` to opt out. Apify may still keep platform logs and usage records as
described in its terms. See [Apify MCP server](https://docs.apify.com/mcp).

## Data processed by the Actors

An Actor receives the inputs needed to perform the task: links, handles, options, and any other
fields supplied by the client. It produces transcript, metadata, OCR, analysis, translation, or
other task output and stores the results in the run's Apify storages. Run caches and monitoring
history are stored in the account's key-value store.

Some features send content to external service providers from the Actor:

- managed speech-to-text for transcription;
- managed AI models for OCR, analysis, visual descriptions, and some translations;
- a managed translation service for translation fallback.

Only the content and settings needed for the requested feature are sent. The content is the
public material the user asked the Actor to retrieve. We do not send the user's Apify account
credentials or billing data to these providers. Those providers process the content under their
own terms. Vendor names, model routing, and internal prompts are implementation details and are
not published here. Do not submit confidential content unless you are authorized to send it to
external processing services and the Actor developer's processing environment.

Apify's Actor Terms describe the Creator's access to Actor input and output. On the Apify
account side, the **Share run data with developers** setting is opt-in; when enabled, it makes
your runs of public Actors, including logs, inputs, and output storages, visible to the Actor
creator. Attaching a run URL to an issue also shares that run with the developer. Check
**Settings > Login & Privacy** (or **Settings > Security & Privacy** for organizations) before
sending sensitive data. See
[General resource access](https://docs.apify.com/account/collaboration/general-resource-access)
and the [Actor Terms and Conditions](https://docs.apify.com/legal/actor-terms-and-conditions).

### Operational records and alerts kept by N1raxi

All four Actors write operational records to N1raxi's private Apify storage. Their fields vary
by Actor and can include a pseudonymous identifier derived from the Apify user ID, run flags and
categories, the run's settings, result counts, duration, reported cost, service-health metrics,
limited example identifiers used in diagnostics, error messages, and a technical run log in which
links and names are replaced by short codes. These records are used to run, monitor, and
support the Actors. Owner alerts sent to N1raxi's private Telegram chat can also quote an example
app or channel name and error text.

The records do not contain the API token or session cookie value. They are not intended to store
scraped review text, captions, transcripts, media files, or full request URLs. Error diagnostics
can include an exception message. These records currently do not have a separate user-facing
opt-out. Do not include secrets or confidential material in Actor inputs.

Apify also provides usage and quality statistics to Actor developers. N1raxi does not receive
card details or your Apify password.

## Payments and spending controls

The MCP connection has no separate charge. Running an Actor is billed through Apify. All four
Actors use pay-per-event pricing; the live event list and prices are returned by
`fetch-actor-details` and shown on the Actor pages. Some events, such as an Actor-start event,
can be charged when a run starts. Check the pricing for the selected Actor before the first paid
run.

Ways to limit what can be spent:

1. **Apify usage limit.** In Apify Console, open **Billing > Limits** and set the account's
   usage limit. This is the broadest spending control. See
   [Subscriptions](https://docs.apify.com/account/subscriptions) and
   [Billing](https://docs.apify.com/account/billing).
2. **Per-run maximum.** Apify supports `maxTotalChargeUsd` per run through the API and Console.
   Apify's generic `call-actor` MCP tool also accepts `maxTotalChargeUsd` in its `callOptions`
   argument. The direct per-Actor tools in this package do not expose `callOptions`.
3. **Prepaid agentic payments.** Apify's experimental
   [agentic payments](https://docs.apify.com/agents/payments) let an agent buy a prepaid Apify
   token with a hard fixed spending cap, for example with x402, MPP, card, or Skyfire. At the
   time of writing the minimum is USD 1, the token expires after 14 days, unused balance is
   non-refundable, and it works only with limited-permission Actors. These four Actors meet that
   requirement. Provider and payment terms are Apify's.

OAuth is recommended because it avoids putting a long-lived API token in the client
configuration. If you use an API token, keep it in an environment variable or the client's
secret store, never in a URL or committed file, and rotate it if it is exposed.

Questions about an Actor or this package can be sent through the Actor's Apify Store page.
Do not include tokens, cookies, private URLs, or unredacted run links in a public issue.
