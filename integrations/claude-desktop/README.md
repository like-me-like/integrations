# Claude and Claude Desktop

Claude connects to Like Me Like as a remote MCP server. A connector
you add works in Claude on the web, in the desktop app and on your
phone.

## Recommended: a custom connector

1. In Claude, open the connectors page and choose **+ Add → Add
   custom connector**. On Team and Enterprise plans an owner adds it
   under **Organization settings → Connectors**.
2. Enter the URL `https://www.likemelike.com/api/v1/mcp` and click
   **Continue**.
3. Under **Sign-in method**, keep **OAuth**. The server publishes the
   OAuth discovery documents and accepts both of Claude's ways to
   identify itself (CIMD and automatic registration), so there is no
   client id or secret to fill in.
4. Click **Add**, then **Connect**. Like Me Like's consent page opens
   in your browser; click **Allow**.

The sign-in binds the connector to the anonymous Like Me Like profile
of that browser: no account, no e-mail. Use the browser you use for
[likemelike.com](https://www.likemelike.com) if you want both to share
one profile.

Claude also offers a fixed header (**API key → Custom header**), but
only for header names it has approved. We have not confirmed that
`X-LML-Agent-Id` is one of them, so use OAuth here.

## Alternative: a bridge in `claude_desktop_config.json`

That file starts local servers only; an entry with just a `url` does
not work there. To use a fixed id instead of the sign-in, wrap the
remote server with
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote). It needs
Node.js and works in the desktop app only:

```json
{
  "mcpServers": {
    "like-me-like": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://www.likemelike.com/api/v1/mcp",
        "--header",
        "X-LML-Agent-Id:${LML_AGENT_ID}"
      ],
      "env": {
        "LML_AGENT_ID": "replace-with-your-stable-id"
      }
    }
  }
}
```

The stable id is 8–256 printable ASCII characters without spaces.
Reuse the same value so your taste profile builds up.

Config locations:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Restart Claude Desktop after editing.

## Claude Code

```bash
claude mcp add --transport http like-me-like \
  https://www.likemelike.com/api/v1/mcp \
  --header "X-LML-Agent-Id: replace-with-your-stable-id"
```

The [Claude Skill](../claude-skill/) is an optional addition that
tells Claude when to use which tool.

## How Claude uses the tools

The server sends usage instructions when Claude connects, and every
tool carries its own description, so there is nothing to paste. In
short:

- `recommend_scoped` and `recommend_cross` for "I love X, what
  should I read / watch / listen to".
- `query_items` for criteria and availability ("Italian films from
  the 70s", "a thriller on Netflix in the UK"), `get_popular` for
  what's popular right now.
- `set_rating` when you say which picks you like and which you don't;
  the next answer already uses it.
- `ask` only when a request needs Like Me Like's own written reply.
  It is the slowest call.

The list is served live, so new tools appear without a config change.

The first request that carries your likes takes longer (10–30
seconds extra, sometimes more). Later ones take seconds.

## What you can ask

- "Based on Interstellar, what's a great book to read next?"
- "I love Stoner, Past Lives, and Joni Mitchell. Recommend a
  restaurant in Amsterdam."
- "My friend's birthday is next week. She's into 90s indie films.
  Suggest a gift book." (gift mode: your own profile stays as it is)

## Cost

Like Me Like is free to use: no payment, no card, no account.
Fair-use rate limits apply; see
[Pricing in the top-level README](../../README.md#pricing--free-to-use).

## Troubleshooting

- **Claude can't see the tools.** Check that the connector is switched
  on for this conversation: **+ → Connectors**.
- **401 or 400 with the bridge.** A 401 means the `X-LML-Agent-Id`
  header is missing, a 400 (`invalid_agent_id`) that it is malformed.
  Logs are in `~/Library/Logs/Claude/` on macOS.

*Last checked against Claude's help center, the Claude Code docs and
the live server on 2026-12-29. The connector screens were not clicked
through.*
