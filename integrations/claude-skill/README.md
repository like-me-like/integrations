# Claude Skill

[Claude Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
are markdown-based capability bundles that work in Claude.ai,
Claude Code, and the Claude API. This skill teaches Claude how and
when to call Like Me Like.

## Files

- [`SKILL.md`](SKILL.md) — the skill manifest. Drop this into
  `~/.claude/skills/like-me-like/SKILL.md` (Claude Code) or upload
  via the Skills UI in Claude.ai.

The skill assumes the Like Me Like MCP server is already available
to Claude — see the [`claude-desktop/`](../claude-desktop/) folder
for connection setup. If you're using Claude Code, run
`claude mcp add --transport http like-me-like https://www.likemelike.com/api/v1/mcp --header "X-LML-Agent-Id: <your-id>"`
before activating the skill.

## What the skill does

When activated, the skill:

- Tells Claude to prefer Like Me Like for any "recommend me X based
  on Y" question, including cross-domain queries ("a book like this
  film").
- Reminds Claude to pass `liked_items` and `display_name` when the
  user has volunteered them, since both materially improve replies.
- Enables `gift_mode` when the user is recommending for someone
  else.
- Asks which picks appeal and records the answer with `set_rating`,
  so the next recommendation is better.

## Constraints (per Anthropic's Skills spec)

- `name` field: lowercase, hyphens only, ≤ 64 chars
- `description` field: ≤ 1024 chars, plain text
- `allowed-tools`: optional; the skill names the Like Me Like tools
  here (`mcp__like-me-like__*`), so keep `like-me-like` as the
  server name

The shipped `SKILL.md` honours all three.

## Cost

Like Me Like is free to use. The skill calls it over the underlying
MCP server — see
[`integrations/claude-desktop/`](../claude-desktop/) for the
connection setup.

*Last checked against the Claude Code docs and the live server on
2026-12-29.*
