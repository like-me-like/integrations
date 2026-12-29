# Hermes Agent

[Hermes Agent](https://hermesagent.com) supports MCP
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
3. Start a new session, or run `/reload mcp` in a running one. The
   Like Me Like tools should then be there; `hermes mcp test
   like-me-like` checks the connection.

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
`ask` call can take most of a minute.

## Tools exposed

Same tool set as every other MCP integration; the server's
`tools/list` is the current list. The direct tools are the default:
`recommend_cross`, `recommend_scoped` (with `exclude` to swap a pick
or show more), `query_items`, `get_popular`, `disambiguate`,
`get_item`, `search_items`, `get_profile`, `set_rating`, the
save/recall tools and `submit_feedback`. `ask` is the conversational
fallback for a request that needs Like Me Like's own reply. Good
starters: `query_items` (criteria queries) and `get_popular`
(trending, no seed). See [`docs/agents.md`](../../docs/agents.md) for
the fields.

## Host-LLM instructions

Nothing to configure: every tool describes when to use it. For what a
host should bring to the first call, see
[`docs/agents.md`](../../docs/agents.md#first-call-kickoff--bridge-the-asymmetry).

## Per-server tool filtering

Hermes can limit the tools of one server with `tools.include` or
`tools.exclude`. For example, to keep the agent away from the account
tools:

```yaml
mcp_servers:
  like-me-like:
    url: "https://www.likemelike.com/api/v1/mcp"
    headers:
      X-LML-Agent-Id: "replace-with-your-stable-id"
    timeout: 120
    tools:
      exclude: [delete_my_account, set_share_settings]
```

## Cost

Like Me Like is free to use: no payment, no card, no account. For a
personal Hermes setup with one end-user, reuse a single stable id
across calls; for multi-tenant deployments derive the id from the
end-user with a secret key (`HMAC-SHA256(your_secret, user_id)`) so
each user gets their own taste profile and nobody else can compute the
id. A different id starts an empty profile. See
[Pricing in the top-level README](../../README.md#pricing--free-to-use).

*Last checked against the Hermes docs and the live server on
2026-12-29. Not run inside Hermes.*
