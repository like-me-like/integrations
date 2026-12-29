# Gemini

Two ways to use Like Me Like with the Gemini API:

- **Remote MCP** (recommended): you name the server in the request and
  Gemini calls the tools itself.
- **Function calling**: you declare the endpoints as functions and
  your own code makes the HTTP calls. Choose this when you want to
  see or change every call.

## Remote MCP

The Gemini API's Interactions API connects to remote MCP servers over
Streamable HTTP and sends the headers you give it:

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="I loved Interstellar and Stoner. What should I read next?",
    tools=[
        {
            "type": "mcp_server",
            "name": "like_me_like",
            "url": "https://www.likemelike.com/api/v1/mcp",
            "headers": {"X-LML-Agent-Id": "replace-with-your-stable-id"},
        }
    ],
)
```

Use an underscore in the server name: Gemini does not accept `-`
there. `allowed_tools` limits which tools the model may call. See
Google's
[Remote MCP section](https://ai.google.dev/gemini-api/docs/function-calling#mcp)
for JavaScript and REST.

## Function calling

### Files

- [`tools.json`](tools.json) — function declarations to pass in
  the `tools` array on `generateContent` requests.
- [`example.py`](example.py) — minimal Python loop that wires
  Gemini ↔ Like Me Like.
- [`example.mjs`](example.mjs) — same in Node, using
  `@google/genai`.

### How it works

1. Your code sends a `generateContent` request to Gemini with the
   user's prompt + the function declarations from `tools.json`.
2. Gemini decides whether to call a function. If yes, it returns a
   `functionCall` part with `name` and `args`.
3. Your code dispatches the corresponding HTTP request to
   `https://www.likemelike.com/api/v1/...` with the `X-LML-Agent-Id`
   header.
4. Pass the response back to Gemini as a `functionResponse` part,
   after the model's own turn exactly as you received it: Gemini 3
   and later put a thought signature in it that must come back.
   Gemini then composes the final natural-language reply.

### Suggested system prompt

When you call `generateContent`, set a system instruction that
teaches Gemini to use the tools well. Suggested block (paste into
your `systemInstruction` config):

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

## Cost & identity

Like Me Like is free to use: no payment, no card, no account.

On both routes your code sets the header, so
**you control the agent ID per request** — derive it from the
end-user's identifier with a secret key
(`HMAC-SHA256(your_secret, user_id)`), so each user gets their own
taste profile and nobody else can compute the id. A different id
starts an empty profile.

See [Pricing in the top-level README](../../README.md#pricing--free-to-use).

*Last checked against the Gemini API docs on 2026-12-29. The examples
were run against a stand-in for the Gemini API and the live Like Me
Like API, not against Gemini itself.*
