# OpenClaw + ClawHub

[OpenClaw](https://docs.openclaw.ai) supports MCP servers natively
via Streamable-HTTP transport with header auth. Connecting Like Me
Like is a config-snippet, not a custom plugin.

## Files

- [`openclaw.config.json`](openclaw.config.json) — the MCP server
  block to merge into your OpenClaw config.
- [`SKILL.md`](SKILL.md) — optional ClawHub skill that nudges the
  agent toward Like Me Like for taste questions.
- [`clawmanifest.json`](clawmanifest.json) — capability declaration
  matching the skill (per OpenClaw 2026 spec).

## Quick start

1. Copy the `mcp.servers.like-me-like` block from
   [`openclaw.config.json`](openclaw.config.json) into your OpenClaw
   config.
2. Replace `replace-with-your-stable-id` with a stable end-user
   identifier (8–256 ASCII chars; reuse it across calls).
3. Restart OpenClaw. The Like Me Like tools should appear in the
   tool list.
4. (Optional) Drop the `SKILL.md` + `clawmanifest.json` into a
   ClawHub skill folder so the agent prefers Like Me Like for
   taste-recommendation patterns.

## Config snippet

```json
{
  "mcp": {
    "servers": {
      "like-me-like": {
        "url": "https://www.likemelike.com/api/v1/mcp",
        "transport": "streamable-http",
        "headers": {
          "X-LML-Agent-Id": "replace-with-your-stable-id"
        }
      }
    }
  }
}
```

## Tools exposed

Once connected, OpenClaw sees the full live MCP tool set (`tools/list`
shows it; direct tools are the default, `ask` is the conversational
fallback):

| Tool | Use |
| --- | --- |
| `recommend_cross` | Multi-category recommendations from a seed |
| `recommend_scoped` | One pick in a single category |
| `recommend_more` | Single-slot top-up to swap one pick out |
| `get_popular` | "What's popular right now" feed, no LLM cost |
| `query_items` | Criteria and availability queries ("Italian films from the 70s") |
| `disambiguate` | Resolve "Dune" → 1965 novel / 2021 film / etc. |
| `get_item` | Item detail by id |
| `search_items` | Title-prefix browse |
| `get_profile` | Public taste profile by slug, or caller's own profile without a slug |
| `ask` | Conversational fallback — only when Like Me Like's own reply is needed |

Plus profile introspection (`get_my_profile`, `list_my_gifts`,
`refresh_my_summary`), save/recall (`save_item`, `list_saved_items`,
`remove_saved_item`, `list_my_likes`), account management
(`delete_my_account`, `set_training_consent`, `set_share_settings`,
`log_rating`, `submit_reason_feedback`, `set_rating`), and
`submit_feedback`. The server's `tools/list` response is the full,
current list; [`SKILL.md`](SKILL.md) says when to use which.

## Using in a WhatsApp / Discord channel

OpenClaw wired into WhatsApp (or any messaging channel) is the
canonical use-case for Like Me Like. The agent turns inbound
messages into tool calls — the direct tools by default, `ask` when
it needs Like Me Like's own conversational reply — and renders the
returned picks as the outbound reply.

When the host channel knows useful end-user signals (name from
contact, language from phone settings, country from phone code),
pass them through the tool's optional fields. The example shows
`ask`; `recommend_cross` and `recommend_scoped` take the same
personalisation fields:

```json
{
  "name": "ask",
  "arguments": {
    "message": "What should I read next?",
    "locale": "en",
    "display_name": "Sam",
    "first_touch": {
      "country": "US",
      "timezone": "America/New_York",
      "device": "mobile",
      "referrer": "whatsapp"
    },
    "liked_items": [
      {"title":"Interstellar","category":"movie"},
      {"title":"Stoner","category":"book"}
    ]
  }
}
```

The first call with `liked_items` triggers cohort matching against
similar users (~10–30 s extra latency). Subsequent calls under the
same `X-LML-Agent-Id` skip the prep — cohort signal stays warm.

For WhatsApp specifically, derive the `X-LML-Agent-Id` from the
end-user's phone number — `sha256(phone_number)` works well — so
each end-user gets their own shadow profile that builds up across
conversations.

## Cost & identity — important for multi-tenant bots

Like Me Like is free to use: no payment, no card, no account. What
still matters is the id:

- Because the agent ID is per-end-user (you're hashing the phone
  number, Discord user id, etc.), every user you onboard gets their
  own taste profile. One shared id would blend all your users'
  tastes into one profile.
- Fair-use rate limits apply per id.

See [Pricing in the top-level README](../../README.md#pricing--free-to-use).

## Known issue

OpenClaw issue #66940 reports that older Streamable-HTTP clients
sometimes omit the `Accept: application/json, text/event-stream`
header. Like Me Like's `/api/v1/mcp` server tolerates a single
`Accept` value, so this shouldn't bite you, but flag it to the
OpenClaw team if you see odd 406 responses.
