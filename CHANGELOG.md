# Changelog

All notable changes to the Like Me Like integrations repo. The
SKILL.md files in `integrations/openclaw/` and
`integrations/claude-skill/` carry an `lml_skill_version:` field in
their YAML frontmatter that matches the most recent date a SKILL
content change shipped — compare yours against the
[`/api/v1/skills/versions`](https://www.likemelike.com/api/v1/skills/versions)
endpoint, or eyeball the dates below.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Date stamps are ISO YYYY-MM-DD; meaningful skill content changes
bump that date. Pure copy-edits, typo fixes, and dev-facing README
changes do not bump the SKILL version.

## 2027-01-02

### Changed

- A link in `provider_links` can now carry `source`. When it says
  `JustWatch`, name JustWatch when you tell the user where to watch.
  `docs/agents.md` and `docs/openapi.json` describe the field.

### Fixed

- `docs/openapi.json` said that popular picks carry `provider_links`.
  They do not, and neither do picks from `/recommend/more`.

## 2026-12-29

### Changed

- The MCP server's `tools/list` is shorter since 2026-12-26. Five
  tools are no longer listed: `recommend_more`, `log_rating`,
  `submit_reason_feedback`, `list_my_gifts` and
  `refresh_my_summary`. A connection that still calls one gets an
  answer, and their REST endpoints are unchanged. Use
  `recommend_scoped` with `exclude` to swap a pick or show more, and
  `set_rating` to record a reaction. A host that keeps its own copy of
  the list (ChatGPT, Muse) needs a refresh.
- Both `SKILL.md` files (`lml_skill_version: "2026-12-29"`): follow the
  shorter list; 8–12 results per call instead of about ten;
  `released_within_years` for "recent" and "new"; all examples in
  English. The passages about context blocks and fields that MCP hosts
  never receive are gone.
- `integrations/openclaw/`: setup with `openclaw mcp add`, a request
  timeout in the config, a description that fits OpenClaw's limit, and
  a section on more than one person. `clawmanifest.json` and the
  `requires.mcp_servers` entry are removed: OpenClaw's documentation
  describes neither.
- `integrations/claude-desktop/`: the connector with OAuth sign-in is
  the recommended route; the bridge stays as the alternative.
- `integrations/chatgpt/`: the current steps for a custom MCP server.
  Custom GPTs were retired by OpenAI on 2026-12-11;
  `actions-openapi.yaml` stays until 2027-02-28 for workspaces with a
  deferral.
- `integrations/gemini/` and `integrations/grok/`: both APIs now
  connect to remote MCP servers, and that is the recommended route.

- Advice on `X-LML-Agent-Id` for apps with several users: derive it
  with a secret key (HMAC-SHA256) instead of a plain `sha256` of a
  phone number or user id, which others can compute. The server accepts
  any stable id as before; changing an id you already send starts an
  empty profile.

### Fixed

- `integrations/claude-skill/`: `claude mcp add` needs
  `--transport http` for this server.
- `integrations/hermes/`: tools are filtered with `tools.include` and
  `tools.exclude`, not `enabled_tools`.
- `integrations/gemini/` examples: the model's turn goes back
  unchanged, thought signature included, and several function calls in
  one turn are all answered. Current model names in both folders.

## 2026-12-18

### Added

- `released_within_years` on the item query (`docs/openapi.json`,
  `POST /api/v1/item/query`; `docs/agents.md`): only works released
  in the last N years (1 to 30), counted back from today by the
  server, for asks like "recent" or "new". An explicit
  `released_after` wins when both are given, and `applied_filters`
  shows the date that was used. The catalog knows when a work was
  released, not when a provider added it. `docs/agents.md` gains an
  example with a provider and region filter.

## 2026-12-13

### Fixed

A read-through of `examples/` and `integrations/` against the live
API. Server side nothing changed.

- Both `SKILL.md` files (`lml_skill_version: "2026-12-13"`): the
  passage that said taste is never read from the `message` now says
  what happens: the structured arrays are the reliable path, and
  taste the user states as their own in the message is recorded as
  well, nothing else. `query_items` lists `sort: personal` (ordered
  by the user's own taste). The card field is `image_url`, not
  `imageUrl`. The "Keeping this skill up to date" section no longer
  repeats a version date in its text; the frontmatter is the one
  place.
- `sort: personal` on the item query in
  `integrations/chatgpt/actions-openapi.yaml`,
  `integrations/gemini/tools.json` and `integrations/grok/tools.json`.
- `integrations/chatgpt/actions-openapi.yaml`: the item query answers
  with `items`, not `recommendations`.
- A missing `X-LML-Agent-Id` header gets a 401 (`missing_agent_id`),
  a malformed one a 400 (`invalid_agent_id`): the troubleshooting
  notes of `integrations/claude-desktop/` and `integrations/muse/`
  said 401 for both. The id in `examples/README.md` was shorter than
  the 8 characters an id needs.
- The direct tools are the default and `ask` is the conversational
  fallback (see 2026-10-16). The texts that still named `ask` or
  `/api/v1/chat` as the first way in now say so: the top-level
  README, the READMEs of `integrations/claude-desktop/`,
  `integrations/hermes/`, `integrations/muse/` and
  `integrations/openclaw/`, and the description line of
  `integrations/claude-skill/SKILL.md`.
- `integrations/openclaw/README.md`: the tool table showed seven
  tools. It now shows the direct tools and names the rest; the
  server's `tools/list` response is the full, current list.
- `integrations/muse/README.md`: Like Me Like cannot see the earlier
  conversation with Muse, only what Muse passes along. The text said
  preferences are never read from free text.

## 2026-11-27

### Added

- `title_assumed` on the identified seed of the chat response
  (`docs/openapi.json`, `recommendation_seed_identified`;
  `docs/agents.md`): `true` when the work a look-up identified for
  an unknown seed is from the user's own language under a title that
  does not match the one they wrote. No translation explains the
  difference then, so it may be a different work. A host that
  publishes picks should name the identified work as the one the
  picks were made for, and state nothing about the title as written.

## 2026-11-18

### Added

- `recommendation_seed_known_as` on the chat response
  (`docs/openapi.json`; `docs/agents.md`, "Seed titles the catalog
  holds only as something else"): present when every recommendation
  in the turn ran on a seed title the catalog holds only as another
  kind of thing than was asked about (a brand, a place or a person
  for a film or book request). The value is the catalog's one entry
  under that title in one line. If that entry is not what the user
  meant, the picks are a guess, and a host that publishes picks
  should rather ask which work was meant. The field also ships on
  the SSE `done` event and in the MCP `ask` tool's
  `structuredContent`; the `recommend_cross` / `recommend_scoped`
  results carry the same line as `seed_known_as`.

## 2026-11-17

### Changed

- Works left out of lists (`docs/agents.md`, "Works left out of lists"):
  recommendation lists, popular lists and item queries now also leave
  out works that are themselves hate propaganda against a group of
  people. A work is not left out for its subject: films, books and
  documentaries about hatred are listed, and a work asked for by its
  title can still be looked up.

## 2026-11-16

### Changed

- `recommendation_seed_identified` on the response of `/api/v1/chat`
  (`docs/openapi.json`): the identified work now carries `subtitle`
  next to `title`. `title` is the main title; `subtitle` is present
  when the work has one. A title given together with its subtitle is
  one work.

## 2026-11-09

### Added

- `year` on a candidate of `/api/v1/disambiguate`
  (`DisambiguateCandidate` in `docs/openapi.json`): the release year,
  when known. Two works of one title (a film and its remake) come back
  as two candidates, told apart by year; pass the chosen candidate's
  `id` as `item_id` / `anchorItemId`.

## 2026-10-17

### Changed

- `request_text` on `recommend_cross`, `recommend_scoped`, `query_items`
  and `get_popular`: what the request states about the end-user's own
  taste ("I loved X", "I read a lot about AI") is now added to the
  profile as a like or a taste signal, after the response. A request
  about someone else's taste, or a gift ask, adds nothing. The field is
  still never answered from directly.

## 2026-10-16

### Changed

- The direct tools are the default path; `ask` is the conversational
  fallback. The MCP server now sends `instructions` on `initialize`
  saying so, `ask` opens as "Conversational fallback — NOT the
  default", and `recommend_cross`, `recommend_scoped` and
  `query_items` open as the default tool for their kind of ask.
- Teach the profile: the field descriptions ask for every work the
  user named (`liked_items` / `disliked_items`), the user's own words
  about why in `taste_signals` (`text` + `reason`), and a follow-up
  after the picks recorded with `set_rating`. The SKILL.md files carry
  the same rules (`lml_skill_version: 2026-10-16`): a brain-safe
  "When to use", a new section "Hosts: ask, request_text and the
  follow-up", and three rules under "Earn trust by drawing out
  preferences".
- New optional `request_text` (≤ 500 characters) on `recommend_cross`,
  `recommend_scoped`, `query_items` and `get_popular`: the user's
  request verbatim, kept with the profile's recent requests, where a
  later `ask` reads it. MCP tools only; the REST routes ignore it.
- `docs/agents.md`: a "Teach the profile" section, the `ask` row and
  the paragraph under the MCP tools table, the `request_text` field.

## 2026-10-14

### Changed

- Works left out of lists (`content_note`): lists now leave out works
  that are pornography or erotica, and works that present a sexual
  relationship between an adult and a child as romance. A work is not
  left out for its subject alone: films, books and documentaries about
  sexual violence or abuse are listed. A work asked for by its title can
  still be looked up, as before.

## 2026-10-13

### Changed

- Lists leave out works whose main subject is sexual violence or the
  sexual abuse of a minor, on every assistant and bot call (MCP tools,
  `/api/v1/chat`, `/api/v1/recommend*`, `/api/v1/popular`,
  `/api/v1/item/query`); a work asked for by title is still found, and
  a shortened list carries a `content_note`. See "Works left out of
  lists" in `docs/agents.md`.
- Every MCP tool now carries a `title` next to its annotations (shown by
  hosts in tool lists and approval prompts). A connected ChatGPT app
  needs its refresh to pick the new manifest up.
- OAuth client registration: a `client_name` that claims a known host
  (ChatGPT, Claude, Gemini, Muse, Perplexity, Mistral, Copilot, Cursor,
  VS Code) is accepted only with redirect URIs on that host's own
  domains; at most 60 registrations per hour from one address. The
  consent page now states the address the user is sent back to, and
  marks a self-registered name as unverified.
- `X-LML-Agent-Id` values may not start with a reserved prefix
  (`cookie:`, `oauth:`, `x:`, `api:`, `x-service`); such a header gets
  a 400 `invalid_agent_id`.
- `GET /api/v1/profiles/{slug}` and the `get_profile` tool called with a
  slug no longer return another person's rejected items: `disliked` is
  always an empty list there. What someone rejected is not public. A
  caller still reads its own through `/api/v1/me`, `get_my_profile` and
  `list_my_likes`. The key stays in the response, so existing clients
  keep working. `docs/openapi.json` says so on the field.
- The `summary` of a profile read by slug is written for other readers:
  it describes the person's taste without naming the items they liked.
- Both `SKILL.md` files (`lml_skill_version: "2026-10-13"`): the
  paragraph on the persisted context names the lines the assistant gets
  now, which are the visitor's languages, how they came in and the part
  of the day. It no longer names a device, dark mode or the local time:
  the assistant on the website is not told the kind of device, the time
  zone, the weekday or the clock time any more, and it keeps what it is
  told out of its replies.

## 2026-10-03

### Changed

- `integrations/chatgpt/`: the recipe now leads with **Route A — a
  ChatGPT app** (remote MCP server + OAuth sign-in, per-user profile,
  all tools, developer-mode quick start, what to expect). The Custom
  GPT Action recipe is kept as Route B for people who publish their
  own GPT. Top-level README host table and the "platform not listed"
  note updated accordingly. Dev-facing README change, no SKILL bump.

## [2026-09-23]

### Changed — Like Me Like is free to use

The "paid API with a 10-call free tier" story is gone from every
recipe, the README, the examples and both SKILL.md files. Like Me
Like is free to use: no payment, no card, no account; fair-use rate
limits apply. The server's `tier` block (`GET /api/v1/me`, MCP
`get_my_profile`, the chat meta event) gained a `metered` flag —
`false` today — so a host can tell programmatically whether the
`freeCallsRemaining` counter beside it gates anything (it doesn't).
The prepaid-balance endpoints stay documented in `docs/agents.md`
§ Payments as optional, for a future paid tier.

SKILL content change → `lml_skill_version` bumped to `2026-09-23`
in both SKILLs (cost section rewritten; per-tool "consumes a
credit" notes removed).

## [2026-09-19] — recipe only, no SKILL version bump

### Added — Meta Muse recipe

New [`integrations/muse/`](integrations/muse/) recipe for Meta's
personal agent: the custom-connector prompt (remote MCP over
Streamable HTTP, `X-LML-Agent-Id` header entered via Muse's secure
credential prompt), how to pick a stable id, the per-user free tier
and which tools are metered, measured first-call latency, the
OpenAPI fallback prompt, and a Muse Code `settings.json` snippet.
Server side nothing changed; the SKILL.md files stay at
`2026-08-05`.

## [2026-05-14.5]

### Added — `recommendations_mode` parity on MCP `ask`

The render-mode hint (`"discovery"` / `"recall"` / `"disambiguate"`)
that the chat surface uses to drive its already-rated filter now
also ships in MCP `ask`'s `structuredContent`. Was already on
`/api/v1/chat`'s JSON + SSE done event; this closes the parity
gap so MCP hosts (OpenClaw, Claude.ai-style integrations) can
honour the same contract:

- **`discovery`** (default) — fresh picks; host applies its
  already-rated filter so items the user has engaged with don't
  recycle.
- **`recall`** — the user's own list from `list_saved_items` or
  `list_my_likes`; host skips the filter.
- **`disambiguate`** — option set from `disambiguate(query)`;
  host skips the filter.

### Changed — SKILL "Cards over text" expanded

The SKILL section that tells host LLMs to frame lists rather
than enumerate titles now includes the full per-mode rendering
contract (discovery / recall / disambiguate), plus the fields
hosts need to build matching cards (`image_url`, `wikipedia_url`,
`wikipedia_pages` for locale-aware Wikipedia links).

### Changed — `confidence_source` on UI-driven likes

Direct thumb-up writes via `POST /api/profile/like` now stamp
`confidence: 1.0` and `confidence_source: "explicit_like"` on
the resulting profile entry, matching the shape the chat brain
writes via tool-driven `liked_items[]`. Wire change — UI clicks
and brain-extracted likes now produce identical profile rows.

## [2026-05-14.4]

### Added — `search_items` and `disambiguate` surface as cards

Same upgrade as the list tools in `2026-05-14.3`: the items
these tools return now also populate the response's
`recommendations[]` so host UIs can render them as interactive
cards. `search_items` uses mode `discovery` (already-rated
filter applies); `disambiguate` uses mode `disambiguate` (filter
skipped — option set, not discovery).

## [2026-05-14.3]

### Added — new tool `list_my_likes`

Surfaces the user's own taste anchors (liked + optionally
disliked items) as recommendation cards. Use when the end-user
asks "what have I liked?" / "wat had ik geliked?" — the brain
calls this, the cards render the items visually, and the brain's
text reply frames the list rather than enumerating titles.

### Changed — `list_saved_items` surfaces as cards

The existing tool now also pushes its items into the response's
`recommendations[]` with mode `recall`. Was previously only
returning a structured `items` list in the tool result. Hosts
that render cards now get them for "what did I save?" queries
without changing the call shape.

### Added — `recommendations_mode` field

Render hint on `/api/v1/chat`'s JSON response and SSE `done`
event. See `2026-05-14.5` above for the full mode contract (the
field landed in `.3` but MCP parity arrived in `.5`).

### Added — SKILL "Cards over text" section

New SKILL section instructing host LLMs to frame lists ("hier
zijn je bewaarde films") rather than enumerate titles ("After
Yang, Primer, The Creator") when the host renders cards. The
host can override with a future `display_hints.cards: false` for
audio-only surfaces.

## [2026-05-14.2]

### Changed — locale-neutral SKILL examples

All concrete title references in the SKILL playbook (Stoner, Past
Lives, Friends, Lost in Translation, Sicilië, Paterson, Sea of
Voices, etc.) have been replaced with bracketed placeholders
(`[item]`, `[place]`, `[category]`, `[strong-positive-past-tense]`,
etc.). Trigger patterns now read as language-neutral structural
rules rather than NL/EN-skewed sample phrases.

**Why:** the previous sample phrases biased pattern-matching toward
Dutch and English. A host LLM whose end-user writes in French,
German, Japanese, etc. still has to apply the same rules but had
no in-prompt example in their language to ground on. Abstracted
patterns force rule-application instead of phrase-match — slightly
less precise but locale-fair.

**Trigger-vocabulary lists stay concrete** — `save` / `bewaar` /
`bookmark` / `onthoud` / `on my list` / `op m'n lijst` — those ARE
the multilingual surface forms the brain needs to recognise, not
content references.

## [2026-05-14.1]

### Changed — confidence-tier calibration

Confidence tier table tightened in the "Save vs Like" section:

- **1.0** is now reserved for declarative explicit claims with
  clear prior experience and no hedge ("[item] is my favourite
  [category]", "[item] was [strong-positive-past-tense]", "I love
  [item]"). Previously documented as "0.85-1.0", which encouraged
  hosts to score every explicit like at 0.9 — producing a fuzzy
  taste profile over time.
- **0.85-0.95** for explicit claims with softening hedges ("I
  think", "denk dat", "best wel", "kind of").
- **0.5-0.7** for casual mentions, prior experience implied.
- **0.2-0.4** for ambiguous acks on fresh suggestions (no
  prior-experience claim).

### Changed — save vs soft-like distinction

A positive ack on a fresh suggestion ("sounds good", "klinkt
aardig", "[item] is leuk" where [item] was just suggested) is now
documented as a **soft like** (`liked_item` with `confidence: 0.3`
and `confidence_source: "ambiguous_ack"`), NOT a `save_item`.

Previous SKILL conflated these: positive acks routed to save,
which collapsed two distinct signals (bookmark intent vs soft
taste signal). The taste graph quietly missed soft signals.

`save_item` is now reserved exclusively for explicit bookmark
verbs (`save` / `bewaar` / `bookmark` / `onthoud` / `ga ik
kijken`). Both actions are independent and can fire together
when the user combines an ack with a save verb ("sounds good,
save it").

## [2026-05-14]

### Added — confidence scores on liked / disliked items

`liked_items[]` and `disliked_items[]` now accept an optional
`confidence` field (0-1) plus a `confidence_source` label
(`"explicit_like"` / `"casual_mention"` / `"ambiguous_ack"`).
Cohort matching weighs anchors by confidence — low-confidence
items land on the profile (so the brain has continuity) but
don't dominate cohort retrieval. Missing `confidence` defaults
to 1.0 for backwards compat.

## [2026-05-13]

### Added — save-for-later distinction (save_item / list_saved_items / remove_saved_item)

New tool family for items the user wants to come back to but has
NOT yet experienced. Cleanly separates "interested" (save) from
"liked" (experienced + positive). Save does NOT touch the cohort
signal — softer "interested" tier.

## [2026-05-12]

### Added — feed + account-management surfaces

**Feed tools.** Two new low-cost / no-cost ways to pull picks
without a full recommend call:

- `POST /api/v1/recommend/more` + MCP `recommend_more` — single-slot
  top-up. Swap ONE pick out of an already-shown carousel without
  re-running the whole recommend. Same personalisation inputs as
  `recommend_cross`. Consumes one call credit.
- `POST /api/v1/popular` + MCP `get_popular` — server-cached
  "what's popular right now" feed. Locale + categories scoped, with
  a per-cohort layer over a shared baseline. Cheap starting point
  when the user hasn't given an anchor. Does NOT consume a credit
  (cache-only).

The `ask` tool's chat brain now uses both tools natively:
"what's popular?" / "wat is populair?" pulls from the cache
(~200 ms tool, no LLM recommend cost) instead of firing
`recommend_cross`; "give me a different book for that slot" reaches
for `recommend_more` with the seen-titles list.

**Account-management tools.** Five new identifyAgent-gated
endpoints (none consume a credit) so a host LLM can manage the
end-user's Like Me Like shadow profile end-to-end:

- `DELETE /api/v1/me` + MCP `delete_my_account` — wipe account
  end-to-end (CASCADE on every per-user table). Idempotent: each
  call wipes whatever state currently exists.
- `POST /api/v1/me/consent` + MCP `set_training_consent` — toggle
  training-data consent (`granted` / `denied` / `unknown`).
- `POST /api/v1/me/share` + MCP `set_share_settings` — patch
  `screen_name` + `enabled` on the public profile at
  `/profile/{slug}` on the website. Lazy-mints the slug.
- `POST /api/v1/me/rating-log` + MCP `log_rating` — append
  up/down rating events to the training corpus. Same shape as
  the website thumb log; idempotent on `ratingId`; max 100 per
  call.
- `POST /api/v1/me/reason-feedback` + MCP `submit_reason_feedback`
  — per-(user, item) free-text feedback on the LLM "why this fits"
  reason line. Distinct from `log_rating`; captures reaction to
  REASONING, not the pick itself. Upsert semantics.

## [2026-05-11.1]

### Added — host LLMs can undo anchors

- **`unlike_items[]` / `undislike_items[]`** as inputs on every
  personalisation-accepting surface (`ask` tool args, `recommend_cross`
  / `recommend_scoped` tool args, `/api/v1/chat` body,
  `/api/v1/recommend{,/scoped}` body). Mirrors the website's
  thumb-toggle undo for host LLMs. Two shapes accepted: string array
  (`["Liverpool FC", "Mohamed Salah"]`) or the same
  `{title, category?}` shape as `liked_items`. Matching is
  case-insensitive, accent-folded, parenthetical-stripped.
- The typical recovery pattern fits in one round-trip: pass
  `unlike_items` with the bad anchors AND `liked_items` with the
  same titles AND `gift_mode: true` — the server removes the bad
  anchors, then re-applies as a gift session so they don't
  pollute the main profile a second time.
- Both SKILL.md files gain an "Undoing anchors" section explaining
  the contract.

## [2026-05-11]

### Added — Wikipedia URLs in recommendations + admin recovery tool

- **`wikipedia_url` on every recommendation.** Server-populated
  during the existing image-enrichment pass (no extra HTTP calls).
  Locale-aware: Dutch users searching for Dutch titles get
  `nl.wikipedia.org` links; English fallback when the localised
  article doesn't exist. Field is absent when lookup fails entirely
  (rare — most LMLM-suitable items have a Wikipedia article).
  Host LLMs can optionally surface as a clickable reference; both
  SKILL.md files gain a "Wikipedia URLs in recommendations"
  section.
- **`POST /api/admin/user-undo-likes`** — surgical rollback of the
  N most-recently-added liked / disliked entries on a user's
  profile, with summary + cluster_axes + cohort re-derive. Built
  for profile-pollution recovery: when a host LLM forgot to set
  `gift_mode: true` on a "for someone else" turn, the recipient's
  anchors get into the user's main profile and pivot their
  cluster_axes (the 2026-05-10.2 gift heuristic prevents this
  prospectively; this endpoint cleans up sessions where it
  already happened). `?dropLikes=N&dropDislikes=M`.

## [2026-05-10.2]

### Added — host-side attribution + agent-side observability

- **Attribution discipline section** in both SKILL.md files. When
  the host LLM presents recommendations to the end-user, mark the
  line between LML output and the host's own additions ("LML
  suggests X, Y; I'd also add Z because…"). Anti-pattern is calling
  out specifically: 5 picks as a flat list with no marking.
- **`agent_calibration` on atomic recommend tools.** The structured
  output of `recommend_cross`, `recommend_scoped`, and the JSON
  body of `POST /api/v1/recommend/scoped` now carries the same
  signal-quality / missing-signals / hint block that `ask` returns.
  Hosts who skip the chat brain still get per-call feedback.
- **gift_mode heuristic.** Server-side detection of gift-context
  patterns ("voor [naam]", "verjaardag", "for my friend",
  "een cadeau voor X") in the user's message. When detected AND
  `gift_mode` was NOT passed, `gift_mode` lands at the TOP of
  `agent_calibration.missing_signals` with a hint warning about
  profile pollution. Multilingual (Dutch + English at minimum);
  conservative (self-reference patterns suppress).
- **`allow_source_variants` override.** Default behaviour stays
  unchanged: recommendations are NEVER variants of the source
  item — not in the same category and not across categories
  (validator rules B + D enforce this). When the user explicitly
  asks for derivatives ("the soundtrack of X", "the book version
  of Y", "another work by [creator]"), the host LLM can now pass
  `allow_source_variants: true` on `recommend_*` tools (or the
  REST body) to skip rules B + D for that one call.

## [2026-05-10.1]

### Changed — equal weight to dislikes in first-call kickoff

- **Kickoff guidance now pairs `liked_items[]` and `disliked_items[]`.**
  Previous version focused on positives only. Negative space is
  hard for the cohort pipeline to guess from likes alone — explicit
  rejections (genres / titles the user has bounced off) sharpen the
  match meaningfully, so the host should extract both directions
  with the same diligence.
- **Tool description / SKILL.md / agents.md** all explicitly state:
  LMLM does NOT parse `message` text for preferences; only the
  structured `liked_items[]` / `disliked_items[]` arrays feed the
  cohort pipeline. The host LLM is the extractor.
- **`agent_calibration.missing_signals`** gains `disliked_items` as
  a follow-up signal (only flagged once likes have arrived). New
  hint case explains the disliked_items shape and where to source
  negatives from.
- **Same-day sub-revision** (`.1` suffix) so integrators who pulled
  the earlier 2026-05-10 SKILL today see "remote is newer" on the
  lexical version compare.

## [2026-05-10]

### Added — agent quality of life

- **First-call kickoff guidance.** Both SKILL.md files and every
  recipe README now name the asymmetry explicitly (the host LLM
  knows the user from prior conversation; Like Me Like does not)
  and prescribe two patterns: confident extraction (pass items
  directly when the user has unambiguously praised them) or
  propose-and-confirm ("I'll factor in X, Y, Z that you've
  mentioned loving — that OK?"). Anti-pattern called out: don't
  fire a generic call and accept the generic reply as the
  product's ceiling.
- **`agent_calibration` response field.** Every chat-orchestrator
  response (`POST /api/v1/chat` JSON body and MCP `ask`
  `structuredContent`) now carries a programmatic feedback block
  for the host LLM: `signal_quality` (`weak` / `partial` / `rich`),
  `missing_signals[]` ordered by impact, and a one-sentence `hint`.
  Replaces having to memorise input-passing rules with per-turn
  feedback the host reacts to.
- **Cold-start cohort prep for agent flow.** The first `ask` /
  `chat` call without `liked_items` now triggers a Haiku-tier
  early-sketch summary + embedding + cohort assign synchronously
  (~10–15 s on first call), so the chat brain has a learned
  profile to ground in even on turn 1. Mirrors what the website's
  `/api/init` does for cold-start visitors. Subsequent calls
  reuse the warm signal.
- **`/api/v1/skills/versions` endpoint.** Returns the canonical
  ISO-date version stamp for each shipped SKILL.md plus their
  raw URLs, so integrators can compare against their local
  copies.

### SKILL.md frontmatter additions

- `lml_skill_version: "2026-05-10"`
- `lml_skill_canonical_url: <raw github url>`

## [2026-05-04]

### Added

- **Cost transparency across all surfaces.** Every recipe README
  and both SKILL.md files now explain the 10-call free tier per
  end-user and the x402 / L402 paid path. Tool descriptions
  surface the cost framing for host LLMs to relay accurately.
- **Supported categories list.** All recipes now list the canonical
  category ids (book, movie, song, ..., dier, overig) plus English
  aliases (animal, food, place, artist) that resolve automatically.
- **`animal` / `pet` aliases** added to the category resolver — was
  previously a silent drop; now resolves to canonical `dier`.
- **`unknown_category_ids[]` in `recommend_cross` results** — the
  brain (and host LLMs) can acknowledge dropped categories instead
  of pretending they were returned.
- **Minimum tool timeout note (≥ 60 s).** First call with
  `liked_items` triggers cohort matching that takes 15-30 s extra;
  default 20-30 s timeouts cut the call off.
- **`display_name` upgraded to "always pass when known".** Was
  previously framed as "optional"; replies addressing the user by
  name materially improve perceived quality.

## [2026-05-02]

### Changed

- **All URLs canonicalised to `www.likemelike.com`.** Some MCP
  clients don't follow the apex-domain 307 redirect, so all recipe
  examples now use the www subdomain directly.

### Added

- **Wallet compatibility table** for x402 USDC payments,
  documenting the [coinbase/x402#623](https://github.com/coinbase/x402/issues/623)
  CDP-side limitation with Smart-Wallet sigs (ERC-6492 wrapped
  signatures aren't yet unwrapped by the facilitator). EOA wallets
  (MetaMask, Rabby, etc.) work end-to-end.

## [2026-04-30]

### Added

- **Lightning Network (L402) as a peer payment rail to x402.**
  USDC on Base via x402 OR sats over Lightning via L402 — same
  challenge / poll / settle envelope, agents pick whichever rail
  matches their wallet.
- **C-lite hosted payment pattern.** A `/pay/<challengeId>` page
  the agent can deep-link the end-user to, server-rendering a QR
  for either rail. Closes the loop for hosts that can't sign
  EIP-712 in their own runtime.

## [2026-04-26]

### Added

- **Initial public release** of the Like Me Like integrations repo.
  MIT licensed. Recipes for: ChatGPT (Custom GPT actions), Claude
  Desktop (MCP), Claude Skills (skill markdown), Gemini (function
  calling), Grok (xAI function calling), Hermes Agent (MCP YAML),
  OpenClaw (MCP + skill).
- **`docs/agents.md`** central guide with curl examples for every
  endpoint plus the JSON-RPC handshake for the MCP transport.
- **`docs/openapi.json`** auto-extracted from the canonical OpenAPI
  source so spec consumers can generate clients.
