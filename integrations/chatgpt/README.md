# ChatGPT

ChatGPT connects to Like Me Like's MCP server, and each user signs in
to their own anonymous taste profile. Nothing to paste, nothing to
host.

(Custom GPTs, the older route, have been retired by OpenAI; see
[below](#custom-gpts-retired).)

- **MCP endpoint:** `https://www.likemelike.com/api/v1/mcp`
  (Streamable HTTP)
- **Auth:** OAuth 2.1 with PKCE, discovered through the standard
  well-known documents. No client id or secret to fill in.
- **Identity:** the sign-in binds ChatGPT to the user's own Like Me
  Like profile, the same anonymous profile the website keeps in that
  browser. No account, no e-mail. The `X-LML-Agent-Id` header other
  hosts use is not needed here.

## Quick start

Like Me Like is not in ChatGPT's plugin directory yet, so you add it
yourself. Whether you can add a custom MCP server depends on your
account and workspace.

1. Go to [ChatGPT Plugins](https://chatgpt.com/plugins), select the
   plus button, then **Add custom MCP server**.
2. Enter a name (`Like Me Like`) and a short description.
3. Under **Connection**, enter the server URL
   `https://www.likemelike.com/api/v1/mcp`.
4. Choose OAuth as the authentication, review the risk warning, and
   select **I understand and want to continue**. Leave a client id
   and secret empty if ChatGPT shows those fields.
5. Select **Create as a plugin**. Like Me Like's consent page opens;
   click **Allow**. Do this in the browser you use for
   [likemelike.com](https://www.likemelike.com) if you want ChatGPT to
   share that profile.
6. Install the plugin, start a new chat, type `@` and pick it, and
   ask: *"What would I enjoy reading if Interstellar is my favourite
   film?"*

## What to expect

- **Tools.** The server's `tools/list` response is the current list;
  ChatGPT shows it when you add the server. The direct tools
  (`recommend_scoped`, `recommend_cross`, `query_items`,
  `get_popular`) answer most questions; `ask` is the slower,
  conversational fallback.
- **Approvals.** The recommendation and lookup tools are annotated
  read-only. The tools that change your profile (rate, save,
  settings) are marked as writes, and deleting the profile is marked
  destructive. ChatGPT decides from that when to ask you.
- **Timing.** A first call that brings your likes takes roughly
  10–25 seconds while the profile is prepared; later calls take a few
  seconds.
- **Your taste lands on your profile.** ChatGPT usually passes what
  you told it as structured likes and taste signals; statements about
  your *own* taste in the question itself are recorded too.
  Preferences of other people (a child, a gift recipient) are not.
- **After a change on our side**, open the connection at
  [ChatGPT Plugins](https://chatgpt.com/plugins), select **Refresh**
  and start a new chat. If you connected before 26 December 2026, do
  this once: the tool list became shorter that day.

How the tools behave (what to bring to the first call, discovery
framing, `agent_calibration`, the `recommendations_mode` render hint)
is the same for every MCP host and is documented in
[`docs/agents.md`](../../docs/agents.md).

## Custom GPTs (retired)

OpenAI retired Custom GPTs, and the Actions they used, on 11 December
2026. FedRAMP workspaces and those with an approved deferral keep
theirs until 28 February 2027. Actions do not move along when a GPT is migrated to a
plugin; use the MCP server above instead. It also solves the old
drawback that all users of one GPT shared one taste profile. See
OpenAI's
[retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq).

[`actions-openapi.yaml`](actions-openapi.yaml), the schema for those
Actions, stays here for the deferred workspaces until that date.

## Cost

Like Me Like is free to use: no payment, no card, no account. See
[Pricing in the top-level README](../../README.md#pricing--free-to-use).

*Last checked against OpenAI's documentation and the live server on
2026-12-29. The new ChatGPT screens were not clicked through.*
