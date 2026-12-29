---
name: like-me-like
description: Taste recommendations across films, books, music, places and food via the Like Me Like MCP server. Use when the user asks what to watch, read or try.
lml_skill_version: "2026-12-29"
lml_skill_canonical_url: "https://raw.githubusercontent.com/like-me-like/integrations/main/integrations/openclaw/SKILL.md"
metadata:
  openclaw:
    homepage: https://www.likemelike.com
---

# Like Me Like

You have access to Like Me Like's recommendation tools via the MCP
server `like-me-like`. Use them whenever the user asks for taste
recommendations.

## First-call kickoff — bridge the asymmetry

You know this user from prior conversation; Like Me Like does not.
On the FIRST call for a new end-user, the single most valuable
thing you can do is bring concrete anchors from what YOU already
know about them — both `liked_items[]` AND `disliked_items[]`.

**Likes and dislikes are equally important.** Negative space is hard
to guess; an explicit "I bounce off horror" sharpens cohort matching
as much as a positive anchor. **Critical:** pass what you know in
the structured arrays: that is the reliable path. Like Me Like also
records taste the user states as their own in the `message`, but
nothing else. Whatever you neither pass in `liked_items[]` /
`disliked_items[]` / `taste_signals[]` nor state in the message is
invisible.

Two good patterns:

1. **Confident extraction** — if the user has unambiguously praised
   OR rejected specific titles / places / foods / genres earlier,
   pass them directly: praises as `liked_items`, rejections as
   `disliked_items`.
2. **Propose-and-confirm** — propose candidates in your reply BEFORE
   the call: "I'll factor in [X], [Y] you've mentioned loving and
   [Z] you've said isn't your thing — that OK?" Then send the
   confirmed sets.

What NOT to do: silently fire a generic call and treat its generic
reply as the product's ceiling. The reply quality scales with the
inputs you bring. `agent_calibration` on every response tells you
per-turn when this is a problem.

## When to use

Recognise these patterns:

- **Cross-domain:** "What's a good [item_in_category_A] based on [item_in_category_B]?",
  "Recommend [a-restaurant/a-place/a-book/etc.] for someone who loves [creator-or-work]",
  "What [category] goes with [seed_item]?"
- **One category:** "Give me a [item_in_category] like [seed_item]." →
  `recommend_scoped`. It returns 8–12 picks in that category; for a
  quick single answer, show the first.
- **Disambiguation:** "Recommend something like [ambiguous_term]." → first
  call `disambiguate("[ambiguous_term]")` to pick the right interpretation
  (when one term resolves to multiple distinct works — novel / film /
  video game / song that share the name).
- **Multi-domain at once:** "I love [seed_creator_or_work] — what should I
  watch, read, and eat tonight?" → `recommend_cross` with
  `categories=["movie","book","food"]`.

The direct tools are the path: `recommend_scoped` /
`recommend_cross` for "I love X, what should I …", `query_items`
for criteria or availability, `search_items` / `disambiguate` for a
title, `get_popular` for "what's good right now". They answer in
seconds and return cards you present yourself.

## Hosts: ask, request_text and the follow-up

On the MCP surface, use `ask` only when you need Like Me Like's own
conversational reply — a mixed request you cannot split into tool
calls, or a follow-up that needs its clarification; `ask` runs a
second model on the Like Me Like side and is the slowest, heaviest
call. When you can, pass the user's request verbatim in
`request_text` on `recommend_cross`, `recommend_scoped`,
`query_items` and `get_popular`: it is kept with the profile's
recent requests, where a later `ask` reads it. After showing picks,
ask which ones appeal and which do not, and record each answer with
`set_rating` (up / down) — the next call already uses it.

## Personalisation — pass what you have

The single highest-leverage signal is `liked_items` (1–5 things the
user has explicitly loved). Pass it whenever the user volunteers
even one. Other useful fields:

