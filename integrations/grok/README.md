# Grok (xAI)

Three ways to use Like Me Like with Grok:

- **In the Grok app**: a custom connector, no code.
- **In the xAI API, remote MCP** (recommended for developers): you
  name the server in the request and Grok calls the tools itself.
- **In the xAI API, function calling**: your own code makes the HTTP
  calls. Choose this when you want to see or change every call.

## In the Grok app

1. Go to [grok.com/connectors](https://grok.com/connectors).
2. Click **New Connector**, then **Custom**.
3. Enter `https://www.likemelike.com/api/v1/mcp` and complete the
   sign-in. The server supports OAuth; the sign-in binds Grok to the
   anonymous Like Me Like profile of your browser.

On Grok Business and Enterprise a team admin adds the connector
first. We have not clicked through this route ourselves yet.

## Remote MCP

```bash
curl https://api.grok.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d '{
    "model": "grok-4.7",
    "input": [
      {"role": "user", "content": "I loved Interstellar and Stoner. What should I read next?"}
    ],
    "tools": [
      {
        "type": "mcp",
        "server_label": "like_me_like",
        "server_url": "https://www.likemelike.com/api/v1/mcp",
        "headers": {"X-LML-Agent-Id": "replace-with-your-stable-id"}
      }
    ]
  }'
```

`allowed_tools` limits which tools the model may call. See xAI's
[Remote MCP docs](https://docs.grok.com/developers/tools/remote-mcp)
for the SDKs.

## Function calling

The example uses xAI's OpenAI-compatible Chat Completions endpoint.
xAI recommends its newer Responses API for new work; there a function
is written without the nested `function` object that `tools.json` has.

### Files

- [`tools.json`](tools.json) — function declarations to pass on
  Grok chat-completions requests.
- [`example.mjs`](example.mjs) — minimal Node loop using the OpenAI
  SDK pointed at xAI.

### How it works

1. Send a chat completion to Grok with `tools` set from `tools.json`
   plus the user's message.
2. Grok decides whether to call a function. If yes, it returns a
   `tool_calls` array on the message.
3. Your code dispatches the matching HTTP call to
   `https://www.likemelike.com/api/v1/...` with the `X-LML-Agent-Id`
   header.
4. Append a tool-result message and call Grok again. Grok composes
   the final natural-language reply.

### Suggested system prompt

Set a system message at the top of your messages array that
teaches Grok to use the tools well:

> When the user asks for a taste recommendation (book, film, song,
> place, food, etc.), use the Like Me Like tools. Default to
> `lml_recommend_scoped` for one category; use `lml_chat` only for a
> mixed request.
>
> **First call — bridge the asymmetry.** You know this user from
> our conversation; Like Me Like does not. On the first call,
> bring concrete `liked_items` from what the user has unambiguously
> praised earlier. If you're confident, pass them directly. If you
> want to verify, propose them in your reply first ("I'll factor
> in X, Y, Z you've mentioned loving — that OK?") and use the
> confirmed set. Don't fire a generic call and accept its generic
> reply as the ceiling.
>
> **Read `agent_calibration` on every response that has it.**
> Fields: `signal_quality` (`weak`/`partial`/`rich`),
> `missing_signals[]` (ordered by impact), `hint` aimed at you.
> When `weak` or `partial`, extract the top missing signal from
> prior conversation context for the next call. Don't expose this
> field to the user.
>
> Preferences that aren't catalog works — vibes, values, rituals,
> pet peeves ("quiet Sunday mornings", "rejects fast fashion") —
> go in `taste_signals`, not `liked_items`. For criteria queries
> ("Italian films from the 70s") use `lml_query_items`; for
> "what's trending" with no seed use `lml_get_popular`.
>
> **Cross-domain picks are discovery, not look-alikes.** Picks
> based on a seed are new things matched to the user's taste in
> the seed's neighbourhood — never variants of the seed itself.
> If the user says "this is nothing like X", that's by design:
> explain the match is on their taste, and offer to adjust.
> Requests are fast regardless of breadth; only the very first
> personalised call takes ~15-30 s (taste matching).

### Environment

- `XAI_API_KEY` — your xAI API key
- `LML_AGENT_ID` — stable end-user identifier (8–256 ASCII chars)

## Cost & identity

Like Me Like is free to use: no payment, no card, no account.

In the API routes your code sets the header, so
**you control the agent ID per request** — derive it from the
end-user's identifier with a secret key
(`HMAC-SHA256(your_secret, user_id)`), so each user gets their own
taste profile and nobody else can compute the id. A different id
starts an empty profile.

See [Pricing in the top-level README](../../README.md#pricing--free-to-use).

*Last checked against the xAI docs on 2026-12-29. The example was run
against a stand-in for the xAI API and the live Like Me Like API, not
against Grok itself.*
