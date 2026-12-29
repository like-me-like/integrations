# OpenClaw + ClawHub

[OpenClaw](https://docs.openclaw.ai) connects to remote MCP servers
over Streamable HTTP and can send a fixed header with every request.
Connecting Like Me Like is one command or one config block; no plugin
needed.

## Files

- [`openclaw.config.json`](openclaw.config.json): the MCP server
  block to merge into your OpenClaw config
  (`~/.openclaw/openclaw.json`).
- [`SKILL.md`](SKILL.md): optional skill that tells the agent when to
  use which Like Me Like tool.

## Quick start

1. Pick a stable id: 8–256 printable ASCII characters without spaces,
   for example `openclaw-` followed by a long random string. This id
   *is* your taste profile. Keep it to yourself and reuse it; a new id
   starts an empty profile.
2. Add the server:

   ```bash
   openclaw mcp add like-me-like \
     --url https://www.likemelike.com/api/v1/mcp \
     --transport streamable-http \
     --header 'X-LML-Agent-Id=replace-with-your-stable-id' \
     --timeout 120 \
     --no-probe
   ```

   `--header` takes `name=value`, with an equals sign. `--no-probe`
   saves without connecting, which `add` needs while the Gateway is
   running.
3. Check the connection. Stop the Gateway first, because a probe does
   not work while it runs:

   ```bash
   openclaw mcp doctor like-me-like --probe
   ```

4. Start the Gateway and a new chat, and ask for something you would
   like to watch or read.

## The same in config

Instead of the command, merge this under `mcp.servers`:

```json
{
  "mcp": {
    "servers": {
      "like-me-like": {
        "url": "https://www.likemelike.com/api/v1/mcp",
        "transport": "streamable-http",
        "requestTimeoutMs": 120000,
        "headers": {
          "X-LML-Agent-Id": "replace-with-your-stable-id"
        }
      }
    }
  }
}
```

- Leave `transport` in: without it OpenClaw uses SSE, which this
  server does not offer.
- `requestTimeoutMs` gives the first personal request room. That one
  is slow (up to about a minute with `ask`); later ones take seconds.
- `openclaw mcp doctor` warns about a value written directly in
  `headers`. To keep the id out of the file, write
  `"${LML_AGENT_ID}"` and set that environment variable for the
  Gateway.

## Optional: the skill

```bash
mkdir -p ~/.openclaw/workspace/skills/like-me-like
curl -fL https://raw.githubusercontent.com/like-me-like/integrations/main/integrations/openclaw/SKILL.md \
  -o ~/.openclaw/workspace/skills/like-me-like/SKILL.md
openclaw skills list
```

Start a new session with `/new`, or run `openclaw gateway restart`, to
load it. The skill works without any `requires` entry: OpenClaw can
gate a skill on programs, environment variables and config paths, not
on an MCP server, so add the server first.

## Tools

The server's `tools/list` response is the current list. The tools you
will use most:

| Tool | Use |
| --- | --- |
| `recommend_scoped` | "I love X, what's a good book?": 8–12 picks in one category. Pass titles already shown in `exclude` to swap a pick or show more |
| `recommend_cross` | The same across several categories (three at most per call) |
| `query_items` | Criteria and availability ("Italian films from the 70s", "a thriller on Netflix in the UK") |
| `get_popular` | What's popular right now, no starting title needed |
| `disambiguate`, `search_items`, `get_item` | Find or look up one title |
| `set_rating` | Record a like or dislike; the next call uses it |
| `save_item`, `list_saved_items`, `remove_saved_item` | A list for later |
| `list_my_likes`, `get_my_profile` | What Like Me Like knows about the user |
| `ask` | Like Me Like's own written reply. The slowest call; only for a request the tools above cannot carry |

Account tools (`delete_my_account`, `set_training_consent`,
`set_share_settings`) and `submit_feedback` are there as well. To hide
a tool from your agent:

```bash
openclaw mcp tools like-me-like --exclude delete_my_account
```

## In WhatsApp, Discord and other channels

Once the server is connected, the agent can use it in every channel
OpenClaw is connected to. Pass what you know about the user: `locale`
for language and market, the works they love in `liked_items`, the
ones they reject in `disliked_items`. An example call:

```json
{
  "name": "recommend_scoped",
  "arguments": {
    "item": "Interstellar",
    "target_category": "book",
    "locale": "en-US",
    "liked_items": [
      {"title": "Interstellar", "category": "movie"},
      {"title": "Stoner", "category": "book"}
    ],
    "request_text": "I loved Interstellar and Stoner, what should I read next?"
  }
}
```

### More than one person

The header in the config is the same for every message, so everyone
who talks to your OpenClaw shares one taste profile. That is right for
a personal install and wrong for a group.

OpenClaw documents a separate sign-in per person for servers that
support OAuth, which this one does: `auth: "oauth"` with
`oauth.identity: "per-requester"`, instead of the header. It needs a
public HTTPS address for your Gateway. See
[Separate accounts for each person](https://docs.openclaw.ai/cli/mcp/transports#separate-accounts-for-each-person).
We have not tried this combination yet.

If you write your own bot, send one id per end-user yourself: a hash
with a secret key (HMAC-SHA256) of the channel and the user id.

## Cost

Like Me Like is free to use: no payment, no card, no account.
Fair-use rate limits apply per id. See
[Pricing in the top-level README](../../README.md#pricing--free-to-use).

## Troubleshooting

- **401 / 400.** A 401 (`missing_agent_id`) means the header is
  missing, a 400 (`invalid_agent_id`) that its value is malformed.
- **No tools in the chat.** The `minimal` tool profile leaves MCP
  tools out; `coding` and `messaging` include them.
- **A call times out.** Raise `requestTimeoutMs`, then ask again. What
  the first attempt learned is normally kept.

*Last checked against docs.openclaw.ai and the live server on
2026-12-29. The commands were not run on an OpenClaw install.*