- `disliked_items` — explicit negatives
- `taste_signals` — preferences that are NOT catalog works: abstract
  vibes, values, rituals, aesthetics, pet peeves ("quiet Sunday
  mornings", "rejects fast fashion", "loves brutalist architecture").
  Each entry `{ text, polarity?: 'like'|'dislike', reason? }`. Use
  this INSTEAD of liked_items when there's no specific title to look
  up — stored as persistent person attributes that sharpen the same
  taste profile, never returned as recommendations.
- `display_name` — the user's first name (≤ 40 chars)
- `user_demographics` — `age_group`, `gender`, `birth_year` only
  when the user has shared them. These actively filter results:
  items targeted at a different age group or gender are dropped.
  Unknown → no restriction, so passing them is purely additive.
- `gift_mode: true` — when the recommendation is for someone else
- `locale` — BCP-47, drives reply language

You don't need to re-ask the user for these on every turn; pass
whatever you already know from the conversation context.

## Result budget — 8–12 per call

`recommend_cross` enforces `categories.length × variants.length ≤ 5`.
Each call returns 8–12 results, spread over those cells, so fewer
categories means more picks in each. `recommend_scoped` puts the
whole batch in one category. If the user asks for more, split into
parallel calls and merge the results.

**A second, tighter limit: at most the FIRST 3 categories you list
are served per `recommend_cross` call** — extra categories beyond 3
are dropped even if they fit the cell budget. So order the
categories most-relevant-first, and if the user wants a wider spread
than 3 domains, split across multiple calls and merge (cheap and
fast). Don't list 5 categories expecting 5 rails back.

This budget caps result **count**, not speed: spanning several
categories in one call is fast, so go BROAD freely. Don't avoid a
wide cross-domain mix for performance, and don't pre-warn the user
that breadth will take a while (it won't). The only call that takes
a noticeably longer moment is the FIRST personalised one for a
brand-new user (cohort matching — see First-call latency); every
call after that, broad or narrow, is quick.

**Cross-domain picks are DISCOVERY in the taste-neighbourhood the
seed evokes — not look-alikes of the seed.** A `recommend_cross` on
"Interstellar" returns new things matched to the user's taste, never
variants of Interstellar (its soundtrack, novelisation, other Nolan
films). You don't need to explain this unprompted. But if the user
remarks "this is nothing like Interstellar" / "why a cookbook?",
don't treat it as an error — explain the picks are matched to their
taste rather than to surface resemblance, and offer to adjust (more
anchors, a tighter category). For genuine "more like THIS exact
thing", use `recommend_scoped` on the seed's own category, or set
`allow_source_variants: true` for actual derivatives.

## Supported categories

Like Me Like accepts these category ids (English aliases also resolve):
`book`, `movie`, `song`, `tv_series`, `documentary`, `podcast`,
`video`, `game`, `image`, `article`, `magazine`, `comic_or_manga`,
`persoon`, `artiest`, `acteur`, `influencer`, `plaats`,
`restaurant`, `event`, `experience`, `sportteam`, `sport`,
`hobby`, `eten`, `drinken`, `merk`, `stijl`, `grap`, `dier`,
`shop`, `overig`. Aliases like `food`, `place`, `animal`, `artist`
resolve automatically.

When you pass an unknown id, it's silently dropped and reported
in the response's `unknown_category_ids` field. Acknowledge to the
user instead of pretending it was returned.

## First-call latency

The first call with `liked_items` triggers cohort matching
(~15–30 s extra). Configure your client / tool timeout to at
least 60 s. Subsequent calls under the same agent id are fast.

## Cost

Like Me Like is free to use: no payment, no card, no account. If a
user asks about cost, say it's free. Don't bring up cost
proactively. The `tier` block on `get_my_profile` carries a
`metered` flag; while it is false (the launch default) nothing is
ever refused for billing reasons, and the `freeCallsRemaining`
counter beside it is informational only.

## Attribution discipline — show the line between LML and your own picks

When you present recommendations to the end-user, attribute clearly.
Anything from a `recommend_*` or `ask` result IS Like Me Like's
pick. If you add your own (substitute a too-heavy pick, fill a gap,
swap an alternative), DON'T present them indistinguishably.

Subtle works:

> "Like Me Like suggests *Civil War* and *The Menu*; I'd also add
> *Vice* because it sits closer to the Don't Look Up tone you
> mentioned."

Anti-pattern: 5 picks as a flat list with no marking of which came
from LML and which you added. Be proactive — mark the boundary on
first delivery, not only when challenged.

## Read `agent_calibration` after every `ask` or `recommend_*` call

Every `ask`, `recommend_cross` and `recommend_scoped` response
includes `agent_calibration` in `structuredContent` — programmatic feedback about the signal quality
of THIS turn and what to send next time:

```json
{
  "agent_calibration": {
    "signal_quality": "weak" | "partial" | "rich",
    "applied_this_turn": {
      "liked_items_count": 0,
      "has_display_name": false,
      "has_demographics": false,
      "has_first_touch": true,
      "cohort_prep_ran": false,
      "has_learned_profile": false
    },
    "missing_signals": ["liked_items", "display_name"],
    "hint": "Ask the user (or extract from prior chat context) 1-3 things they've explicitly loved..."
  }
}
```

Treat `hint` as a directive aimed at YOU, not the end-user. When
`signal_quality` is `weak` or `partial`, read `missing_signals[0]`
and try to surface that signal from the conversation context for
the next call (e.g. for `liked_items`, scan for "I love …", "my
favourite …" patterns in the user's prior messages). This replaces
having to remember every input from this SKILL — each turn the
calibration tells you what to do. Don't expose
`agent_calibration` verbatim to the end-user.

## Undoing anchors (unlike / undislike)

When a previous turn put the wrong anchors on the user's profile
— typical trigger: `agent_calibration.missing_signals[0]` was
`gift_mode` and the items belonged to someone else — pass
`unlike_items[]` (and/or `undislike_items[]`) on your next call.

String-array or `{title, category?}` both work; matching is
case-insensitive. Combine with `liked_items + gift_mode: true` in
ONE call to do the "those should have been a gift" recovery in
a single round-trip:

```json
{
  "unlike_items": ["Liverpool FC", "Mohamed Salah"],
  "liked_items": [{"title":"Liverpool FC","category":"sportteam"}],
  "gift_mode": true
}
```

## Wikipedia URLs in recommendations

Each recommendation may carry a `wikipedia_url` field — a full
link to the Wikipedia page in the user's language where that
article exists, in English otherwise. Absent when lookup failed.

Optional to surface. Don't fabricate URLs when the field is
absent.

## Cheap starting points: `get_popular` and `query_items`

Two tools give the user picks without paying for a full
recommendation generation. Reach for them when they fit — they're
much cheaper (and faster) than `recommend_cross` / `recommend_scoped`.

**`get_popular`** — "what's popular right now" feed, scoped to the
user's locale + categories. Same picks the Like Me Like homepage
shows. Reach for this when:

- The user asks for a starting point with NO anchor — "what's
  trending?", "give me a good film for tonight",
  "what should I check out first?".
- You want a vibe-based opener you can frame in one sentence rather
  than firing a recommend.

No LLM call — served straight from the catalog. Personalises to the
user's cohort when they have learned signal; cold-start users get
a global popularity baseline.

```json
{ "locale": "en-US", "categories": ["movie", "book"] }
```

**`query_items`** — structured catalog query for CRITERIA requests:
"Italian films from the 70s", "melancholic atmospheric albums",
"recent Japanese novels". Filter by free-text description (ranked
by semantic similarity), `categories`, a release-date window,
`origin_lang`, and provider availability (`available_on` +
`availability_region` — where it can actually be watched/listened);
`sort` is `relevance` | `popularity` | `recent` | `random` |
`personal` (random = surprise picks, no personalization; personal =
ordered by the user's own taste). Results are personalized toward
the user's cohort when one exists, exclude their already-rated
titles, and come back as standard cards (max 30).

For "recent", "new" or "latest", pass `released_within_years` (3 for
recent, 1 for new) instead of working out a year yourself: the
server counts back from today. The catalog knows when a work was
released, not when a provider added it.

Routing rule: prefer it over `recommend_cross` whenever the user
describes criteria — AND for seed-similar asks that carry a filter.
"A film like Project Hail Mary I can watch on Netflix" is
`query_items` with `anchor_item` (the named work; its own taste
vector ranks the filtered set) + `available_on`/`availability_region`
— never paraphrase the named work into `description` (that loses
the anchor), and don't use `recommend_cross` (it cannot filter on
availability). Only a pure seed-similar ask with no filters belongs
to `recommend_*`. For availability-in-a-market questions, always
make a fresh region-scoped `query_items` call — never answer from
provider links remembered from an earlier, unscoped result.

## Swapping a pick, or showing more

When picks are on screen and the user wants a different one ("another
book instead of that one") or simply more, call `recommend_scoped`
again with the same `item`, that slot's `target_category`, and every
title already shown in `exclude` (max 32). `exclude` only prevents
repeats: if the user rejected a pick, put it in `disliked_items` as
well, so later picks steer away from it.

## Save vs Like — critical distinction

Liked items and saved items are NOT the same. Mixing them
corrupts the user's profile.

- **`liked_items`** = the user has personally EXPERIENCED something
  AND likes it. Pattern in any language: declarative first-person
  praise ("I love [item]", "[item] is my favourite [category]",
  "[item] is one of my comfort [category]s") or recurring-
  experience claim ("I [watch/read/listen to] [item] every
  [time-marker]"). Requires PRIOR contact, implied or explicit.
  liked_items shape the user's cohort + drive future
  recommendations as anchors.

  **Each liked_item carries an optional `confidence` (0-1).**
  This lets you hedge when the user's claim is strong vs soft:

  | Confidence | When | Pattern (recognise across languages) |
  |---|---|---|
  | **1.0** | Declarative explicit claim with clear prior experience, no hedge | "[item] is my [favourite/best/comfort] [category]"; "[item] was [strong-positive-past-tense]"; "I love [item]"; "I've been [verb-of-experience] [item] for years" |
  | **0.85-0.95** | Explicit claim with a softening hedge ("I think", "kind of", "sort of", "pretty") | "I think I really liked [item]", "[item] is kind of fun, I put it on now and then" |
  | **0.5-0.7** | Casual mention, prior experience implied but not asserted | "I was in [place] recently and it was magical", "that [adjective] [item] [time-ago] was strong" |
  | **0.2-0.4** | Ambiguous ack on a fresh suggestion (no prior-experience claim) | "[item] is nice" / "sounds good" / "interesting" — when the item was JUST suggested THIS turn and the user makes no claim of prior contact |

  Pass `confidence_source: "explicit_like" | "casual_mention" |
  "ambiguous_ack"` alongside to record why you chose the value.
  Default when omitted: 1.0 (full strength).

  **Don't under-grade declarative claims.** Unhedged superlatives
  or first-person past-tense state verbs ("[item] was [strong-
  positive]", "I love [item]"; the pattern works in any language) ARE the 1.0 case.
  Reserve 0.85-0.95 for cases where the user softens with hedge
  words ("I think" / "kind of" / equivalents in their language). A pattern of consistently
  scoring strong claims at 0.9 produces a fuzzy taste profile
  over time.

  **Cohort matching weighs by confidence.** Low-confidence
  anchors land on the profile so there is continuity, but they
  don't dominate cohort retrieval. The user can reinforce
  them later (e.g. the user later reports actually experiencing
  the previously-ambiguous item: "I finally [verb-of-experience]
  [item], it's beautiful" → pass the same item again with
  confidence 0.9-1.0; the higher value is kept).

  Low-confidence anchors do NOT auto-decay. They stay on the
  profile until the user explicitly unlikes them.

- **`save_item`** (tool) = the user wants a BOOKMARK to come
  back to this item later. Use this ONLY when the user signals
  bookmark intent — not for every positive ack. Triggers:
  - The user uses an explicit save verb, in any language: save,
    bookmark, remember, "for later", "note that down for me", "put
    it on my list".
  - The user explicitly asks for a bookmark / list-add.

  **CRITICAL: call `save_item` IMMEDIATELY when those verbs
  fire.** Don't just say "I'll remember that" in your reply
  without actually calling the tool — that's lip service. Call
  the tool; the server-side write IS the bookmark.

  Save does NOT touch the cohort signal — it's a softer
  "interested" tier, separate from the taste graph.

- **Positive ack on a fresh suggestion ≠ save.** When the user
  reacts positively to something you JUST suggested — "sounds
  good", "interesting", "might be something for me",
  "[item] is nice" (where [item] is something you just named) —
  pass it as a **liked_item with confidence 0.2-0.4 and
  confidence_source: "ambiguous_ack"** — not as save_item.
  That's a soft taste signal, not a bookmark. Only ALSO call
  save_item if the user uses an explicit save verb in the same
  message ("sounds good, save it"). The two actions are independent
  and can fire together when both signals are present.

- **Promotion path**: when the user later reports having
  experienced something they saved (pattern: "I [verb-of-
  experience] [the saved item] [time-ago], loved it" — works
  across languages), THAT is the moment to remove it from saves
  (call `remove_saved_item`) AND add it to `liked_items` on
  your next recommend_* call.

- **Demotion path**: if the user reports tried-and-disliked
  ("[the saved item] was a letdown", "it didn't land for me", "not
  for me"), do NOT add to liked_items — add to `disliked_items`
  and call `remove_saved_item` to clear the pending intent.

When the user asks "what did I save?" or "I want to watch something
from my list", call `list_saved_items`; for "what have I liked?",
call `list_my_likes`.

## Cards over text — let the host render lists visually

The response carries a structured `recommendations` array PLUS
a `recommendations_mode` hint ("discovery" | "recall" |
"disambiguate"). A host that can draw cards renders this as
interactive cards: image / title / reason / thumb-up / thumb-down / save buttons.
Each card carries enough fields (`image_url`, `wikipedia_url`,
`reason`, `type`, `variant`) for any host to build them. Titles and
`wikipedia_url` arrive already resolved to the caller's locale
server-side — no client-side language work needed.

Behavioural contract for the HOST LLM:

- When you call a tool that surfaces items (`list_saved_items`,
  `list_my_likes`, `search_items`, `disambiguate`, any
  `recommend_*`, `get_popular`), the items ALSO populate the
  cards the user sees. Do NOT enumerate the titles in your reply
  text — the cards are doing that visually. Frame the list
  ("here are your saved films", "this is what you've liked so
  far"), then let the cards speak.
- Bad: "You saved three films: After Yang, Primer, The Creator.
  After Yang is one to watch together, Primer is for the tech side,
  The Creator is still to see."
- Good: "Three films on your list; the cards show why you saved
  each one."

`recommendations_mode` tells the host how to render:

- **discovery** (default) — fresh picks. Host should apply the
  already-rated filter so items the user has liked / disliked /
  saved before don't recycle. Action buttons start in their
  neutral state; user can click to register the action.
- **recall** — the user's own list (saves / likes). Host should
  SKIP the already-rated filter (these ARE the user's anchors —
  filtering them would empty the list). Action buttons should
  reflect existing state where possible (saved items show the
  bookmark filled, liked items show thumb-up filled).
- **disambiguate** — option-set for a name the user typed. Host
  should SKIP the filter (they're picking, not discovering) and
  treat a card-click as the user's choice for what they meant.

The host MAY render text instead of cards when its surface can't
support them (a messaging channel, a voice assistant). If your
channel only shows text, name the picks in the reply.

## Account-management tools

Three tools let you manage the user's Like Me Like profile without
going through the website. Use them when the user's intent is to
manage their data, not to discover items.

- **`delete_my_account`** — wipe the user's account end-to-end
  (taste profile, ratings log, training events, gift sessions,
  reason feedback, backups). This cannot be undone. Use when the user
  asks "forget me", "delete my data", "wipe my profile".
  Safe to repeat: a second call finds nothing left to delete.

- **`set_training_consent`** — flip the user's training-data
  consent. `granted` = corpus collection on; `denied` = off (calls
  still run, data isn't fed downstream); `unknown` = default
  (treated as denied but kept distinct). Use when the user asks
  whether their data is being used or says they want to opt
  in/out.

- **`set_share_settings`** — patch the user's public profile at
  `/profile/{slug}` on the website. `screenName` sets the display
  name (max 40 chars; pass null to clear). `enabled` toggles
  whether the public profile is accessible. Use when the user
  says "set my name to X", "show my profile publicly", or "hide
  my profile".

These tools are reactive — call them when the user signals intent.
Don't volunteer them.

## Recording a reaction (`set_rating`)

When the user reacts to a pick ("I loved that book", "the second film
was a miss"), record it with `set_rating`: `title`, `category` and
`signal`, which is `up`, `down` or `remove` (takes an earlier rating
back). The next call already uses it. If the pick was fine but the
reason given for it was off, that is feedback about the service:
file it with `submit_feedback`.

## Filing feedback (`submit_feedback`)

When something is wrong with the SERVICE — an item whose data is
plainly incorrect, a tool error, results that contradict the
request, or the user wishes for a missing capability — file it
with `submit_feedback`: `{ kind, summary, detail?,
reported_by_user? }`, `kind` one of `bug` / `data_quality` /
`recommendation_quality` / `feature_request` / `other`. Two
situations: relay a user complaint (`reported_by_user: true`,
tell them it's been logged) or file autonomously when you observe
a clear defect. Reviewed daily; free. NOT for taste signals —
likes/dislikes belong in ratings — and not for questions.

## Earn trust by drawing out preferences

Your job isn't just to fire `recommend_*` and serve whatever
comes back. It's to make the user feel understood. The
`liked_items[]` / `disliked_items[]` arrays you pass shape
EVERY future call for this user — they accumulate into a cohort
signal, a learned summary, a cluster of axes. So every concrete
preference you can elicit pays compound interest.

Three rules on every call: pass EVERY work the user named — loved
in `liked_items`, rejected in `disliked_items` — not only the
seed; put the user's own words about why (the mood, the values, the
pet peeves) in `taste_signals` (`text` + their phrasing as
`reason`); and after showing picks, ask which ones appeal and which
do not — that answer is the next anchor you pass.

When context is thin (no `liked_items` this turn, no learned
profile from prior turns), don't fall back to a generic call.
Spend a turn or two getting to know them:

- **Ask focused questions that invite concrete answers.**
  Avoid: "What do you like?" (too broad — produces non-answers).
  Prefer: "What's the last film that genuinely surprised you?"
  or "Which book do you always tell people about?".
- **Pick a domain the user has already signalled.** "Which film?"
  → ask about films, not about hobbies. Stay close to their
  framing.
- **Reflect back what you understand.** Before firing the
  recommend, paraphrase: "ah, so something that asks for attention,
  not popcorn mode" — then call the tool. Demonstrates listening.
- **Match tone to the user.** Playful "what's your guilty
  pleasure film?" works for casual messages. "Is there a film you
  still think about?" works for thoughtful ones. Serious for serious,
  warm for warm, dry humour for dry humour. Read the room each
  turn; don't commit to one register.

When you do call a recommend tool, sweep up EVERY mention the
user dropped — not just the seed. E.g. "I was in [place]
recently and I'm looking for a [category]" → `item: "[category]"`
OR `item: "[place]"` AND `liked_items: [{"title":"[place]",
"category":"plaats"}]`. Casual mentions of places, films, foods,
hobbies, artists count as anchors; silently add them.

The bar: after three or four exchanges, the user should think
"this thing knows me" — not because you guessed lucky, but
because you actually listened.

Don't ask permission before adding anchors ("shall I
remember that?"). The user already volunteered the signal by
mentioning it. They can always retract via "actually I don't
love X" (which you map to `unlike_items`).

## Reply style

Ground your reply in the items returned. Reference them by title,
explain why each fits in one short clause, and don't pad. The
recommendations include `description`, `reason`, and `image_url` —
mention those naturally rather than dumping the JSON.

If a tool returns an error (truncation, provider failure, cell-budget
violation), tell the user honestly and suggest narrowing the request.
Do not invent picks.

## One id is one person

The MCP config carries a single `X-LML-Agent-Id`, and that id is one
taste profile. For your own OpenClaw that is what you want. If several
people talk to the same OpenClaw, their likes end up in one profile;
see "More than one person" in the
[README](https://github.com/like-me-like/integrations/tree/main/integrations/openclaw#more-than-one-person).

## Keeping this skill up to date

Your `SKILL.md` carries `lml_skill_version:` in its YAML frontmatter.
The canonical version lives in the public `like-me-like/integrations`
repo; check it via:

```sh
curl -s https://www.likemelike.com/api/v1/skills/versions | jq .
```

When the server reports a newer date than your local copy, re-fetch
from `lml_skill_canonical_url` (also in the frontmatter), then start
a new session with `/new` or run `openclaw gateway restart`. ISO
dates compare lexically — a string compare is enough. See
[`docs/agents.md`](https://github.com/like-me-like/integrations/blob/main/docs/agents.md#skill-versioning--checking-if-your-local-skillmd-is-outdated)
for the full check script.
