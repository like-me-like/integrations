# Hermes Agent

[Hermes Agent](https://hermes-agent.nousresearch.com) supports MCP
servers natively as a first-class config block. Connecting Like Me
Like is a YAML snippet — no Python plugin required.

## Files

- [`config.yaml`](config.yaml) — the `mcp_servers.like-me-like`
  block to merge into your `~/.hermes/config.yaml`.

## Quick start

1. Copy the snippet from [`config.yaml`](config.yaml) into your
   `~/.hermes/config.yaml`, merging under `mcp_servers:`.
2. Replace `replace-with-your-stable-id` with a stable end-user
   identifier (8–256 ASCII chars; reuse it across calls).
3. Restart Hermes. The Like Me Like tools should appear when you
   list MCP tools.

## Config snippet

```yaml
mcp_servers:
  like-me-like:
    url: "https://www.likemelike.com/api/v1/mcp"
    headers:
      X-LML-Agent-Id: "replace-with-your-stable-id"
    timeout: 120
    connect_timeout: 60
```

The 120 s timeout is generous — the first call with `liked_items`
triggers cohort matching that can take ~10–30 s, and a chained
`recommend_*` call adds another 10–20 s of LLM work on top.

## Tools exposed

Same tool set as every other MCP integration. The direct tools are
the default — `recommend_cross`, `recommend_scoped`,
`recommend_more`, `query_items`, `get_popular`, `disambiguate`,
`get_item`, `search_items`, `get_profile`, the save/recall tools and
`submit_feedback` — and `ask` is the conversational fallback for a
request that needs Like Me Like's own reply. The manifest is served
live by the server, so new tools appear automatically. Good
starters: `query_items` (criteria queries) and `get_popular`
(trending, no seed). See the [OpenAPI spec](../../docs/openapi.json)
or [`docs/agents.md`](../../docs/agents.md) for argument shapes.

## Host-LLM instructions (recommended)

The MCP `ask` tool's description already carries first-call-kickoff
guidance + how to read `agent_calibration` — Hermes' host LLM picks
this up automatically when it lists tools. No extra config needed
to teach the host the right behaviour.

For a quick orientation on what the host LLM will read at runtime,
see [`docs/agents.md`](../../docs/agents.md#first-call-kickoff—bridge-the-asymmetry).

## Per-server tool filtering

Hermes supports allow-listing tools per MCP server. The direct tools
are the default (faster than `ask`, which runs a second model
server-side), but if you only want the conversational `ask` fallback
exposed, restrict it:

```yaml
mcp_servers:
  like-me-like:
    url: "https://www.likemelike.com/api/v1/mcp"
    headers:
      X-LML-Agent-Id: "replace-with-your-stable-id"
    enabled_tools:
      - ask
```

For agents that want fine control, expose all tools and let the
host LLM choose.

## Cost

Like Me Like is free to use: no payment, no card, no account. For a
personal Hermes setup with one end-user, reuse a single stable id
across calls; for multi-tenant deployments derive the id from the
end-user (`sha256(user_id)`) so each user gets their own taste
profile. See
[Pricing in the top-level README](../../README.md#pricing--free-to-use).
