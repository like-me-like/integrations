# Like Me Like Agent API — quick start

The agent surface is stable from the `v1/` prefix. All endpoints
take an `X-LML-Agent-Id` header carrying a stable third-party-supplied
end-user identifier (8-256 ASCII chars). First call from a new
identifier auto-creates a shadow profile. Like Me Like is free to
use: nothing is gated on payment, fair-use rate limits apply, and
there are no paid plans and none are planned (the Payments section
below documents dormant prepaid-balance machinery for completeness
only).

```sh
BASE="https://www.likemelike.com"
AGENT="agent-test-$(openssl rand -hex 4)"   # any 8-256 ASCII chars
```

## Spec discovery

```sh
curl -s "$BASE/api/v1/openapi" | jq .
```

## Recommend (cross-domain, streaming)

The streaming response uses the LMLM wire format:
`SOURCE: <category> | <enriched item> | <orig lang> | <anchor lang>\n`
followed by narration text, then a sentinel + JSON tail.

Picks carry `provider_links` (direct watch/listen deeplinks from
the catalog's own availability layer) when offers are known — one
link per provider, caller's-market-preferred. These are best-known
offers, NOT a per-market guarantee: for "must be available on
[provider] in [market]" asks, use `/api/v1/item/query` with
`available_on` + `availability_region` (and `anchor_item` when the
ask is seed-similar) — recommend cannot filter on availability.

**Name the source of where-to-watch data.** A link can carry
`source`, today always `"JustWatch"`: the data on where that film or
series can be watched comes from there. When you tell the user where
to watch something, name that source ("on Netflix, according to
JustWatch"). The field is optional. Links for music, podcasts and
books do not have it. It is on the links from the REST endpoints
`/recommend`, `/recommend/scoped` and `/item/query`, on those of the
picks from `/api/v1/chat`, and on those from the MCP tools. Picks
from `/recommend/more`, `/popular` and the `get_popular` tool carry no
links at all. The text of a chat reply (`/api/v1/chat` or `ask`) can
name a watch service without a link beside it, and then no source
comes with it. For the links of one work with their source, call the
`get_item` tool.

**Per-call cell budget.** Configure categories and variants freely
as long as their **product** stays within budget:

```
categories.length × variants.length ≤ 5
```

Each cell yields ~2 picks from the LLM, so this caps each call at
~10 results — safely under the truncation threshold of the
recommendation model (~25% parse-error rate observed above ~10–12
items in one streamed JSON response).

The cell budget is about result **count**, not speed: spanning
several categories in one call is fast, so don't avoid a wide
cross-domain mix for performance reasons. The only request that
takes a noticeably longer moment is the **first** personalised
call for a brand-new end-user (cohort matching — see "Total extra
latency on the FIRST call" under Personalisation); every call
after that, broad or narrow, is quick.

Examples:

| categories | variants | cells | items | OK? |
| --- | --- | --- | --- | --- |
| 5 | best | 5 | ~10 | ✓ |
| 4 | best | 4 | ~8 | ✓ |
| 2 | best, recent | 4 | ~8 | ✓ |
| 1 | best, recent, wild | 3 | ~6 | ✓ |
| 3 | best, recent | 6 | ~12 | ✗ — too many cells |
| 5 | best, recent | 10 | ~20 | ✗ — too many cells |

The website avoids this constraint via client-side variant
splitting + parse-side salvage + per-cell top-ups via
`/api/recommend/more`. Agents have no UI to drive that, so the
cap is enforced server-side on input — explicit failure with a
hint beats silent truncation.

**Default values** (when fields omitted): `categories` = first 2
default categories (book + movie typically), `variants` =
`["best","recent"]`. That's 4 cells / ~8 items — a safe default.

**For larger asks**, fire multiple parallel calls and merge
client-side:

```sh
# Call A: 5 cats × 1 var (best)
curl -s -N "$BASE/api/v1/recommend" \
  -H "X-LML-Agent-Id: $AGENT" -H "Content-Type: application/json" \
  -d '{"item":"Interstellar","categories":["book","movie","song","eten","plaats"],"variants":["best"]}' &

# Call B: same 5 cats × 1 var (recent)
curl -s -N "$BASE/api/v1/recommend" \
  -H "X-LML-Agent-Id: $AGENT" -H "Content-Type: application/json" \
  -d '{"item":"Interstellar","categories":["book","movie","song","eten","plaats"],"variants":["recent"]}' &

wait
```

Each call ticks the usage counter reported as
`tier.freeCallsRemaining`; `tier.metered` is false and stays so, so
nothing is ever refused on it.

Basic single-call example:

```sh
curl -s -N "$BASE/api/v1/recommend" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"item": "Interstellar", "locale": "en"}'
```

URL-as-item works too — server resolves to the page title:

```sh
curl -s -N "$BASE/api/v1/recommend" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"item": "https://en.wikipedia.org/wiki/Interstellar_(film)"}'
```

Or pass the URL explicitly via `source_url`:

```sh
curl -s -N "$BASE/api/v1/recommend" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"source_url": "https://en.wikipedia.org/wiki/Interstellar_(film)"}'
```

Image input via URL (server fetches, base64s internally):

```sh
curl -s -N "$BASE/api/v1/recommend" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"item": "this picture", "image_url": "https://upload.wikimedia.org/.../foo.jpg"}'
```

## Recommend scoped (single-category, JSON)

`{"item": "Interstellar", "target_category": "book", "num_picks": 1}`
→ 1 book recommendation, returned as JSON (not a stream).

```sh
curl -s "$BASE/api/v1/recommend/scoped" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "item": "Interstellar",
    "target_category": "book",
    "num_picks": 1,
    "locale": "en"
  }' | jq .
```

`num_picks` accepts `1`. For more picks in the same category,
call repeatedly with each returned title appended to a
client-side exclude list.

## Disambiguate

Resolve an ambiguous title to ranked candidates from the items
catalog. Confidence 1.0 = exact title-key match in the category
hint; 0.85 = exact match without category match; 0.4-0.6 = prefix
match.

```sh
curl -s "$BASE/api/v1/disambiguate" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"query": "Dune", "category_hint": "film"}' | jq .
```

## Popular

"What's popular right now" picks for the caller's locale +
categories, drawn from the catalog by taste affinity. No LLM
call. When the caller has been assigned to a
cohort, picks are biased toward that cohort's tastes; cold-start
callers get a global popularity baseline. Same feed the LMLM
website's homepage shows.

Response shape: a top-level `result.recommendations[]` of
`Recommendation` objects, a `cached` boolean, plus two optional
diagnostic fields. `cached` is true when every requested category
resolved to at least one pick. `source` is `"db"` (picks biased
by the caller's cohort affinity) or `"catalog"` (global popularity
baseline, cold-start callers). `cacheLevel` is `"l1"` / `"l2"` /
`"l2-stale"` / `"miss"` — which cache tier served the payload
(`"l2-stale"` = a stale precomputed payload served immediately
while a background refresh runs; picks still valid, just possibly
a day old). The diagnostics are informational; hosts MAY surface
them in telemetry, otherwise ignore.

One display contract specific to this surface:

- **`description` follows a viewer-language rule:**
  `taste[locale] → description[locale] → taste[en] →
  description[en] → flat`. A viewer sees densified taste text in
  their own language when available, else a localised factual
  blurb, else English — never a stale English text over a
  localised one.

Titles on this surface — and on every other recommend / popular
endpoint — are stripped of trailing disambiguator parentheticals
("Het diner (2009 roman, Herman Koch)" → "Het diner") for clean
display; the catalog's canonical `title_display` keeps the parens
for matching. For Wikipedia-anchored items the strip is
unconditional across every language edition AND the title arrives
already resolved to the caller's own locale when that language's
article exists (else the original-language title) — same
locale-aware resolution as `wikipedia_url`. People categories
(artist, persoon, etc.) are exempt from the locale override since
a name is a name across languages. So the title you receive is
ready for direct display but should NOT be treated as globally
unique across categories.

```sh
curl -s "$BASE/api/v1/popular" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"locale": "nl", "categories": ["film", "book"]}' | jq .
```

## Item lookup (GET)

```sh
# By id
curl -s "$BASE/api/v1/item/abc123" -H "X-LML-Agent-Id: $AGENT" | jq .

# Search
curl -s "$BASE/api/v1/item/search?q=Interstellar&category=film&limit=5" \
  -H "X-LML-Agent-Id: $AGENT" | jq .
```

## Item query (POST) — criteria → items

Structured catalog query for CRITERIA requests that don't fit
title-prefix search or seed-anchored recommend: filter by a free-text
taste/topic description (ranked by semantic similarity), categories,
a release-date window and the work's origin language; returns the
best matches (max 30). For an ask relative to now ("recent", "new",
"of the last ten years") pass `released_within_years` instead of a
year: the server counts back from today, and `applied_filters` shows
the date it used. For an identified caller, results are
personalized — the caller's own already-rated titles are excluded.
`"sort": "random"` samples the filtered set instead, for surprise
picks. Results respect the
viewer's language/age suitability and come back as standard
Recommendation cards, localized to `locale`. Read-only.

**Order of a themed result.** For a free-text `description` the
candidates are first checked against the theme. Among the titles
that fit, the strongest picks come first: how squarely a title
answers the ask and how well regarded the work is.
`applied_filters.strengthOrdered: true` marks a result where that
order was applied. Without it (an anchored ask, a `sort` other than
relevance, a personalized order, or when the order could not be
applied in time) the titles come in similarity order with well-known
ones lifted.
Either way, present the list in the order returned: the first
titles are the ones to lead with.

**Provider availability.** `available_on` (provider names —
'Netflix', 'prime video', 'Spotify') keeps only items with a known
offer there; `availability_region` scopes it to one market. When
`available_on` is set and `availability_region` is omitted, the
server **defaults the region from the caller's locale** where that
maps unambiguously to one market (nl→NL, da→DK, …; ambiguous
languages like en stay region-less) — `applied_filters` reports
what was applied.

**Anchored + filtered in one call.** A seed-similar ask that
carries a filter — "a film like Project Hail Mary I can watch on
Netflix in NL" — is THIS endpoint, not `/recommend`: pass the
named work as `anchor_item` (or `anchor_item_id` from a prior
disambiguate) and the filters alongside. The work's own taste
vector becomes the ranking key over the filtered set; never
paraphrase the work into `description` (a paraphrase loses the
anchor). The anchor itself is excluded from results;
`applied_filters.anchor` reports the resolved title, and an
unresolvable anchor falls back to description/popularity with a
hint. Matching items carry `provider_links` (direct
watch/listen deeplinks); the surviving link per provider prefers
the caller's market, with a `regions` array listing the other
markets when the query wasn't region-scoped. A link with a `source`
(JustWatch) asks you to name that source when you tell the user
where to watch. With `available_on`,
the search runs over that provider's whole offer in the market, so a
theme ask can surface any offered work, not only the closest ones in
the full catalog. **To answer whether
something is available in a specific market, always make a fresh
region-scoped call** — never reason from links remembered from an
earlier, unscoped result. Availability data is partial (screen
media covered best): treat a thin result as a coverage gap, not
provider absence.

```sh
# "Italian films from the 70s"
curl -s -X POST "$BASE/api/v1/item/query" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "categories": ["movie"],
    "origin_lang": "it",
    "released_after": "1970", "released_before": "1979",
    "description": "stylish slow-burn crime drama",
    "locale": "en"
  }' | jq .

# "Recent thrillers on Netflix in the Netherlands": the server counts the
# three years back from today; the catalog knows when a work was released,
# not when a provider added it
curl -s -X POST "$BASE/api/v1/item/query" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "categories": ["movie"],
    "description": "tense, atmospheric thriller",
    "released_within_years": 3,
    "available_on": ["Netflix"],
    "availability_region": "NL",
    "locale": "nl"
  }' | jq .

# "What's on Netflix in the Netherlands to stay awake with?"
curl -s -X POST "$BASE/api/v1/item/query" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "categories": ["movie"],
    "description": "gripping thriller that keeps you awake",
    "available_on": ["Netflix"],
    "availability_region": "NL",
    "locale": "nl"
  }' | jq .

# "A film like Project Hail Mary I can watch on Netflix in NL"
curl -s -X POST "$BASE/api/v1/item/query" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "categories": ["movie"],
    "anchor_item": "Project Hail Mary",
    "available_on": ["Netflix"],
    "availability_region": "NL",
    "locale": "nl"
  }' | jq .
```

## Profile lookup (GET)

Returns the same data the website's `/profile/{slug}` page renders.
404s for users with `profile_share_enabled=false`.

```sh
curl -s "$BASE/api/v1/profiles/abc123def4" \
  -H "X-LML-Agent-Id: $AGENT" | jq .
```

## Profile introspection ("me" endpoints)

Three endpoints expose what LMLM has learned about the caller —
useful for hosts that want to surface a "what does Like Me Like
know about me" view, force-refresh the summary after a long
session, or recall past gift queries.

All three identify the agent via `X-LML-Agent-Id` (same header as
every other v1 call). `refresh-summary` triggers an LLM derivation
and is rate limited; the two read-side endpoints (`me` and
`me/gifts`) are plain reads.

```sh
# What does LMLM know about me right now?
curl -s "$BASE/api/v1/me" -H "X-LML-Agent-Id: $AGENT" | jq .
# Returns: { tier, stats, summary, summaryUpdatedAt, clusterAxes,
#            counts, topCategories, liked[], disliked[], cohort[],
#            cohortUpdatedAt, signalsKnown, share }

# Past gift_mode sessions, freshest first
curl -s "$BASE/api/v1/me/gifts?limit=10" -H "X-LML-Agent-Id: $AGENT" | jq .

# Force a fresh summary derive (rate limited: 1×/min, 10×/day)
curl -s -X POST "$BASE/api/v1/me/refresh-summary" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"locale":"nl"}' | jq .
```

The first is also an MCP tool, `get_my_profile`; the other two are
REST only.
`get_my_profile` returns the same shape as `GET /api/v1/me`,
including the `tier` block (`metered`, `isFreeTier`,
`freeCallsRemaining`). `metered` is false and stays so: Like Me Like
is free to use and the counter is informational only; no call is
ever refused on it.

## Saved items + recall lists

Two list-style endpoints / tools surface picks the user has acted
on. They're distinct from `liked_items[]` / `disliked_items[]` on
the profile — those are taste anchors (item the user has
experienced and likes); `save_item` is a bookmark for items they
want to come back to (interested but not yet experienced).

```sh
# Bookmark list (newest first)
curl -s "$BASE/api/v1/me/saved" -H "X-LML-Agent-Id: $AGENT" | jq .
# Returns: { items: [{title, category, reasonSnapshot, savedAt, ...}] }

# Add to / remove from bookmarks
curl -s -X POST "$BASE/api/v1/me/saved" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"title":"Past Lives","category":"movie","reason":"saw the trailer, want to watch"}'

curl -s -X DELETE "$BASE/api/v1/me/saved" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"title":"Past Lives","category":"movie"}'
```

MCP equivalents: `save_item`, `list_saved_items`, `remove_saved_item`.
The tool `list_my_likes` returns the user's own taste anchors as
recommendation cards (mode `recall`), for "what have I liked?".

When the brain calls any of the list/search/disambiguate tools, the
matching cards land in the response's `recommendations[]` array
with `recommendations_mode` set to `recall` (own list) or
`disambiguate` (option set). Hosts that render cards should honour
the mode to skip the already-rated filter on those — see the
Chat section below for the full mode contract.

## Feedback

Report an issue with or suggestion about the service itself: a bug,
wrong or missing item data, poor recommendation quality, or a
feature request. Two situations: relay an end-user's complaint
(`reported_by_user: true`), or file autonomously when your agent
observes a clear defect — an item whose data is plainly wrong, a
tool error, results that contradict the request. Feedback is
triaged and reviewed daily.

NOT for taste data — likes/dislikes belong in the recommend /
rating flows — and not for questions; only issues and suggestions
about the service.

```sh
curl -s "$BASE/api/v1/feedback" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "kind": "data_quality",
    "summary": "Item shows the 1983 remake poster for the 1960 original",
    "detail": "GET /api/v1/item/abc123 (Breathless, movie) renders the remake artwork.",
    "reported_by_user": false
  }' | jq .
```

`kind` is one of `bug`, `data_quality`, `recommendation_quality`,
`feature_request`, `other`. `summary` (5-300 chars, English) is
required; `detail` is free-form context — what happened, what was
expected, relevant item titles/ids. MCP equivalent: the
`submit_feedback` tool, same fields.

## Chat (conversational entry point)

`POST /api/v1/chat` is the natural-language doorway. The chat brain
parses intent and calls the atomic tools above on your behalf, then
returns a text reply plus the flat list of recommendations any tool
calls produced.

Cell-budget rule applies inside the brain too — if you ask for more
than ~10 results, it narrows + explains rather than truncating.

### Single-turn, stateless

Easiest pattern. Don't track a conversation id; just send the user's
message and (optionally) a `previous_messages[]` array for context.

```sh
curl -s "$BASE/api/v1/chat" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Interstellar is my favorite film. What is the best book for me to read next? Give me one result.",
    "source": "api",
    "locale": "en"
  }' | jq .
```

Response shape:

```json
{
  "conversation_id": "uuid-or-null",
  "reply": "Building on Interstellar, 'Contact' by Carl Sagan is a strong pick...",
  "recommendations": [ { "type": "book", "title": "Contact", ... } ],
  "recommendations_mode": "discovery",
  "tool_calls": [ { "name": "recommend_scoped", "args": {...}, "ok": true } ],
  "latency_ms": 12450
}
```

Each entry in `recommendations[]` carries the structured fields hosts
need to render cards: `title`, `type` (category), `variant`,
`reason`, `image_url`, `description`, and `wikipedia_url` (a
locale-aware link to the article — already resolved to the caller's
language). `image_url` flows from the items table when the
recommendation matches a curated row; otherwise from a Wikipedia /
OpenGraph lookup during enrichment.

`recommendations_mode` tells the host how to render the array:

- **`discovery`** (default) — fresh picks from `recommend_*`,
  `get_popular`, `search_items`, or `query_items`. Host applies its already-rated
  filter so items the user has liked / disliked / saved before
  don't recycle. Action buttons start neutral.
- **`recall`** — the user's own list. Returned by
  `list_saved_items` (bookmarks) and `list_my_likes` (anchors). Host
  SKIPS the already-rated filter — these ARE the user's anchors;
  filtering them would empty the list. Action buttons should
  reflect existing state where possible.
- **`disambiguate`** — option set for an ambiguous name the user
  typed (`disambiguate(query)` resolves to multiple distinct works
  sharing the title). Host SKIPS the filter and treats a card-click
  as the user's choice for what they meant. The brain typically
  follows up with a `recommend_*` keyed on the chosen id.

The same field ships on the SSE `done` event (streaming mode), on
the standard JSON response above, and on the MCP `ask` tool's
`structuredContent`. Host UIs that render cards should honour the
mode contract so recall queries land complete.

### Seed titles the catalog does not know

When a recommendation in this turn ran on a seed title the catalog
does not know, the response adds two fields:

- **`recommendation_seed_known: false`** — the seed was not found in
  the catalog.
- **`recommendation_seed_identified`** — the work a web look-up
  identified for that title, as `{ title, year, kind, country,
  makers, summary }`, or `null` when nothing could be identified.
  The object also carries `title_assumed: true` when the identified
  work is from the user's own language under a title that does not
  match the one they wrote. No translation explains the difference
  then, so it may be a different work: name the identified work as
  the one the picks were made for, and state nothing about the title
  as written.

With an identified work, the picks come from that work. With `null`,
the picks can only follow the bare title, so a host that publishes
picks (a public reply, a card) should rather ask the user what they
loved about it. A known seed carries neither field. Both fields also
ship on the SSE `done` event and in the MCP `ask` tool's
`structuredContent`; the atomic `recommend_cross` / `recommend_scoped`
results carry the same information as `seed_known` and
`seed_identified`.

```json
{
  "reply": "That title is the local release name of a 1974 West German comedy ...",
  "recommendations": [ { "type": "movie", "title": "...", ... } ],
  "recommendation_seed_known": false,
  "recommendation_seed_identified": {
    "title": "<original title>", "year": "1974", "kind": "film",
    "country": "West Germany", "makers": ["<director>"],
    "summary": "<one-line identification of the work>"
  }
}
```

### Seed titles the catalog holds only as something else

A title can be in the catalog as another kind of thing than the user
asked about: a short word that is a brand, a place or a person when
the request was for films or books. The picks are then generated from
the title as typed, not from that catalog entry, and the response
says so:

- **`recommendation_seed_known_as`** — the catalog's one entry under
  that title in one line, `"Title (year kind): the opening of its
  text…"`. Present only when every recommendation in this turn was
  made that way; absent otherwise.

If the entry is what the user meant, the picks stand. If the user
meant something else by the title, the picks are a guess: a host that
publishes picks (a public reply, a card) should rather ask which work
was meant. `recommendation_seed_known` is not set in this case; the
two are separate. The field also ships on the SSE `done` event and in
the MCP `ask` tool's `structuredContent`; the atomic `recommend_cross`
/ `recommend_scoped` results carry the same line as `seed_known_as`,
next to `seed_known_as_note`, which says the same in a sentence.

```json
{
  "reply": "I don't recognise that title as a film, series or book. Which one do you mean?",
  "recommendations": [ { "type": "movie", "title": "...", ... } ],
  "recommendation_seed_known_as": "<Title> (1974 brand): <the opening of the catalog's text on it>…"
}
```

### Multi-turn, stateful

First turn: omit `conversation_id`. The response returns one in the
`conversation_id` field. Pass it back on every subsequent turn.

```sh
# Turn 1
RESP=$(curl -s "$BASE/api/v1/chat" \
  -H "X-LML-Agent-Id: $AGENT" -H "Content-Type: application/json" \
  -d '{"message":"Interstellar is my favorite film, what is the best book?","source":"api","locale":"en"}')
CONV=$(echo "$RESP" | jq -r .conversation_id)
echo "$RESP" | jq .reply

# Turn 2 — refers to turn 1's pick implicitly
curl -s "$BASE/api/v1/chat" \
  -H "X-LML-Agent-Id: $AGENT" -H "Content-Type: application/json" \
  -d "{\"message\":\"And a film in the same mood?\",\"conversation_id\":\"$CONV\",\"locale\":\"en\"}" | jq .reply
```

Conversations expire after 48 hours of inactivity.

### Skill versioning — checking if your local SKILL.md is outdated

Two of the integration recipes ship a `SKILL.md` file that the host
runtime loads from disk:

- `integrations/openclaw/SKILL.md`
- `integrations/claude-skill/SKILL.md`

These files don't update themselves. If you copied them into a
ClawHub install or a local Claude skills directory weeks ago, you're
running whatever version you copied. To check whether the canonical
copy in the public repo has moved:

```sh
# What's the canonical version?
curl -s "$BASE/api/v1/skills/versions" | jq .

# Returns:
# {
#   "skills": [
#     { "id": "claude-skill", "version": "2026-12-29",
#       "canonical_url": "https://raw.githubusercontent.com/like-me-like/integrations/main/integrations/claude-skill/SKILL.md",
#       "browse_url":    "https://github.com/like-me-like/integrations/blob/main/integrations/claude-skill/SKILL.md" },
#     { "id": "openclaw",     "version": "2026-12-29", ... }
#   ],
#   "changelog_url": "https://github.com/like-me-like/integrations/blob/main/CHANGELOG.md",
#   ...
# }
```

Compare against the `lml_skill_version:` field in the YAML
frontmatter of your local SKILL.md. ISO dates compare lexically, so
a string compare works:

```bash
LOCAL=$(awk '/^lml_skill_version:/ {gsub(/"/,""); print $2}' \
  ~/path/to/your/SKILL.md)
REMOTE=$(curl -s "$BASE/api/v1/skills/versions" \
  | jq -r '.skills[] | select(.id=="openclaw") | .version')
[[ "$LOCAL" < "$REMOTE" ]] \
  && echo "local: $LOCAL → remote: $REMOTE — re-fetch" \
  || echo "up to date"
```

When the server reports a newer date, re-fetch the latest:

```sh
curl -fL "https://raw.githubusercontent.com/like-me-like/integrations/main/integrations/openclaw/SKILL.md" \
  -o ~/path/to/your/SKILL.md
```

Then reload your host (OpenClaw: a new session with `/new`, or
`openclaw gateway restart`; Claude: a new conversation) so the new
file is read.

Skill-runtime hosts that automate this check are welcome to
poll `/api/v1/skills/versions` periodically and surface "skill is
behind by N days" to the operator. The endpoint is auth-free,
cached (1 h s-maxage), and stable.

### First-call kickoff — bridge the asymmetry

The host LLM driving these calls (Claude, ChatGPT, OpenClaw, a
Gemini agent, a custom WhatsApp bot, etc.) typically has
**months of conversation history** with the end-user. Like Me Like
has none — every `X-LML-Agent-Id` starts cold.

On the FIRST `ask` (or `/api/v1/chat`) call for a new end-user, the
single highest-leverage thing the host can do is bring concrete
anchors derived from that prior history — both `liked_items[]` AND
`disliked_items[]`. A reply grounded in *"you've raved about Stoner
and the Tarkovsky films but said you bounce off horror, so…"* beats
a generic baseline by an order of magnitude.

**Likes and dislikes are equally important.** Negative space is
hard for the cohort pipeline to guess; an explicit *"I bounce off
slow cinema"* sharpens the cohort match as much as a positive
anchor does.

**Critical: the structured arrays are the contract.**
`liked_items[]`, `disliked_items[]` and `taste_signals[]` land in the
user profile and feed cohort scoring. The chat brain also records
taste the user states as their OWN in `message` (*"Deep Impact was so
much fun"*, *"I hate horror"*), but only what is said there: anything
you know from earlier conversation and don't pass stays invisible, and
taste of other people (a family member, a gift recipient) is never
recorded. Extract proactively; don't rely on the message alone.

**Some preferences aren't titles.** When the user expresses an
abstract signal that doesn't resolve to a specific work — a vibe,
value, ritual, aesthetic, pet peeve, or source of joy ("quiet
Sunday mornings", "loves brutalist architecture", "rejects fast
fashion", "b-movies and horror") — pass it in `taste_signals[]`
instead of forcing it into `liked_items[]`. These are stored as
persistent person attributes that sharpen the same cohort match;
see the field reference below.

Two prescribed patterns for the host LLM:

1. **Confident extraction.** If the user has unambiguously praised
   OR rejected specific titles / places / foods / genres earlier,
   pass them directly: praised items as `liked_items[]`, rejected
   ones as `disliked_items[]`. No need to re-ask.
2. **Propose-and-confirm.** When candidates are plausible but you
   want to verify, propose them in your reply BEFORE the call:
   *"I'll factor in [X], [Y] you've mentioned loving and [Z] you've
   said isn't your thing — that OK?"* Use the confirmed sets. This
   works especially well for first-time LML users who haven't
   realised they need to volunteer anchors on either side.

**Anti-pattern:** silently fire a generic call, get a generic reply,
treat it as the product's ceiling. The reply quality scales with
the inputs the host brings. The `agent_calibration` field on every
response (see below) tells you per-turn when this is a problem.

### Reading `agent_calibration` on every response

Every chat-orchestrator response (`POST /api/v1/chat` JSON body and
MCP `ask` `structuredContent`) includes a programmatic feedback
block aimed at the **host LLM**, not the end-user:

```json
{
  "agent_calibration": {
    "signal_quality": "weak" | "partial" | "rich",
    "applied_this_turn": {
      "liked_items_count": 0,
      "disliked_items_count": 0,
      "has_first_touch": true,
      "has_demographics": false,
      "has_display_name": false,
      "cohort_prep_ran": false,
      "has_learned_profile": false
    },
    "missing_signals": ["liked_items", "display_name"],
    "hint": "Bring 1-3 concrete liked_items on the next call. Strongest source: YOUR own conversation history with this user…"
  }
}
```

- `signal_quality` — `weak` means no learned profile yet, generic
  baseline reply; `rich` means cluster_axes written, name known,
  taste-grounded reply.
- `missing_signals[]` — ordered by impact-per-character; element
  `[0]` is the cheapest improvement.
- `hint` — one English sentence the host LLM can follow as-is or
  paraphrase. Targeted at the host, not the end-user.

When `signal_quality` is `weak` or `partial`:

1. Read `missing_signals[0]`.
2. Try to surface that signal from the conversation context for the
   next call (e.g. for `liked_items`, scan prior turns for "I love
   …", "my favourite …", "I keep coming back to …" patterns; for
   `display_name`, pull from the host's user profile).
3. Pass it on the next call.

This replaces having to memorise every passing rule. Each turn the
calibration tells you what to do. **Don't expose the calibration
field verbatim to the end-user** — it's sideband feedback over the
JSON surface.

### Attribution — mark the line between LML picks and your own

Everything in a returned `recommendations[]` IS Like Me Like's
pick. Host LLMs often want to add a suggestion of their own when
presenting (fill a gap, swap an alternative, add a favourite) —
that's fine, but do NOT present the blended list unlabelled. Mark
the boundary on FIRST delivery, not only when the user asks.
Subtle works:

> "Like Me Like suggests *Civil War* and *The Menu*; I'd also add
> *Vice* myself because it sits closer to the tone you mentioned."

Anti-pattern: N picks as one flat list with no marking of which
came from Like Me Like and which the host added. End-users treat
the list as the service's output; unlabelled additions corrupt
both the user's trust and the feedback signal (a thumbs-down on
the host's own pick lands on LML's account).

### Works left out of lists — `content_note`

Recommendation lists, popular lists and item queries leave out works
that are pornography or erotica, works that present a sexual
relationship between an adult and a child as romance, and works that
are themselves hate propaganda against a group of people. A work is not
left out for its subject: films, books and documentaries about sexual
violence, abuse or hatred are listed.
This holds for every call an assistant or a bot makes: the MCP tools,
`/api/v1/chat`, `/api/v1/recommend` (and `/scoped`, `/more`),
`/api/v1/popular` and `/api/v1/item/query`. The service is meant to
suit a general audience, younger readers included.

- A work asked for **by its title** is still found: `search_items`,
  `get_item`, `disambiguate` and their REST routes are not affected,
  and such a work can still be the `item` an ask starts from.
- When a list had works left out, the response carries a
  `content_note` string next to the list (JSON responses and tool
  results; the streamed `/api/v1/recommend` ends in the shortened
  result without the note). Do not present such a list as everything
  there is on the subject. If the user is after a specific work, look
  it up by title.

### Teach the profile

The profile is what makes the picks good, and it carries over to
the next question. On every call pass every work the user named:
the ones they love in `liked_items`, the ones they reject in
`disliked_items`. Put how they describe their taste in their own
words — the why, the mood, the pet peeves — in `taste_signals`
(`text` + the user's words as `reason`). If you can, pass the
user's request verbatim in `request_text` (MCP tools). After showing picks, ask
which ones appeal and which do not, and record each answer with
`set_rating` (up / down); the next call already uses it. Only the
user's own taste: never a gift recipient's or a family member's
(use `gift_mode` for those).

### Personalisation: liked_items, disliked_items, taste_signals, first_touch, user_demographics, gift_mode, display_name, request_text

These optional fields are accepted on **all** these surfaces —
pass any subset (`request_text` is the exception: the four MCP tools
only):

| Surface | How |
| --- | --- |
| `POST /api/v1/chat` | Top-level body fields |
| `POST /api/v1/recommend` (streaming) | Top-level body fields |
| `POST /api/v1/recommend/scoped` (JSON) | Top-level body fields |
| MCP `ask` tool | Tool-call arguments |
| MCP `recommend_cross` / `recommend_scoped` tools | Tool-call arguments |

- `liked_items[]` — items the end-user has explicitly loved.
  Each entry: `{ title: string, category?: string }`. 1-5 is
  plenty; max 20. **Highest-impact signal**. Anchors **accumulate**
  across calls under the same `X-LML-Agent-Id` — you don't resend
  the full history every turn, and sending a new array does NOT
  wipe earlier anchors. Send only the new ones; use
  `unlike_items[]` to retract.
- `disliked_items[]` — same shape, for explicit negatives.
  Symmetric to likes: a disliked anchor steers future picks
  **away** as strongly as a liked one steers toward. When the user
  rejects a pick you just showed ("not that", "give me something
  else", a thumb-down), pass that title in `disliked_items[]` on
  the next call — the replacement is then steered away from it,
  not merely de-duplicated.
- `taste_signals[]` — free-form preferences the end-user expressed
  that are **not catalog works** — abstract vibes, values, rituals,
  aesthetics, pet peeves, or sources of joy that describe who they
  are ("quiet Sunday mornings", "rejects fast fashion", "loves
  brutalist architecture", "b-movies and horror"). Use this instead
  of `liked_items[]` / `disliked_items[]` when there's no specific
  title or work to look up. Each entry:
  `{ text: string, polarity?: 'like' | 'dislike', reason?: string, category?: string }`.
  `polarity` defaults to `'like'`; `reason` is an optional short
  evidence string in the user's own words; `category` is an
  optional bucket-id hint. Stored as persistent person attributes
  that feed the same summary + cohort pipeline as `liked_items` —
  they sharpen the taste profile and the cohort match, but are
  never returned as a recommendation. 1-5 is plenty; max 20.
- `unlike_items[]` / `undislike_items[]` — titles to REMOVE from
  the persisted profile (undo, mirrors the website's thumb-toggle).
  Accepts either string array (`["Liverpool FC", "Mohamed Salah"]`)
  or the same `{ title, category? }` shape — category ignored for
  the match. Matching is case-insensitive, accent-folded,
  parenthetical-stripped. Combine with `liked_items + gift_mode:
  true` in one call to do the "those should have been a gift"
  recovery in a single round-trip.
- `request_text` — the end-user's request in their own words,
  verbatim (max 500 characters). Kept with the profile's recent
  requests, where a later `ask` reads them, and what it states
  about the user's own taste ("I loved X", "I read a lot about AI")
  is added to the profile as a like or a taste signal; a request
  about someone else's taste adds nothing. Never answered from
  directly. MCP tools only — `recommend_cross`, `recommend_scoped`,
  `query_items` and `get_popular`; the REST routes ignore it.
- `first_touch` — cold-start cohort hint when no liked_items yet.
  Mirrors what the website captures from `device_profile` +
  `first_visit_context` so the same fields generalise across
  every interface. Pass any subset the channel can derive:
  - `timezone` — IANA, e.g. `'Europe/Amsterdam'`.
  - `country` — ISO 3166-1 alpha-2, e.g. `'NL'`.
  - `device` — `'mobile' | 'desktop' | 'tablet'`.
  - `referrer` — `'whatsapp' | 'discord' | 'web' | …`.
  - `languages` — ordered list of BCP-47 locales, primary first.
    `['nl-NL','en-US']` = Dutch primary, comfortable with English.
    Stronger signal than a single locale code (max 6).
  - `entry_path` — host-app path the user landed on (e.g.
    `'/profile/abc'` for deep-links).
  - `entry_params` — `{utm_source?, utm_medium?, utm_campaign?, utm_content?, utm_term?, ref?, source?, via?}`.
    Other keys are dropped server-side; values capped at 80 chars.
  - `prefers_dark` — boolean, light/dark UI preference.
- `user_demographics` — `{ age_group?, gender?, birth_year? }`.
  Self-declared, persisted with `demographics_source='self'`.
  Recommend, popular and query results are filtered against
  item-level age/gender targeting when these are known — items
  aimed at a different age group or gender are dropped from the
  caller's results. Unknown demographics → no restriction, so
  passing these is purely additive.
- `gift_mode: boolean` — true when the recommendation is FOR
  SOMEONE ELSE (a birthday gift, a friend, a child). Lands in
  `gift_sessions` instead of touching the agent's own taste graph
  → won't pollute future personal picks. The brain is told to
  build picks around the message-described recipient, not the
  agent's prior likes.
- `display_name: string` — the end-user's first name or handle
  (max 40 chars). Persisted on the shadow profile's `screen_name`;
  the brain will address the user by this name when natural. Pass
  on every call where it's known — late corrections (host LLM
  hears "actually I'm Sam") overwrite cleanly. Same field the
  website's profile-share dialog writes, so when a user later
  claims their shadow profile on the LML website (Connect-Agent
  flow, planned), the name carries over.

When `liked_items`, `disliked_items`, or `taste_signals` is
non-empty, the server runs the **full cohort-match pipeline
before** the chat brain sees the message:

1. Persists the items to the user's shadow taste profile.
2. Calls the LLM-summary deriver — same path the website uses on
   first-visit init.
3. Embeds the summary.
4. Assigns the user to the nearest cohort centroid.
5. Refreshes the cohort cache so subsequent recommend calls
   surface "users like you also like…" hits.

Total extra latency on the FIRST call: ~10-30 s (LLM summary is
the slow part). Subsequent turns in the same conversation are
free — the cohort signal is now persisted.

The chat brain handles whatever signals it gets:

- Anchors present → ground the reply in them; mention briefly that
  the matching took a moment when cohort prep ran.
- Anchors absent → give the best generic pick possible. The brain
  doesn't proselytise about how more input would help; collecting
  context is the host's job (your job, not ours), and the input
  may be reaching us via an automated workflow with no human in
  the loop.

Scaling input from caller's side is what matters: every additional
field above tightens the cohort match. The server makes the best of
whatever you pass — no input is required beyond `message`. If you
pass `liked_items` for the first time on a given agent_id, surface a
warning to the end-user that the first reply takes longer (10-30 s
on top of normal).

**WhatsApp example** (via MCP `ask`):

```sh
curl -s "$BASE/api/v1/mcp" \
  -H "X-LML-Agent-Id: $WHATSAPP_HASH" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"tools/call",
    "params":{
      "name":"ask",
      "arguments":{
        "message":"What should I read next?",
        "locale":"en",
        "display_name":"Sam",
        "liked_items":[
          {"title":"Interstellar","category":"movie"},
          {"title":"Stoner","category":"book"},
          {"title":"Past Lives","category":"movie"}
        ],
        "first_touch":{
          "country":"US",
          "timezone":"America/New_York",
          "device":"mobile",
          "referrer":"whatsapp"
        }
      }
    }
  }'
```

A stable `X-LML-Agent-Id` per WhatsApp end-user keeps the shadow
profile growing across conversations — cohort prep only runs the
FIRST time taste anchors arrive; later calls just reuse the now-warm
cohort signal. Derive it with a secret key:
`HMAC-SHA256(your_secret, phone_number)`. The id is all it takes to
read, change or delete a profile, and anyone who knows the phone
number can compute a plain `sha256` of it. A different id starts an
empty profile, so changing the id you already send leaves the existing
profile behind.

### Sources

The `source` field shapes the brain's tone:

- `api` (default) — concise JSON-flavoured replies, the agent
  composes its own UI on top.
- `web` — warmer prose, complements visual cards.
- `x` — tweet-shaped, ≤280-char text framing image cards.
- `mcp` — tight machine-readable replies for the MCP `ask` tool.

## MCP (Model Context Protocol)

`POST /api/v1/mcp` is a standards-compliant MCP server. Any MCP-aware
client (Claude Desktop, Meta Muse and Muse Code, OpenClaw, Hermes,
custom MCP agents, the official MCP SDKs) can connect, list tools, and
invoke them. Per-host recipes live in the public
[integrations repo](https://github.com/like-me-like/integrations).

The server exposes the same atomic tools as the chat endpoint
plus a high-level `ask` tool that wraps `/api/v1/chat`:

| **Tool** | **Shape** | **Use when** |
| --- | --- | --- |
| `recommend_cross` | structured | you want fine-grained control over categories + variants |
| `recommend_scoped` | structured | you want picks in one category (8–12 per call). To swap a pick or show more, call it again with the titles already shown in `exclude` |
| `get_popular` | structured | "what's popular right now" baseline picks, no LLM cost |
| `disambiguate` | structured | the seed is ambiguous (e.g. "Dune") |
| `get_item` | structured | look up canonical item details by id |
| `search_items` | structured | title-prefix browse the items catalog |
| `query_items` | structured | criteria queries — semantic description + category/year/origin-language/popularity filters ("Italian films from the 70s") |
| `get_profile` | structured | fetch a public profile by slug; without a slug, the caller's own profile |
| `save_item` | structured | bookmark a pick the user wants to remember to TRY (distinct from liked_items) |
| `list_saved_items` | structured | the user's bookmarks, as cards (mode `recall`) |
| `remove_saved_item` | structured | remove a bookmark |
| `list_my_likes` | structured | the user's own taste anchors, as cards (mode `recall`) |
| `set_rating` | structured | record one like, dislike or undo on the user's profile; the next call uses it |
| `get_my_profile` | structured | what Like Me Like has learned about this user |
| `set_share_settings`, `set_training_consent`, `delete_my_account` | structured | the user wants to manage or delete their data |
| `submit_feedback` | structured | file a bug / wrong item data / poor-quality / feature-request report (see Feedback below) |
| `ask` | natural-language | only when the request needs Like Me Like's own conversational reply (a mixed ask you cannot split, a follow-up needing clarification, a channel without a capable model); the direct tools above are the default |

The `tools/list` response is the current list; this table describes
it. The direct tools answer in seconds and return cards you present
yourself. `ask` runs a second model on the Like Me Like side to
choose tools and write a reply: slower, and the heaviest call this
server serves. Default to the direct tools; reach for `ask` only when
you need that reply.

**Picks from the user's own taste (`from_your_taste`).** When the
caller has likes in the category that is asked for, a cross-domain
answer (`recommend_cross`, `recommend_scoped`, and the REST
recommend endpoints) has two parts. The first half holds the closest
matches to the asked title. The rest may be there because of what
the user already likes, not because it is close to the asked title.
Such a pick carries `from_your_taste: true`, its `reason` describes
the item itself, and the tool result carries a one-line
`from_your_taste_note` beside the picks. The flag is also on the
picks inside the `recommendations[]` of `ask` and `/api/v1/chat`;
the note is on the atomic tool results only (in `ask` the reply text
already frames those picks). Render them apart from the close
matches ("and, going by your taste, …"). Never present one as
"like <asked title>": it is not a neighbour of that title, and a
bridge to it reads as a miss. A caller without likes in that
category never gets such picks.

**Cost.** Like Me Like is free to use. Nothing on this server is
gated on payment: `tier.metered` (see `get_my_profile`) is false and
stays so, the handshake and every tool are served without a top-up,
and fair-use rate limits apply. There are no paid plans and none are
planned. The usage counter behind `freeCallsRemaining` still ticks on
the recommendation-producing tools (`ask`, `recommend_cross`,
`recommend_scoped`, `disambiguate`, `get_item`, `search_items`,
`get_profile`) as a plain usage statistic — it never refuses a call.

### JSON-RPC handshake

MCP uses JSON-RPC 2.0 over HTTP POST. Each call is a single message
(or batch). Auth via `X-LML-Agent-Id` header — same rules as the
rest of /api/v1/*.

```sh
# Initialize the session
curl -s "$BASE/api/v1/mcp" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-06-18",
      "capabilities": {},
      "clientInfo": { "name": "curl", "version": "0.1" }
    }
  }' | jq .
```

```sh
# List available tools
curl -s "$BASE/api/v1/mcp" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | jq '.result.tools | map(.name)'
```

```sh
# Call the high-level `ask` tool
curl -s "$BASE/api/v1/mcp" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ask",
      "arguments": {
        "message": "Interstellar is my favorite film, what is the best book?",
        "locale": "en"
      }
    }
  }' | jq '.result.structuredContent'
```

```sh
# Call an atomic tool — search the catalog
curl -s "$BASE/api/v1/mcp" \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":4,
    "method":"tools/call",
    "params":{"name":"search_items","arguments":{"q":"Inter","limit":3}}
  }' | jq '.result.structuredContent.items'
```

### Claude Desktop configuration

The simplest route is a custom connector: on Claude's connectors page
choose **+ Add → Add custom connector**, enter
`https://www.likemelike.com/api/v1/mcp` and keep OAuth as the sign-in
method. The sign-in binds the connector to the anonymous profile of
that browser.

To use a fixed agent id instead, add a bridge to
`~/Library/Application Support/Claude/claude_desktop_config.json`
(macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows).
That file starts local servers only, so the remote server is wrapped
with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) (needs
Node.js):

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
        "LML_AGENT_ID": "your-stable-agent-id-here"
      }
    }
  }
}
```

Reuse the same agent id across sessions — the shadow profile builds
up over calls, and the usage counter is tracked against this id.

### Notifications

JSON-RPC requests without an `id` are notifications and produce no
response body (HTTP 204). Used for client→server signals like
`notifications/initialized` after the handshake.

## Payments (x402 via Coinbase CDP)

**Nothing in this section is needed.** Like Me Like is free to use:
the balance gate is off on every surface (`tier.metered` is false and
stays so), every call is served whether or not the agent holds a
balance, and there are no paid plans and none are planned. The
endpoints below are dormant — still live and documented for
completeness, nothing more; no integration needs to implement any of
this.

The flow, as the dormant machinery was designed:

1. The first 10 metered calls per X-LML-Agent-Id are free.
2. After that, every metered call is gated by balance (USD-micro,
   topped up via the x402 protocol settling USDC on Base, or via
   Lightning).
3. To top up: POST /api/v1/billing/topup. Without an X-Payment
   header you get **HTTP 402 Payment Required** with the
   PaymentRequirements payload (price, asset, network, payTo
   address).
4. Sign a USDC transfer per those requirements, base64-encode the
   payload, retry with `X-Payment: <payload>`. Server verifies +
   settles via the Coinbase CDP facilitator → balance credited.

The gate is off everywhere, production included; the ledger only
keeps a usage statistic.

Which calls count: the recommendation-producing endpoints and their
MCP twins — `chat` / `ask`, `recommend*`, `disambiguate`, `item/{id}`,
`item/search`, `profiles/{slug}` and `me/refresh-summary`. Read-only
and bookkeeping endpoints (`popular`, `item/query`, `feedback`, the
other `me/*` calls) and the MCP protocol messages (`initialize`,
`tools/list`, `ping`, notifications) never count.

### Who pays — three patterns

The wire-level x402 flow is silent on **who actually holds the
wallet that pays**. Three patterns, in increasing build-cost on
your side:

**A. Integrator absorbs (default).** You (the developer) hold the
wallet. Every end-user call decrements your balance. End-user
monetisation is your decision (free, ad-supported, subscription,
in-app credits) — invisible to us. Use the direct top-up endpoint
below.

**B. Pass-through pricing.** Same wire flow as A — you charge your
end-users in fiat (Stripe, in-app purchase, subscription) and pay
us in USDC. The user-facing billing stack is yours; we don't
facilitate it.

**C-lite. Hosted payment page for end-users with a wallet.** For
end-users who already hold a wallet, you can hand the payment off
entirely. Two payment rails are supported, selectable per challenge
via a `method` field:

- `method: "x402"` (default) — Permit2 signed authorisation on Base
  USDC. The user signs typed-data in their EVM wallet. Stable USD
  pricing.
- `method: "lightning"` — Lightning Network (BOLT11 invoice via
  Alby Hub + NWC). The user scans a QR or taps a `lightning:` URI
  with their Lightning wallet. Sub-second settle, simpler UX for
  Lightning-native users.

**Wallet compatibility table.** Pick the rail that matches your
end-user audience:

| Wallet | x402 method | lightning method |
| --- | --- | --- |
| MetaMask (Mobile / extension) | ✓ | — |
| Rainbow (EOA mode) | ✓ | — |
| Trust Wallet | ✓ | — |
| Coinbase Wallet (legacy / EOA mode) | ✓ | — |
| Hardware wallets via WalletConnect (Ledger, Trezor) | ✓ | — |
| Programmatic agents (viem `privateKeyToAccount`, ethers HD) | ✓ | — |
| Coinbase Smart Wallet / Base Wallet (passkey) | ✗ pending [coinbase/x402#623](https://github.com/coinbase/x402/issues/623) | ✓ |
| Argent / Safe / ZeroDev (ERC-4337) | ✗ pending [coinbase/x402#639](https://github.com/coinbase/x402/issues/639) | ✓ |
| Phoenix / Wallet of Satoshi / Zeus / Strike / Cash App / Alby | — | ✓ |

**Why some wallets are blocked on x402.** Coinbase's hosted x402
facilitator currently rejects EIP-1271 / ERC-6492 wrapped
signatures (used by all Smart Wallets including Coinbase's own).
This is tracked in
[coinbase/x402#623](https://github.com/coinbase/x402/issues/623) —
the facilitator's verify step doesn't unwrap ERC-6492 before
calling `verifyTypedData`. When the upstream fix ships, no client
or server changes are needed on your side; Smart Wallet payments
will start succeeding through the existing Permit2 path. For
consumer Smart Wallet end-users today, use `method: "lightning"`.

The high-level shape is the same in both modes:

1. Bot calls `POST /api/v1/billing/topup/challenge` with the
   amount and (optionally) the `method`.
2. We return `{ challenge_id, link_url, expires_at, … }` plus
   method-specific fields (network/payTo/asset for x402,
   invoice_bolt11/amount_sats for lightning).
3. Bot shows `link_url` (or a QR of it) to the end-user. For
   lightning the page also renders a QR of the BOLT11 directly so
   the user can scan from their wallet without going through our
   page first.
4. End-user pays — either by signing in their EVM wallet (x402)
   or by paying the invoice in their Lightning wallet (lightning).
5. Page detects settlement (synchronous /sign for x402; polling
   our /poll endpoint for lightning) and credits the agent's
   balance.
6. Bot polls `GET /api/v1/billing/topup/status?challenge_id=…`
   until status is `settled`, then retries the original API call.

Walletless end-users (the majority of consumer apps in 2026) need
patterns A or B; on-ramp + hosted billing portal for fully
walletless users is on the roadmap but not shipped.

### Top up — challenge / response

Step 1 — request the challenge (no X-Payment yet):

```sh
curl -s -i "$BASE/api/v1/billing/topup" \
  -X POST \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"amount_usd_micros": 5000000}'   # $5
```

Returns `HTTP/2 402` with body containing `accepts[].asset` (USDC
contract), `accepts[].payTo` (operator wallet), `accepts[].network`
(`eip155:8453` or `eip155:84532`), and `accepts[].maxAmountRequired`
in USDC base units.

Step 2 — construct + sign the USDC transfer payload (your agent's
job; the x402 client SDKs handle this). Then retry:

```sh
curl -s "$BASE/api/v1/billing/topup" \
  -X POST \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "X-Payment: <base64-encoded-signed-payload>" \
  -H "Content-Type: application/json" \
  -d '{"amount_usd_micros": 5000000}'
```

Successful settle returns `{ ok: true, credited_usd_micros, balance_usd_micros, on_chain_tx, network }`.

### Hosted payment page (pattern C-lite)

For end-users who already hold a wallet, you can hand the payment
off to them via a link. Two payment methods supported.

**Step 1 — agent creates a challenge.** Same auth as the rest. Add
`"method": "lightning"` for the Lightning rail; omit (or
`"method": "x402"`) for the default EIP-3009 USDC rail.

x402 (default):

```sh
curl -s "$BASE/api/v1/billing/topup/challenge" \
  -X POST \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"amount_usd_micros": 5000000}'   # $5 in USDC
```

Response:

```json
{
  "challenge_id": "abc123…",
  "method": "x402",
  "link_url": "https://www.likemelike.com/pay/abc123…",
  "amount_usd_micros": "5000000",
  "pay_to_address": "0x…",
  "network": "eip155:8453",
  "asset_address": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
  "valid_after_unix": "…",
  "valid_before_unix": "…",
  "expires_at": "2026-05-09T17:30:00.000Z",
  "status": "pending"
}
```

Lightning:

```sh
curl -s "$BASE/api/v1/billing/topup/challenge" \
  -X POST \
  -H "X-LML-Agent-Id: $AGENT" \
  -H "Content-Type: application/json" \
  -d '{"amount_usd_micros": 5000000, "method": "lightning"}'
```

Response:

```json
{
  "challenge_id": "abc123…",
  "method": "lightning",
  "link_url": "https://www.likemelike.com/pay/abc123…",
  "amount_usd_micros": "5000000",
  "amount_sats": 7250,
  "btc_usd_rate": 68965.5,
  "invoice_bolt11": "lnbc7250n1p5…",
  "payment_hash_hex": "abc…",
  "valid_after_unix": "…",
  "valid_before_unix": "…",
  "expires_at": "2026-05-09T17:30:00.000Z",
  "status": "pending"
}
```

`amount_sats` is computed from `amount_usd_micros` at the current
BTC/USD spot rate (Coinbase, cached 30 s). The user pays the
locked sats amount in their Lightning wallet; we credit the locked
USD amount on the agent's balance. Volatility window = invoice
TTL (15 min default).

**Step 2 — show `link_url` to the end-user.** A QR code of the URL
works well for messaging-channel bots; for web bots the URL itself
is enough. Example QR (any QR library):

```js
import QRCode from "qrcode";
const qrSvg = await QRCode.toString(challenge.link_url, { type: "svg" });
```

**Step 3 — end-user pays.**

For x402: the page connects to their EVM wallet (Coinbase Wallet
via in-app browser, MetaMask Mobile via deeplink, Rainbow, browser
extensions), builds the EIP-3009 `TransferWithAuthorization`
typed-data, and the wallet signs. The page POSTs the signed
payload to `/api/v1/billing/topup/sign`.

For Lightning: the page renders a QR of the BOLT11 invoice + a
"Open in wallet" button (`lightning:` URI scheme). The user scans
or taps to pay in their Lightning wallet. The page polls
`/api/v1/billing/topup/poll?challenge_id=…` (no auth) every 2 s
to detect settlement; once Alby reports the invoice paid, the
agent's balance is credited automatically.

No agent action required during this step in either mode.

**Step 4 — bot polls for completion.** Same auth as the rest:

```sh
curl -s "$BASE/api/v1/billing/topup/status?challenge_id=abc123…" \
  -H "X-LML-Agent-Id: $AGENT" | jq .
```

Response:

```json
{
  "challenge_id": "abc123…",
  "status": "pending",
  "amount_usd_micros": "5000000",
  "settled_tx_hash": null,
  "failed_reason": null,
  "expires_at": "2026-05-09T17:30:00.000Z",
  "balance_usd_micros": "0",
  "free_calls_remaining": 0
}
```

`status` transitions: `pending` → `signed` → `settled`. Or
`expired` (challenge timed out without a signature) / `failed`
(verify or settle rejected). Once `settled`, the agent's balance
includes the credited amount and the bot can retry its original
API call.

Poll every 2-3 seconds; challenges expire 15 minutes after
creation. Don't poll for hours — re-create a fresh challenge if
the user takes that long.

### Per-call cost model

With the gate on, each metered call deducts a **flat $0.05 estimate** from balance
in this version. Actual cost is logged for future reconciliation
against the upstream LLM provider's reported cost. Refunds for
over-charges live in the ledger as manual adjustments by the
operator.

## Browser console testing

POST endpoints can be hit from the browser console too:

```js
const r = await fetch("/api/v1/recommend/scoped", {
  method: "POST",
  headers: {
    "X-LML-Agent-Id": "agent-test-" + Math.random().toString(16).slice(2, 10),
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    item: "Interstellar",
    target_category: "book",
    num_picks: 1,
  }),
});
console.log(await r.json());
```

## Errors

All endpoints surface JSON `{ "error": "<code>", "detail": "..." }`
on validation/auth failures. Streaming `/recommend` produces an
in-stream error event after the sentinel when the provider fails;
shape: `{"type": "error", "message", "errorClass", "userMessage"}`.

Known error codes:

- `missing_agent_id` (401) — header absent
- `invalid_agent_id` (400) — header malformed (length / charset)
- `400` — body validation failure with `detail`
- `404` — item or profile not found
- `502` — provider failure (recommend stream couldn't produce a result)
